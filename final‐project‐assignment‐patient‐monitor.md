# Overview

The project is a simple bedside-style patient monitor that acquires, processes and displays two physiological signals, ECG and PPG waveforms. It also presents two indirect parameters computed from those waveforms: heart rate (from either ECG or PPG) and oxygen saturation (SpO2, from PPG).

Abstracting the analog front-end design is desirable to keep the project complexity manageable, so signal acquisition relies on tested, off-the-shelf modules that can be bought online. The goal is to concentrate the effort on the Linux side of the system: the build system, device tree, hardware access from user space, IPC between applications and service management.

The system is split in two sections:

- **Backend (acquisition)**: a C daemon running on the board. It reads the MAX30100 pulse oximeter (PPG) and the ADS1115 ADC connected to the SparkFun AD8232 module (ECG) through a single I2C bus. Each sensor signals "data ready" on a dedicated GPIO line, which the daemon waits on using `libgpiod` and `poll()`. The daemon filters the signals, detects heart rate and SpO2 and publishes the data through a Unix domain socket.
- **Frontend (presentation)**: a Qt 6 / QML application that connects to the backend socket and draws the waveforms and numeric parameters on a 3.5 inch SPI touchscreen display, rendered directly on the Linux framebuffer (`linuxfb`, no GPU/desktop environment). Touch input is read through the Linux input subsystem.

Both applications are started and supervised by systemd on a Yocto-built image for the Raspberry Pi 4.

**Scope of this project**: the work delivered for this course is the Yocto image and the system integration around the two applications: layer and image configuration, kernel and device tree configuration for the display, touchscreen and sensor bus, recipes, systemd services, and the Unix-socket link between backend and frontend. The backend and frontend applications are maintained in their own repositories and are only fetched, built and started by the Yocto recipes; their development is not part of the project schedule.

```mermaid
flowchart LR
    subgraph Sensors
        ECGAFE["SparkFun AD8232<br/>(ECG analog front-end)"] --> ADS["ADS1115<br/>16-bit ADC<br/>I2C 0x48"]
        MAX["MAX30100<br/>PPG / SpO2<br/>I2C 0x57"]
    end

    subgraph RPI["Raspberry Pi 4 (Yocto, systemd)"]
        I2C["I2C bus"]
        GPIO["GPIO<br/>data-ready edge events"]
        ACQ["MonitorAcquisition<br/>(C daemon)<br/>filters, HR, SpO2"]
        QT["QtPatientMonitor<br/>(Qt6 / QML, linuxfb)"]
        FB["Framebuffer"]
        TS["Touch input"]
        ACQ -- "Unix domain socket" --> QT
    end

    ADS -- I2C --> I2C
    MAX -- I2C --> I2C
    ADS -. "data ready" .-> GPIO
    MAX -. "data ready" .-> GPIO
    I2C --> ACQ
    GPIO --> ACQ
    QT --> FB
    FB -- SPI --> LCD["3.5in SPI LCD<br/>480x320"]
    LCD2["Resistive touch<br/>(SPI)"] --> TS
    TS --> QT
```

Note that acquisition, processing and presentation are fully centralized on the Linux board computer, which raises questions about acquisition determinism and filtering quality. This is intentional: the project goals and motivations are to learn the Linux system and its features, so the Linux experience obtained by handling I2C, GPIOs, device tree, sockets and systemd is considered more valuable here than avoiding the loss of a few samples. Moving the acquisition to a deterministic mechanism such as a microcontroller may be an extension or a next step for this project.

# Target Build System

Yocto, based on the Poky distribution (Scarthgap, 5.0), with a custom layer holding the project recipes and a custom image. A Yocto SDK is generated from the same layers so the applications can be cross-developed from Qt Creator and deployed over SSH.

# Hardware Platform

Linux board computer: Raspberry Pi 4 model B, which is already supported by Yocto through [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi).

I will source all of the hardware myself; no boards are requested from the department.

| Function | Part | Link |
|---|---|---|
| Display + touch | 3.5 inch RPi SPI display with resistive touch, 480x320 | https://www.lcdwiki.com/3.5inch_RPi_Display |
| ECG analog front-end | SparkFun AD8232 heart rate monitor | https://cdn.sparkfun.com/datasheets/Sensors/Biometric/AD8232_Heart_Rate_Monitor_v10.pdf |
| ECG analog front-end IC | AD8232 | https://www.analog.com/media/en/technical-documentation/data-sheets/ad8232.pdf |
| Analog-to-digital converter | ADS1115, 16-bit, I2C | https://www.ti.com/lit/ds/symlink/ads1115.pdf |
| PPG / SpO2 | MAX30100 module | https://www.analog.com/media/en/technical-documentation/data-sheets/max30100.pdf |

