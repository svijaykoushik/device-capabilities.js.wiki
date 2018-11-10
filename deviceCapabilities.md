## Class: deviceCapabilities
Identifies the device's capabilities.
_source: [deviceCapabilities.js line 18](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L18)_

ancestor: [Device](https://github.com/svijaykoushik/device-capabilities.js/wiki/Device)
## Constructor
`deviceCapabilities()`

creates a new instance of deviceCapabilities.
## Private Properties
[`ua`](#ua:-string)

#### ua: _string_
The User Agent of the client browser.

This property automatically stores the User agent string of the client browser. This property is used internally and should not be modified.

_source: [deviceCapabilities.js line 158](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L158)_
### Public Properties
[`android`](#android:-boolean) - [`androidBrowser`](#androidBrowser:-boolean) - [`blackberry`](#blackberry:-boolean) - [`canvas`](#canvas:-boolean) - [`chrome`](#chrome:-boolean) - [`chromeMobile`](#chromeMobile:-boolean) - [`desktop`](#desktop:-boolean) - [`edge`](#edge:-boolean) - [`edgeMobile`](#edgeMobile:-boolean) - [`fireFox`](#fireFox:-boolean) - [`fireFoxMobile`](#fireFoxMobile:-boolean) - [`gamepad`](#gamepad:-boolean) -  [`ie`](#ie:-boolean) - [`ieMobile`](#ieMobile:-boolean) - [`iOS`](#iOS:-boolean) - [`kindle`](#kindle:-boolean) - [`linux`](#linux:-boolean) - [`localStorage`](#localStorage:-boolean) - [`mac`](#mac:-boolean) - [`mobile`](#mobile:-boolean) - [`opera`](#opera:-boolean) - [`safari`](#safari:-boolean) - [`silk`](#silk:-boolean) - [`touch`](#touch:-boolean) - [`webOS`](#webOS:-boolean) - [`windows`](#windows:-boolean) - [`windowsPhone`](#windowsPhone:-boolean)  
#### android: _boolean_

is device running android?

This property is set to `true` if the device is running Android operating system.

_source: [deviceCapabilities.js line 68](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L68)_

#### androidBrowser: _boolean_

is the client browser default Andorid browser?

This property is set to `true` when the client browser is the Android stock browser.

_source: [deviceCapabilities.js line 143](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L143)_

#### blackberry: _boolean_
is the device running blackberry?

This property is set to `true` if the device is running BlackBerry operating system.

#### canvas: _boolean_

does the client device support canvas API?

This property is set to `true` if the client browser suppoets HTML5 canvas API.

_source: [deviceCapabilities.js line 38](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L38)_

#### chrome: _boolean_
is the client Chrome browser?

This property is set to `true` if the client browser is Chrome.

_source: [deviceCapabilites.js line 93](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L93)_

#### chromeMobile: _boolean_
is the cilent mobile version of chrome?

This property is set to `true` if the client browser is mobile version of Chrome.

_source: [deviceCapabilites.js line 123](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L123)_

#### desktop: _boolean_
is the cilent device desktop?

This property is set to `true` if the client device is a desktop.

_source: [deviceCapabilites.js line 23](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L23)_

#### edge: _boolean_
is the cilent browser is Edge?

This property is set to `true` if the client browser is Edge.

_source: [deviceCapabilites.js line 113](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L113)_

#### edgeMobile: _boolean_
is the cilent browser is mobile version of Edge?

This property is set to `true` if the client browser is mobile version of Edge.

_source: [deviceCapabilites.js line 138](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L138)_

#### firefox: _boolean_
is the cilent browser is fireFox?

This property is set to `true` if the client browser is Firefox.

_source: [deviceCapabilites.js line 98](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L98)_

#### firefoxMobile: _boolean_
is the cilent browser is mobile version of fireFox?

This property is set to `true` if the client browser is mobile version of Firefox.

_source: [deviceCapabilites.js line 128](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L128)_

#### gamepad: _boolean_

does the client device support gamepad API?

This property is set to `true` if the client browser supports HTML5 gamepad API.

_source: [deviceCapabilities.js line 33](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L33)_

#### ie: _boolean_
is the cilent browser internet explorer?

This property is set to `true` if the client browser is Internet Explorer.

_source: [deviceCapabilites.js line 118](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L118)_

#### ieMobile: _boolean_
is the cilent browser is mobile version of internet explorer?

This property is set to `true` if the client browser is mobile version of Internet Explorer.

_source: [deviceCapabilites.js line 133](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L133)_  

#### iOS: _boolean_

is device running iOS?

This property is set to `true` if the device is running iOS operating system.

_source: [deviceCapabilities.js line 73](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L73)_  

#### kindle: _boolean_

is device is a kindle device?

This property is set to `true` if the device is a kindle device.

_source: [deviceCapabilities.js line 83](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L83)_
  
#### linux: _boolean_

is device running linux?

This property is set to `true` if the device is running linux operating system.

_source: [deviceCapabilities.js line 53](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L53)_
  
#### localStorage: _boolean_

does the browser support local storage API?

This property is set to `true` if the client browser supports local storage API.

_source: [deviceCapabilities.js line 153](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L153)_
  
#### mac: _boolean_

is device running mac?

This property is set to `true` if the device is running apple mac operating system.

_source: [deviceCapabilities.js line 58](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L58)_
  
#### mobile: _boolean_

is device a mobile device?

This property is set to `true` if the device is a mobile phone or a tablet.

_source: [deviceCapabilities.js line 43](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L43)_
  
#### opera: _boolean_

is the browser opera?

This property is set to `true` if the client browser is Opera.

_source: [deviceCapabilities.js line 103](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L103)_
  
#### silk: _boolean_

is the browser Amazon Silk?

This property is set to `true` if the client browser is Amazon Silk.

_source: [deviceCapabilities.js line 148](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L148)_
  
#### safari: _boolean_

is the browser Safari?

This property is set to `true` if the client browser is Apple's Safari.

_source: [deviceCapabilities.js line 108](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L108)_
  
#### touch: _boolean_

does the browser support touch?

This property is set to `true` if the client browser supports touch API.

_source: [deviceCapabilities.js line 28](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L28)_
  
#### webOS: _boolean_

is device running webOS?

This property is set to `true` if the device is running webOS operating system.

_source: [deviceCapabilities.js line 78](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L78)_
  
#### windows: _boolean_

is device running windows?

This property is set to `true` if the device is running Microsoft's Windows operating system.

_source: [deviceCapabilities.js line 48](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L48)_
  
#### windowsPhone: _boolean_

is device running windowsPhone?

This property is set to `true` if the device is running Microsoft's Windows Phone operating system.

_source: [deviceCapabilities.js line 63](https://github.com/svijaykoushik/device-capabilities.js/blob/09805fdf616ece5c4ea2cfa76030e09ffb32f797/src/deviceCapabilities.js#L63)_