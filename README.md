
# Mingle

An independently developed asymmetric online multiplayer hide-and-seek game built with Unity, C#, FishNet, and Steamworks.

[View on Steam](https://store.steampowered.com/app/4908090/Mingle/)

## Overview

Mingle is a 2–6 player multiplayer game where one player takes the role of a wolf disguised as a sheep, while the remaining players are hunters.

The wolf must imitate NPC behaviour, blend into the environment, and secretly eliminate sheep while avoiding detection.

## Project Highlights

- Online multiplayer supporting up to 6 players
- Steam lobby and invitation integration
- Server-authoritative multiplayer architecture
- Physics-based character movement
- 10+ unique maps with distinct mechanics and disguises
- Independently designed and developed


## Gameplay

<img src="Screenshot1.jpg" width="100%">

<p align="center">
  <img src="Screenshot2.jpg" width="49%">
  <img src="Screenshot3.jpg" width="49%">
</p>


## Technical Highlights

### Multiplayer Networking

Implemented real-time multiplayer networking using FishNet and FishyFacepunch, synchronizing player movement, gameplay interactions, and shared game state across connected clients.

### Server-Authoritative Physics

Implemented server-authoritative Rigidbody movement, where clients transmit player inputs and the server simulates movement and synchronizes results across connected players.

### Steam Integration

Integrated Facepunch.Steamworks to handle lobby creation, joining, leaving, friend invitations, and multiplayer connection initialization.

### NPC Behaviour

Developed NPC behaviour systems that form the foundation of the game's social deception mechanics, allowing players to imitate computer-controlled characters and hide in plain sight.

### Asymmetric Gameplay

Implemented distinct player roles, character disguises, environmental interactions, and competing gameplay objectives within a shared multiplayer environment.

## Technologies

- C#
- Unity
- FishNet
- FishyFacepunch
- Facepunch.Steamworks
- Git

## Development

**Developer:** Leo Langlois

**Role:** Independent Developer

**Status:** Upcoming — 2027

## Source Code

Mingle is a commercial game project. Its source code remains private.

This repository serves as a technical overview of the project and its development.
