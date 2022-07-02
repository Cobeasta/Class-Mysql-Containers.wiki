This setup guide requires the docker and git to be installed already.

If you have not installed git or docker yet, install follow the steps referenced in [[Home|Home]]

# Clone repository
Clone the repository and obtain a local copy of the project.
`git clone https://github.com/Cobeasta/Class-Mysql-Containers.git`

# Add your first project config file
1. Move the file config/.env.template into the disabled folder.
2. Create a copy of the config/.env.template into the config folder. Provide it a relevant name. Modify the basepath to match your OS and whatever path you would like the data stored in. Replace the "projname", and "[projport](https://dev.mysql.com/doc/mysql-port-reference/en/mysql-ports-reference-tables.html#:~:text=Port%203306%20is%20the%20default,such%20as%20mysqldump%20and%20mysqlpump.)" variable values in this new file to match your use case.

3. In the docker-compose.yml file (at the root level of the project), change the MYSQL_ROOT_PASSWORD parameter to whatever value is desired. If familiar with Docker, this file can be modified to manage all instances created by this project.

The following are valid ports on a Windows machine 
# Run startup script

1. Open a terminal or bash window into the project location.

2. Then run `./start-dbs.sh`.

3. Once all of the containers are running, the terminal will prompt you to "Press enter to remove all containers" 

**do not close the terminal or press enter until you wish for the terminals to stop.** Otherwise you need to use the Docker CLI to stop the containers manually.

At this point, a separate, isolated container with a barebones OS and MySQL server installed will be running.
# Connect to database
 Docker automatically forwards traffic from whichever port you specified to a virtual port (3306) on the Docker container instance. 

When connecting to the MySQL server, use localhost:{port}.


 

