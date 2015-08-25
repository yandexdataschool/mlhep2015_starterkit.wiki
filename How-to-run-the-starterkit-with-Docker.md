
Dear MLHEP students,

While we are doing our best to deploy a cluster where you'll work on school you can do MLHEP Starterkit to make yourself familiar with environment.

What you need to do (birdseye view):

1. Run [yandex/rep-mlhep2015-local](https://hub.docker.com/r/yandex/rep-mlhep2015-local/) docker image. In the container you'll need starter kit [repository](https://github.com/yandexdataschool/mlhep2015_starterkit) and [data](http://ydf-papers.web.cern.ch/ydf-papers/data.zip) for it.
2. Have a look on notebooks in `REP_howto` directory. They can help you!
3. Comlpete `MLHEP 2015 starterkit.ipynb` notebook.

These instructions are kinda abstract, here are two concrete ways how you can do it:

1. The "GUI" way. If you are runnning OS X or Windows you can install [Kitematic](https://kitematic.com) and follow instructions on the video: http://www.youtube.com/watch?v=EU7eWvoq2tE

2. The "terminal" way. Probably this is a way if you are using Linux. You'll need to install docker in your system. There are lots of tutorials how to do that, just google it. Here is one for [Ubuntu](https://docs.docker.com/installation/ubuntulinux/).

  Then you should do:

```bash
# Create directory where your data would be stored
export DATA_DIR=$HOME/mlhep
mkdir $DATA_DIR

# Download starter kit
git clone https://github.com/yandexdataschool/mlhep2015_starterkit.git $DATA_DIR/mlhep2015_starterkit
wget -P /tmp http://ydf-papers.web.cern.ch/ydf-papers/data.zip
unzip -d $DATA_DIR/mlhep2015_starterkit /tmp/data.zip

# Run docker container
docker pull yandex/rep-mlhep2015-local:1.0
docker run -d -p 8888:8888 -v $DATA_DIR:/work yandex/rep-mlhep2015-local:1.0

# Find out docker ip and navigate to http://<docker_ip>:8888
# There are couple ways to find docker ip, google them. Also these links can help
# https://docs.docker.com/articles/networking/
# http://stackoverflow.com/questions/17157721/getting-a-docker-containers-ip-address-from-the-host

```


If you'll have any problems, please drop a mail to [a.baranov@cern.ch](mailto:a.baranov@cern.ch).