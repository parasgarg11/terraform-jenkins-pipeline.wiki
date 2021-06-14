# Hygieia 
Hygieia is a configurable DevOps dashboard that provides a near real-time consolidated view of the entire delivery pipeline. The tool, which pulls data from other DevOps tools in a company’s development pipeline, offers two distinct views: one for engineers and one for executives. With Hygieia, DevOps teams get an up-to-date view into the real-time status of their projects. 
Everyone on a development team-or an executive team, for that matter, too can look into status at their own leisure. As such, Hygieia helps increase workplace transparency while establishing feedback loops to help continuously improve development processes.
***

## Requirements:

**1. Java**

    apt-get install openjdk-8-jdk

   Check the Java Version `java -version` (1.8.0 version only)

**2. Maven**

    apt install maven

   Check Maven version `mvn -v` (3.5.4 version or later)

**3. Node**

    apt install nodejs 

   Check Node Version `node -v` (10.16.3 version or later)

**4. NPM**

    apt install npm

   Check NPM Version `npm -v` (6.9.0 version or later)

**5. Bower**

    npm install bower -g
    
   Check Bower version `bower -v` (2.2.0 version or later)

**6. Gulp**

    npm install gulp -g 

   Check Gulp version `gulp -v` (1.8.8 version or later)

**7. MongoDB**
   
   Install **wget** if you do not have in the server (apt-get install wget)

    wget -q -O - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
    
    echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list

    sudo apt-get update
 
   Install MongoDB now

    apt-get install -y mongodb-org

   Once installation is completed, start the service.

    systemctl start mongod

   Verifying MongoDB Installation by login to MongoDB

    mongo

    db.version()

   Create database in mongodb and create an user to access the database    

    use dashboarddb

    db.createUser(
                 { 
                   user: "dashboarduser", 
                   pwd: "dbpassword", 
                   roles: [ 
                      {role: "readWrite", db: "dashboard"}
                          ]
                   })

    exit
   
   Here we have created a database name as "dashboarddb" , MongoDB username as "dashboarduser" and password is "dbpassword"

**NOTE**: _Perform all operations with sudo privileges_

***

## Setup Instructions for Hygieia API

* Clone the Hygieia API git repository and learn about how to build and run the API layer

      https://github.com/hygieia/api

## Setup Instructions for Hygieia UI

* Clone the Hygieia UI git repository and learn about how to build and run the UI layer

      https://github.com/hygieia/UI

Thats it, Hygieia installation has been completed successfully.

## Setup instructions for Collectors

Now, we learn how to work with Hygieia collectors and integrate with Hygieia API 

* [Jenkins](https://github.com/hygieia/hygieia/blob/gh-pages/pages/hygieia/collectors/build/jenkins-codequality.md)
* [Github](https://github.com/hygieia/hygieia-scm-github-collector)
* [SonarQube](https://github.com/hygieia/hygieia-codequality-sonar-collector)
* [Jira](https://github.com/hygieia/hygieia/blob/gh-pages/pages/hygieia/collectors/feature/jira.md)