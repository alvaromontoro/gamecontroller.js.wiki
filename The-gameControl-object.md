
After importing the library into your webpage/project, `gameControl` will be available to use. This object comes with a series of properties and methods that will allow to handle the different gamepads connected to the computer. 

## Properties

| Name | Type | Description |
|------|------|-------------|
| `isReady` | Boolean | Specifies if the `gameControl` object is ready and listening for gamepads, or managing already connected ones |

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
        <pre><code>gameControl.on("connect", function() {
  console.log("gamepad connected!")
})</code></pre><br/>
        At most one action can be associated to each event at any given moment.
      </td>
    </tr>
    <tr>
      <td valign="top"><code>.off(EVENTNAME)</code></td>
      <td>
        Deassociates the event handler, so no action is performed when the event is triggered.<br>
        Example of use:<br><br>
        <pre><code>gameControl.off("connect");</code></pre>
      </td>
    </tr>
    <tr>
      <td valign="top"><code>.getGamepad(ID)</code></td>
      <td>
        Returns the gamepad associated to the provided ID or <code>null</code> if none exist. Note that this is not the browser's gamepad, but a <code>gamepad</code> object with different properties and methods (see below section).<br>
        Example of use:<br><br>
        <pre><code>const myGamepad = gameControl.getGamepad(0);</code></pre>
      </td>
    </tr>
    <tr>
      <td valign="top"><code>.getGamepads()</code></td>
      <td>
        Returns a list of the gamepads connected to the browser and managed by <code>gameControl</code>. Note that these are not browser's gamepads. but instance of <code>gamepad</code> with different properties and methods (see below section).<br>
        Example of use:<br><br>
        <pre><code>gameControl.getGamepads();</code></pre>
      </td>
    </tr>
    <tr>
      <td valign="top"><code>.set(PROPERTY, VALUE)</code></td>
      <td>
        Sets the value of a property. This property will be inherited by all the gamepads. At the moment, only the <code>axeThreshold</code> property can be used with this method.<br>
        Example of use:<br><br>
        <pre><code>gameControl.set('axeThreshold', 0.5);</code></pre>
      </td>
    </tr>
  </tbody>
</table>
  

## Associated Events

This is a list of the events that can be associated to `gameController` itself.

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><code>connect</code></td>
      <td>Triggered every time that a gamepad is connected to the browser. It returns an instance of the `gamepad` object described below.</td>
    </tr>
    <tr>
      <td valign="top"><code>disconnect</code></td>
      <td>Triggered when a gamepad is disconnected from the browser.</td>
    </tr>
    <tr>
      <td valign="top"><code>beforeCycle</code></td>
      <td>Triggered before the gamepads are checked for pressed buttons/joysticks movement (before those events are triggered).</td>
    </tr>
    <tr>
      <td valign="top"><code>afterCycle</code></td>
      <td>Triggered after the gamepads are checked for pressed buttons/joysticks movement (after those events have been triggered).</td>
    </tr>
  </tbody>
</table>
