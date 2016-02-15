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
1. Download and Install Java 1.8 and TomCat 7.0
1. Open tomcat in eclipse and in Server Locations check "Use Tomcat installation"
1. Create a New java project and select the source of crowd-debug-firefly
1. Open Project properties go to project facets and click in Convert to facet form and check Dynamic Web Module
1. Find PropertyManager.java (Ctrl+Shift+R will help)
1. Change the path of fileName, devPropertyPath, serverPropertyPath;
1. Go to FileUpload.jsp and click in Run As -> On Server
1. Check Manually define a new server
1. Choose tomcat v7.0
1. Click in configure run time environments, select Apache tomcat v7.0 and click in Edit
1. Chose JRE 1.8 and finish.
1. Back to Run on Server, click Finish

### Running an Example:

### Upload a failing program file
1. Set the folders in the following file: edu.uci.ics.sdcl.firefly.PropertyManager.java
1. Run the following page in Tomcat FileUpload.jsp
1. Enter the following data:

**Suspicious file**: <github>/firefly/samples/10-VoldemortVersioning/13buggy_VectorClock_buggy.txt

**Failure description**:   java.lang.IllegalArgumentException: Version -532 is not in the range (1, 32767) in ClockEntry constructor.

**Method Name**:merge

1. Click  "Generate Worker Sessions" and inspect the output (number of questions generated etc)

### Let's answer a question
1. Run the following page in Tomcat ConsentForm.jsp?fileName=HIT01_8
1. Take the test
1. Read the failure description, the question, the highlighted source code
1. Choose one the answer options and submit
1. Take the survey and voilà! You are done!

### Results?
Look at the logs in the folder defined in the following property you configured before
PropertyManager.devPropertyPath 

