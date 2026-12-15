# SPDX-FileCopyrightText: 2018-2025 CERN and the Allpix Squared authors
# SPDX-License-Identifier: MIT

FROM allpix-squared-gui-deps:ubuntu-24.04
LABEL maintainer="Aaron Young <youngar@ornl.gov>"
ARG ALLPIX_BUILD_ENV="Docker"

# Copy currently checked out git revision:
COPY . /tmp/allpix-squared

ENV ROOT_INCLUDE_PATH=/usr/local/include/objects
WORKDIR "/data"

# Compile Allpix Squared, install to /usr/local
RUN mkdir -p /tmp/allpix-squared/build && \
    cd /tmp/allpix-squared/build && \
    cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ \
          -DBUILD_DatabaseWriter=ON \
          -DBUILD_LCIOWriter=ON \
          -DBUILD_VisualizationGeant4=ON \
          -DBUILD_DepositionGenerator=ON \
          .. && \
    make -j`grep -c processor /proc/cpuinfo` && \
    make install && \
    rm -rf /tmp/allpix-squared

# Set FISH environment varible for Aaron's tag
ENV SLURM_INTERACTIVE_STATUS=allpix

# Install locate and index files
RUN apt-get install -y \
   plocate && \
   updatedb

# Default command for starting the container, executed after the ENTRYPOINT
CMD ["bash"]
