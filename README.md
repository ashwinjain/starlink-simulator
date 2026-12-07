# Starlink Simulator

A scaled-down, Starlink-inspired satellite constellation, with flight software I am writing from scratch.

**Status: in progress, not finished yet.** The source code is private for now. This repo is the write-up. See it on my site: [ashwinjain.me/projects/starlink-simulator](https://ashwinjain.me/projects/starlink-simulator).

## Why I'm building it

Starlink fascinates me: thousands of small satellites at about **550 km** acting as one network. I wanted to learn how that works by building a small version, so this is a **testbed of three satellites, two ground gateways and simulated laser links** between the satellites, with the **flight software written from scratch**.

Eventually one "hero" satellite will be real hardware (a **Raspberry Pi 3** flight computer plus an **STM32** attitude controller with a reaction wheel) and the other two Raspberry Pi Zero 2 W boards, all running the same software.

## Build status

**Done**
- Concept of operations
- Requirements (mode management, time)
- World simulator: orbits, laser links and gateway passes

**Up next**
- Flight software, written from scratch
- Hero satellite hardware (Raspberry Pi 3 + STM32)

## What I've learned so far

- Writing a **concept of operations**: following one satellite through a full 95-minute orbit, from eclipse to a gateway pass to a collision warning, to work out what the software has to do
- Flying the three satellites with **SGP4 orbits in Skyfield**, working out when the laser links have a **clear line of sight** and when each gateway has a **usable pass** (above 25 degrees elevation)
- Designing for the **worst-case link**: assume there is no contact until the next gateway pass, so events are stored, sent in priority order and kept until acknowledged
- Writing **testable requirements** (mode management, time) where every line says one thing, has a number on it, and has a way to pass or fail
- Keeping **one time scale** (GPS time) everywhere, after a bug where the satellites did not start at exactly 00:00:00

## Stack

Python · Skyfield · SGP4 · NumPy · Raspberry Pi · STM32
