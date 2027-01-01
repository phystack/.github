# PhyStack

**The nervous system for physical AI.**

PhyStack connects the AI models that think to the hardware that acts. It works alongside the cameras, doors, screens, sensors, robots, and machines you already have on site. Every physical location becomes one live digital record that people, software, and AI share and control. Run spaces on simple rules that react in an instant, or let AI act with a person's approval where it matters. You replace nothing, and humans stay in control.

In production since 2018. 170+ customers across 50+ countries. 1.5B+ data points per month.

- [Watch PhyStack run our Dubai office](https://youtu.be/Q6rGcebt5eg) (2mins)
- [Read the developer docs](https://build.phystack.com)

## Why PhyStack

Getting one pilot working has always been possible. Scaling across sites and keeping them running is where most projects stall.

PhyStack takes the hardware and operations burden off your team, the way AWS and Azure did for cloud infrastructure and Stripe did for payments. You stop writing custom device code, deliver multi-site rollouts faster, and keep your team focused on your product.

Start with ready-made apps and device types from the PhyStack marketplace, or build and publish your own. When you need a new device type, integrate it once as a typed descriptor. After that, every app, site, and agent uses it through the same API, SDK, CLI, and MCP tools.

## Where it runs

PhyStack is a horizontal platform for building and running software in the physical world, from single-site apps to global enterprise fleets.

- AI-native physical app development: apps, settings, dashboards, and device drivers all live in versioned code. With starter templates, a local device simulator, and AI-ready docs, software teams and coding agents build for physical spaces like any other codebase.
- Brownfield modernization at enterprise scale: connect the cameras, doors, screens, sensors, and machines already on site without replacing them. Inherit configuration across regions and locations, override only what differs, and keep existing safety systems in charge.
- Deploying physical AI: run fast local rules and edge AI models where latency and offline reliability matter, call cloud models across the fleet, and automate the handoffs around robots, vehicles, and people.
- Repeatable multi-site delivery for integrators and hardware makers: stop rebuilding fleet ops, remote access, and OTA updates for every customer. Package an app or device type once, roll it out across every site, or publish it to the PhyStack marketplace.

Use cases span warehouses, factory floors, offices, public venues,retail stores, autonomous depots, and cold storage.

## How it works

### Runtime: [PhyOS](https://phystack.com/platform/runtime) & PhyNode

PhyOS runs your apps, local rules, and AI models on x86-64 and ARM devices, and on virtual machines (VMware, Hyper-V, KVM/QEMU, OpenShift). That covers edge boxes, kiosks, screens, robots, and drones. Existing hardware and machines on site connect alongside PhyOS as peripherals, with no rewiring.

- Run apps as standard OCI containers in any language, from any public or private registry.
- Run local rules for instant reactions, and local AI models on GPU-equipped devices.
- Push OS and app updates over the air as small delta downloads.
- Keep apps running when the internet drops, and restart them automatically after a power cut.
- Connect outward over a single port, and store device secrets in TPM 2.0 hardware.

PhyNode brings wireless sensors, cameras, and relays onto the same platform with no local gateway.

### Fleet: [PhyHub](https://phystack.com/platform/fleet)

Bring new sites online in minutes, and run one device or ten thousand from one place.

- Map the physical world itself (regions, buildings, zones, and rooms) so every device knows where it lives.
- Set your configuration once at the top: every new site inherits it and overrides only what differs for a zone or device.
- Bring new hardware online in minutes with no IT on site (code or bulk serial provisioning), keeping desired and reported state live in sync.
- Step straight into any device shell, screen, camera, logs, file copy, or port forward from your desk.
- Separate tenants cleanly with RBAC, SSO/SAML, and regional data residency (EU, US, AU, IN, or UAE).

### Data: [Signals](https://phystack.com/platform/data)

Turn mixed hardware across all your sites into one clean stream of data you can query.

- Collect sensor readings, camera events, device heartbeats, and app logs in one shared format.
- Query your full signal history with ClickHouse-backed analytics, live dashboards, exports, and threshold alerts.
- Keep raw video on site so only structured events leave the building.
- Use real-world telemetry from your fleet to train, test, and redeploy your models.

### Control: [Descriptors, API & MCP](https://phystack.com/platform/control)

Give people, software, and AI agents one safe way to act on physical devices.

- Write one typed descriptor for a device type. It defines the device's actions, events, and properties, whatever protocol the hardware speaks.
- Install ready-made descriptors from the marketplace, or publish your own. PhyStack, developers, and device makers can all add to the catalog.
- Set the state you want (`peripheral.updateDesired()`) or send a direct command through `@phystack/hub-client`, the REST API, or the CLI.
- Run MCP on two planes: locally on the device for real-time offline action, and in the cloud across the whole fleet.
- Bring any model you want, in the cloud or small and offline at the edge. Emergency stops, rate limits, and human approval gates are built in, and existing safety systems stay untouched.

## Built for software teams and coding agents

Everything on PhyStack lives in versioned code (`src/app.ts`, `src/schema.ts`, `src/analytics-schema.ts`, `settings.json`), not behind vendor portals. Your web and AI engineers can build device drivers and site apps like any other software, leaving embedded specialists free for the hard low-level work.

You can test apps locally in the standalone device simulator (`phy-simulator`) before you touch live hardware, and point coding agents at our agent-ready docs ([build.phystack.com/llms-full.txt](https://build.phystack.com/llms-full.txt)) and live OpenAPI spec ([api.phystack.com/openapi.json](https://api.phystack.com/openapi.json)).

PhyStack supports four app types:

- Edge apps: OCI containers in any language (starter templates for TypeScript, Python, and CUDA Python).
- Screen apps: web UIs on displays and kiosks (React starter template).
- Cloud apps: fleet-wide backend services on your own infrastructure (starter templates for TypeScript and Rust).
- Web apps: browser companions and QR-code handoffs.

## Quickstart

Install the [PhyStack CLI](https://www.npmjs.com/package/@phystack/cli) and [device simulator](https://www.npmjs.com/package/@phystack/device-simulator):

```bash
npm i -g @phystack/cli @phystack/device-simulator
```

Log in, scaffold an edge app, and run it locally on the simulator:

```bash
phy login
phy app init my-edge-app --type edge
cd my-edge-app
bun install

# Terminal 1: start the local device simulator
phy-simulator start

# Terminal 2: run your app against the simulated device
bun run dev
```

Register the app, sign in to your container registry (Docker Hub or any OCI registry), and publish a versioned build:

```bash
phy app create my-edge-app --type edge
phy registry login docker.io
bun run pub
```

Once a PhyOS device or VM is connected, check its containers and stream logs from your terminal:

```bash
phy device container list <device-name>
phy device logs <device-name> -f
```

Full walkthroughs:
[Edge App](https://build.phystack.com/tutorials/build-your-first-edge-app) |
[Screen App](https://build.phystack.com/tutorials/build-your-first-screen-app) |
[Cloud App](https://build.phystack.com/tutorials/build-your-first-cloud-app) |
[Web App](https://build.phystack.com/tutorials/build-your-first-web-app)

## Get started

1. [Set up your tenant](https://build.phystack.com/getting-started/tenant-setup): create your workspace and admin account.
2. [Prepare your dev environment](https://build.phystack.com/getting-started/dev-environment-setup): install the CLI, simulator, and Docker tooling.
3. [Provision your first device](https://build.phystack.com/getting-started/device-setup): install PhyOS on hardware or a VM and pair it to your tenant.

## Trust, security, and compliance

- Existing safety PLCs, robot controllers, site software, and your own UI stay in charge; PhyStack coordinates around them.
- Raw video stays on site, so only structured events leave the building.
- ISO 27001 certified for security and privacy management.
- Store your data in the region you choose: EU, US, AU, IN, or UAE.
- Encrypt traffic end to end (TLS in transit, AES-256 at rest) and store on-device secrets in TPM 2.0 hardware.
- Keep devices outbound-only over a single port.
- Control access with RBAC, SSO/SAML, and an audit log for every action.
- Guard AI actions with emergency stops, rate limits, and human approval gates.

## Built on PhyStack

[PhyGrid](https://phygrid.com) runs production retail software on this stack, including queue management, self-checkout, product catalog, and customer engagement for retailers and travel retail.

## Resources

### Documentation & API
- [Website](https://phystack.com) ([llms.txt](https://phystack.com/llms.txt))
- [Developer docs](https://build.phystack.com) ([llms.txt](https://build.phystack.com/llms.txt) | [llms-full.txt](https://build.phystack.com/llms-full.txt))
- [Console user guide](https://learn.phystack.com) ([llms.txt](https://learn.phystack.com/llms.txt))
- [API reference](https://api.phystack.com/docs) ([OpenAPI spec](https://api.phystack.com/openapi.json))
- [Developer hub](https://phystack.com/developers)

### Packages
- [`@phystack/cli`](https://www.npmjs.com/package/@phystack/cli)
- [`@phystack/hub-client`](https://www.npmjs.com/package/@phystack/hub-client)
- [`@phystack/device-simulator`](https://www.npmjs.com/package/@phystack/device-simulator)

### Community & contact
- [X](https://x.com/phystack) | [LinkedIn](https://www.linkedin.com/company/phystack) | [YouTube](https://www.youtube.com/@phystack) | [Instagram](https://www.instagram.com/phystack)
- General inquiries: [hello@phystack.com](mailto:hello@phystack.com)
- Security vulnerabilities: see our [Security Policy](https://github.com/phystack/.github/blob/main/SECURITY.md) or email [security@phystack.com](mailto:security@phystack.com)
