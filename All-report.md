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
 * There a is a critical lack of documentation, it wasn't thought to be used by external people.

# Our Project
So we are 3 students for this project: one French (Laurent Meyer, Android Guru, [@lolobosse](https://github.com/lolobosse)), one Swedish (Pontus Andersson, UI/UX Guru, [@Moderbord](https://github.com/Moderbord)) and one German (Sebastian Weitzel, Jersey-DB-RAML-License Guru, [@mlin2](https://github.com/mlin2)).

We tried to tackle few issues of DroidForce with a main focus on the user experience which definitely needed to be improved.

## Which problems are we solving?

Enrico Lovat, our referent, gave us some leads to improve the quality of `DroidForce` and from these many ideas we chose the following ones:

That were our objectives at the beginning of the project: "**We want to create a big central app which could:**"
 * Act as a « Instrumented App Store »
 * Send the existing apks to server for instrumentation.
 * Maintain the record of which app are instrumented.
 * Allow the user to write policies and to send these to the server which will return the instrumented app based on these.

We called this "big central app" `Sentinel` (idea of Sebastian(@mlin2)).

The advantages of this approach were the following:
* Doesn’t need to change PEP (Instrumentation code) at all.
* Can create a (small) wave around the project and interest other developers.
* Will allow to test DroidForce on more apps and discover limitations or problems.
* We will get closer to a B2C product quality.

### Out of scope
Another idea of Enrico was to modify the OS directly and trace every app from there, we didn't tackle this problem for few (good) reasons:
 * None of us has deep knowledge in C++
 * None of us knows the native code of Android
 * It would have require more than the timeframe (3 month) to compensate this lack of competence.
 * We'd have lost the characteristics of Droid Force: *No root*!
 * None of us found it particularly exciting ;)

## Concretely, what are we going to code?

We'll mostly focus on 2 parts: an Android app (Laurent and Pontus) which will be responsible for creating/modifying/deploy policies and send/download/install apps and a server (Sebastian) which will hash/store/instrument/return the apps.

The basic structure can be pretty good described with this scheme:

![Server workflow](http://i.imgur.com/GcKDHZ3.png)

#App

## Requirements
**SPEAK ABOUT REQUIREMENTS**

## Philosophy of development

**SPEAK ABOUT CODE STANDARD AND UNIT TESTS**
The workflow we had for the app was **"we build quick, we improve later"**, so if you look at the commit diffs, you should see that they're pretty big and that the project has been rebuilt many times. It's in part due to the fact that the team has been constantly reducing, we were 6 at the beginning, we did the whole work with 3 people!

So, basically, the first commits were setting the libs/model classes and then we built the UI on it and the last ones were there to connect the app with the server and document/refractor the code properly.

## Policy Editor
This topic was supposed to be the easiest of the whole app but it was, from very far, the most complicated one: Laurent was responsible for that and made 75% of his changes on this topic.

### What went wrong?
At first, Laurent was having a really bad approach: he took the examples and wrote a decent parser for these example but not for the language as it was defined in the XSD (**XSD language link here**).

Of course, after a talk with Enrico, it was pretty clear that the idea was extremely bad and that everything needed to be rewritten from scratch to fit the constraints of the XSD definition.

#### XSD Epic Story
It took one day (13 hours precisely) to have the parsing of the XSD perfectly working and bound to the existing UI (which was before bound to the incomplete parser) because there is really no good documentation of how to parse XSD on Android on the Internet (and Laurent is not the kind of guy who will loose hours in exploring source code). 

We could have used [JAXB](https://en.wikipedia.org/wiki/Java_Architecture_for_XML_Binding) (whose [best tutorial](http://www.jmdoudoux.fr/java/dej/chap-jaxb.htm) is in french) but we'd have some trouble which are really well explained [here](http://stackoverflow.com/a/5461155/2545832) so we moved to much cleaner solution called [Jibx](http://jibx.sourceforge.net/) which is [pretty good documented](http://blog.tourgeek.com/2011/12/xml-data-binding-for-java-on-android.html).

The reason why `Jibx`is better are:
 * It has been or, at least was, the fastest XML data binding framework for Java.
 * 133 KB jar against 9MB for JAXB
 * It is not hacky to run on Android, you do not need to do [that](http://www.docx4java.org/blog/2012/05/jaxb-can-be-made-to-run-on-android/)

A limitation of Jibx: it fails to retain important information like TimeZone in XML date elements (but we do not care in our case).

Actually this wasn't needed at all because the existing `app-PDPj-lib` is also doing a parsing with a repackaged version of JAXB (so we could have use it), the only problem for the team was we weren't sure if we will be kicking this `appPDPj-lib` from the project because none of us is very keen on its coding style. 

So we got at a middle state with that kind of screenshot **SCREENSHOT OF POLICY EDITOR**

And then we met Enrico (18/01/2016) and there, it was pretty clear that for some limitations of the OSL (the internal language of DroidForce), Laurent won't be able to meet the highest expectations of Enrico for this feature and the whole team decided to drop the feature to something as good (or even better) for the end user which would require much less work: a XML Editor. 

There is not that much good, open source, complete XML Editor on Android but we used the one which was the most downloaded on the Play Store: [Axel](https://play.google.com/store/apps/details?id=fr.xgouchet.xmleditor) whose original source is [there](https://github.com/xgouchet/Axel).

#### Open Source, here we come!

As you will see if you click on the link, the project is an IntelliJ and, as we try to use the latest standards, we needed to move it to Gradle. That's what why [Laurent's clone](https://github.com/lolobosse/Axel2) is doing and the changes were so important (lots of 9.png changes, libs moved, submodules deletion...) that we needed to repush the project totally.
So we respected in some way the rule: we got something from the community and we give some improvements back! :smile: 

Btw, we'd like to thank [@xgouchet](https://github.com/xgouchet) for his support and his advices in order to get the app working.

#### How we ended up?

So, we decided to focus on the next features and to get something okay for the user so we included the app of @xgouchet in the project and this is automatically installed when `gradlew install` is run. The user have to choose a policy to edit and he is sent to the Axel XML Editor (btw, we made a [bugfix](https://github.com/lolobosse/DroidForce/commit/3349617628071a4d30971f389fb45909b07d585c#diff-8d44de9faf33925b3fa54c07f38d06e5R617) for 5.0 devices).

## Instrumentation Server

That's also an interesting part because we were two teams at the beginning working on the same project: having a server which will be able to run the instrumentation of an app. The approach were very different: Laurent wanted to use some quick and dirty [Flask](http://flask.pocoo.org/) Python script with [Websocket](https://flask-socketio.readthedocs.org/en/latest/) to display the logs. It was actually working very well but we would have issues with the websocket on the mobile (it is doable but it would have required some extra time).

If you're curious about multithreading in Python and Websocket, checkout the repo [here](https://github.com/lolobosse/InstrumentationServer).

The approach of Sebastian was very different and much more academic, he used a [RAML](http://raml.org/) file do define his interface (his endpoints) and generates some stub from that, here is the current RAML file for instance:

```raml
#%RAML 1.0
title: IaaS
# description: Instrumentation As A Service
version: v1
protocols: [http, https]
baseUri: http://sentinel.org/{version}
schemas:
  - error: !include schemas/error-schema.json
  - apk: !include schemas/apk-schema.json
  - apks: !include schemas/apks-schema.json
  - hash: !include schemas/hash-schema.json
  - metadata: !include schemas/metadata-schema.json
  - metadataList: !include schemas/metadataList-schema.json
/instrument:
  post:
    description: |
      Instrument an apk file based on the configuration files attached
      to the request
    body:
      multipart/form-data:
        formParameters:
          sourceFile:
            description: Source file containing the android's source methods
            displayName: Source File
            type: file
            required: true
            example: !include examples/sources.txt
          sinkFile:
            description: Sink file containing the android's sink methods
            displayName: Sink File
            type: file
            required: true
            example: !include examples/sinks.txt
          easyTaintWrapperSource:
            description: |
              Taint wrapper file containing the android's package names that
              should be considered during the instrumentation phase
            displayName: Easy Taint Wrapper File
            type: file
            required: true
            example: !include examples/taintWrapperSource.txt
          apkFile:
            description: APK file that should be instrumented
            displayName: APK File
            type: file
            required: true
          logo:
            description: The logo of the app
            displayName: Logo
            type: file
            required: false
          appName:
            description: The name of the app
            displayName: App Name
            type: string
            required: false
          packagename:
            description: The packagename of the app
            displayName: Package Name
            type: string
            required: false
    responses:
      202:
        body:
          application/json:
            schema: apk
            example: !include examples/instrumentPost-response.json
      400:
        body:
          application/json:
            schema: error
            example: !include examples/error-response.json
  /all:
    description: |
      Instrument apk based on the configuration files contained in the request.
    get:
      description: Retrieve a list of instrumented apk files
      responses:
        200:
          body:
            application/json:
              schema: apks
              example: !include examples/instrumentGet-response.json
  /{apkHash}:
    get:
      description: |
        Retrieve the location of the instrumented apk file based its hash sum value.
        The hash value is calculated from the non-instrumented apk with sha512.
      responses:
        200:
          body:
            multipart/form-data:
                    formParameters:
                        apkFile:
                            description: The instrumented APK file
                            displayName: APK File
                            type: file
                            required: true
        404:
          body:
            application/json:
              schema: error
              example: !include examples/error-response.json
/metadata:
  /all:
    description: |
      Get a list of all the metadata saved on the server.
    get:
      description: Retrieve a list of all the metadata of all instrumented apps
      responses:
        200:
          body:
            application/json:
              schema: metadataList

  /logo/{apkHash}:
      get:
        description: |
          Retrieve the logo of the APK corresponding to the hash.
        responses:
          200:
            body:
              multipart/form-data:
                      formParameters:
                          logoFile:
                              description: The logo for the APK
                              displayName: Logo File
                              type: file
                              required: true
          404:
            body:
              application/json:
                schema: error
                example: !include examples/error-response.json
```

To generate the code from that he uses [this library](https://github.com/mulesoft/raml-for-jax-rs) and it had some important issues concerning the `Multipart` that were already reported [here](https://github.com/mulesoft/raml-for-jax-rs/issues/105)

### Why is that cool?
 * If we change the RAML, the endpoints are getting changed as well without needing to change the implementation.
 * It is running Maven
 * It's just clean software engineering.
 * Because we want that other devs try our server code, we made its configuration pretty simple and devs just have to follow the steps described there: ** DO SERVER STEPS **
 * To make things even easier, Laurent creates a config file at the time of the Python server and this `config.ini` file idea was reused by Sebastian in the current server project. **EXAMPLE OF CONFIG FILE**

### What could have been better:
 * The RAML-To-Java code could have been better because the handling of multipart is a bit cranky and forced us to make hack fixes.

### How did we manage the instrumentation itself?
