Dockerfile

compile with
`docker build --tag pbielefeldt/genfit:latest ./`

push to hub.docker.com with
`docker push pbielefeldt/genfit:latest`

```yaml
FROM registry.opensuse.org/opensuse/leap:latest

# bring up-to-date
RUN zypper ref -s
RUN zypper update -y

# dependencies from default repo
RUN zypper --non-interactive install cmake make gcc-c++
RUN zypper --non-interactive install git
RUN zypper --non-interactive install gtest
#RUN zypper --non-interactive install eigen3

# CERN ROOT
RUN zypper --non-interactive addrepo https://download.opensuse.org/repositories/science/openSUSE_Leap_15.3/science.repo
RUN zypper --non-interactive --gpg-auto-import-keys ref -s
RUN zypper --non-interactive install root6

# build Genfit
RUN mkdir build && mkdir install
RUN git clone https://github.com/GenFit/GenFit.git src

RUN cd build && cmake ../src -DCMAKE_INSTALL_PREFIX=../install/ && make && make install
``` 