Support in the build platform:

- **Display and touch**: the display vendor documents Raspberry Pi support for the panel and the touch controller (link above). That support has to be reproduced in the Yocto build, using the kernel drivers and device tree configuration it requires.
- **I2C**: the display occupies SPI0 and part of the header, so the sensors are placed on a separate I2C bus. The pins for it are chosen after mapping the pins already in use.
- **GPIO**: the data-ready outputs of the MAX30100 and the ADS1115 are read from user space through `libgpiod`.
- **Networking**: static IP over Ethernet and an SSH server for development and deployment.

# Open Source Projects Used

- [poky](https://git.yoctoproject.org/poky), [meta-openembedded](https://github.com/openembedded/meta-openembedded), [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) and [meta-qt6](https://code.qt.io/yocto/meta-qt6.git): Yocto layers, all kept on the same release.
- [Qt 6](https://www.qt.io/) (Qt Quick / QML) for the user interface, and Qt Creator as the IDE for cross-development with the Yocto SDK.
- [libgpiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/) for GPIO edge-event handling.
- Display vendor's Raspberry Pi driver and configuration material (see the display link above) as the reference for enabling the 3.5 inch display.

# Previously Discussed Content

- **Yocto layers and recipes** (assignment 6): the custom layer, recipes that fetch application code from Git, and the kernel/image configuration follow the same approach used in the `meta-aesd` layer.
- **Cross-compilation and Makefiles** (assignment 2): the backend is a C project built with a Makefile and the Yocto cross toolchain.
- **File I/O and process manipulation**: the backend uses file descriptors for device nodes and sockets, and runs as a long-lived background service.
- **Sockets, `poll()` and signals** (`aesdsocket`, assignment 3): the same concepts are used for the backend event loop, the non-blocking socket server and graceful shutdown on `SIGINT`/`SIGTERM`. The transport is a Unix domain socket instead of TCP.
- **Syslog / logging and daemon-style operation**.
- **Device drivers and device nodes** (assignments 5 to 7): the project consumes existing kernel drivers and device nodes (I2C, GPIO, framebuffer, input) rather than writing a new one.

# New Content

Items already discussed in class but not used in previous assignments:

- **systemd** to start, order and supervise the applications, replacing the init scripts used in the previous assignments. The services wait for their hardware and are restarted on failure.
- **Yocto recipes for applications** (not only kernel modules): `systemd` class integration, installing configuration files and service units, and generating an SDK.

Items not yet discussed in class:

- **Kernel and device tree configuration** to enable an SPI display, a touch controller and an additional I2C bus.
- **User-space I2C** access from C and **GPIO edge events with libgpiod** used as data-ready interrupts.
- **Framebuffer graphics and touch input** (`linuxfb` and the Linux input subsystem) with Qt 6 and QML on a headless image.
- **Unix domain sockets** as IPC between a C service and a Qt application, with a versioned binary protocol.
- **Biomedical signal processing** on embedded Linux: digital filtering, QRS detection, heart rate and SpO2 estimation.

# Shared Material

No content from other students or previous semesters is used.

The backend (MonitorAcquisition) and frontend (QtPatientMonitor) applications are developed independently of this course in their own repositories (linked below). The portion specific to this course, implemented completely by me, is the Yocto layer and image, kernel and device tree configuration, systemd services and the integration of both applications on the target.

The SpO2 estimation in the backend is an approximation intended for demonstration only and is not clinically validated.

# Source Code Organization

The Yocto repository (layers as submodules, custom layer, documentation) will be hosted at https://github.com/MatheusOgata/final-project-assignment-patient-monitor.git

Backend (acquisition daemon, C): https://github.com/MatheusOgata/MonitorAcquisition

Frontend (Qt 6 / QML application): https://github.com/MatheusOgata/QtPatientMonitor

The Yocto recipes fetch both application repositories by pinned commit, so no additional repositories are required.

# Schedule Page


GitHub Project (grouped by sprint):  [https://github.com/users/MatheusOgata/projects/3/views/1?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C462725789%5D&groupedBy%5BcolumnId%5D=462725789] (Project-Schedule)
