The standard gamepad layout is described in the [Gamepad API specification](https://w3c.github.io/gamepad/#fig-visual-representation-of-a-standard-gamepad-layout):

![Standard gamepad layout drawn by Alvaro Montoro](https://github.com/alvaromontoro/gamecontroller.js/blob/master/public/gamepad.svg)

Not all gamepads will follow this layout. There are gamepads/joysticks with 4 buttons, or 10 buttons, or 17 buttons... but the gamepads that follow this standard layout will also follow a pattern:

- Button 4 will be the left back button (<kbd>L1</kbd>).
- Button 5 will be the right back button (<kbd>R1</kbd>).
- Button 8 will be the <kbd>Select</kbd>/<kbd>Back</kbd> button.
- Button 9 will be the <kbd>Start</kbd>/<kbd>Forward</kbd> button.

This will allow to simplify the process for standard-layout gamepads. You can check if your gamepad follows this layout by reading the `mapping` property:

```javascript
if (gamepad.mapping === "standard") {
  // the controls have been mapped to the standard layout
} else {
  // the controls may not follow the standard layout
}
```

If the connected gamepad does not follow the standard layout (or even if it does), developers may want to prompt a remapping option, to verify which gamepad button is mapped to which API button. 