# Sentinel documentation

Sentinel is a second factor for Minecraft logins on Velocity and Paper.

## Getting started

- [Installation](Installation) - requirements, first start, bots, first link.

## Configuration

- [config.yml](config.yml) - storage, policies, sessions, limits, access rules.
- [messengers.yml](messengers.yml) - Discord, Telegram and VK bots.
- [roles.yml](roles.yml) - Discord role and nickname sync (Velocity).
- [Messages](Messages) - language files and every message key.

## Administration

- [Commands and permissions](Commands-and-permissions) - in game and in the messengers.
- [Logging and debug mode](Logging-and-debug-mode) - what is logged and how to find a problem.

## Features

- [TOTP codes](TOTP-codes)
- [Second admin approval](Second-admin-approval)
- [Primary auth: AuthMe and LimboAuth](Primary-authentication)
- [Login history](Login-history)
- [GeoIP country risk](GeoIP-country-risk)
- [Discord Linked Roles](Discord-Linked-Roles)
- [Cluster mode](Cluster-mode)
- [Metrics](Metrics)

## Development

- [Design](Design) - architecture, login flow, state machine, storage.
- [Addons](Addons) - writing channels and auth integrations, the test kit.
