# Server side instructions
Please visit https://github.com/matiasdelellis/facerecognition/wiki/Installation

# Guides
As long as the Face Recognition app is setup properly, we should be able to pick up the results with no further configurations.

# Troubleshooting
### No people are shown
- Please make sure Face Recognition app **0.8.5** or up is installed. Lower versions will **not** work as the required app APIs are not there
- Check the Nextcloud web UI to see if there's actually any detected person. Our app can only show people that are successfully recognized by the Face Recognition app

# Still doesn't work?
[File an issue](https://github.com/nc-photos/nc-photos/issues)

(*) We can only help you to resolve issues regarding the Photos app. If your issue is related to the setup of the Face Recognition app, please visit their support page

# Sample Dockerfile
This will build a Nextcloud 25 image with all dependencies for Face Recognition. Small adjustments are likely needed if you want to build for other Nextcloud version.
```
FROM nextcloud:25 as builder
RUN apt-get update ; \
    apt-get install -y build-essential wget cmake libx11-dev libopenblas-dev
# dlib
ARG DLIB_BRANCH=v19.24
RUN wget -c -q https://github.com/davisking/dlib/archive/$DLIB_BRANCH.tar.gz \
    && tar xf $DLIB_BRANCH.tar.gz \
    && mv dlib-* dlib \
    && cd dlib/dlib \
    && mkdir build \
    && cd build \
    && cmake -DBUILD_SHARED_LIBS=ON --config Release .. \
    && make \
    && make install
# PDLib
ARG PDLIB_BRANCH=master
RUN apt-get install unzip
RUN wget -c -q https://github.com/matiasdelellis/pdlib/archive/$PDLIB_BRANCH.zip \
    && unzip $PDLIB_BRANCH \
    && mv pdlib-* pdlib \
    && cd pdlib \
    && phpize \
    && ./configure \
    && make \
    && make install
RUN echo "extension=pdlib.so" > /usr/local/etc/php/conf.d/pdlib.ini
# bzip2
RUN apt-get install -y libbz2-dev
RUN docker-php-ext-install bz2

# testing PDlib, you can skip this
RUN apt-get install -y git
RUN git clone https://github.com/matiasdelellis/pdlib-min-test-suite.git \
    && cd pdlib-min-test-suite \
    && make

FROM nextcloud:25
RUN apt-get update ; \
    apt-get install -y libopenblas-base
COPY --from=builder /usr/local/lib/libdlib.so* /usr/local/lib/
# the path of the php extensions will be different if you install a different version of php
COPY --from=builder /usr/local/lib/php/extensions/no-debug-non-zts-20210902/pdlib.so \
	/usr/local/lib/php/extensions/no-debug-non-zts-20210902/bz2.so \
	/usr/local/lib/php/extensions/no-debug-non-zts-20210902/
RUN echo "extension=pdlib.so" > /usr/local/etc/php/conf.d/pdlib.ini
RUN echo "extension=bz2.so" > /usr/local/etc/php/conf.d/bz2.ini

# you likely also want ffmpeg to have video thumbnails
RUN apt install -y --no-install-recommends --fix-missing ffmpeg \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/
```
