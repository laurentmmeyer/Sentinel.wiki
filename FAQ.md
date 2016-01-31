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
Yes (but we accept everything: money, bitcoin, coffee, beer, burgers...)

# What is happening to my applications?
The application file is sent to a server to be instrumented. This entails injecting lines of code where there is a possibility of data leakage. When the application tries to execute one sensible instruction, the decision point of Sentinel is called, and based on the policy the user has created/chosen, the request is allowed or denied.

# What is a Sink/Source?
A source is a method susceptible to acquire some private information. [For instance here is the default list](https://github.com/lolobosse/DroidForce/blob/policyUI/sentinel/src/main/res/raw/sources.txt)
 
A sink is a method where private information would escape from the application. [List here](https://github.com/lolobosse/DroidForce/blob/policyUI/sentinel/src/main/res/raw/sinks.txt)

# Is it legal?
Nope, but we like danger!

Actually it is a complicated story: Google do not authorise to decompress and analyse the content of the Play Store apps and we're doing exactly that. So when using the instrumentation process, you're violating Google Rules. However, the apps for our "PlayStore" are coming from the FDroid Repo and these are only open source apps, that is legal :smile: 

# Where is the file sent?
To a server hosted at the TUM but you're free to run your version of the server, code is [there](https://github.com/mlin2/InstrumentationServer)

# Why do I need to uninstall my application before I can install the instrumented version?
Due to how the Android system handles packages you can not install a application with the same package name and different certificate <- because we are not the original creators of the applications you instrument, we need to resign them.

# Do I loose any data?
Probably not but it depends on the app you're instrumenting: if the dev checks the signature, the app will probably won't work anymore, so yes, you'll loose data!

# Why does it not work on devices with KitKat 4.4 and above?
Ask the original DroidForce creators. There is some limitations with 5.0 like no implicit `Intent` allowed.

# How can I contribute?
You can write `Espresso` test cases or extend ours or even create new features, only requirement: every submitted feature must have a test case with a decent coverage.