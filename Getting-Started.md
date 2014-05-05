# Requirements

You're gonna need a browser (exHelp might work in Node.js, but I cannot confirm nor deny it) and jQuery (any version 1.7+ should do).

# Setup

Add the "exHelp.js" or "exHelp.min.js" to your document via script tags

    <script src="/js/lib/exHelp.min.js" type="text/javascript"></script>

you can also load it asynchronously (just make sure that jQuery is loaded synchronously, **will be fixed to support complete async loading in next patch**)

    <script async src="/js/lib/exHelp.min.js" type="text/javascript"></script>

If you want to make use of the Date Helper plugin, also load the "exHelp_Date[.min].js" file, it shouldn't matter where you load it, since it hooks asynchronously to exHelp, but just to be sure do it after the main file.

Now you should have the exHelp Prototype available and you can create a new exHelp instance by calling:

    var app = new exHelp();

Now all exHelp functionality is accessible via the `app` object. For example:

    var myStorage = app.storage("temp_data"); // Create a new storage object
    // save data to storage
    myStorage.username = "test";
    myStorage.password = app.random.string(6); // Get a random string of length 6

# Extending

You can also add your own functions to exHelp, either by extending the current instance or by extending all current and future instances.

Assume we have got an object with a few functions:

    var o = {
        times: function(num, multi)
        {
            return num * multi;
        }
    };

We can now add this function to our running instance `app`:

    app.extend(o);

Or we can hook it on all running instances, as well as equip all future instances with it:

    exHelpExtend(o);

and then you can simply call

    app.times(2, 4); // = 8

# Best practice

In my opinion (or at least, this is how I do it) put all your functions inside your exHelp instance, this will make everything neat and organized, you can even add your own "subclasses" to keep everything categorized.

Some examples:

    var o = {
        custom: {
            myFnc1: function(e)
            {
                return e * e;
            },
            myFnc2: function(e)
            {
                // You can use this.
                return this.myFnc1(e) * e;
            },
            myFnc3: function(e)
            {
                // Or you can use your exHelp instance, if you have set it up as a global variable
                return app.custom.myFnc2(e) * e;
            }
        }
    };
    app.extend(o);

now you can easily access you new functions via:

    app.custom.myFnc1(2);
    app.custom.myFnc2(4);
    app.custom.myFnc3(8);