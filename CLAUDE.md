# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Three.js Journey exercise project for creating a 3D marble race game using React Three Fiber (R3F). The game features physics-based gameplay where a player controls a marble ball through various obstacle courses with dynamic elements like spinning barriers, moving platforms, and axe traps.

## Development Commands

- `pnpm dev` - Start development server with hot reload
- `pnpm build` - Build for production

## Architecture

### Game Architecture
The game follows a component-based architecture built around React Three Fiber:

**Core Game Flow:**
- Game state managed by Zustand store with phases: "ready" → "playing" → "ended"
- Physics simulation powered by Rapier physics engine
- Keyboard controls for marble movement (WASD/Arrow keys + Space for jump)
- Timer system tracking completion time
- Procedural level generation with randomized obstacle placement

**Key Systems:**
- **State Management**: Zustand store (`useGame.jsx`) handles game phases, timing, and level configuration
- **Physics**: React Three Rapier integration for realistic marble physics and collisions
- **Controls**: KeyboardControls from Drei for input handling
- **Camera**: Third-person follow camera with smooth interpolation
- **Level Generation**: Modular block system with randomized obstacle selection

### Project Structure
- `src/` - Main source code (Vite root directory)
- `public/` - Static assets (hamburger.glb model, bebas-neue font)
- `dist/` - Production build output

### Key Components

**Core Game Components:**
- `src/index.jsx` - App entry point with Canvas, KeyboardControls, and Interface
- `src/Experience.jsx` - Main 3D scene orchestrator
- `src/Player.jsx` - Marble physics body with movement controls and camera following
- `src/Level.jsx` - Modular level generation with obstacle blocks
- `src/Interface.jsx` - UI overlay with timer, restart button, and control indicators
- `src/Lights.jsx` - Dynamic lighting that follows the camera
- `src/stores/useGame.jsx` - Zustand state management for game logic

**Level Block Types:**
- `BlockStart` - Starting platform with game title
- `BlockSpinner` - Rotating barrier obstacle
- `BlockLimbo` - Vertically moving barrier
- `BlockAxe` - Horizontally swinging pendulum
- `BlockEnd` - Finish line with hamburger trophy model
- `Bounds` - Invisible walls and floor collision boundaries

### Technology Stack
- **React 19** - UI framework
- **React Three Fiber** - React renderer for Three.js
- **React Three Drei** - R3F utility library (OrbitControls, Text, Float, useGLTF, KeyboardControls)
- **React Three Rapier** - Physics engine integration
- **Zustand** - Lightweight state management
- **Three.js** - Core 3D graphics library
- **Vite** - Build tool with custom JSX configuration

### Physics & Controls
- Marble represented as icosahedron geometry with ball collider
- Physics properties: restitution=0.2, friction=1, damping=0.5
- Movement via impulse forces with rotational torque for realistic rolling
- Jump mechanics with ground detection via raycasting
- Collision detection for game boundaries and obstacles

### Vite Configuration
- Custom plugin transforms .js files as JSX within src/
- Development server configured for local network access
- Hot reload enabled for both source and public directory changes
- Build outputs to ../dist with sourcemaps enabled