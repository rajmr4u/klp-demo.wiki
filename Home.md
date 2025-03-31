Welcome to the Project Klp Assignment. This space contains all necessary documentation related to this project

# Table of Contents

1. ###  Introduction
1. ###  Installation
1. ###  Usage
1. ###  Contributing

# Introduction
This project is klp assignment to evaluate developer skills . There are 2 tasks.

TASK 1 :- Create the Spring boot application to CREATE and READ operations in H2 Database with rest API

TASK 2 :- Create Spring boot application to consume the external rest service and display the results.

# Installation
To install the project, follow these steps:

Clone the repository:

git clone https://github.com/rajmr4u/klp-demo.git

Navigate to the project directory:

klp-demo

Install dependencies:

GIT

MAVEN

Java 21


# Usage

After installation, you can start using the project with the following commands:

Navigate to Product directory and run below command

mvn spring-boot:run

Usage any of the API Testing tool or CURL operations to access application

### TASK 1
Add the new User into the Database and restive the data from data base. Data is stored in memory does not persist in physical storage.
Below URL to add the USER into Database.
 
* Applicable User types are ADMIN or USER.
* Email should be unique.

http://localhost:8080/user Using POST Method


![image](https://github.com/user-attachments/assets/3860d8af-27d8-4284-beec-29289e3bb562)

To Retrieve all the User details from Database use the GET method with below URL

http://localhost:8080/user
![image](https://github.com/user-attachments/assets/86a9c070-1355-457f-9d04-3a3fab8e66bb)

To Retrieve specific the User details from Database use the GET method with optional parameter with id 
http://localhost:8080/user/{id}

![image](https://github.com/user-attachments/assets/c81945f3-7b26-42a7-a3ec-4e94ddb3c0e4)

To Retrieve specific the User details from Database by using type filter as optional parameter 
http://localhost:8080/user?type-filter=USER

![image](https://github.com/user-attachments/assets/f52e990c-df28-40e3-a97b-8fd814b7585a)

### TASK 2
Access the details from third party service and show to the user. 

http://localhost:8080/county/42

![image](https://github.com/user-attachments/assets/fc1e6b6b-9049-4cfb-959e-0ac24ceb46cb)

