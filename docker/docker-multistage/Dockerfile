FROM python:3.8.12-bullseye AS base

RUN apt-get update
RUN apt-get -y install make curl
RUN apt-get update \
    && apt-get -y upgrade \
    && apt-get -f -y install cmake lsb-release gnupg \ 
    && curl -sL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > /etc/apt/trusted.gpg.d/microsoft.asc.gpg && \
    CLI_REPO=$(lsb_release -cs) \
    && echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ ${CLI_REPO} main" \
    > /etc/apt/sources.list.d/azure-cli.list \
    && apt-get update \
    && apt-get install -y azure-cli=2.29.2-1~bullseye\ 
    && rm -rf /var/lib/apt/lists/*

FROM alpine:3.10 

COPY --from=base /usr/bin/az /usr/bin/az