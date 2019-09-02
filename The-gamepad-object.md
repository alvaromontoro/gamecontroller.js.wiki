
The connected gamepads will be stored in a list of `gamepad` objects. **This `gamepad` object is not the default one returned by the browser** but an interface to interact with it and simplify its usability.

## Properties

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><code>id</code></td>
      <td valign="top">String</td>
      <td>ID of the controller.</td>
    </tr>
    <tr>
      <td valign="top"><code>axes</code></td>
      <td valign="top">Integer</td>
      <td>Number of axes/joysticks available on the gamepad.<br>Notice that in some cases, what may seem like directional buttons are in reality a joystick.</td>
    </tr>
    <tr>
      <td valign="top"><code>axeThreshold</code></td>
      <td valign="top">Number</td>
      <td>Indicates the axe/joystick sensitivity threshold (when should the directional event be triggered).<br>Values must be numeric and range between 0.0 and 1.0 (included).</td>
    </tr>
    <tr>
      <td valign="top"><code>buttons</code></td>
      <td valign="top">Integer</td>
      <td>Number of buttons available on the gamepad.</td>
    </tr>
    <tr>
      <td valign="top"><code>mapping</code></td>
      <td valign="top">String</td>
      <td>
      Indicates if the gamepad matches the standard gamepad layout specified in the <a href="https://w3c.github.io/gamepad/#fig-visual-representation-of-a-standard-gamepad-layout">W3C definition</a>.<br>
        Possible values <code>"standard"</code> or <code>""</code>. <br><br>
        <strong>If the value is <code>""</code>, developers may want to prompt a remap option to the users, as the buttons may not match the default ones displayed below.</strong>.
      </td>
    </tr>
    <tr>
      <td valign="top"><code>vibration</code></td>
      <td valign="top">Boolean</td>
      <td>Indicates if the vibration is supported for the gamepad/browser combination.<br>This is an experimental feature.</td>
    </tr>
  </tbody>
</table>

## Methods

<table>
  <thead>
    <tr>
      <th>Name and Parameters</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><code>.on(EVENTNAME, CALLBACK)</code></td>
      <td>
        Associates a function (callback) to be executed when the specified event is triggered (see list of events below).<br>
        Example of use:<br><br>
        <pre><code>gamepad.on("start", function() {
  console.log("Start button was pressed!")
})</code></pre><br/>
        At most one action can be associated to each event at any given moment.
      </td>
    </tr>
    <tr>
      <td valign="top"><code>.off(EVENTNAME)</code></td>
      <td>
        Deassociates the event handler, so no action is performed when the event is triggered.<br>
        Example of use:<br><br>
        <pre><code>gamepad.off("select");</code></pre>
      </td>
    </tr>
    <tr>
      <td valign="top"><code>.vibrate([INTENSITY], [DURATION])</code></td>
      <td>
        Triggers the gamepad vibration (if available). It can be called with up to two parameters<br><br>
        <ul> 
          <li>Intensity: the intensity of the vibration. It will be a number between 0 and 1.</li>
          <li>Duration: the duration of the vibration in milliseconds.</li>
        </ul>
        It can also be called without parameters, in which case, the default values will be an intensity of 0.75 for a duration of 500 milliseconds (half a second).<br>
        Example of use:<br><br>
        <pre><code>// gamepad will vibrate 1 second at highest intensity
gamepad.vibrate(1, 1000);</code></pre>
     </td>
    </tr>
    <tr>
      <td valign="top"><code>.set(PROPERTY, VALUE)</code></td>
      <td>
        Sets the value of a property. At the moment, only the <code>axeThreshold</code> property can be used with this method.<br>
        Example of use:<br><br>
        <pre><code>gamepad.set('axeThreshold', 0.5);</code></pre>
      </td>
    </tr>
  </tbody>
</table>
  

## Associated Events

This is a list of the events that can be associated to the `gamepad` object. They are the name of the button or directional joystick that will trigger the event when pressed/moved. 

