# Introduction

Eclipse Dirigible is a great platform for developing applications online and offline. All you have to do is to choose how are you going to use it, to set it up and to code, code, code. 
For the different purposes of your applications, there are different suitable ways to use Eclipse Dirigible.

# Different Eclipse Dirigible Options - Pros and Cons

The following table aims to help you choose the best way to use Eclipse Dirigible. It depends on what application you are writing and for what purpose. Read the pros and cons for each option and choose carefully.

|          |      Pros     | Cons  |
|----------|-------------|-------|
| **As a Tryout** |<ul><li>No additional downloads and installations</li><li>No need to deploy anything</li><li>You get all the functionality.</li></ul>| <ul> <li>Works only online</li><li>One instance is shared between all the users. Others can see and even delete your code.</li><li>You cannot manage this instance. You cannot restart it.</li><li>You miss services available on SAP HANA Cloud Platform, such as the Mail and the Connectivity services.</li></ul>|
| **On the SAP HANA Cloud Platform** |<ul><li>You get all the functionality, including Mail and Connectivity services.</li><li> You use your own instance, which you can share if you want to.</li><li>You have full control over this instance.</li></ul>|<ul><li>Works only online</li><li>You need an account on the cloud.</li><li>You have to build the Eclipse Dirigible project in advance and deploy it on the cloud.</li></ul>|
| **Using a Docker Image** |<ul><li>You can work faster.</li><li>Uses less system resources</li><li>You just need a browser in order to access the ready-for-work instance.</li> <li>You can have many docker images in a single instance.</li></ul>|Works only online|
| **As an Eclipse Plug-In** |<ul><li>Works offline</li><li>You work faster without sharing anything.</li><li>Great for business logic and database development</li></ul>|Lacks some capabilities, such as UI rendering|
| **On a Local Tomcat Server** | <ul><li>Works offline</li><li>You get all the functionality.</li></ul>|<ul><li>You miss services available on SAP HANA Cloud Platform, such as the Mail and the Connectivity services.</li><li>No in-system programming because you work offline</li><li>You need to implement your application offline and then transfer it to the system for the users to be able to find it.</li></ul>|
| **As a Java Executable** |<ul><li>Works offline</li><li>All you need installed is Java.</li><li>Starts an embedded Tomcat server</li><li> You don't need the Tomcat server itself.</li></ul>|<ul><li>No persistency</li><li>If you stop the server, all the changes that you have made will disappear.</li></ul>|

# Eclipse Dirigible as a Tryout

