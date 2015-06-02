# Welcome to the photinus wiki!

## What is photinus?

Photinus is a second version of a tool named CrowdDebug that enables a crowd to discover the software fault that is causing a failure in the program. For that, CrowdDebug generates questions and collect from a crowd.
Therefore, CrowdDebug has three main modules. One module automatically generates questions based on files uploaded by a developer (e.g., the source code of the program that is failing). Second module collect answers from questions presented with an appropriate context (e.g., source code, failure description, test input, and source code of program dependencies). The third module aggregate the answers in different reports in order to make sense of where the fault actually is.

## Why photinus?
photinus is a genus of fireflies, which is a bug that has bioluminescence during twilight to attract mates or prey. It goes along with our general idea of discoving bugs by spotting a light on them. 

## How to deploy and run the application?

### Installation requirements
Eclipse Luna
Tomcat 7.0
Java 1.8

### Setting up the environment (by Nathan Martins)
1 - Download and Install Java 1.8 and TomCat 7.0
2 - Open tomcat in eclipse and in Server Locations check "Use Tomcat installation"
3 - Create a New java project and select the source of crowd-debug-firefly
4 - Open Project properties go to project facets and click in Convert to facet form and check Dynamic Web Module
	- 4.1 Find PropertyManager.java (Ctrl+Shift+R will help)
	- 4.2 	change the path of fileName, devPropertyPath, serverPropertyPath;
5 - Go to FileUpload.jsp and click in Run As -> On Server
6 - Check Manually define a new server
7 - Choose tomcat v7.0
8 - Click in configure runtime enviroments, selecet Apache tomcat v7.0 and click in Edit
9 - Chose JRE 1.8 and finish.
10 - Back to Run on Server, click Finish

### Running an Example:

**1. Upload a failing program file**
1.1 Set the folders in the following file: edu.uci.ics.sdcl.firefly.PropertyManager.java
1.2 Run the following page in Tomcat FileUpload.jsp
1.3 Enter the following data:

**Suspicious file**: <github>/firefly/samples/10-VoldemortVersioning/13buggy_VectorClock_buggy.txt

**Failure description**:   java.lang.IllegalArgumentException: Version -532 is not in the range (1, 32767) in ClockEntry constructor.

**Method Name**:merge

1.4. Click  "Generate Worker Sessions" and inspect the output (number of questions generated etc)

**2. Let's answer a question**
2.1 Run the following page in Tomcat ConsentForm.jsp
2.2 Take the test
2.3 Answer one single question and the survey at the end

**3. Results?**
3.1 Look at the logs in the folder defined in the following property you configured before
PropertyManager.devPropertyPath 

