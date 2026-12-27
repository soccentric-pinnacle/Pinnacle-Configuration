# Pinnacle-Configuration

## Overview

Pinnacle-Configuration is an on-device web configuration service for Pinnacle Yocto and embedded-Linux systems. A C++17 engine library and the `webconfigd` daemon (Drogon) serve a vanilla JavaScript UI for networking, updates and other settings.

## How it fits

![How Pinnacle-Configuration fits in](docs/diagrams/system.drawio.svg)

meta-pinnacle fetches and builds this repository into the device image. No other direct code connection was confirmed.

## Getting started

See [Getting started](docs/getting-started.md).
Project background: [overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
