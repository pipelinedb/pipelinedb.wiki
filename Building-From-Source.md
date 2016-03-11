The [readme](https://github.com/pipelinedb/pipelinedb/blob/master/README.md) file only has instructions to build from source for Debian flavored Linux distros. If you're using a different OS, you might find instructions here (or add them once you're done, so others can benefit).

# CentOS 6.5 
## PipelineDB
```
sudo yum -y update
sudo rpm -ivh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
sudo yum -y install git gcc gcc-c++ readline-devel flex bison zlib-devel check python-pip postgresql-devel python-devel
git clone https://github.com/pipelinedb/pipelinedb.git ~/pipelinedb
cd ~/pipelinedb
./configure CFLAGS="-g -O0" --enable-cassert --prefix=<pipeline_path>
make
make install
export PATH=<pipeline_path>/bin:$PATH
make bootstrap
```
*If you see an error saying `check` is missing or `check.h` cannot be found, ignore it. It's only needed to build our unit test binary.*

## pipeline_kafka
```
git clone https://github.com/edenhill/librdkafka.git ~/librdkafka
cd ~/librdkafka
./configure --prefix=/usr
make
sudo make install

cd ~/pipelinedb/contrib/pipeline_kafka
make
make install
```