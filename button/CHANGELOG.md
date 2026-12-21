# kamath-robotics-button version history

## 0.2.0

- Optional State Topic setting in service mode
- Service events are also read from a remapped `service_event` topic
- A hint is shown when there is no source of state feedback

## 0.1.0

- Button state follows external changes: topic messages in publisher mode, service introspection events in service mode
- A toggle reverts if its service call fails or returns `success: false`
- A push button only releases what was pressed in the panel

## 0.0.1

- Initial release
- Toggle and push button modes
- Publisher mode: publishes `std_msgs/Bool` on a configurable topic
- Service mode: calls a `std_srvs/SetBool` service
- Configurable active/inactive colors and label text
- Responsive button sizing that scales with panel dimensions
