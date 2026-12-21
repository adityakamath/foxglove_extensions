# Button Extension

A Foxglove extension that provides a configurable toggle or push button for sending boolean commands to ROS 2 systems.

### Features

- **Output Modes:**
  - **Publisher**: Publishes `std_msgs/Bool` messages on state change
  - **Service Call**: Calls `std_srvs/SetBool` service on state change

- **Button Types:**
  - **Toggle**: Click to switch states (latching)
  - **Push**: Active while held (momentary)

- **Appearance:** Configurable colors and text labels for each state

## State Sync

The button follows changes made elsewhere, such as from the ROS 2 CLI or another node.

- **Publisher mode:** the button follows `std_msgs/Bool` messages on the configured topic.
- **Service Call mode:** the button follows successful calls, using [ROS 2 service introspection](https://docs.ros.org/en/lyrical/Tutorials/Demos/Service-Introspection.html) on `<service>/_service_event`.

Service Call mode needs the following:

1. The service server publishes introspection events with contents:

   ```python
   from rclpy.qos import QoSProfile
   from rclpy.service_introspection import ServiceIntrospectionState

   service.configure_introspection(
       node.get_clock(), QoSProfile(depth=10), ServiceIntrospectionState.CONTENTS
   )
   ```

   Use an explicit queue depth. With `qos_profile_system_default`, the request event can be lost when the response follows immediately, and the button then does not update.

2. `foxglove_bridge` 3.4.3 or newer, with hidden topics included:

   ```sh
   ros2 launch foxglove_bridge foxglove_bridge_launch.xml include_hidden:=true
   ```

Without these, service calls from the button still work, but external calls are not shown. Events are not replayed, so a newly opened panel shows the inactive state until the next change.

## Configuration

Access the panel settings (gear icon) to configure:

| Setting | Description | Default |
|---------|-------------|---------|
| **Output Mode** | Choose between `Publisher` (topic) or `Service Call` | `Publisher` |
| **Topic/Service Name** | The ROS 2 topic or service name | `/button` |
| **Button Type** | `Toggle` (latching) or `Push` (momentary) | `Toggle` |
| **Active Color** | Color when button is in active state | Green (#10B981) |
| **Inactive Color** | Color when button is in inactive state | Red (#EF4444) |
| **Active Text** | Optional label shown in active state | (empty) |
| **Inactive Text** | Optional label shown in inactive state | (empty) |

## Installation

**From releases:** Download the `.foxe` file → **Extensions** → **Install Extension** in Foxglove

**From source:**
```sh
cd foxglove_extensions/button
npm install && npm run local-install
```

Restart Foxglove (`Ctrl+R` / `Cmd+R`) and add the Button panel.

## Develop

Install dependencies and build:

```sh
npm install
npm run local-install
```

Refresh Foxglove (`Ctrl+R`) to see changes.

### Development Tips

- **Hot Reload**: Changes require rebuilding (`npm run local-install`) and refreshing Foxglove (`Ctrl+R`)
- **Debugging**: Open Foxglove DevTools (**Help** → **Toggle Developer Tools**) to see console logs
- **State Persistence**: Button settings are saved per-layout and persist across sessions
- **Testing**: Configure the button with a test topic and use `ros2 topic echo` to verify output

## License

This extension is licensed under the Apache License 2.0.

## Support

Create an issue on the repository or contact [Kamath Robotics](https://kamathrobotics.com).

---

**Keywords**: button, control, boolean, publisher, service, toggle, push, ros, ros2, foxglove