To try out what you can do with Eclipse Dirigible, just go to the [Eclipse Dirigible Tryout Page](http://dirigible.eclipse.org/services/ui/index.html#/home "Eclipse Dirigible Tryout Page").

# Eclipse Dirigible Deployed on the SAP HANA Cloud Platform

## Prerequisites

You need to set up:

* SAP HANA Cloud Platform [developer account](https://help.hana.ondemand.com/help/frameset.htm?65d74d39cb3a4bf8910cd36ec54d2b99.html) 
* [GIT](http://git-scm.com/)
* [Maven 3.0.x](http://maven.apache.org/docs/3.0.5/release-notes.html)

## Procedure

1. Clone the GIT repository from here: https://github.com/eclipse/dirigible or [download the latest release ](https://github.com/eclipse/dirigible/archive/master.zip).

2. Go to the `org.eclipse.dirigible/org.eclipse.dirigible.parent` folder.

3. Build the Eclipse Dirigible project using the following command:

     `mvn clean install`

4. (Optional) If the project fails because of a failed test, you can run this command to skip the tests:

    `mvn install -DskipTests=true`

5. Go to `dist/tomcat/allinone` folder. Find the _dirigible.war_ file.

6. Deploy the _dirigible.war_ file on the SAP HANA Cloud Platform. You can do that via the [cockpit](https://help.hana.ondemand.com/help/frameset.htm?abded969628240259d486c4b29b3948c.html) or the [Console Client](https://help.hana.ondemand.com/help/frameset.htm?030863cd5d0d4dd3b742957970f8eec9.html). If you want to use the console commands, you have to: 

      1. Go to the `neo-java-web-sdk-2.xxx/tools` SDK folder.
      2. Deploy with the command: `neo deploy --account <your_account> --application <application_name> --user <your_user> --host <target_landscape_host> --source <source_directory> --password <your_password>`
      3. Start the application with the command (make sure you have added the roles from the next point to your user): `neo start --account <your_account> --application <application_name> --user <your_user> --host <target_landscape_host> --password <your_password> -y`

7. Go to the [cockpit](https://account.hanatrial.ondemand.com/cockpit) in the _Authorizations_ section. Add _Developer_ and _Operator_ roles to your user, which gives you full access to all the features.

# Eclipse Dirigible Using a Docker Image

## Prerequisites

You need to set up a [Docker](https://docs.docker.com/engine/installation/).

## Procedure

1. Pull the already built container from Quay.io:

      `docker pull quay.io/delchevn/dirigible223`

2. Start the container using the command:

      `docker run -p 8888:8080 -p quay.io/delchevn/dirigible223`

3. Open a web browser and go to: 
 
      `http://[docker container ip]:8888/`

4. (Optional) You can enhance and customize the Docker file from [here](https://github.com/eclipse/dirigible/blob/master/org.eclipse.dirigible/org.eclipse.dirigible.parent/releng/docker/Dockerfile).

# Eclipse Dirigible as an Eclipse Plug-In

1. Open Eclipse
2. Choose _Help_ and select _Install New Software_.
3. In the _Work with_ field enter:
      http://download.eclipse.org/dirigible/drops/R-2.3-201603171717/p2/rcp/
4. Select the _Dirigible RCP Bundles_ and choose _Next_. And again _Next_. It may take a while. Then again _Next_.
5. Accept the terms of the license agreement and then choose _Finish_.
6. Run the preparation command in the console:
      `mvn eclipse:eclipse`
7. Import the project as an existing Maven project into your local Eclipse environment.
8. Go to project `org.eclipse.dirigible/org.eclipse.dirigible.parent/platform/org.eclipse.dirigible.platform.target` and open the file `org.eclipse.dirigible.platform.base.target` using the _Target Editor_.
9. Click on the _Set as Target Platform_ link and wait until the required bundles get synchronized.
10. From the _dirigible-local.launch_ file, choose the _Run As_ configuration.
11. Open a web browser and go to:

      `http://localhost:8080/dirigible`

# Eclipse Dirigible on a Local Tomcat Server

## Prerequisites

You need to set up:

* [GIT](http://git-scm.com/)
* [Maven 3.0.x](http://maven.apache.org/docs/3.0.5/release-notes.html)
* a Tomcat server

## Procedure

1. Clone the GIT repository from here: https://github.com/eclipse/dirigible or [download the latest release](https://github.com/eclipse/dirigible/archive/master.zip).

2. Go to the `org.eclipse.dirigible/org.eclipse.dirigible.parent` folder.

3. Build the Dirigible project using the following command:

     `mvn clean install`

4. If the project fails because of a failed test, you can run this command to skip the tests:

    `mvn install -DskipTests=true`

# Eclipse Dirigible as a Java Executable

## Prerequisites

You need to set up:

* [GIT](http://git-scm.com/)
* [Maven 3.0.x](http://maven.apache.org/docs/3.0.5/release-notes.html)

## Procedure

1. Clone the GIT repository from here: https://github.com/eclipse/dirigible or [download the latest release ](https://github.com/eclipse/dirigible/archive/master.zip).

2. Go to the `org.eclipse.dirigible/org.eclipse.dirigible.parent` folder.

3. Build the Eclipse Dirigible project using the following command:

     `mvn clean install`

4. If the project fails because of a failed test, you can run this command to skip the tests:

    `mvn install -DskipTests=true`
5. Go to the `dist/trial/allinone` folder and start a console from there. 
6. Use the command:
     `java -jar <the_name_of_the_jar_available_in_that_folder>.jar`

      Note: You can get the same JAR from the last Eclipse Dirigible stable version without building anything from here: 
            [http://download.eclipse.org/dirigible](http://download.eclipse.org/dirigible).
7. Open a web browser and go to: 

     `http://localhost:8080/dirigible`
