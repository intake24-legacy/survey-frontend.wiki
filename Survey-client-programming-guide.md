Before making changes to the source code please read the [building the Intake24 survey frontend](Building-the-Intake24-survey-frontend) page to make sure that the necessary dependencies have been installed and that the unmodified code compiles and works on your machine.

# Source code overview

In to understand and modify the Intake24 survey client source code you need to be familiar with the following technologies:

### Java programming language

Most of the Intake24 survey client is written in Java that is compiled to JavaScript using GWT.

### Google Web Toolkit

[Google Web Toolkit home page](http://www.gwtproject.org/)

The core of GWT is a Java-to-JavaScript compiler. GWT is used for all Intake24 client-side code that runs in the browser, and to handle most of the communication between client and server via [[http://www.gwtproject.org/doc/latest/tutorial/RPC.html|GWT RPC]].
