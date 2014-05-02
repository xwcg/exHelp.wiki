This documentation assumes that you have exposed a new exHelp to the global variable "x".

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

- x.defer(**function** _e_, [**object** _context_ = undefined, [**array** _args_ = [], [**int** _time_ = 1]]])
Defer function _e_, so it is executed at the end of the execution stack (i.e. next time there is some free idle time) [and passes _context_ to function call [and with arguments _args_ [ and after _time_ miliseconds]]]