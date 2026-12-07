---
layout: post
title: ROS 2 on an Arduino Uno Q
tag: [ros2, ros2_control, arduino]
repo: nnarain/msgpack_hardware
---

I bought myself an Arduino Uno Q as a little Christmas present. I'm actually really liking it and it does seem perfect for robotics projects.

Basically the Uno Q has an embedded linux system as well as an STM32U5 co-processor. Which is something I've been thinking about building myself for a while.

I really like how integrated it feels. No SD card to mess with. Just plug in a USB cable and go. You can connect to it over wifi or use `adb` to interface with it over the serial link.

If you want to interface with the STM32 from you "Arduino App", Arduino provides the "Arduino Router", a daemon that talks to the co-processor using `messagepack` rpc.

So naturally I wanted to get ROS on this thing. The official Arduino tutorials use docker (as the embedded linux system is debian based), however I want to try using Pixi.

In a [previous post]({% post_url 2026-10-20-ROS 2 and Pixi on a Raspberry Pi %}) I used pixi to install ROS 2 on my Raspberry Pi. It felt like a good option here.

## Installing Pixi and ROS

Honestly this is dead simple. It's more simple then the official tutorials.

Install Pixi

```bash
$ curl -fsSL https://pixi.sh/install.sh | sh
```

Create a pixi workspace:

```bash
pixi init my_ros_ws -c https://prefix.dev/robostack-humble -c https://prefix.dev/conda-forge
cd my_ros_ws
pixi add ros-jazzy-ros-base
```

You will having something like this:

```toml
[workspace]
channels = ['https://prefix.dev/robostack-jazzy', 'https://prefix.dev/conda-forge']
name = "my_ros_ws"
platforms = ['linux-aarch64']
version = "0.1.0"

[tasks]

[dependencies]
ros-jazzy-ros-base = ">=0.11.0,<0.12"
```

That's it...

## RPC Blink

```c++
#include <Arduino_RouterBridge.h>

void set_led_state(bool state)
{
  digitalWrite(LED_BUILTIN, state ? LOW : HIGH);
}

void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, HIGH);
  Bridge.begin();
  Bridge.provide("set_led_state", set_led_state);
}

void loop() {}
```

Upload the STM32 manually (I found this was necessary as I'm not sure how to "detach" an Arduino labs app)

```bash
arduino@unoq: arduino-cli upload --fqbn arduino:zephyr:unoq --port /dev/ttyHS1 .
```

## Controlling LEDs with ROS 2 control

I'll probably write more about this in the future. But will keep it simple for this one. If I'm using ROS. I want to use ros2_control as my go to for interfacing with hardware. As I mentioned above, the Arduino Uno Q using the Arduino Router for communication. Basically you connect to the router daemon socket and send MessagePack RPC message and the router will send it to the STM32.

So to connect ros2_control to the STM32 we have write a hardware component that can connect to the daemon socket and send rpc messages. The Arduino [official tutorials](https://docs.arduino.cc/tutorials/uno-q/routerbridge-multilanguage/) have an example of this to I just copied it to a hardware component.

The main thing is using the `msgpack` library to create a notify frame and send it to the router socket.

```c++
bool Transport::notify(const std::string & method, bool value, std::string & error)
{
  if (fd_ < 0) {
    error = "Transport is not open";
    return false;
  }

  msgpack::sbuffer buffer;
  msgpack::packer<msgpack::sbuffer> packer(buffer);
  packer.pack_array(3);
  packer.pack(2);
  packer.pack(method);
  packer.pack_array(1);
  packer.pack(value);

  ssize_t written;
  do {
    written = socket_ ? ::send(fd_, buffer.data(), buffer.size(), MSG_NOSIGNAL) :
      ::write(fd_, buffer.data(), buffer.size());
  } while (written < 0 && errno == EINTR);
  if (written < 0 || static_cast<size_t>(written) != buffer.size()) {
    error = written < 0 ? std::strerror(errno) : "Partial MessagePack frame written";
    close();
    return false;
  }
  return true;
}
```

Minimal URDF:

```xml
<?xml version="1.0"?>
<robot name="uno_q_led">
  <link name="base_link"/>
  <ros2_control name="uno_q" type="system">
    <hardware>
      <plugin>msgpack_hardware/MsgPackHardware</plugin>
      <param name="transport">unix</param>
      <param name="path">/var/run/arduino-router.sock</param>
      <param name="rpc_method">set_led_state</param>
    </hardware>
    <gpio name="led">
      <command_interface name="value"/>
    </gpio>
  </ros2_control>
</robot>
```

For this example, the hardware component assumes it's just controlling a single GPIO (bool) value. The rpc method is specified as a parameter.

I'm using a simple forward command controller to control the LED.

```yaml
controller_manager:
  ros__parameters:
    update_rate: 10
    led_controller:
      type: forward_command_controller/ForwardCommandController

led_controller:
  ros__parameters:
    joints: [led]
    interface_name: value
```

And a launch file to bring it together.

```python
from pathlib import Path

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    examples = Path(get_package_share_directory('msgpack_hardware')) / 'examples'
    robot_description = (examples / 'led.urdf').read_text()
    return LaunchDescription([
        Node(
            package='robot_state_publisher', executable='robot_state_publisher',
            parameters=[{'robot_description': robot_description}],
        ),
        Node(
            package='controller_manager', executable='ros2_control_node',
            parameters=[str(examples / 'controllers.yaml')], output='screen',
        ),
        Node(
            package='controller_manager', executable='spawner',
            arguments=['led_controller', '--controller-manager', '/controller_manager'],
            output='screen',
        ),
    ])
```

I sent this package over to uno and built it locally. Then

```bash
user@ubuntu: ros2 launch msgpack_hardware led.launch.py
```

Then you can use the topic to control the LEDs

```bash
ros2 topic pub --once /led_controller/commands std_msgs/msg/Float64MultiArray '{data: [1.0]}'
ros2 topic pub --once /led_controller/commands std_msgs/msg/Float64MultiArray '{data: [0.0]}'
```

