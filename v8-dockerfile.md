########## Linux on z Systems Dockerfile for v8 version 3.28 #########
#
# This Dockerfile builds a basic installation of v8.
#
# V8 is Google's open source JavaScript engine.
# It can run standalone, or can be embedded into any C++ application.
#
# To build this image, from the directory containing this Dockerfile
# (assuming that the file is named Dockerfile):
# docker build -t <image_name> .
#
# To simply run the resultant image, and provide a bash shell:
# docker run -it <image_name> /bin/bash
#
# Below is an example to use v8 : 
# docker run --name <container_name> --rm=true -it <image_name>
#
#######################################################################
# Base image
FROM s390x/ubuntu:16.04

# The author
MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

# Install dependencies
RUN apt-get update && apt-get install -y git subversion make tar wget gcc g++ python && \

# Pull depot_tools src. Contains gclient: a dependency for v8 build
    git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git  
ENV PATH /depot_tools:"$PATH"

# Pull v8z for s390x
RUN git clone https://github.com/andrewlow/v8z.git && cd v8z && git checkout 3.28-s390 && \

# Change the Makefile to add the new v8 dependencies repositories
sed -i "s/svn\ checkout\ --force http\:\/\/gyp.googlecode.com\/svn\/trunk/git\ clone\ https\:\/\/chromium.googlesource.com\/external\/gyp\  build\/gyp\/gyp/g" Makefile && \
sed -i "/\-\-revision\ 1831/d" Makefile && \ 
sed -i "s/http\:\/\/googletest.googlecode.com\/svn\/trunk/https\:\/\/github.com\/google\/googletest.git\/trunk\/googletest/g" Makefile && \
sed -i "s/testing\/gtest\ \-\-revision\ 692/testing\/gtest\ \-\-revision\ 951/g" Makefile && \ 
sed -i "s/http\:\/\/googlemock.googlecode.com\/svn\/trunk/https\:\/\/github.com\/google\/googlemock.git\/trunk\/googlemock/g" Makefile && \
sed -i "s/testing\/gmock\ \-\-revision\ 485/testing\/gmock\ \-\-revision\ 286/g" Makefile && \

# Build v8
   make CFLAGS='-g -O0 -w' CXXFLAGS='-g -O0 -w' dependencies && make CFLAGS='-g -O0 -w' CXXFLAGS='-g -O0 -w' s390x -j4 && make CFLAGS='-g -O0 -w' CXXFLAGS='-g -O0 -w' s390x -j4 library=shared && \

# Install the V8 libraries and header files
    cp -r include/* /usr/include/ && chmod 644 /usr/include/v8*h && cp out/s390x.release/lib.target/libv8.so /usr/local/lib/ && chmod 755 /usr/local/lib/libv8.so && cp out/s390x.release/obj.target/tools/gyp/lib*.a /usr/local/lib/ && chmod 644 /usr/local/lib/libv8*.a

# Cleanup the sources
 RUN apt-get clean && \
 rm -rf depot_tools

# This dockerfile does not have a CMD statement as the image is intended to be
# used as a base for building an application. If desired it may also be run as
# a container e.g. as shown in the header comment above.
           
# End of Dockerfile.
