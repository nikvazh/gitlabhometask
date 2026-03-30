# gitlabhometask
nik@nik-VirtualBox:/var/lib$ docker ps -a --no-trunc
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
nik@nik-VirtualBox:/var/lib$ sudo systemctl start docker.socket
nik@nik-VirtualBox:/var/lib$ sudo systemctl start docker
nik@nik-VirtualBox:/var/lib$ docker ps -a --no-trunc
CONTAINER ID                                                       IMAGE                                                                     COMMAND                   CREATED             STATUS                           PORTS     NAMES
d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0   sha256:7613944c7bc318c7b97541bd0e65b8a18d033e37e204305f1ee2639fc9a03827   "dockerd-entrypoint.sh"   About an hour ago   Exited (137) About an hour ago             
nik@nik-VirtualBox:/var/lib$ docker rm -f d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0
Error response from daemon: No such container: d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0
nik@nik-VirtualBox:/var/lib$ docker inspect d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0
[]
error: no such object: d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0
nik@nik-VirtualBox:/var/lib$ sudo rm -f d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0
nik@nik-VirtualBox:/var/lib$ docker ps -a
CONTAINER ID   IMAGE          COMMAND                  CREATED             STATUS                           PORTS     NAMES
d3cb7efb2f7b   7613944c7bc3   "dockerd-entrypoint.…"   About an hour ago   Exited (137) About an hour ago             
nik@nik-VirtualBox:/var/lib$ sudo docker rm -f d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0
Error response from daemon: No such container: d3cb7efb2f7b086f311410992645c59fe05b10cf95aead52d5a892287efabff0
nik@nik-VirtualBox:/var/lib$ 
