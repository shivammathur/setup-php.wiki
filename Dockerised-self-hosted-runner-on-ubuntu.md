## Dockerfile

You can use this dockerfile to setup a self hosted runner for GitHub Actions on ubuntu.

```Dockerfile
FROM shivammathur/node:bionic-slim
# ubuntu:bionic and ubuntu:xenial would also work
# shivammathur/node:bionic-slim is optimised for setup-php

ARG RUNNER_VERSION=ver
ARG RUNNER_URL=https://github.com/foo/bar
ARG RUNNER_TOKEN=tkn

RUN set -ex && apt-get update && apt-get install -y ca-certificates curl sudo --no-install-recommends

RUN adduser --disabled-password --gecos '' runner \
  && usermod -aG sudo runner \
  && mkdir -m 777 -p /home/runner \
  && sed -i 's/%sudo\s.*/%sudo ALL=(ALL:ALL) NOPASSWD : ALL/g' /etc/sudoers

USER runner
WORKDIR /home/runner

RUN sudo curl -o runner.tar.gz -sSL https://github.com/actions/runner/releases/download/v${RUNNER_VERSION}/actions-runner-linux-x64-${RUNNER_VERSION}.tar.gz \
  && sudo tar xf runner.tar.gz \
  && sudo bash ./bin/installdependencies.sh

CMD [ "bash", "-c", "./config.sh --url ${RUNNER_URL} --token ${RUNNER_TOKEN}; ./run.sh; sleep infinity"]
```

## Build and Launch

In the runner installation instructions you can find the `RUNNER_VERSION` from the curl command and `RUNNER_URL` and `RUNNER_TOKEN` from the config command. Replace the values in commands below before executing.

```bash
docker build -t selfhosted:0.0.1 . --build-arg RUNNER_VERSION 1.2.3 --build-arg RUNNER_URL https://github.com/foo/bar --build-arg RUNNER_TOKEN ABCDEFGHIJKLNMOPQRSTUVWXYZABC
docker run -it selfhosted:0.0.1 --env RUNNER_VERSION 1.2.3 --env RUNNER_URL https://github.com/foo/bar --env RUNNER_TOKEN ABCDEFGHIJKLNMOPQRSTUVWXYZABC
```