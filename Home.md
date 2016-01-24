Welcome to the Sentinel wiki!

# What is Sentinel?
Wouldn't be great to have an app managing all your instrumented app? Sentinel allows that!
Sentinel is a android application that is extending the work of [DroidForce](https://github.com/secure-software-engineering/DroidForce)

Here are the great features:

 * Explore the applications installed on your phone and see which one are instrumented and which not.
 * Run PDP as a Service
 * Edit policy easily and save them where you want
 * Deploy policy to PDP
 * Download already instrument apps from our Store!
 * Send your third party apk(s) to be secured by our systems and get an instrumented apk back.
 * Define your custom sinks and sources to be instrumented

# Why should I use it?
Prohibits instrumented applications from accessing/sending private information (i.e. phone number, contacts, location...) to unknown/not trusted 3rd parties. 

# Is it free?
Yes

# What is happening to my applications?
The application file is sent to a server to be instrumented. This entails injecting lines of code where there is a possibility of data leakage. When the application tries to execute one sensible instruction, the decision point of Sentinel is called, and based on the policy the user has created/chosen, the request is allowed or denied.

# What is a Sink/Source?
A source is a method susceptible to acquire some private information. [For instance here is the default list](https://github.com/lolobosse/DroidForce/blob/policyUI/sentinel/src/main/res/raw/sources.txt)
 
A sink is a method where private information would escape from the application. [List here](https://github.com/lolobosse/DroidForce/blob/policyUI/sentinel/src/main/res/raw/sinks.txt)

# Is it legal?
Limited to open-source applications

# Where is the file sent?
To a server

# Why do I need to uninstall my application before I can install the instrumented version?
Due to how the Android system handles packages you can not install a application with the same package name and different certificate <- because we are not the original creators of the applications you instrument, we need to resign them.

# Do I loose any data?
??

# Why does it not work on devices with KitKat 4.4 and above?
??

# How can I contribute?
