IDF offers several conveniences to ease integration with a [Trick](https://github.com/nasa/trick) simulation. They can all be found under the `trick` directory.

# Makefile

`trick/makefiles/idf.mk` handles all of the stuff you'd usually have to put in your sims's `S_overrides.mk` file:

- including the path to header files in `TRICK_CFLAGS` and `TRICK_CXXFLAGS`
- including the path to sim objects in `TRICK_SFLAGS`
- including necessary (OS-specific) libraries in `TRICK_USER_LINK_LIBS`
- making `IDF_HOME` available as an environment variable at run time

A bunch of details about which you'd rather not worry! Rest easy, my friend, and simply include IDF's makefile from your sim's `S_overrides.mk`:

```make
include ${IDF_HOME}/trick/makefiles/idf.mk
```

# Sim Object

Frequent users of IDF will find themselves implementing the same infrastructure over and over again to manage IDF devices. For more than trivial uses, you usually need some sort of manager to handle maintaining a list of devices and performing operations on them as a group (like opening, updating, and closing). On top of that, you'll probably want to wrap it in a `SimObject` with appropriately-classed jobs that call manager functions. Most managers end up looking pretty similar with the same core structure and some additional application-specific extras. I have a special hatred in my heart for duplicated code, so IDF offers you a ready-to-use `SimObject` that takes care of all that boiler-plate code for you! Take a look at `trick/sim_objects/IdfInputDeviceManager.sm`, and you'll find:

- an initialization job that opens all devices
- a shutdown job that closes all devices
- a job (with a configurable phase, period, and class) to update all devices
- functions for adding devices
- functions for setting properties of all devices at once

Now that all the boring standard infrastructure stuff is taken care of, you're left with the decidedly more enjoyable task of adding your application-specific functionality by deriving your `SimObject` from `IdfInputDeviceManager` like so:

```c++
// make sure you include trick/makefiles/idf.mk from your S_overrides.mk so this file can be found!
#include "IdfInputDeviceManager.sm"

class MyInputDeviceManager : public IdfInputDeviceManager {

    public:

    /**
     * IdfInputDeviceManager's constructor requires the period at which you want to run the update job.
     * It has some optional arguments too, so be sure to check it out!
     */
    MyInputDeviceManager() :
        IdfInputDeviceManager(<period>) {}

    // no boiler-plate code, only cool extra stuff!
};
```

IDF's own example simulations use this approach, so if you need a little more substance, head on over to `examples/trick` and peruse an `S_define` or two.

# Python Module

Are you still programming in the compiled side of Trick? Didn't you know you can write entire simulations in the input file!? Type safety and proactive syntax checking be damned! If you like your errors at run time, `trick/python/idf` is for you.