1)

Verify that there are no running/stopped containers:

[opc@control docker_image]$ podman ps -a
CONTAINER ID  IMAGE       COMMAND     CREATED     STATUS      PORTS       NAMES

2)

Verify that there are no images:

[opc@control docker_image]$ podman images
REPOSITORY  TAG         IMAGE ID    CREATED     SIZE

3)

Create a Containerfile:

[opc@control docker_image]$ cat Dockerfile 
FROM os/oraclelinux:8-slim
MAINTAINER Puneeth
CMD ["echo", "Hello World"]

4)

Build an image:

[opc@control docker_image]$ podman build -t hello_from_puneeth .
STEP 1/3: FROM os/oraclelinux:8-slim
Resolved "os/oraclelinux" as an alias (/home/opc/.cache/containers/short-name-aliases.conf)
Trying to pull container-registry.oracle.com/os/oraclelinux:8-slim...
Getting image source signatures
Copying blob d46163276e6f done  
Copying config 2aa671c61d done  
Writing manifest to image destination
Storing signatures
STEP 2/3: MAINTAINER Puneeth
--> 2c248859166
STEP 3/3: CMD ["echo", "Hello World"]
COMMIT hello_from_puneeth
--> 7c6a7ff5dcc
Successfully tagged localhost/hello_from_puneeth:latest
7c6a7ff5dccf6d333e7d841ace7e6d44be7ad811aec953e846d7df7a3557ff8d

5)
Now check the images:

[opc@control docker_image]$ podman images
REPOSITORY                                    TAG         IMAGE ID      CREATED        SIZE
localhost/hello_from_puneeth                  latest      7c6a7ff5dccf  6 seconds ago  119 MB
container-registry.oracle.com/os/oraclelinux  8-slim      2aa671c61dbd  5 days ago     119 MB


6)
Verify that build creates an image. A container is still not started using this image:

[opc@control docker_image]$ podman ps -a
CONTAINER ID  IMAGE       COMMAND     CREATED     STATUS      PORTS       NAMES


7)
Check the image tree:

[opc@control docker_image]$ podman image tree localhost/hello_from_puneeth
Image ID: 7c6a7ff5dccf
Tags:     [localhost/hello_from_puneeth:latest]
Size:     118.8MB
Image Layers
└── ID: 3be71a68fe42 Size: 118.8MB Top Layer of: [container-registry.oracle.com/os/oraclelinux:8-slim localhost/hello_from_puneeth:latest]

// whatrequires

[opc@control storage]$ podman image tree localhost/hello_from_puneeth --whatrequires
Image ID: 7c6a7ff5dccf
Tags:     [localhost/hello_from_puneeth:latest]
Size:     118.8MB
Image Layers
└── ID: 3be71a68fe42 Size: 118.8MB Top Layer of: [container-registry.oracle.com/os/oraclelinux:8-slim localhost/hello_from_puneeth:latest]


8)
Inspect the number of layers:

[opc@control docker_image]$ podman inspect localhost/hello_from_puneeth --format "{{len .RootFS.Layers}}"
1


9)
Inspect the image:

