This documentation assumes that you have exposed a exHelp to the global variable "x" for convenience. Without having done so, simply replace "x" with "exHelp" which is exposed by default.

# Adding your own functions

- x.extend(**object** _obj_)
Extends the current exHelp instance with _obj_.

# Storage Functions (Non-Persistent)

All storage functions here only manage an internal object to save data and to use them globally over your app. You are still responsible to persistently save this information (with localStorage for example).

- x.addStorage(**string** _name_)
Creates a new Storage Object called _name_ and returns a reference to it.

- x.getStorage(**string** _name_)
Returns a reference to the Storage Object _name_ or undefined it it does not exist.

- x.storage(**string** _name_)
Returns a reference to the Storage Object _name_ or creates it and then returns a reference to it if it does not exist. 

# Events

exHelp includes a very simple and lightweight event/subscriber model.

- x.subscribe(**string** _name_, **function** _callback_)
Subscribes the _callback_ to event _name_

- x.unsubscribe(**string** _name_, **function** _callback_)
Unsubscribes the _callback_ from event _name_#

- x.clearSubscriptions(**string** _name_)
Unsubscribes all subscribed functions from event _name_

- x.trigger(**string** _name_, [**array** _e_ = [], [**boolean** _clearAfter_ = false, [**boolean** _immediate_ = false]]])
Triggers event _name_ [and passes array _e_ as arguments to the callback function [and if _clearAfter_ is **true**, all subscribers will be cleared from the event after triggering [and if _immediate_ is set to **true** the event will be executed immediately instead of being deferred  ]]]

# Deferring Functions

Normally functions will execute the moment you call them and often that is exactly what you want. However, in a responsive web application doing this can lead to stuttering and you may want to defer the execution of a function to a point when other intensive operations have been completed.

- x.defer(**function** _e_, [**object** _context_ = undefined, [**array** _args_ = [], [**int** _time_ = 1]]])
Defer function _e_, so it is executed at the end of the execution stack (i.e. next time there is some free idle time) [and passes _context_ to function call [and with arguments _args_ [ and after _time_ miliseconds]]]

# JSON Functions

These JSON functions will not stop your code when an error occurs but instead just return null

- x.jsonParse(**string** _str_)
Parses JSON _str_ and returns an object or **null** if an error occurred.

- x.jsonStringify(**object** _obj_)
Stringyfies object _obj_ and returns a JSON string or **null** if an error occurred.

# Randomization

It's always handy to have some helper functions to generate commonly needed random stuff!

- x.random.number(**Number** _min_, **Number** _max_)
Generates a random number between _min_ and _max_

- x.random.string(**Int** _len_, [**boolean** _upper_ = false])
Generates a random string of length _len_ [and in UPPERCASE if _upper_ is set to **true**]

- x.random.hex(**Int** _len_)
Generates a random HEX String ([a-f0-9]) of length _len_

- x.random.guid()
Generates a random GUID ([a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12})

- x.random.hexColor()
Generates a random HEX Color (#[a-f0-9]{6})

- x.random.date(**Date** _min_, **Date** _max_)
Generates a random date between _min_ and _max_ **Requires exHelpDate Extension**

# Array Helper

- x.array.clone(**Array** _a_)
Returns a copy of array _a_. I.e.: No references, you can freely edit this one without changing the original array.

# Math Helpers

- x.math.Percentage.XofY(**Number** _current_, **Number** _max_)
Returns the percentage given a maximum value of _max_ and the current value of _current_

# Color Helpers

- x.color.HexToRGB(**string** _hex_)
Returns an RGB Object {r,g,b} for HEX Color string _hex_

- x.color.HexToHSV(**string** _hex_)
Returns an HSV Object {h,s,v} for HEX Color string _hex_

- x.color.RGBToHex(**RGBObject** _rgb_)
Returns a HEX Color String for RGB Object _rgb_

- x.color.RGBToHex(**Int** _red_, **Int** _green_, **Int** _blue_)
Returns a HEX Color String for given color values _red_, _green_ and _blue_

- x.color.RGBToHSV(**Int** _red_, **Int** _green_, **Int** _blue_)
Returns an HSV Color Object for given color values _red_, _green_ and _blue_

- x.color.HSVToRGB(**Int** _h_, **Int** _s_, **Int** _v_)
Returns an RGB Color Object for given HSV values _h_, _s_ and _v_

- x.color.HSVToHex(**Int** _h_, **Int** _s_, **Int** _v_)
Returns a HEX Color String for given HSV values _h_, _s_ and _v_

- x.color.Saturate(**Color** _color_, **Int** _intensity_)
Sets saturation of color _color_ (Color object or Hex String) to _intensity_% and returns the color in input format.

- x.color.Lightness(**Color** _color_, **Int** _intensity_)
Sets the lightness (brightness) of color _color_ (Color object or Hex String) to _intensity_% and returns the color in input format.

# A few cookie helper functions

- (**array**) x.cookies.cookies
Array holding cookies that have been read with x.cookies.Read()

- x.cookies.Read()
Reads all current cookies into array x.cookies.cookies

- x.cookies.Clear()
Sets all current cookies to expire

# String Helper Functions

- x.string.pad(**String** _str_, **String** _char_, **Int** _num_)
Left-Pads string _str_ with _char_ until it is at least _num_ characters long.

# Browser Detection

Sometimes you just need to do that one little workaround for one specific browser.

These are all getters, aka. properties, you cannot set the value only get it

- x.browser.isMobile
true if it's a mobile device

- x.browser.isTouch
true if the device supports touch input

- x.browser.isFirefox
true if the browser is a variation of the Mozilla Firefox Browser

- x.browser.isChrome
true if the browser is Google Chrome

- x.browser.isSafari
true if the browser is Apple Safari

- x.browser.isOpera
true if the browser is Opera

- x.browser.isMSIE
true if the browser is Microsoft Internet Explorer

- x.browser.isIEMobile
true is the browser is MS Internet Explorer on Windows Phone 8+ Devices

- x.browser.isWebkit
true if the browser is part of the Webkit family

- x.browser.isiOS
true if the device is running iOS

- x.browser.isiOS7
true if the device is running iOS 7.*

- x.browser.supportsHistoryAPI
true if the browser supports the History API

# Checking Functions

- x.isString(**anything** _e_)
True if the argument _e_ is a string

- x.isjQuery(**anything** _e_)
True if the argument _e_ is a jQuery object

- x.isFunction(**anything** _e_)
True if the argument _e_ is a function