# 2D Adventure Game

A 2D action platformer built with Unity. Explore a tile-based world, fight off waves of enemies with a sword, and clear levels. The project is built around object-oriented programming: player classes and enemies all inherit from a shared base class.

## Gameplay Video

https://github.com/user-attachments/assets/3c23e9c7-006b-4930-bfa4-00b43a2c0dc8

## Game Overview

You play as an adventurer in a hand-built tilemap level. Enemies spawn from openings in the map and chase you. Swing your weapon to defeat them: weak enemies go down in one hit, while hard red enemies take several and change color as they get damaged. Defeat all of them to move on to the next level. If an enemy touches you, the game restarts.

## Features

- **Tilemap levels** – Worlds painted with Unity tilemaps, with separate layers for the ground and for decoration
- **Parallax-ready backgrounds and vegetation** – Backdrop and environment tiles for a more alive world
- **Player classes** – Warrior (strong, slower) and Rogue (fast, weaker), each with its own stats and weapon
- **Smooth movement** – Physics-based running and jumping with a following camera
- **Sword combat** – Animated weapons that damage enemies on contact
- **Two enemy types** – Weak white enemies and tougher red enemies with more health
- **Visual damage feedback** – Enemies turn yellow when wounded
- **Enemy spawning** – Enemies appear one by one from random spawn points
- **Multiple levels** – Clearing all enemies loads the next level
- **Prefab-based weapons** – Swords and daggers with their own colliders and animations

## Controls

| Input         | Action            |
|---------------|-------------------|
| A / D or Arrow keys | Move left / right |
| Space         | Jump              |
| Left mouse button | Attack        |
