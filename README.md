# Wall Scene Maker v2

Wall Scene Maker v2 is an interactive web application designed for creating/importing and editing wall scene arrangements for SeedQueue using a powerful 2D canvas.
It has a canvas that can have groups like "main", "preparing" and "locked" which can be dragged and resized. Each group can be of type "grid" or "positions" and can have multiple different configurations.

## Amp orbs

`.agents/setup` prepares Node.js and the npm dependencies for Amp's reusable orb
snapshot. It reuses a Vite-compatible Node.js installation, or installs Node.js
24.24.0 LTS when needed. Dependency installation includes development tools and
reuses restored `node_modules` and npm's cache without changing the lockfile.

`.agents/resume` intentionally does no work: this app needs no secrets, databases,
or background services, and waking an orb should not reinstall dependencies.
After activation, use `npm run dev -- --host 0.0.0.0` to start Vite,
`npm run build` to build, and `npm run lint` to lint.

# License

Distributed under the GNU GPLv2 License. See `LICENSE` for more information.
