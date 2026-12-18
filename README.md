# Boid-Simulator

**HTML Boid Simulator w/JS**

A browser-based flocking simulator inspired by Craig Reynolds' boids model. Forty triangle-shaped boids steer continuously using separation, alignment, and cohesion rules while remaining inside the browser window.

## Live demo

Visit the [live simulator](https://cooperprovins.github.io/web-boid-simulator/) to see it in action.

## Behavior

- **Separation:** Avoids nearby boids.
- **Alignment:** Moves in roughly the same direction as neighboring boids.
- **Cohesion:** Turns toward the local flock.
- **Heading variation:** Adds natural-looking randomness to movement.
- **Screen boundaries:** Bounces boids back inside the viewport.
- **Responsive canvas area:** Recalculates the viewport size when the browser is resized.

The simulation runs at 30 updates per second. Speed and flocking factors are defined in `index.js` and can be adjusted directly.

## Run locally

This project has no build step or external dependencies:

1. Clone the repository:
   ```bash
   git clone https://github.com/CooperProvins/web-boid-simulator.git
   ```
2. Open `index.html` in a browser.

Alternatively, use an editor such as VS Code with the Live Server extension.