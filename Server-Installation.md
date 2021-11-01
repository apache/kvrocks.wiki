
## Run Kvrocks Using Docker

For installing docker, follow the Docker installation instructions found here: https://docs.docker.com/engine/installation/.

Start the kvrocks service:

```shell
$ docker run -it -p 6666:6666 kvrocks/kvrocks
```
then you can use the redis-cli to play the kvrocks server as Redis.

## Run Kvrocks Using Binary

We will automated build the release binary for the CentOS7 and Ubuntu(>= 18.04) when releasing a new version, please step forward to [kvrocks releases](https://github.com/KvrocksLabs/kvrocks/releases) page to download the binary zip file. 

## Run Kvrocks Using Source Code

### 1. Install Dependencies

```shell
# Centos/Redhat
sudo yum install -y epel-release && sudo yum install -y git gcc gcc-c++ make snappy snappy-devel autoconf automake libtool which gtest gtest-devel

# Ubuntu
sudo apt-get install gcc g++ make libsnappy-dev autoconf automake libtool which libgtest-dev

# MACOSX
brew install autoconf automake libtool snappy googletest
```

### 2. Compile Kvrocks Source

```
$ git clone --recursive https://github.com/kvrockslabs/kvrocks.git
$ cd kvrocks
$ make -j4
```

The binary file `kvrocks` would be generated at `src` dir if everything was going well, or you can help to file an issue with your context.

