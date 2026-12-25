# kamath-robotics-button version history

## Unreleased

- A button with no known state is grey and labelled **Unknown**, not shown as inactive
- Push button: one tap on a touch screen sends one `true` and one `false`, not two of each
- Push button: releases when a touch is cancelled, the button loses focus or the panel closes
- Push button: works with Space and Enter, and ignores right clicks

## 0.0.2

- Button state follows changes made outside the panel: `std_msgs/Bool` messages in publisher mode, and a state source in service mode
- Service mode: optional **State Topic** setting for a `std_msgs/Bool` topic that reports the current state
- Service mode: without a State Topic, service introspection events are used (`<service>/_service_event` with `foxglove_bridge` `include_hidden:=true`, or remapped to `<service>/service_event`)
- A hint is shown in service mode when there is no source of state feedback
- A toggle reverts if its service call fails or returns `success: false`
- A push button only releases what was pressed in the panel
- Documentation: state sync, troubleshooting, and installation from a `.foxe` file

## 0.0.1

- Initial release
- Toggle and push button modes
- Publisher mode: publishes `std_msgs/Bool` on a configurable topic
- Service mode: calls a `std_srvs/SetBool` service
- Configurable active/inactive colors and label text
- Responsive button sizing that scales with panel dimensions
