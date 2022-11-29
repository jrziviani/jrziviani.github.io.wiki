# Docker
* Environment Variables:
  * `MYSQL_ROOT_PASSWORD` - mandatory, specifies the password that will be set for the MariaDB root superuser account.
  * `MYSQL_DATABASE` - optional, specifies the database name to be created at startup.
  * `MYSQL_USER, MYSQL_PASSWORD` - optional, create a new user with password.
  * `MYSQL_ALLOW_EMPTY_PASSWORD` - optional, if `=yes` allow empty password.
  * [Docker vvv](https://github.com/jrziviani/jrziviani.github.io/wiki/Docker#starting-instances)
```Shell
$ docker run --name some-mariadb -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mariadb:tag
                   |------------|  |--------------------------------|  |-----------|
                    assign a name   password I want to set              docker tag

$ # runs mysql client connect to the server
$ docker run -it --network some-network --rm mariadb mysql -hsome-mariadb -uexample-user -p
                  |--------------------| |----------|      |-------------------------------|
                   docker network         containers        mysql connection (host, user, pw)

$ # remote client
$ docker run -it --rm mariadb mysql -hsome.mysql.host -usome-mysql-user -p

$ # redirecting X
$ docker run -it --name chrome -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix opensuse/tumbleweed
```

# Creating/Restoring dumps
* Creating database dump
```Shell
$ docker exec some-mariadb sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > /path/to/all-databases.sql
$ docker exec -i some-mariadb sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < /path/to/all-databases.sql
```

# Reference
* [MariaDB DockerHub](https://hub.docker.com/_/mariadb)