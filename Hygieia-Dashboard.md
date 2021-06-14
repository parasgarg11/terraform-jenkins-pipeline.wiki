# Hygieia 
Hygieia is a configurable DevOps dashboard that provides a near real-time consolidated view of the entire delivery pipeline. The tool, which pulls data from other DevOps tools in a company’s development pipeline, offers two distinct views: one for engineers and one for executives. With Hygieia, DevOps teams get an up-to-date view into the real-time status of their projects. 
Everyone on a development team—or an executive team, for that matter, too-can look into status at their own leisure. As such, Hygieia helps increase workplace transparency while establishing feedback loops to help continuously improve development processes.

Image

### Prerequisites:

1. Java (version 8 recommended)
   > apt-get install openjdk-8-jdk
2. Maven
   > apt install maven
3. Node
   > apt install nodejs
4. NPM
   > apt install npm
5. Bower
   > npm install bower -g
6. Gulp
   > npm install gulp -g 
7. MongoDB
   > wget -q -O - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -

   > `echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`

   > sudo apt-get update

   > apt-get install -y mongodb-org

   > systemctl start mongod

   > mongo
   
   > db.version()

   > use dashboarddb

   > `db.createUser(` 
                 `{ `
                   `user: "dashboarduser", `
                   `pwd: "dbpassword", `
                   `roles: [ `
                      `{role: "readWrite", db: "dashboard"} `
                           `] `
                   `}) `

   > exit

**NOTE**: Perform all operations with sudo privileges 

   > git clone https://github.com/hygieia/api.git 

   > git clone https://github.com/hygieia/Hygieia.git 



