**Author:** Chris Miller

# Overview
The Android solution for Load.In is a solution based of Android Studio.  You can find out more information by visiting the help documentation on Android app development.  It utilizes the combination of java files along side xml to create activities that display and perform different actions based on user input.

# Location
The Android solution is located under the following relative path from the root of the repository:

```
./solution/app
```

# Loading the Solution in Android Studio
Begin by starting Android Studio.

If you have not already loaded any project, you may see a window similar to this:

![android_studio_no_project](uploads/6246e0c8a4d12de46b12b4449efe2a02/image.png)

To load the project, select the open option:

![open_project_android](uploads/8e784e158f43c34054b6ec9135c3394d/image.png)

Next, find and select the appropriate path from the root of your repository so that you are opening the root folder of the android application.

Select "Ok" to load the project.

# Build tasks
The project is designed to use gradle. The project dependencies are contained within the build.gradle file. This file within the app contains the repositories that the application depends on. Load.In uses google() and jcenter().

For more information on how to manage the build tasks see gradle documentation and intellij documentation by searching online through a search engine.

# Location of critical items
The project is separated between different sections within the ./solution/app directory. These are to separate tests from the main java files for the application. The majority of the files that determine the functionality of the application and how the pages work are within the following two directories.

```
./solution/app/app/src/java/com.example.loadin_app
```
```
./solution/app/app/src/res
```
The java directory contains the java files for different activities while the res directory contains images and xml files for UI formatting and functionality.

# Running the Application
To run the application make sure that Android Studio has an AVD phone emulator installed. To do this navigate to "Tools" in the toolbar, and then select "AVD Manager". If there are no virtual devices create one by selecting the "Create Virtual Device" button shown here.

![create_virtual_device](uploads/3bf5ada312ad7f2832f79d4fa7f40d79/image.png)

Once a virtual device is installed in Android Studio merely press the "Run" button located at the top right of Android Studio. Without the web api running and the database set up a user will only be able to access the login screen. Ensure proper implementation and activation of every aspect in order to access all the pages within the Load.In application.

![run_app](uploads/3823d69afd02ecddd26d33883fef2267/image.png)

# Debugging the Application

To debug the application, run it in the debugger mode, this creates a debugging console at the bottom of Android Studio that provides feedback on what is happening when the application is running.

![debugging](uploads/29427f518dd64ba135df2a4f18bff319/image.png)


| [User Manual](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/User-Manual) | [Back to Home](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/Home) |