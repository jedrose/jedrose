# Hey, I'm Jed

I'm an electrical engineering student at Michigan ('28). I build hardware and the software that runs it. Right now that's a warehouse robot with a motor drive board I designed, a handheld radar, and a live NBA rating app.

I'm looking for a Summer 2027 internship in hardware or forward deployed engineering.

## Projects

### [Certified](https://playcertified.app) (private repo)

Fans rate NBA starters live during the game, then get scored on how close they landed to the crowd. Live on the App Store. Built with a partner.

- React Native with Expo and TypeScript, one codebase for iOS and web
- Supabase backend: Postgres with row level security on every table, schema changes shipped as versioned migrations
- Local database runs in Docker, and CI applies every migration to a throwaway database so a broken one fails the build
- Google sign-in and email code sign-in
- Web deploys on Vercel with a preview link for every pull request, iOS releases go through TestFlight to the App Store

### MDT Intelligence Hub (private repo)

The member portal for Michigan Defense Technology. I built it solo.

- React and TypeScript, built with Vite
- Meeting check-in by code or QR, hour logging, teams with join requests, a member directory and a board dashboard
- Role-based access for members, team leads, board and invited partners, with every rule in one place
- Data layer written against a single client interface with contract tests, so the sample data can be swapped for a Palantir Foundry Ontology
- Type-check, tests and build run on every pull request

### [warehouse-vision-robot](https://github.com/jedrose/warehouse-vision-robot)

A four-wheel robot that maps a warehouse with LiDAR. The goal is for it to drive the aisles and scan inventory barcodes on its own.

- ROS 2 Jazzy on a Raspberry Pi 5, with SLAM mapping from an RPLIDAR A1
- Custom motor drive board designed in KiCad around a Raspberry Pi Pico 2, with encoders, IMU and a hardware e-stop
- Firmware tested against a simulated robot on a PC, odometry logic covered by pytest
- Status: LiDAR working, drive board ordered, hasn't driven yet

### [pocket-radar](https://github.com/jedrose/pocket-radar)

The Call of Duty heartbeat sensor, for real. It tracks up to 3 people on a sweeping radar display and reads heart rate up close.

- 60 GHz mmWave radar on an ESP32-C6, written in C++
- 128x128 OLED over hardware I2C at 400 kHz, which took the display from 1 fps to 16 fps
- Status: working, handheld case designed in CadQuery and waiting to be printed

### [jed-portfolio](https://github.com/jedrose/jed-portfolio)

My site, built as a 16-bit arcade you walk around in. Live at [jedroseman.com](https://jedroseman.com).

- Canvas-based React with Vite and Tailwind, deployed on Vercel

## Outside of GitHub

- **Founder, [Michigan Defense Technology](https://github.com/Michigan-Defense-Tech).** A 35+ member student org running industry-sponsored projects on drone swarms, underwater vehicles and wind tunnel data.
- **Product manager intern, First Financial Bank USA (Summer 2026).** Led a team of six interns launching a new product.
- **VP of Consulting, Ascend Consulting Group.** Scoping and delivering projects for YC startups.

## Tools

- **Languages:** C++, Python, TypeScript, JavaScript, SQL
- **Software:** React, React Native, Supabase, Postgres, Docker, Vercel, GitHub Actions
- **Hardware:** ROS 2, Arduino, ESP32, KiCad, PCB prototyping
- **Design:** Onshape, MATLAB

## Find me

[jedroseman.com](https://jedroseman.com) · [LinkedIn](https://www.linkedin.com/in/jedroseman) · jedrose@umich.edu
