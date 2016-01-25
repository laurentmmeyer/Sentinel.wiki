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

### Wait, wait policies that I need to define? Decision Point? What are you talking about?

Yep, it's research, it won't be as easy to use as Facebook (but if you land on this page, you're definitely lost or you already a rough idea of the topic). In order that the Decision Point (which run in the Sentinel app, but see our Project Part) takes the good decision, the user needs to define some policies which would be in English **"I do not want to send SMS to 12345 because it costs me money."** (the good part with computers is that you do not need to explain why). 

It would look like this in a policy for DroidForce:

```xml
<?xml version='1.0' standalone='yes'?>
<policy     
    xmlns="http://www22.in.tum.de/enforcementLanguage"
    xmlns:tns="http://www22.in.tum.de/enforcementLanguage" 
    xmlns:a="http://www22.in.tum.de/action"
    xmlns:e="http://www22.in.tum.de/event" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    
    name="policyForWiki">

    <preventiveMechanism name="nope" >
        <description>I do not want to send any money to 12345</description>
        <timestep amount="3" unit="SECONDS" />
        <trigger action="sendTextMessage" tryEvent="true" >
            <paramMatch name="destination" value="12345" />
        </trigger>
        <condition>
          <true/>
        </condition>
        <authorizationAction name="default" >
            <inhibit />
        </authorizationAction>
    </preventiveMechanism>
</policy>

```

But do not worry, there is some templates and we hope to have more soon!

## DroidForce Limitations before our project

Our Practical Course master made us aware of some limitations of DroidForce that we would somehow need to tackle:
 * User Experience is really bad (we need to download the app, instrument it, move it to the device and then install it).
 * The policies cannot be created/modified on the device.
 * Instrument all the apps of the system is a pain and without doing that, we cannot guarantee that the system is proof because of this possible scenario: **PONTUS SCHEME**
 * The native calls are not instrumented at all, so basically instrumenting apps like Facebook which do a massive usage of native methods (use of the [NDK](http://developer.android.com/tools/sdk/ndk/index.html)) doesn't work.
 * The policy language is not very intuitive (but we broke our teeth on this problem)

# Our Project
So we are 3 students for this project: one French (Laurent Meyer, Android Guru), one Swedish (Pontus Andersson, UI/UX Guru) and one German (Sebastian Weitzel, Jersey-DB-RAML-License Guru).

We tried to tackle few issues of DroidForce with a main focus on the user experience which definitely needed to be improved.

## Which problems are we solving?

Enrico Lovat, our referent, gave us some leads to improve the quality of `DroidForce` and from these many ideas we chose the following ones:

