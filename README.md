## General

This repo contains code that builds the v8 engine for Android from source by either using GitHub actions or locally

## Goals

  * Build any v8 version from code
  * Use as few v8 code modifications as possible
  * Make the build reproducible by running the process in VMs (e.g. docker)
  * Support armeabi-v7a and arm64-v8a platforms
  * Support easy switching between CI and local running
  * Support only the v8 configurations needed for my personal projects

## Non-goals

  * Support any platforms other than armeabi-v7a and arm64-v8a
  * Support multiple configurations which can be helpful to others but not me
  * Host built libraries publicly in releases/tags/any other place on GitHub or outside

## Building the monolithic static library of v8

On CI:
1. Fork this repository
1. Run the "Build v8" workflow with required variables
1. Find the results in the artifacts of the completed jobs

Locally:
1. Run the docker with the image mentioned in the GitHub workflow file - `debian:bookworm-slim` at the moment of writing
1. Execute `commands.sh` script with required arguments - arguments will be listed to the terminal if you forget to pass them
1. Find the results in the `/home/v8-building/artifacts` directory