Not all events will be available in all the gamepads. E.g. if a gamepad only has 10 buttons, the events for button 11-16 will never be triggered. Also, aliases will work in `"standard"` gamepads (see properties above), but may not work as expected on non-standard gamepads.

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><code>button0</code></td>
      <td>Triggered when button 0 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button1</code></td>
      <td>Triggered when button 1 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button2</code></td>
      <td>Triggered when button 2 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button3</code></td>
      <td>Triggered when button 3 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button4</code></td>
      <td>Triggered when button 4 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button5</code></td>
      <td>Triggered when button 5 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button6</code></td>
      <td>Triggered when button 6 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button7</code></td>
      <td>Triggered when button 7 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button8</code></td>
      <td>Triggered when button 8 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button9</code></td>
      <td>Triggered when button 9 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button10</code></td>
      <td>Triggered when button 10 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button11</code></td>
      <td>Triggered when button 11 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button12</code></td>
      <td>Triggered when button 12 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button13</code></td>
      <td>Triggered when button 13 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button14</code></td>
      <td>Triggered when button 14 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button15</code></td>
      <td>Triggered when button 15 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>button16</code></td>
      <td>Triggered when button 16 is pressed.</td>
    </tr>
    <tr>
      <td valign="top"><code>up0</code></td>
      <td>Triggered when the first axe/joystick is moved up.</td>
    </tr>
    <tr>
      <td valign="top"><code>down0</code></td>
      <td>Triggered when the first axe/joystick is moved down.</td>
    </tr>
    <tr>
      <td valign="top"><code>right0</code></td>
      <td>Triggered when the first axe/joystick is moved right.</td>
    </tr>
    <tr>
      <td valign="top"><code>left0</code></td>
      <td>Triggered when the first axe/joystick is moved left.</td>
    </tr>
    <tr>
      <td valign="top"><code>up1</code></td>
      <td>Triggered when the second axe/joystick is moved up.</td>
    </tr>
    <tr>
      <td valign="top"><code>down1</code></td>
      <td>Triggered when the second axe/joystick is moved down.</td>
    </tr>
    <tr>
      <td valign="top"><code>right1</code></td>
      <td>Triggered when the second axe/joystick is moved right.</td>
    </tr>
    <tr>
      <td valign="top"><code>left1</code></td>
      <td>Triggered when the second axe/joystick is moved left.</td>
    </tr>
    <tr>
      <td valign="top"><code>start</code></td>
      <td>Triggered when Start button is pressed.<br>This is an alias for event <code>button9</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>select</code></td>
      <td>Triggered when Select button is pressed.<br>This is an alias for event <code>button8</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>power</code></td>
      <td>Triggered when Power button is pressed (e.g. the Xbox logo in an Xbox controller).<br>This is an alias for event <code>button16</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>l1</code></td>
      <td>Triggered when the left back button 1 is pressed.<br>This is an alias for event <code>button4</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>l2</code></td>
      <td>Triggered when left back button 2 is pressed.<br>This is an alias for event <code>button6</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>r1</code></td>
      <td>Triggered when right back button 1 is pressed.<br>This is an alias for event <code>button5</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>r2</code></td>
      <td>Triggered when right back button 2 is pressed.<br>This is an alias for event <code>button7</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>up</code></td>
      <td>Triggered when the main/first axe/joystick is moved up.<br>This is an alias for event <code>up0</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>down</code></td>
      <td>Triggered when the main/first axe/joystick is moved down.<br>This is an alias for event <code>down0</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>right</code></td>
      <td>Triggered when the main/first axe/joystick is moved right.<br>This is an alias for event <code>right0</code>.</td>
    </tr>
    <tr>
      <td valign="top"><code>left</code></td>
      <td>Triggered when the main/first axe/joystick is moved left.<br>This is an alias for event <code>left0</code>.</td>
    </tr>
  </tbody>
</table>

These names are not arbitrary. They match the buttons and axes described in the [W3C Gamepad API specicification](https://w3c.github.io/gamepad/#fig-visual-representation-of-a-standard-gamepad-layout):

![https://github.com/alvaromontoro/gamecontroller.js/blob/master/public/gamepad.svg](https://github.com/alvaromontoro/gamecontroller.js/blob/master/public/gamepad.svg)