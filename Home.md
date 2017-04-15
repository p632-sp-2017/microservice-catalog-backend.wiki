Welcome to the microservice-catalog-backend wiki!
---
# Introduction:

Microservice Catalog project provides a comprehensive list of all the microservices developed by the developers of UITS.

MicroService-Catalog-Backend is an application that contains the backend assets of the project Microservice Catalog. The backend contains a Java Spring Boot application that holds the java code which calls a service to fetch the microservices data from the Mongo DB database. Apart from that it also contains methods to handle the bean validations for the microservice data as a part of Spring Boot features. The Backend application performs validations on the data before inserting any new microservice data in the database.

This wiki page explains about the developer setup - stating all the necessary softwares required for creating the correct environment for the backend application and about how to get started with it.   

---

Developer Setup:

To start with the Backend Application, you need the following softwares:
1) **Java 8 or higher**
2) **Eclipse Luna or higher  OR Spring tool suite (STS 3.8.2.RELEASE or higher)**
3) **Mongo DB database**

To begin with:
1) Install Java 8: you can install Java 8 by clicking [here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html). This would take you the oracle java page where based on your operating system, you can choose the appropriate link to install Java 8 on your local machine.

2) Install Eclipse Luna or higher: You can install Eclipse Luna or higher by clicking [here](http://www.eclipse.org/downloads/packages/all). This page would give you a list of all the Eclipse releases. Choose the appropriate version which you want and click on the particular version like (Neon 1, Neon 1.RC2, Mars M1, Mars M2 etc). After clicking on the particular version, it will lead you to a list of all the packages available for that version. On this page, at the right-hand column for the **Eclipse IDE for Java EE Developers**, select the version according to the type of your operating system. The page offers Windows 32, 64 bit, Mac Cocoa 64-bit and Linux 32, 64 bit packages. Clicking on the appropriate version would download the zip package for you. Unzip the downloaded package and click on 
Follow the instructions and click on "next" buttons for few times would successfully install Eclipse in your machine.

3) Install Spring Tool Suite: You can install Spring Tool Suite by clicking [here](https://spring.io/tools/sts/legacy). This page would give you a list of all the versions of the Spring Tool Suite along with installables for different operating systems as well. You can select any version from STS 3.8.2 or higher and the version for your appropriate operating system. 

