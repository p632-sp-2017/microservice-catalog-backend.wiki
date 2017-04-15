Welcome to the microservice-catalog-backend wiki!
---
# Introduction:

Microservice Catalog project provides a comprehensive list of all the microservices developed by the developers of UITS.

MicroService-Catalog-Backend is an application that contains the backend assets of the project Microservice Catalog. The backend contains a Java Spring Boot application that holds the java code which calls a service to fetch the microservices data from the Mongo DB database. Apart from that it also contains methods to handle the bean validations for the microservice data as a part of Spring Boot features. The Backend application performs validations on the data before inserting any new microservice data in the database.

This wiki page explains about the developer setup - stating all the necessary softwares required for creating the correct environment for the backend application and about how to get started with it.   

---

# Developer Setup:

To start with the Backend Application, you need the following softwares:
1) **Java 8 or higher**
2) **Eclipse Luna or higher  OR Spring tool suite (STS 3.8.2.RELEASE or higher)**

To begin with:
1) **Install Java 8**: you can install Java 8 by clicking [here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html). This would take you the oracle java page where based on your operating system, you can choose the appropriate link to install Java 8 on your local machine.

2) **Install Eclipse Luna or higher**: You can install Eclipse Luna or higher by clicking [here](http://www.eclipse.org/downloads/packages/all). This page would give you a list of all the Eclipse releases. Choose the appropriate version which you want and click on the particular version like (Neon 1, Neon 1.RC2, Mars M1, Mars M2 etc). After clicking on the particular version, it will lead you to a list of all the packages available for that version. On this page, at the right-hand column for the **Eclipse IDE for Java EE Developers**, select the version according to the type of your operating system. The page offers Windows 32, 64 bit, Mac Cocoa 64-bit and Linux 32, 64 bit packages. Clicking on the appropriate version would download the zip package for you. Unzip the downloaded package and open the folder and execute the eclipse.exe file to launch eclipse on your machine.

3) **Install Spring Tool Suite**: You can install Spring Tool Suite by clicking [here](https://spring.io/tools/sts/legacy). This page would give you a list of all the versions of the Spring Tool Suite along with installables for different operating systems as well. You can select any version of STS 3.8.2 or higher and the version for your appropriate operating system. Clicking on the appropriate version would download the zip package for you. Unzip the downloaded package and open the folder and execute the STS.exe file to launch Spring Tool Suite on your machine.

---
# **Getting Started with the Project Setup**

After downloading the required software, you now need to clone the backend repository to get the backend project. Before you proceed with cloning the repository, you need to install git in your system. You can access git from user-interface or through command line interface as well. 

Steps:-
1) Open git using the command line tool. Go to the destination folder in your computer where you want to checkout the project.

2) Type **git clone https://github.com/p632-sp-2017/microservice-catalog-backend.git**. This command will clone the backend repository. This will download the entire repository on your destination path.

3) After cloning the entire project, you can want to launch the application using Eclipse or Spring Tool Suite.
   We would recommend using Spring Tool Suite to launch the backend application.

4) Launch Spring Tool Suite using STS.exe file in the Spring Tool Suite folder which you have downloaded earlier.

5) In STS, go to **File --> Open Projects from File System**

6) In the dialog box which has opened, in the import source file browse the folder where you have checked out the backend application. This would automatically find the pom.xml file and in the "Import As" field, it will be written as Maven.

7) Select Finish and this would load the backend application in Spring Tool Suite.

8) Since your the entire Microservice catalog application, we need both the frontend and backend application running. Assuming the frontend application is up, it would be executing on port number 8080. So we would run the backend application on port 8081.

9) Expand the project and go to **src-->main-->resources**. You will see the application.properties file in the path. Add one line to this file in the end. Copy and paste this in the file: **server.port=8081**. This would enable the project to launch on port 8081.

10) Now our project setup is complete and we would just run the backend application. Go to run from the top toolbar and select the run command. This would launch up the backend application.

---
# **Alternative Way**
1) Open git using the command line tool. Go to the destination folder in your computer where you want to checkout the project.

2) Type **git clone https://github.com/p632-sp-2017/microservice-catalog-backend.git**. This command will clone the backend repository. This will download the entire repository on your destination path.

3) After cloning the entire project, you can want to launch the application using Eclipse or Spring Tool Suite.
   We would recommend using Spring Tool Suite to launch the backend application.

4) Launch Spring Tool Suite using STS.exe file in the Spring Tool Suite folder which you have downloaded earlier.

5) In STS, go to **File --> Import**

6) In the dialog box which has opened, expand**Git** and select **Projects from Git**. Click Next. On the next page, select **Existing local repository** and click on Next. The next window will list the microservice-catalog-backend repository. Click Next. Click Next again. Select the project in the dialog window and click on finish.

7) Select Finish and this would load the backend application in Spring Tool Suite.

8) Since your the entire Microservice catalog application, we need both the frontend and backend application running. Assuming the frontend application is up, it would be executing on port number 8080. So we would run the backend application on port 8081.

9) Expand the project and go to **src-->main-->resources**. You will see the application.properties file in the path. Add one line to this file in the end. Copy and paste this in the file: **server.port=8081**. This would enable the project to launch on port 8081.

10) Now our project setup is complete and we would just run the backend application. Go to run from the top toolbar and select the run command. This would launch up the backend application.


