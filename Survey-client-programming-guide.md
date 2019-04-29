Before making changes to the source code please read the [building the Intake24 survey frontend](Building-the-Intake24-survey-frontend) page to make sure that the necessary dependencies have been installed and that the unmodified code compiles and works on your machine.

Please also see (setting up the development environment)[Setting-up-the-development-environment].

# Source code overview

In to understand and modify the Intake24 survey client source code you need to be familiar with the following technologies:

### Java programming language

Most of the Intake24 survey client is written in Java that is compiled to JavaScript using GWT.

### Google Web Toolkit

[Google Web Toolkit home page](http://www.gwtproject.org/)

The core of GWT is a Java-to-JavaScript compiler. GWT is most of Intake24 survey client code that runs in the browser.

Intake24 does not use any of GWT's client-server communication features. Instead, the communication is implemented using [Resty GWT](https://resty-gwt.github.io/) which generates JSON codecs and Java JSON API clients from plain Java classes and annotations.

# Getting started 

[SurveyEntryPoint.java](https://github.com/intake24/survey-frontend/blob/master/SurveyClient/src/main/java/uk/ac/ncl/openlab/intake24/client/SurveyEntryPoint.java)
