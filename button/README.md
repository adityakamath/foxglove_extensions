# Button Extension

A Foxglove extension that provides a configurable toggle or push button for sending boolean commands to ROS 2 systems.

### Features

- **Output Modes:**
  - **Publisher**: Publishes `std_msgs/Bool` messages on state change
  - **Service Call**: Calls `std_srvs/SetBool` service on state change

- **State Sync:** Follows changes made from the CLI or other nodes, through a state topic or service events

- **Button Types:**
  - **Toggle**: Click to switch states (latching)
  - **Push**: Active while held (momentary)

- **Appearance:** Configurable colors and text labels for each state

## State Sync

The button follows changes made elsewhere, such as from the ROS 2 CLI or another node.

- **Publisher mode:** the button follows `std_msgs/Bool` messages on the configured topic.
- **Service Call mode:** clicks call the service. The state comes from the first of these that applies:

| Condition | State comes from |
|---|---|
| **State Topic** is set | That `std_msgs/Bool` topic. No bridge or server changes needed. Publish it as transient local so new panels get the current state. |
| `<service>/_service_event` is visible | Service introspection events (`foxglove_bridge` with `include_hidden:=true`) |
| `<service>/service_event` is visible | The same events, remapped with `-r /my_service/_service_event:=/my_service/service_event` |
| None of the above | Nothing. The button still calls the service, but does not follow external changes. |

To use [ROS 2 service introspection](https://docs.ros.org/en/lyrical/Tutorials/Demos/Service-Introspection.html) events:

1. The service server publishes introspection events with contents:

   ```python
   from rclpy.qos import QoSProfile
   from rclpy.service_introspection import ServiceIntrospectionState

   service.configure_introspection(
       node.get_clock(), QoSProfile(depth=10), ServiceIntrospectionState.CONTENTS
   )
   ```

   Use an explicit queue depth. With `qos_profile_system_default`, the request event can be lost when the response follows immediately, and the button then does not update.

2. `foxglove_bridge` 3.4.3 or newer, with the event topic visible: either remapped as above, or with hidden topics included:

   ```sh
   ros2 launch foxglove_bridge foxglove_bridge_launch.xml include_hidden:=true
   ```

Volatile events are not replayed, so a newly opened panel shows **Unknown** until the next change.

### Using a State Topic

Use this when a node already reports the state on a `std_msgs/Bool` topic. For example:

| Service Name | State Topic |
|---|---|
| `/emergency_stop` | `/emergency_stop_active` |
| `/moveit` | `/moveit_active` |
| `/use_leader` | `/use_leader_active` |

The topic must report every change, including calls that did not come from the button. A minimal latched publisher:

```python
from rclpy.qos import DurabilityPolicy, QoSProfile
from std_msgs.msg import Bool

qos = QoSProfile(depth=1, durability=DurabilityPolicy.TRANSIENT_LOCAL)
state_pub = node.create_publisher(Bool, 'emergency_stop_active', qos)
state_pub.publish(Bool(data=True))  # publish on every change
```

### Button Behavior

- A toggle flips as soon as it is clicked, and reverts if the call fails or returns `success: false`.
- A push button sends `true` while held and `false` on release. It only releases what was pressed in the panel. Mouse, touch, pen, Space and Enter work. It also releases if the touch is cancelled, the button loses focus or the panel closes.
- A grey button labelled **Unknown** means no state has been clicked or received yet. The first click of a toggle sends `true`.
- **No state feedback** under the button means there is no State Topic and no visible service event topic.

> **Safety:** the button is a convenience, not a safety indicator. It can show an old state, for example when the node reporting the state has stopped. A release can also be lost if the connection drops. Do not rely on it to confirm that an emergency stop is engaged or released.

## Troubleshooting

If the button does not follow external calls:

1. **Version:** check that Foxglove shows the latest Button version, then restart Foxglove.
2. **Names:** include the leading `/` in the service and topic names.
3. **State Topic:** `ros2 topic echo <state_topic>` should print a message after each call. If the field is filled in, service events are not used.
4. **Service events:** `ros2 topic echo <service>/_service_event` should show `event_type` 1 and 2 for each call.
   - No messages: introspection is not enabled on the server.
   - `request: []`: introspection is set to metadata only. Use contents.
   - Only `event_type` 2: set an explicit QoS depth on the server.
5. **Bridge:** `ros2 param get /foxglove_bridge include_hidden` should be `True`, unless you use a State Topic or a remap.

## Configuration

Access the panel settings (gear icon) to configure:

| Setting | Description | Default |
|---------|-------------|---------|
| **Output Mode** | Choose between `Publisher` (topic) or `Service Call` | `Publisher` |
| **Topic/Service Name** | The ROS 2 topic or service name | `/button` |
| **State Topic** | Service Call mode only: `std_msgs/Bool` topic with the current state | (empty) |
| **Button Type** | `Toggle` (latching) or `Push` (momentary) | `Toggle` |
| **Active Color** | Color when button is in active state | Green (#10B981) |
| **Inactive Color** | Color when button is in inactive state | Red (#EF4444) |
| **Active Text** | Optional label shown in active state | (empty) |
| **Inactive Text** | Optional label shown in inactive state | (empty) |

## Installation

**From a `.foxe` file:** drag the file into the Foxglove window. To build one:

```sh
cd foxglove_extensions/button
npm install && npm run package
```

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
- **Testing**: In publisher mode, use `ros2 topic echo` to verify output. In service mode, use `ros2 service call` to check that the button follows

## License

This extension is licensed under the Apache License 2.0.

## Support

Create an issue on the repository or contact [Kamath Robotics](https://kamathrobotics.com).

---

**Keywords**: button, control, boolean, publisher, service, toggle, push, ros, ros2, foxglove
