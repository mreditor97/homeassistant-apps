# Home Assistant App: Gatus

Monitor the health of your services, and see it from the Home Assistant sidebar.

[![Release][release-shield]][release]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

## About

This app runs [Gatus][gatus], a health dashboard that checks your services on a schedule (over HTTP, TCP, DNS, SSH
and more), keeps their history, and can alert you when one goes down. Its dashboard opens from the Home Assistant
sidebar, and you can also open the status page on its own port.


[release-shield]: https://img.shields.io/badge/version-v1.0.0-blue.svg
[release]: https://github.com/mreditor97/app-gatus/tree/1.0.0
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[gatus]: https://github.com/TwiN/gatus