# Linux Setup

## Distribution

I'm using Debian 13 with mostly with its factory settings

## Java

For that I'm using [SdkMan](https://sdkman.io/) which makes it 
quite easy to pick any JDK/JVM which is needed and allows easily switching
between them.

## Git and pre-commit

Git on Debian is easily installable using `apt`, but the pre-commit hooks
used in our repositories will not work with installed Python version.

After some experiments I've settled on using [uv](https://docs.astral.sh/uv/)
Python package manager.

And this is what I usually do in the root of cloned repository

```sh
$ uv venv --python python3.8
$ uv pip install pre-commit
$ source .venv/bin/activate
$ pre-commit install
```

Note: You need to remember to do a `source .venv/bin/activate` in terminal before
you commit.

## MySql

Our projects use a version of MySql (5.7) which cannot installed directly in
Debian so I'm using **Podman** to run it in a container using a `docker-compose.yml`
file. For each country I have a folder with `docker-compose.yml` in it.

The setup is mostly identical for all countries, the only difference is that
usually I add the country code to `container_name`.

Then all have to is `podman-compose up -d` when I start working with a country, 
and `podman-compose down` when I no longer need it.

Another problem which I had to solve is that `POS client` uses `mysqldump` and
`mysql` command lines utilities and those are dynamically linked to libraries
which are no longer supported in latest Debian.
 
So I've solved using a script which calls those utilities directly from the
`MySql` image, and adding this script as `mysql` in path.

```sh
#!/bin/bash
# Script to run the mysql client inside a Podman container

# Execute the mysql client inside the container, passing all arguments ($@)
podman run --rm -i \
    --network=host \
    -v "$HOME/Extenda:$HOME/Extenda" \
    -v "$(pwd):$(pwd)" \
    mysql:5.7 \
    mysql "$@"
```

The important part here is the `-v` options which set up the volumes so that
a program from the `mysql` image can read/write the local files.

I have Git repository [mysql-podman](https://github.com/vasile-rotaru1ws/mysql-podman)
where my setup and the `mysql` and `mysqldump` scripts. 

(It assumes that your projects are under `${HOME}/Extenda` if that is not the
case, update accordingly.

## Just

This is strictly optional, but it simplifies greatly most repetitive, day to
day tasks. I'm using [just](https://just.systems/) to execute most of stuff
which otherwise I would have to type again and again. And I alias `just` to `j`

When I need to switch to France, I open a new terminal and type `j france` and
I have a 8 tabs open, each one with correct title and in the correct folders. 

And for Poland, the same. But, there 10 open tabs, because there are 2 source
repositories and an extra simulator to run.

Here is "receipt" for France in the `justfile`

```
france:
    ptyxis --tab -T "CM FR" -d GH/countrymodule-fr-pos -x fish
    ptyxis --tab -T "MySQL FR" -d Data/Fr
    ptyxis --tab -T "CO" -d Extenda/France/CO/tomcat/bin
    ptyxis --tab -T "CO Client" -d Extenda/France/CO/tomcat/webapps/centraloffice/centraloffice-client/linux/
    ptyxis --tab -T "Server" -d Extenda/France/Server/nodes/posserverco
    ptyxis --tab -T "EPS" -d Extenda/France/EPS-15.1/bin/
    ptyxis --tab -T "Client Logs" -d Extenda/France/Client/logs
    ptyxis --tab -T "Client" -d Extenda/France/

```

## Fish

Also, optional, but `fish` is a better interactive shell then `bash`. In Debian
you can just `apt install` it
