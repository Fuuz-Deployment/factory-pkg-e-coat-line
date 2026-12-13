# Factory Sim E-coat Line Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **E-coat paint line (OPC UA)**
simulator (`ecoat-line`), which is [Part 1, Factory Sim E-coat Line](https://marketplace.fuuz.com/apps/factory-sim-e-coat-line) and runs in Docker on your own computer.

A nine-tank pretreatment and e-coat dip line with hoists and a cure oven. Process and batch data from a paint shop.

The package adds 1 device, 24 device subscriptions, 3 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim E-coat Line](https://marketplace.fuuz.com/apps/factory-sim-e-coat-line): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim E-coat Line@1.0.0.fuuz](Plant%20Sim%20E-coat%20Line@1.0.0.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **E-coat Line Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsEcoatLine
- Screens: Plant Sim E-coat Line Dashboard
- Routes: E-coat Line Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsEcoatLineLive
- Roles: Plant Simulators
- Device subscriptions: 24

Version 1.0.0. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
