# RigScope
RigScope

A free, open-source PC hardware monitoring app.

RigScope gives you a clean, simple way to see what your computer is doing. Monitor system resources, explore your hardware, and keep an eye on your PC through a modern desktop interface.

Status: Early Alpha — v0.3.0
RigScope is actively being developed. Some hardware metrics and platform support are still limited.

Features

* System Dashboard — View important system information in one place.
* CPU Monitoring — Monitor processor information and available usage metrics.
* Memory Monitoring — View RAM information and usage.
* Storage Monitoring — Inspect storage devices and available information.
* Hardware Inventory — Explore detected PC hardware.
* Refresh Controls — Choose between 500 ms, 1 second, 2 seconds, and 5 seconds.
* Light Theme — Switch to a lighter interface.
* Privacy-Minded — Designed as a local desktop monitoring application.

Built With

* Rust
* Tauri
* Web technologies for the desktop interface

Compatibility

RigScope is in early development.

Platform	Status
Linux	Tested
Windows	Not yet fully tested on physical hardware
macOS	Not yet verified

Hardware monitoring availability depends on the operating system, hardware, and supported sensor interfaces.

Current Limitations

Some features are not fully supported yet:

* NVIDIA GPU telemetry needs further Windows testing.
* AMD and Intel GPU monitoring is limited.
* CPU temperature readings are not currently available.
* Motherboard sensor readings are not currently available.
* SMART storage health information is not currently available.
* Windows support requires additional real-hardware testing.

These limitations will be updated as development progresses.

Source Code Development

RigScope is open source, and developers are welcome to explore the code, report issues, and contribute improvements.

Requirements

* Git
* Rust and Cargo
* Node.js and the package manager used by the frontend, if applicable
* Tauri system dependencies for your operating system

Get the Source

git clone https://github.com/RacingJJ/RigScope.git
cd RigScope

Development

Use the development scripts and configuration included in the repository to install dependencies, launch the Tauri development environment, and build the application.

The exact commands depend on the current frontend and project configuration.

Note: These instructions are intended for developers working with the source code, not regular app users.

Reporting Issues

Found a bug or hardware compatibility problem?

Open a GitHub Issue

When reporting an issue, include:

* Operating system and version
* CPU and GPU model
* Relevant error messages
* Steps to reproduce the problem

Contributing

Contributions are welcome!

You can help by:

* Reporting bugs
* Testing hardware compatibility
* Improving monitoring accuracy
* Improving the interface
* Submitting code improvements

Please open an issue before making major changes so proposed work can be discussed.

License

RigScope is released under the MIT License.

See the LICENSE file for details.

⸻

RigScope
Built for PC enthusiasts, hardware explorers, and people who like knowing what’s happening inside their computers.

GitHub Repository
