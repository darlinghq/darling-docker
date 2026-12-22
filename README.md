# Darling in Docker

This repository holds an old Docker image for Darling. Its last update was in 2022, and it no longer works with current versions of Darling:

- It's based on Ubuntu 21.04, which is no longer supported.
- Its instructions relied on the `darling-mach` kernel module, which Darling removed in 2023.

The current Dockerfile is [ci/Darling.Dockerfile](https://github.com/darlinghq/darling/blob/master/ci/Darling.Dockerfile) in the main repository. There's no up-to-date image to download, so you have to build it yourself, which compiles all of Darling. Get the source as described in [Fetch the Sources](https://docs.darlinghq.org/build-instructions.html#fetch-the-sources).

[ci/DOCKERHUB.md](https://github.com/darlinghq/darling/blob/master/ci/DOCKERHUB.md) describes how to build the image, its known problems, the capabilities the container needs, and how to run it without any.

The images on [Docker Hub](https://hub.docker.com/r/darlinghq/darling) are from April 2020 and need the old kernel module too.

The files here are kept for reference. The previous instructions are in the [history of this file](https://github.com/darlinghq/darling-docker/commits/master/README.md).
