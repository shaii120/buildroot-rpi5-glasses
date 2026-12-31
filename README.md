# Glasses for the Blind – Buildroot Configuration

This repository contains the Buildroot patch required to build the *Glasses for the Blind* embedded project for Raspberry Pi 5.

## Overview

The patch integrates the project application into Buildroot and configures the system to run it automatically.

The patch includes:

- Buildroot package integration for the glasses application.
- Application dependencies and build configuration.
- Bluetooth initialization and BlueALSA startup scripts.
- Monit configuration for application process monitoring and automatic restart.
- Linux kernel patch for Raspberry Pi 5 SD card initialization.
- Root filesystem overlay and post-build configuration.
- A complete Buildroot `.config` file.

## Requirements

- The Buildroot source archive provided as part of the course.
- Raspberry Pi 5.
- Linux build environment.
- Internet connection for downloading package sources, unless they are already available locally.

## Build Instructions

1. Extract the Buildroot source archive provided by the course.

2. Apply the patch from the root of the extracted Buildroot directory:

   ```bash
   git apply /path/to/buildroot-project.patch
   ```

3. Build the system:

   ```bash
   make
   ```

   *Note: The patch includes a complete `.config` file. There is no need to run a defconfig command before building.*

## Build Output

After a successful build, the Raspberry Pi SD card image is generated at:

```text
output/images/sdcard.img
```

This image can be written to an SD card and used to boot the Raspberry Pi 5.

## Compatibility

This patch was created and tested against the Buildroot source archive provided as part of the course.

Compatibility with the official, unmodified Buildroot source distribution has not been verified.