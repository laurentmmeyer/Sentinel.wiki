#Droid Force Project TUM Praktikum WS 2015-2016


Following is the technical report about the project, it may be a bit too much information if you just want to use the app but if you want to take a closer look at the structure of the project, it may be useful.

## Droid Force Introduction

### A bit of story

Droid is a product of the collaboration between researchers from [TUM](http://www.tum.de) and [TU Darmstadt](http://www.tu-darmstadt.de/) and a paper has been written about it and is available [here](https://www.dropbox.com/sh/vh3u8exf68qwpg6/AADmCchjZn6I27Z0qR9sPycEa/DROIDFORCE%20Enforcing%20Complex%2C%20Data-Centric%2C%20System-Wide%20Policies%20in%20Android.pdf?dl=0).

The concept behind this implementation is fairly simple, the flow of data on Android devices can be very hard to track: the native Android permission system does have some limitations (we won't talk about Android 6):
 * You need to accept all permissions to install an app
 * You cannot see how often a permission is used
 * You cannot get a proper idea of which data flies where
 * There can be leaks via the intent system of Android (which is one the typical design pattern of Android)

So you may agree on all these points and ask yourself, **how can an almost unknown software solve what we can call an OS Design Error** (at least, if you care about your privacy)?

### What does DroidForce do?

The approach of DroidForce, is pretty radical it is basically: **well, Blackberry tried to secure the OS, they had some trouble... What about securing all apps?** 

That's why DroidForce doesn't need the root privilege of the device to run, it runs on a standard stock Android device (API<20). 

### But how to secure the apps?

Every app use some methods to receive data from the system. We name these methods `Sources`, and except the native ones (see the Limitations part), we know these and we can detect when they're called.
An app also uses some methods to send data to some external services (typically SMS or Server). We name these methods `Sinks` and except the native ones, we know the name of them and detect where they're called in the app.

**So what about analysing the apps (we can retrieve every third party APK on the phone via the lib we wrote) by passing them in a script which will mark where are these sources and sinks?**

That's what the InstrumentationPEP project was designed for! It basically takes few arguments (like which sources and sinks should he keep track of) and injects a boolean check every time one of the source/sink method is called.

### What? A boolean check? WTF?

Yes, it is already good to see, which app is leaking your data and to send viruses to its creator but **what about avoiding these data to be sent?** Wouldn't that be better? And that's the whole point of the `DroidForce` project: we add the boolean check which will basically call a Decision Point at runtime which will return a boolean based on user-defined policy (we could have extend the type of the return to some fancy `Dialogs` or even `Canvas` but diving in DroidForce Instrumentation code is not very easy to do nor particularly funny!)
