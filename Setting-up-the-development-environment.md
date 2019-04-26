## The back-end infrastructure

In order to run and test the survey client locally a working installation of the back-end infrastructure is required. That includes the database and the Intake24 API server.

Please refer to the [deployment instructions](https://github.com/intake24/deployment) to set up the Intake24 back-end. Although it can be installed on Windows and macOS it is highly recommended to use an Ubuntu Linux VM for development because the back-end software is not tested in any other environment.

Follow the instructions in the [example Intake24 instance configuration](https://github.com/intake24/deployment/blob/master/instances/example) up to and including section 5.

## Running the Intake24 survey server

To run the Intake24 survey server and access the system locally, first edit `SurveyServer/conf/application.conf` and set the API URLs to the appropriate 


sbt "-Dhttp.address=192.168.56.1" "run 9000"
simply run the following command from the root directory of the repository:

    cd SurveyServer
    sbt "-Dhttp.address=192.168.56.1" "run 9000"

where the `http.address` system property is the IP address to bind to (this is important if you're using e.g. a VM host to guest network for development), and the argument after run (`9000`) is the port number.

Provided that the back-end services have been configured properly

## GWT development mode

The primary development mode for GWT applications is called the [super dev mode](http://www.gwtproject.org/articles/superdevmode.html). In this mode, GWT maintains a code server in the background that recompiles the Java source files to JavaScript on demand and serves them to the browser.

The easiest way to start the GWT code server is by using the [Maven GWT plugin](https://gwt-maven-plugin.github.io/gwt-maven-plugin/). Run the following commands from the repository root directory:

    cd SurveyClient
    mvn gwt:run-codeserver -Dgwt.style="PRETTY"

The `-Dgwt.style="PRETTY"` argument is not required but can help in debugging by maintaining original Java class and method names.

If the GWT server starts succesfuly, it will print its local address, e.g.:

    [INFO] The code server is ready at http://127.0.0.1:9876/

This address can be accessed with a web browser to copy the development mode bookmarklets (i.e. JavaScript programs that can be added as links to the favourites bar) which allow quick reloading of the Java code.

The development workflow is as follows:

* Open the survey client page
* Enable GWT dev mode by clicking on the `Dev Mode On` bookmarklet
* Make changes to Java sources
* Open the Dev Mode overlay by clicking on the `Dev Mode On` bookmarklet
* Click the `Compile` button next to the `survey` GWT module

Note that the `Compile` button is also a bookmarklet and can be added to the browser's favourites bar for quick access.

Please refer to the [GWT dev mode documentation](http://www.gwtproject.org/articles/superdevmode.html) for advanced options.