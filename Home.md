## getting started
http://docs.docker.com/installation/mac/

## 2015-03-14 run command
```
{15-03-13 17:35}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% docker run -it ubuntu bash
Unable to find image 'ubuntu:latest' locally
f0dde87450ec: Pull complete
f0dde87450ec: Download complete
76b658ecb564: Download complete
4faa69f72743: Download complete
2103b00b3fdf: Download complete
511136ea3c5a: Download complete
Status: Downloaded newer image for ubuntu:latest
root@5da3e3873e5a:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@5da3e3873e5a:/# pwd
/
root@5da3e3873e5a:/# exit
exit
{15-03-14 11:58}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
{15-03-14 11:58}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% docker run -d -P --name web nginx
Unable to find image 'nginx:latest' locally
36669626e49c: Pull complete
d5570ef1464a: Pull complete
13ab3186eb74: Pull complete
35e12bf33a30: Pull complete
80dbc7d9ecd3: Pull complete
73b9cdd5aab4: Pull complete
9376d1ab0451: Pull complete
258a929ce0a6: Pull complete
d66b711e80d3: Pull complete
bb8e72a046de: Pull complete
5270c7189e21: Pull complete
b17a02c942e1: Pull complete
511136ea3c5a: Already exists
nginx:latest: The image you are pulling has been verified. Important: image verification is a tech preview feature and should not be relied on to provide security.
Status: Downloaded newer image for nginx:latest
94a1d7104e57ab6396f407b7aa2785930424b4eb3cc4af857c3562f24847340b
{15-03-14 12:04}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% docker ps
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                                           NAMES
94a1d7104e57        nginx:latest        "nginx -g 'daemon of   38 seconds ago      Up 37 seconds       0.0.0.0:49153->80/tcp, 0.0.0.0:49154->443/tcp   web
{15-03-14 12:05}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% docker port web
80/tcp -> 0.0.0.0:49153
443/tcp -> 0.0.0.0:49154
{15-03-14 12:05}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% boot2docker ip
192.168.59.103
{15-03-14 12:07}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% docker stop web
web
{15-03-14 12:09}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% docker rm web
web
{15-03-14 12:10}[ruby-2.1.0]server:~/docker@master✗✗✗✗✗✗ shiratsu% cd
{15-03-14 12:10}[ruby-2.1.0]server:~@master✗✗✗✗✗✗ shiratsu% mkdir site
{15-03-14 12:10}[ruby-2.1.0]server:~@master✗✗✗✗✗✗ shiratsu% cd site
{15-03-14 12:10}[ruby-2.1.0]server:~/site@master✗✗✗✗✗✗ shiratsu% ls
{15-03-14 12:10}[ruby-2.1.0]server:~/site@master✗✗✗✗✗✗ shiratsu% echo "my new site" > index.html
{15-03-14 12:13}[ruby-2.1.0]server:~/site@master✗✗✗✗✗✗ shiratsu% docker run -d -P -v $HOME/site:/usr/share/nginx/html --name mysite nginx
542e9bbfb7956da0c2ad361c83f9020ec18b0bf53f05c750af749fcb324667ce
{15-03-14 12:13}[ruby-2.1.0]server:~/site@master✗✗✗✗✗✗ shiratsu% docker port mysite
443/tcp -> 0.0.0.0:49156
80/tcp -> 0.0.0.0:49155
{15-03-14 12:13}[ruby-2.1.0]server:~/site@master✗✗✗✗✗✗ shiratsu% boot2docker ip
192.168.59.103
{15-03-14 12:13}[ruby-2.1.0]server:~/site@master✗✗✗✗✗✗ shiratsu% echo "This is cool" > cool.html
```
