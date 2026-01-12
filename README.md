# Fireworks Animation

An interactive particle physics animation with dynamic bar charts and customizable settings.

## Features

- **Interactive Particle Bursts** - Click and hold to create colorful firework explosions
- **Dynamic Bar Chart** - Real-time visualization of particle distribution across 10 vertical columns
- **Particle Physics** - Gravity, bouncing, and collision detection
- **Color Palettes** - Multiple color schemes including Rainbow, Warm, Cool, Neon, Fire, Ocean, and Gray
- **Customizable Settings** - Adjust ball size, gravity, speed, and collision modes

## How to Use

### Basic Interaction
- **Quick Click** - Creates 8 particles
- **Long Hold (2+ seconds)** - Creates up to 64 particles that are bigger and bouncier
- **Press M or T** - Toggle the settings menu

### Settings Menu
- **Ball Size** - Control the size of particles (1-8)
- **Gravity** - Adjust gravitational force (0-0.5)
- **Particle Speed** - Set initial burst velocity (2-20)
- **Color Palette** - Choose from 7 different color schemes
- **Collision Mode** - Toggle between all balls colliding or only similar colors

## Physics Details

### Particle Behavior
- Particles radiate outward from click point
- Bounce off screen edges and bar chart surfaces
- Longer holds create larger, bouncier particles
- Particles stay visible for 5 seconds, then fade over 4 seconds
- Fading particles have reduced impact on bar heights

### Collision System
- **All Balls Collide** (default) - Every particle bounces off every other particle
- **Similar Colors Only** - Only particles within 60° on the color wheel collide
- Hitbox is 90% of visible ball size

### Bar Chart
- 10 vertical columns track particle distribution
- Bar heights use logarithmic scaling for dramatic visual differences
- Bars display average color of particles in each column
- Fading particles contribute proportionally less to bar height
- Particles bounce off the tops and sides of bars
- Rising bars push resting particles upward

## Technical Specs

- Pure HTML5 Canvas
- 60 FPS animation loop
- Real-time particle collision detection
- Smooth bar height transitions with weighted averaging
- Multiple color palette support with HSL color space

## Color Palettes

- **Rainbow** - Full spectrum cycling
- **Warm** - Reds, oranges, yellows
- **Cool** - Cyans, blues, purples  
- **Neon** - Super saturated rainbow
- **Fire** - Red to yellow gradient
- **Ocean** - Cyan to blue gradient
- **Gray** - Monochrome particles

## Browser Compatibility

Works in all modern browsers that support HTML5 Canvas:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

## License

Free to use and modify!
