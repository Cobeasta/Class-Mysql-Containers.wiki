
# Getting Started: <a name="Getting-Started"></a>
The purpose of this page is to provide a "quick start" enabling users to start developing as quickly as possible.

**Prerequisites:**
This setup guide requires the docker and git to be installed already.

If you have not installed git or docker yet, install follow the steps referenced in [[Home|Home]]

## Clone repository

Clone the repository and obtain a local copy of the project.
`git clone https://github.com/Cobeasta/Class-Mysql-Containers.git`


<figure>

<img src="images/Project-Structure.png" style="width:75%">
<figcaption align = "center"><b>Example Project Structure</b></figcaption>

</figure>

## Add your first project config file
1. Move the file config/.env.template into the disabled folder.
2. Create a copy of the config/.env.template into the config folder. Provide it a relevant name. Modify the basepath to match your OS and whatever path you would like the data stored in. Replace the "projname", and "[projport](https://dev.mysql.com/doc/mysql-port-reference/en/mysql-ports-reference-tables.html#:~:text=Port%203306%20is%20the%20default,such%20as%20mysqldump%20and%20mysqlpump.)" variable values in this new file to match your use case.

<figure>
<img src="images/Project-Config.png" align="center" style="width:100%"
<figcaption align = "center"><b>Example Project Configuration</b></figcaption>
</figure>

## Modify MySQL container config
* **Change service name:** In the services section of the yml file, change the COMS363-db to a general name for your containers to be names.
* **Change password:** Under the  COMS363-DB environment, change MYSQL_ROOT_PASSWORD to a different password
* **Change MYSQL server args:** Change arguments as specified in the command attribute. Other arguments and documentation on argument options are specified in the [MySQL documentation](https://dev.mysql.com/doc/refman/8.0/en/server-options.html)

Other options for modifying the MySQL container are specified in the [MySQL docker image documentation](https://hub.docker.com/_/mysql)

<figure>
<img src="images/docker-compose-example.png" style="width:100%">
<figcaption align="center" <b> Example Docker image configuration</b>
</figcaption>
</figure>

## Run startup script

1. Open a terminal or bash window into the project location.

2. Then run `./start-dbs.sh`.

3. Once all of the containers are running, the terminal will prompt you to "Press enter to remove all containers"

**do not close the terminal or press enter until you wish for the terminals to stop.** Otherwise you need to use the Docker CLI to stop the containers manually.

At this point, a separate, isolated container with a barebones OS and MySQL server installed will be running.

<figure>
<img src="images/run-script-output.png"style="width:75%">
<figcaption align="center"<b>Example startup script output</b></figcaption>

</figure>

## Connect to database
 Docker automatically forwards traffic from whichever port you specified to a virtual port (3306) on the Docker container instance.

When connecting to the MySQL server, use localhost:{port}.

<figure>
<img src="images/sample-mysql-connection.png" style="width:75%">
<figcaption align = "center" <b> Example mysql connection</b>>

</figure>
