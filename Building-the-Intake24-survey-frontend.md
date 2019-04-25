The Intake24 survey frontend consists of three parts: 

- The client-side application that collects the dietary information from respondents (the "_survey client_")
- The client-side application that generates and presents dietary feedback to respondents (the "_feedback client_")
- The server-side application that serves the HTML web pages and JavaScript code for both client-side applications (the "_survey server_")

This document assumes that you are comfortable using the command line interface in your OS of choice.

**REWRITE**

> If you need to get a development environment running to make changes to the code and run it in debug mode, please refer to [[setting_up_eclipse|Setting up Intake24 in Eclipse IDE]].
> For deployment instructions please refer to [[running|Deploying Intake24]].

## Prerequisites

The survey client is a single page web application built using [Google Web Toolkit](http://www.gwtproject.org/). GWT is based on JVM and requires a working Java Development Kit (JDK) to produce and package the client-side JavaScript code.

The feedback client is a single page web application build using [Angular.js](https://angular.io/). The feedback client requires [Node.js](https://nodejs.org/en/) and [npm](https://www.npmjs.com/) to produce and package the client-side JavaScript code.

The survey web server is a server-side application based on [Play Framework](https://www.playframework.com/) which is also based on JVM.

There are no specific OS requirements and the project can be built on Linux, Windows and macOS.

## Configuring a Java Runtime Environment

Most Linux distributions have a version of JRE included with the standard system distribution.

You can check if you have a correctly configured JRE by running the following command:

  java -version

The output should look like this:

    openjdk version "1.8.0_191"
    OpenJDK Runtime Environment (build 1.8.0_191-8u191-b12-2ubuntu0.18.04.1-b12)
    OpenJDK 64-Bit Server VM (build 25.191-b12, mixed mode)

for open-source OpenJDK installations and

    java version "1.8.0_181"
    Java(TM) SE Runtime Environment (build 1.8.0_181-b13)
    Java HotSpot(TM) 64-Bit Server VM (build 25.181-b13, mixed mode)

for Oracle's proprietary JRE.

**IMPORTANT: Please make sure to install JRE version 1.8 or newer.**

If your system does not have a JRE installed (the above command fails), you can get it from [Oracle JDK downloads page](https://www.oracle.com/technetwork/java/javaee/downloads/jdk8-downloads-2133151.html) for Windows and Mac OS.

If you are running a Linux-based OS, please refer to [OpenJDK installation instructions](http://openjdk.java.net/install/index.html) page instead.

## List of tools required to build Intake24

The following tools are required to get the source code and build Intake24:

  * [Git version control system](http://git-scm.com/)
  * [Apache Maven build system](http://maven.apache.org/)
  * [Node.js runtime](https://nodejs.org/en/)
  * [npm package manager](https://www.npmjs.com/)

Please refer to the web pages of those tools for installation instructions. Make sure that the following commands work in your command line interface before proceeding:

    git --version 
    mvn -version
    npm -version

In Windows these tools may have to be added manually to the PATH environment variable.

## Creating a local copy of the source code and data files

Using the `git clone` command, create a local copy of the Intake24 source code:

    git clone --recurse-submodules https://github.com/intake24/survey-frontend.git

Or, if you have Github user account,

    git clone --recurse-submodules git@github.com:intake24/survey-frontend.git

## Building the web client using Maven

Intake24 uses [Apache Maven](http://maven.apache.org/), an automated dependency management and build tool that makes the building process very straightforward.

Using the command line, change to the Intake24 source root directory. Then run the following command:

    mvn clean install

or, to speed up the process:

    mvn clean install -DskipTests 

**Note: many tests are currently out of date and the `skipTests` option is recommended.**

During the first build Maven will automatically download all required dependencies. Because of these downloads the first build could take a significant amount of time (depending on your Internet connection speed). However, once the dependencies have been cached by Maven on your local machine, the following builds will be much faster.

The `install` goal will build, package and copy the survey client code into the local Maven repository. This is required to package the client code and webpages into the survey server application.