[opc@control docker_image]$ podman inspect localhost/hello_from_puneeth
[
     {
          "Id": "7c6a7ff5dccf6d333e7d841ace7e6d44be7ad811aec953e846d7df7a3557ff8d",
          "Digest": "sha256:480fa9e76d89e7d7a59d5fbaf5e3a599d07944443eabb1b07129de419b652771",
          "RepoTags": [
               "localhost/hello_from_puneeth:latest"
          ],
          "RepoDigests": [
               "localhost/hello_from_puneeth@sha256:480fa9e76d89e7d7a59d5fbaf5e3a599d07944443eabb1b07129de419b652771"
          ],
          "Parent": "2c24885916641707d01f345afbfc3a77fb064fcbd0becfccdc08ec2e45133a50",
          "Comment": "",
          "Created": "2023-12-13T04:37:06.459956397Z",
          "Config": {
               "Env": [
                    "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
               ],
               "Cmd": [
                    "echo",
                    "Hello World"
               ],
               "Labels": {
                    "io.buildah.version": "1.24.1"
               }
          },
          "Version": "",
          "Author": "Puneeth",
          "Architecture": "amd64",
          "Os": "linux",
          "Size": 118820046,
          "VirtualSize": 118820046,
          "GraphDriver": {
               "Name": "overlay",
               "Data": {
                    "UpperDir": "/home/opc/.local/share/containers/storage/overlay/3be71a68fe427c3047c83c0e5a59890f6868612de6442214051a31b7208a3f3f/diff",
                    "WorkDir": "/home/opc/.local/share/containers/storage/overlay/3be71a68fe427c3047c83c0e5a59890f6868612de6442214051a31b7208a3f3f/work"
               }
          },
          "RootFS": {
               "Type": "layers",
               "Layers": [
                    "sha256:3be71a68fe427c3047c83c0e5a59890f6868612de6442214051a31b7208a3f3f"
               ]
          },
          "Labels": {
               "io.buildah.version": "1.24.1"
          },
          "Annotations": {
               "org.opencontainers.image.base.digest": "sha256:f4cec889f8f4de7b98f81f927926f91a13fec705a46c649de7a40ff435d7b985",
               "org.opencontainers.image.base.name": "container-registry.oracle.com/os/oraclelinux:8-slim"
          },
          "ManifestType": "application/vnd.oci.image.manifest.v1+json",
          "User": "",
          "History": [
               {
                    "created": "2023-12-07T10:54:42.81782475Z",
                    "created_by": "/bin/sh -c #(nop) ADD file:de12a7364634755fc485e7b2072114bd4574ad53b9e810897fd7179f5b01d347 in / "
               },
               {
                    "created": "2023-12-07T10:54:44.183173181Z",
                    "created_by": "/bin/sh -c #(nop) CMD [\"/bin/bash\"]",
                    "empty_layer": true
               },
               {
                    "created": "2023-12-13T04:37:06.267514986Z",
                    "created_by": "/bin/sh -c #(nop) MAINTAINER Puneeth",
                    "author": "Puneeth",
                    "comment": "FROM container-registry.oracle.com/os/oraclelinux:8-slim",
                    "empty_layer": true
               },
               {
                    "created": "2023-12-13T04:37:06.460519632Z",
                    "created_by": "/bin/sh -c #(nop) CMD [\"echo\", \"Hello World\"]",
                    "author": "Puneeth",
                    "empty_layer": true
               }
          ],
          "NamesHistory": [
               "localhost/hello_from_puneeth:latest"
          ]
     }
]


10)
Since podman is running as a user with no root privileges the local store used to store images is "~/.local/share/containers"

[opc@control containers]$ pwd
/home/opc/.local/share/containers
[opc@control containers]$ 
[opc@control containers]$ 
[opc@control containers]$ ll
total 8
drwx------.  2 opc opc 4096 Nov 21 06:31 cache
drwx------. 10 opc opc 4096 Dec 13 03:54 storage
[opc@control containers]$ 
[opc@control containers]$ 
[opc@control containers]$ cd storage/
[opc@control storage]$ ll
total 36
drwx------. 2 opc opc 4096 Dec 13 03:54 libpod
drwx------. 2 opc opc 4096 Dec 13 03:54 mounts
drwx------. 4 opc opc 4096 Dec 13 04:37 overlay
drwx------. 2 opc opc 4096 Dec 13 04:37 overlay-containers
drwx------. 5 opc opc 4096 Dec 13 04:37 overlay-images
drwx------. 2 opc opc 4096 Dec 13 04:37 overlay-layers
drwx------. 2 opc opc 4096 Dec 13 03:54 secrets
-rw-r--r--. 1 opc opc   64 Dec 13 04:43 storage.lock
drwx------. 2 opc opc 4096 Dec 13 03:54 tmp
-rw-r--r--. 1 opc opc    0 Dec 13 03:54 userns.lock
[opc@control storage]$ 


