# Locker documentation

Locker is a tablet kiosk web app for renting storage lockers and running the locker room: renters find a locker that fits their items, see it on a floor plan, follow a walking route and open it, while staff monitor every locker and edit the layout. It is built for shared tablets in a locker room, with every column holding exactly two lockers, upper and lower. This is a demo: all data is sample data stored in the browser, and the balance and door locks are simulated.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://locker-private.vercel.app) in a browser.
- Watch the [promo video](https://locker-private.vercel.app/showcase/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Locker search by item size and rental length, with rotation allowed unless marked keep upright
- To-scale isometric drawing of the locker with the items and a person for size
- Cheapest mix of hourly, daily, weekly and monthly rates with a full breakdown, deposit and late fee
- Interactive floor plan with upper and lower lockers, status shown by colour and pattern
- Step-by-step route across floors with a no-stairs option and a simple 3D walk-through
- Sign-in by on-device face recognition or ID number and PIN, with PIN required for payment
- Rent, extend, share a temporary guest code, view open history and end a rental
- Live staff map with seven locker statuses, move renter and mark damaged
- Floor plan editor that enforces two tiers per column and detects unreachable lockers
- Reports with CSV export and printable QR labels

## Platforms and technology

| | |
|---|---|
| Version | 0.1.0 |
| Category | Business |
| Platforms | Web |
| Built with | React, TypeScript, Vite, Three.js, PostgreSQL, Vitest, Playwright |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
