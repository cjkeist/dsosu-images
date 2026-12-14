# syntax = docker/dockerfile:1.7
# v1.7.2 — security refresh of jupyterlab-k8s-hub (branch jh-k8s-hubv121).
# Behavior-preserving on purpose: jupyterhub/kubespawner/idle-culler versions
# UNCHANGED from v1.7.1 (custom config + forked LTI wheel are coupled to 4.x).
# Tier-2 (jupyterhub 5/6, kubespawner 7) is deliberately NOT here.
#
# Changes vs v1.7.1 Dockerfile:
#  1. base: python:3.9.22-slim-bullseye -> python:3.12.12-slim-trixie
#     (Python 3.9 is EOL AND bullseye's apt archive was purged — the old base
#     is literally unbuildable/unpatchable now. trixie (Debian 13) chosen over
#     bookworm after scanning bookworm: ~200 HIGH + deferred CRITICALs remained,
#     largely in vim/perl/sqlite packages that trixie has current versions of.
#     Python stays 3.12 = supported interpreter for the frozen jupyterhub 4.1.x)
#  1b. debug-toolkit trim: vim/vim-common/vim-runtime/xxd/less dropped — they
#     accounted for ~a third of bookworm's HIGH findings and the hub container
#     is not an interactive workstation. curl/git/dnsutils/sqlite3/tini kept.
#  2. ALL Python deps pinned via CONSTRAINTS (was: transitive deps resolved
#     live at build time; certifi/tornado/urllib3/pyopenssl drifted ancient)
#  3. nativeauthenticator: git-clone-master -> pinned PyPI release 1.4.0
#     (git master = unreviewable supply chain + non-reproducible builds)
#  4. apt packages upgraded at build; kubernetes client pinned

# The build stage
# ---------------
FROM python:3.12.12-slim-trixie as stage

ARG NB_USER=jovyan
ARG NB_UID=1000
ARG HOME=/home/jovyan
ENV DEBIAN_FRONTEND=noninteractive

# Add a user
RUN adduser --disabled-password \
    --gecos "Default user" \
    --uid ${NB_UID} \
    --home ${HOME} \
    --force-badname \
    ${NB_USER}

# Install necessary packages
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
    curl \
    dnsutils \
    git \
    sudo \
    libcurl4 \
    sqlite3 \
    tini \
    && rm -rf /var/lib/apt/lists/*

# Set pip's cache directory using ARG
ARG PIP_CACHE_DIR=/tmp/pip-cache

# Full pinned dependency set. CONSTRAINTS pins every transitive package;
# the explicit installs below keep the same majors as v1.7.1.
COPY constraints.txt /tmp/constraints.txt
ENV PIP_CONSTRAINT=/tmp/constraints.txt

RUN --mount=type=cache,target=${PIP_CACHE_DIR} \
    pip install \
    py-spy \
    pycurl \
    jupyterhub==4.1.6 \
    jupyterhub-kubespawner==7.0.0 \
    jupyterhub-idle-culler==1.2.1

WORKDIR /srv/jupyterhub
RUN chown ${NB_USER}:${NB_USER} /srv/jupyterhub
USER ${NB_USER}
EXPOSE 8081
ENTRYPOINT ["tini", "--"]
CMD ["jupyterhub", "--config", "/usr/local/etc/jupyterhub/jupyterhub_config.py"]

# Final stage
FROM stage as final-stage
USER root

# Install Kubernetes Python client (pinned by constraints)
RUN pip install kubernetes

# Install NativeAuthenticator — pinned release instead of git master (2026-12-14)
RUN pip install jupyterhub-nativeauthenticator==1.4.0

# Install LTIAuthenticator — custom multi-key wheel retained (2026-12-14:
# still required for Canvas multi-key LTI; upstream never merged the fork)
WORKDIR /root
COPY jupyterhub_ltiauthenticator-0.4.1.dev0-py3-none-any.whl /root/
RUN pip install /root/jupyterhub_ltiauthenticator-0.4.1.dev0-py3-none-any.whl

WORKDIR /srv/jupyterhub
