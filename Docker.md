# Initials
## Download images
```Shell
$ docker pull mariadb
```

## Starting instances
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

## Upgrading images
```Shell
$ docker ps
CONTAINER ID        IMAGE                      COMMAND             CREATED          ...
303bc2009f23        jrziviani/xenial_updated   "/bin/bash"         4 minutes ago    ...

$ docker commit 303bc2009f23 jrziviani/xenial_updated:versionX

$ docker images
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
jrziviani/xenial_updated   version1            bbf341148f77        27 seconds ago      1.61GB
...
```

## List/Remove images
```Shell
$ docker images -a
$ docker rmi xenial-update:042019
```

## List/Remove containers
```Shell
$ docker ps -a
$ docker rm <id or name>
```

## Sharing local folders
```Shell
$ sudo docker run -tip 80:80 -v /home/ziviani/ziviani/ziviani.net/:/var/www/html jrziviani/xenial_updated /bin/bash
$ #                ^^^          |--------------------------------| |-----------|
$ #                |||                           +-- to be mounted here --^
$ #                ||+- publish a container's port to host (80 to 80)
$ #                |+-- interactive (keep stdin open)
$ #                +--- allocate a pseudo tty
```

## Making it automatic
```Shell
$ docker ps
CONTAINER ID        IMAGE                      COMMAND             CREATED          ...
303bc2009f23        jrziviani/xenial_updated   "/bin/bash"         9 minutes ago    ...

$ docker commit --change='CMD ["apachectl", "restart"]' -c "EXPOSE 80" 303bc2009f23 jrziviani/xenial_updated:latest

$ docker images
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
jrziviani/xenial_updated   latest              1d666cbf36e5        3 seconds ago       1.61GB
jrziviani/xenial_updated   version1            bbf341148f77        4 minutes ago       1.61GB
xenial-update              042019              aa1ff57b1694        15 months ago       1.57GB
...

$ docker run -d jrziviani/xenial_updated:latest
```

## Creating my sandbox
* IMPORTANT: Before `exit` the container shell, commit the container if you want it *SAVED*.
* In another terminal:
```Shell
$ docker ps
ONTAINER ID        IMAGE                 COMMAND       ...
3ad60c372b17        jrziviani/ubuntu:v6   "/bin/bash"  ...
$ docker commit 3ad60c372b17 jrziviani/ubuntu:v7
```
* Pull a new image and configure it:
```Shell
$ docker search ubuntu
NAME      DESCRIPTION                 STARS    OFFICIAL   AUTOMATED
ubuntu    Ubuntu is a Debian-based…   11089    [OK]
...
$ docker pull ubuntu
$ docker images
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
jrziviani/xenial_updated   latest              1d666cbf36e5        13 minutes ago      1.61GB
jrziviani/xenial_updated   version1            bbf341148f77        18 minutes ago      1.61GB
ubuntu                     latest              adafef2e596e        44 hours ago        73.9MB
...
$ docker run -it ubuntu
root@9f9bb7676182:/$ apt install vim apache2 libapache2-mod-wsgi python3-pip curl
root@9f9bb7676182:/$ curl https://bootstrap.pypa.io/get-pip.py --output get-pip.py
root@9f9bb7676182:/$ python2 get-pip.py
root@9f9bb7676182:/$ pip install werkzeug
root@9f9bb7676182:/$ pip install Jinja2
root@9f9bb7676182:/$ pip install decorator
root@9f9bb7676182:/$ pip install setuptools
root@9f9bb7676182:/$ pip install lxml
root@9f9bb7676182:/$ vim /etc/apache2/sites-enabled/000-default.conf
```
* 000-default.conf file
```Shell
<VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        WSGIDaemonProcess main threads=5
        WSGIScriptAlias / /var/www/html/main.wsgi

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
        <Directory /var/www/html>
                WSGIProcessGroup main
                WSGIApplicationGroup %{GLOBAL}
                WSGIScriptReloading On
                Require all granted
        </Directory>
</VirtualHost>
```
* finally:
```Shell
root@9f9bb7676182:/$ apache2ctl restart
root@9f9bb7676182:/$ tail -f /var/log/apache2/error.log
root@9f9bb7676182:/$ history -a # to save shell history
root@9f9bb7676182:/$ # DONT FORGET TO COMMIT THE CONTAINER FROM ANOTHER TERM.
root@9f9bb7676182:/$ exit

$ docker run -tip 80:80 -v /home/ziviani/ziviani/ziviani.net/:/var/www/html jrziviani/ubuntu:v6
root@f9f9ccbd0df5:/#
```

## Creating GUI sandbox
* Must run `xhost local:root`
* Make sure it's really docker (not moby-engine or snap or anything else) installed
```Shell
$ docker pull ubuntu
$ docker run -it ubuntu
  root@e414535ce2d5:/# apt update && apt install -y wget sudo firefox gnupg apulse ca-certificates hicolor-icon-theme libasound2 libgl1-mesa-dri libgl1-mesa-glx libpulse0 apt-transport-https libcanberra-gtk* libpangox-1.0-0 libv4l-0 fonts-symbola --no-install-recommends
  root@e414535ce2d5:/# echo 'pref("browser.tabs.remote.autostart", false);' >> /etc/firefox/syspref.js
  root@e414535ce2d5:/# wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | apt-key add -
  root@e414535ce2d5:/# sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list'
  root@e414535ce2d5:/# apt update && apt install -y google-chrome-stable --no-install-recommends
  root@e414535ce2d5:/# groupadd -r chrome && useradd -r -g chrome -G audio,video chrome
  root@e414535ce2d5:/# mkdir -p /home/chrome/Downloads && chown -R chrome:chrome /home/chrome
  root@e414535ce2d5:/# exit
$ docker ps -a
CONTAINER ID   IMAGE    ...
e414535ce2d5   ubuntu   ...
$ docker commit -m "Initial commit" e414535ce2d5 sandbox
$ docker rm e414535ce2d5

$ docker run -it --rm \
  --memory 2GB \
  --env=DISPLAY=$DISPLAY \
  --volume=/tmp/.X11-unix:/tmp/.X11-unix:rw \
  --volume=/etc/localtime:/etc/localtime:ro \
  --volume=$HOME/.config/sandbox:/root/.config:rw \
  --volume=$HOME/.cache/sandbox:/root/.cache:rw \
  --volume=$HOME/Downloads/sandbox:/root/Downloads:rw \
  --device /dev/dri \
  --device /dev/snd \
  sandbox apulse firefox

$ docker run -it --rm \
  --memory 2GB \
  --env=DISPLAY=$DISPLAY \
  --volume=/tmp/.X11-unix:/tmp/.X11-unix:rw \
  --volume=/etc/localtime:/etc/localtime:ro \
  --volume /dev/shm:/dev/shm \
  --volume=$HOME/.config/sandbox:/home/chrome/.config:rw \
  --volume=$HOME/.cache/sandbox:/home/chrome/.cache:rw \
  --volume=$HOME/Downloads/sandbox:/home/chrome/Downloads:rw \
  --device /dev/dri \
  --device /dev/snd \
  --device /dev/video0 \
  --device /dev/video1 \
  --security-opt seccomp:chrome.json \
  --user chrome:chrome \
  sandbox google-chrome
```
* SECCOMP chrome.json:
  * [chrome.json](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/chrome.json)

## References
* Jess Frazelle: https://github.com/jessfraz/dockerfiles/blob/master/chrome/stable/Dockerfile