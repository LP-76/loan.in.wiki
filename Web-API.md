**Author:** Byron Aquilino

# Overview
The web API solution for Load.In is a solution based of Apache CXF.  You can find out more information by visiting the help documentation on Apache CXF.  It utilizes the JAX-RS framework and is based on a restful type construct.  The solution utilizes the Spring framework for configuring the implementations and configures the runtime using both code and a configuration file written in XML.

# Location
The web API solution is located under the following relative path from the root of the repository:

```
./solution/webapi
```

# Loading the Solution in Intelli-J
Begin by starting Intelli-J Ultimate.

If you have not already loaded any project, you may see a window similar to this:

![intellij_load_screen](uploads/7a0bf4d3daa01994279118ebc4cdf76f/intellij_load_screen.png)

To load the project, select the open option:

![intellij_open_project](uploads/0c58199a12308a9c4fe8ceefe4003998/intellij_open_project.png)

Next, find and select the appropriate path from the root of your repository so that you are opening the root folder of the web API project like this:

![webapi_open_intellij](uploads/316ae5ed12790b1837331e9ed93370e3/webapi_open_intellij.png)

Select "Ok" to load the project.

# Build tasks
The project is designed to use gradle.  There are some very simple tasks already defined such as "clean", "jar" and "build".

You can find them under the gradle side bar for the IDE:

![webapi_build_tasks](uploads/048d1866a2af589838b31f9954378124/webapi_build_tasks.png)

For more information on how to manage the build tasks see gradle documentation and intellij documentation by searching online through a search engine.

# Location of critical items

Under the project folder structure there is a web API folder that contains all necessary classes for the current implementation of the web API.

![webapi_core_files](uploads/ba07904b0530a5b82aaf57d7b0b73709/webapi_core_files.PNG)

The main executable which loads the server process and starts it is located in Server.java.  To run the server, either start that file or debug it to initiate a build and start the webserver listening to port 9000.

# Running the server

The web API server requires that the database be setup on the localhost first to be able to run and debug.  Please consult the database sections of the project setup for more information and the database section for more details.

Once the database server is confirmed to be running and available.  Start the Server.java file to begin an instance of the server.

The server is configured to use this root URL:

```
https://localhost:9000/
```
# Testing the Server

Once the server is running, you can test the server is working by opening up a browser and going to the following URL locally:

```
https://localhost:9000/boxservice/boxSizes
```
**NOTE:** you may experience a security warning about certificates.  Since the development project is setup to use self signed certificates, this is ok.  Confirm your security exception in your browser and continue.

You should be prompted for a username and password.  Enter the username and password combination for any user that is already setup in the database (you may use John.smith@test.net for example).

![webapi_test_enter_credentials](uploads/ac1680c5c6cbea899d2657b10a585166/webapi_test_enter_credentials.PNG)

After you have successfully authenticated, if everything is setup correctly, you should see the following (or something similar display on the page):

![webapi_box_service_return_data](uploads/684a7433e45f6d473cde3086d3916327/webapi_box_service_return_data.PNG)

This would indicate that the web API is online, accepting requests, retrieving data from the database, and responding to inquiry.

| [User Manual](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/User-Manual) | [Back to Home](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/Home) |