# Unitree Robot SDK Version 2
Unitree Robot SDK Version 2 is a comprehensive software development kit designed to provide a seamless and efficient way to interact with Unitree robots. This SDK is built on top of a robust architecture, allowing developers to create custom applications and integrate them with Unitree robots.

## Project Description
The Unitree Robot SDK Version 2 is designed to provide a unified interface for developers to access and control various aspects of Unitree robots. This includes motion control, sensor data acquisition, and communication protocols. The SDK is built using a modular approach, allowing developers to easily integrate and customize the components to suit their specific needs.

## Tech Stack
The Unitree Robot SDK Version 2 is built using the following technologies:
* **Programming Languages:** C++, Python
* **Frameworks:** CMake, Eigen, Boost
* **Libraries:** YAML-CPP, Spdlog, Fmt
* **Operating Systems:** Ubuntu 20.04 LTS (supported on both aarch64 and x86_64 architectures)
* **Compilers:** GCC 9.4.0

## Installation and Startup
To get started with the Unitree Robot SDK Version 2, follow these steps:
### Prerequisites
* Install the required dependencies: `apt-get update` and `apt-get install -y cmake g++ build-essential libyaml-cpp-dev libeigen3-dev libboost-all-dev libspdlog-dev libfmt-dev`
* Ensure you have the necessary permissions to install and run the SDK

### Building the SDK
```bash
mkdir build
cd build
cmake ..
make
```

### Installing the SDK
To install the SDK system-wide:
```bash
sudo make install
```
Alternatively, you can install the SDK to a custom directory:
```bash
cmake .. -DCMAKE_INSTALL_PREFIX=/opt/unitree_robotics
sudo make install
```
Note that if you install the library to a custom directory, you need to add the path to `${CMAKE_PREFIX_PATH}` so that CMake can find it with `find_package()`.

## Basic Usage
The Unitree Robot SDK Version 2 provides a range of APIs and examples to get you started. For instance, you can use the `example/cmake_sample` to learn how to import the SDK into your CMake project.

### Example: State Machine
The `example/state_machine` directory contains an example of how to use the SDK to control a state machine. The `params.json` file contains configuration parameters for the state machine, such as the time step (`dt`), proportional gain (`kp`), and derivative gain (`kd`).
```json
{
    "dt": 0.01,
    "kp": 40.0,
    "kd": 1.0,
    "init_pos": [
        0.0,
        0.9,
        -1.8,
        0.0,
        0.9,
        -1.8,
        0.0,
        0.9,
        -1.8,
        0.0,
        0.9,
        -1.8
    ]
}
```
### Example: H1 Parallel Mechanism Control
The `example/h1` directory contains an example of how to use the SDK to control the parallel mechanism of the Unitree H1 robot. The `README.md` file provides a detailed explanation of the control interface and how to use it.

## Contributing
The Unitree Robot SDK Version 2 is an open-source project, and we welcome contributions from the community. If you'd like to contribute, please fork the repository and submit a pull request with your changes.

## Licensing
The Unitree Robot SDK Version 2 is licensed under the [MIT License](https://opensource.org/licenses/MIT). By contributing to this project, you agree to release your contributions under the same license.

## Additional Resources
For more information about the Unitree Robot SDK Version 2, please visit the [Unitree Document Center](https://support.unitree.com/home/zh/developer).