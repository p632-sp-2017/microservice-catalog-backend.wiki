Welcome to the microservice-catalog-backend wiki!
---
# Introduction:

Microservice Catalog project provides a comprehensive list of all the microservices developed by the developers of UITS. You may add a new microservice, edit it, search it through the user interface and also add a microservice using a self-registration mechanism.

This backend project is a Java Spring Boot application which calls a service to fetch the microservices data from the Mongo DB database. Apart from that it also contains methods to handle the bean validations for the microservice data as a part of Spring Boot features.

This wiki page explains about the developer setup - stating all the necessary softwares required for creating the correct environment for the backend application and about how to get started with it.   

---

# Developer Setup:

To start with the Backend Application, you need the following softwares:
1) **Java 8 or higher**
2) **Eclipse Neon or higher  OR Spring tool suite (STS 3.8.2.RELEASE or higher)**
3) **MongoDB**

To begin with:
1) **Install Java 8**: you can install Java 8 by clicking [here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html). This would take you the oracle java page where based on your operating system, you can choose the appropriate link to install Java 8 on your local machine.

2.a) **Install Eclipse Neon or higher**: You can install Eclipse Luna or higher by clicking [here](http://www.eclipse.org/downloads/packages/all). This page would give you a list of all the Eclipse releases. Choose the appropriate version which you want and click on the particular version like (Neon 1, Neon 1.RC2 etc). After clicking on the particular version, it will lead you to a list of all the packages available for that version. On this page, at the right-hand column for the **Eclipse IDE for Java EE Developers**, select the version according to the type of your operating system. The page offers Windows 32, 64 bit, Mac Cocoa 64-bit and Linux 32, 64-bit packages. Clicking on the appropriate version would download the zip package for you. Unzip the downloaded package and open the folder and execute the eclipse.exe file to launch eclipse on your machine.

 **OR**

2.b) **Install Spring Tool Suite**: You can install Spring Tool Suite by clicking [here](https://spring.io/tools/sts/legacy). This page would give you a list of all the versions of the Spring Tool Suite along with installables for different operating systems as well. You can select any version of STS 3.8.2 or higher and the version for your appropriate operating system. Clicking on the appropriate version would download the zip package for you. Unzip the downloaded package and open the folder and execute the STS.exe file to launch Spring Tool Suite on your machine.

3) **Install MongoDB**: You can install MongoDB by clicking [here](https://www.mongodb.com/download-center#community). This page would give installables specific to each operating system. Select the tab specific to your operating system and click on Download button which is highlighted in green. Once you click on Download button, an installable would get download on your machine's downloads folder or target folder. 
---
# **Getting Started with the Project Setup**

After downloading the required software, you now need to clone the backend repository to get the backend project. Before you proceed with cloning the repository, you need to install git in your system. You can access git from user-interface or through command line interface as well. Run the installation wizard and you would be able to successfully install mongoDB on your machine.

Steps:-
1) Open git using the command line tool. Go to the destination folder on your computer where you want to check out the project.

2) Type **git clone https://github.com/p632-sp-2017/microservice-catalog-backend.git**. This command will clone the backend repository. This will download the entire repository on your destination path.

3) After cloning the entire project, you can want to launch the application using Eclipse or Spring Tool Suite.
   We would recommend using Spring Tool Suite to launch the backend application.

4) Launch Spring Tool Suite using STS.exe file in the Spring Tool Suite folder which you have downloaded earlier.

5) In STS, go to **File --> Open Projects from File System**

6) In the dialog box which has opened, in the import source file browse the folder where you have checked out the backend application. This would automatically find the pom.xml file and in the "Import As" field, it will be written as Maven.

7) Select Finish and this would load the backend application in Spring Tool Suite.

8) Since for the entire Microservice catalog application, we need both the frontend and backend application up and running. The frontend application will run on port 8080, it would be executing on port number 8080. So we would run the backend application on port 8081.

09) Now our project setup is complete and we would just run the backend application. Go to run from the top toolbar and select the run command. This would launch up the backend application.

---
## If the MongoDB database is stored Locally

You have already installed MongoDB from the steps given above. Now you need to setup the environment and run the mongoDB service.

# Setting up the MongoDB environment

1) MongoDB requires a data directory to store all data. MongoDB’s default data directory path is the absolute path ```\data\db``` on the drive from which you start MongoDB. Create this folder by running the following command in a command 
  prompt
  
         md \data\db 

    You can even manually created the folder using GUI.  

2) Start the MongoDB service by running the following command:  

        mongod.exe  

   You need to go to the following path before executing the above command. The path is <MongoDBInstallation\bin>. For 
   example "C:\Program Files\MongoDB\Server\3.4\bin (for Windows)

   The above command will run the mongoDB service and from the application basis you just need to start up the service.

---

# Setting up and running the project without Eclipse or Spring Tool Suite

1) * Since the backend project is a maven project, you need to install maven first on your machine. You can install maven from [here](https://maven.apache.org/download.cgi). On this page, under the files section, you have the option of downloading maven from the link, checksum or signature. We recommend that you click on Binary zip archive file from the link column to download maven as a zip.

2) After maven is downloaded, unzip maven folder and paste the entire folder in your program files directory in C drive. It is recommended to do but not necessary. You can still unzip the maven folder and keep it in the same place where it was downloaded.

3) Now we need to setup the environment variables to let the system know the location for maven. Open the system environment variables and set the path variable to point to the location of the downloaded maven folder placed in program files. Edit the path variable and add the following line - **C:\Program Files\apache-maven-3.5.0-bin\apache-maven-3.5.0\bin**

4) Hit ok twice to make sure the changes is reflected in the environment variables.

5) Open git using the command line tool. Go to the destination folder on your computer where you want to check out the project.

6) Type **git clone https://github.com/p632-sp-2017/microservice-catalog-backend.git**. This command will clone the backend repository. This will download the entire repository on your destination path.

7) Open up the command prompt in your machine and navigate to the location where you have checked out the project.
   For example: If your project in checked in C drive then 
   **cd C:\microservice-catalog-backend**

8) type **mvn clean package**

9) type **java -jar target\mscatalog-1.0-SNAPSHOT.jar** This command would run the backend application.

---
### [Essential Meta Data](https://github.com/p632-sp-2017/microservice-catalog-backend/wiki/Essential-Meta-Data-to-be-set-in-your-Project)

### [Functionality](https://github.com/p632-sp-2017/microservice-catalog-backend/wiki/Functionality)