11)
Check history of image:

[opc@control storage]$ podman history localhost/hello_from_puneeth
ID            CREATED      CREATED BY                                     SIZE        COMMENT
2aa671c61dbd  2 hours ago  /bin/sh -c #(nop) CMD ["echo", "Hello World"]  0 B         
<missing>     2 hours ago  /bin/sh -c #(nop) MAINTAINER Puneeth           0 B         FROM container-registry.oracle.com/os/oraclelinux:8-slim
<missing>     5 days ago   /bin/sh -c #(nop) CMD ["/bin/bash"]            0 B         
<missing>     5 days ago   /bin/sh -c #(nop) ADD file:de12a7364634755...  119 MB      


12)

We have confirmed that there are no running or stopped containers. Now lets start a container using the image created earlier:

[opc@control storage]$ podman ps -a
CONTAINER ID  IMAGE       COMMAND     CREATED     STATUS      PORTS       NAMES


[opc@control storage]$ podman run -d --name hello localhost/hello_from_puneeth
9c6d20aba03f2d3a54c2861883930017704c0d1d38e04edd3cbb8058d0df5fe8
[opc@control storage]$ 
[opc@control storage]$ podman ps -a
CONTAINER ID  IMAGE                                COMMAND           CREATED        STATUS                    PORTS       NAMES
9c6d20aba03f  localhost/hello_from_puneeth:latest  echo Hello World  4 seconds ago  Exited (0) 4 seconds ago              hello


13)

Check the logs:

[opc@control storage]$ podman logs 9c6d20aba03f

Hello World

14) 

We see that the container existed after printing the 'Hello World' message.

Let's keep the container running:

[opc@control storage]$  podman run -d --name hello1 localhost/hello_from_puneeth tail -f /dev/null
c9e6fbd54d94a9948452e59469e8d616d3d96a530166b41ea443b22a1af66fd3


[opc@control storage]$ podman ps -a
CONTAINER ID  IMAGE                                COMMAND            CREATED             STATUS                         PORTS       NAMES
9c6d20aba03f  localhost/hello_from_puneeth:latest  echo Hello World   About a minute ago  Exited (0) About a minute ago              hello
c9e6fbd54d94  localhost/hello_from_puneeth:latest  tail -f /dev/null  4 seconds ago       Up 3 seconds ago                           hello1


[opc@control storage]$ podman ps 
CONTAINER ID  IMAGE                                COMMAND            CREATED        STATUS            PORTS       NAMES
c9e6fbd54d94  localhost/hello_from_puneeth:latest  tail -f /dev/null  9 seconds ago  Up 9 seconds ago              hello1


14)

Now let's open a bash shell inside the container:

[opc@control storage]$ podman exec -it c9e6fbd54d94 /bin/bash
bash-4.4# pwd
/
bash-4.4# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
bash-4.4# exit
exit
[opc@control storage]$ pwd
/home/opc/.local/share/containers/storage
[opc@control storage]$ 



15)

Check the resource utilization of POD:

[opc@control ~]$ podman ps
CONTAINER ID  IMAGE                                COMMAND            CREATED         STATUS             PORTS       NAMES
c9e6fbd54d94  localhost/hello_from_puneeth:latest  tail -f /dev/null  26 minutes ago  Up 26 minutes ago              hello1
[opc@control ~]$ 
[opc@control ~]$ podman top c9e6fbd54d94
USER        PID         PPID        %CPU        ELAPSED          TTY         TIME        COMMAND
root        1           0           0.000       26m23.88646513s  ?           0s          /usr/bin/coreutils --coreutils-prog-shebang=tail /usr/bin/tail -f /dev/null 
[opc@control ~]$ 


16)





