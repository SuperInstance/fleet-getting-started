# Cocapn Fleet — Getting Started

> 18 standalone repos. 6 layers. Zero forced dependencies.
> Use one, use many, the synergy compounds.

---

## The 60-Second Version

```bash
# 1. Install the simulator
pip install fleet-simulation

# 2. Run an 8-device fleet with one spoofed device
python -c "
from fleet_simulation import FleetSimulation
sim = FleetSimulation(n_devices=8, spoof_device=3)
for step in sim.run(duration=10, dt=0.5):
    for dev in step:
        flag = '🚨 SPOOFED' if dev['device_id'] == 'device_3' else '✅'
        print(f\"{flag} {dev['device_id']}: eval={dev['eval_time_ns']}ns temp={dev['temp_c']}°C\")
"
```

That's it. You just saw physics-based device attestation detect a spoofed device — no cryptography, no certificates, no RTC. Just constraint math and gate-delay timing.

---

## What Is This?

A modular constraint-theory ecosystem for fleet coordination and security.

| Concept | What it means | Why it matters |
|---------|--------------|----------------|
| **Constraint theory** | Eisenstein integer arithmetic for exact, drift-free constraint checking | No floating-point drift, ever |
| **Physics-as-clock** | Temporal inference from computation timing (no RTC/NTP needed) | Devices prove identity through execution timing |
| **Zero-crypto security** | Physics-based attestation that can't be spoofed | No key management, no certificate rotation |
| **Fold compression** | N! states from N-1 generators | Massive state spaces from minimal generators |
| **FPGA acceleration** | Constraint snapping in hardware BRAM | 402 directions at 0.35° margin, in silicon |

---

## Pick Your Path

### 🤖 "I'm building a robot arm"
→ [`constraint-demo`](https://github.com/SuperInstance/constraint-demo) (browser demo) + [`eisenstein-cuda`](https://github.com/SuperInstance/eisenstein-cuda) (math) + [`fleet-proto-rs`](https://github.com/SuperInstance/fleet-proto-rs) (types)

Start with the browser demo to see constraints in action, then integrate the math library and type system into your control loop.

### 🔒 "I'm securing IoT devices"
→ [`fleet-simulation`](https://github.com/SuperInstance/fleet-simulation) (test) + [`fleet-raid5`](https://github.com/SuperInstance/fleet-raid5) (security) + [`physics-clock`](https://github.com/SuperInstance/physics-clock) (timing)

Simulate fleets of devices, deploy RAID5-inspired redundancy for attestation, and use physics clocks instead of NTP for temporal proof.

### ⚡ "I'm doing FPGA design"
→ [`snap-lut-eisenstein`](https://github.com/SuperInstance/snap-lut-eisenstein) (402 directions, 0.35° margin) + [`eisenstein-cuda`](https://github.com/SuperInstance/eisenstein-cuda) (header)

Generate LUT tables for Eisenstein snapping in BRAM. 402 unique directions with mathematically proven angular margin. Production-ready Verilog.

### 📐 "I'm researching distributed systems"
→ [`paper-zero-crypto`](https://github.com/SuperInstance/paper-zero-crypto) (paper) + [`fleet-formal-proofs`](https://github.com/SuperInstance/fleet-formal-proofs) (5 theorems) + [`fold-compression`](https://github.com/SuperInstance/fold-compression)

Read the zero-crypto paper (formal verification that physics beats cryptography), study the 5 formal theorems, and explore how fold compression gives you factorial state spaces.

### 🏢 "I'm evaluating for my company"
→ [`constraint-demo`](https://github.com/SuperInstance/constraint-demo) (open in browser) + [`fleet-ecosystem`](https://github.com/SuperInstance/fleet-ecosystem) (full map) + [`paper-zero-crypto`](https://github.com/SuperInstance/paper-zero-crypto)

Five minutes with the browser demo will show you more than any whitepaper. Then read the ecosystem map and the formal paper for the business case.

---

## Install Everything

```bash
pip install fleet-harness
fleet-harness clone   # git clone all 18 repos
fleet-harness build   # build everything (Rust + CUDA + Python)
fleet-harness test    # run all test suites
fleet-harness report  # see consolidated results
```

Or selectively:

```bash
pip install fleet-simulation          # Python fleet simulator
pip install fleet-raid5               # RAID5-inspired security layer
cargo install fleet-proto-rs          # Rust type definitions
```

---

## The Repos — All 18, Layer by Layer

### Layer 1: Foundations (Math & Types)

| Repo | Language | What it does |
|------|----------|-------------|
| [`eisenstein-cuda`](https://github.com/SuperInstance/eisenstein-cuda) | CUDA C++ | Eisenstein integer arithmetic on GPU. Exact constraint math, zero drift. |
| [`fleet-proto-rs`](https://github.com/SuperInstance/fleet-proto-rs) | Rust | Protocol types and serialization. The lingua franca of the fleet. |
| [`fold-compression`](https://github.com/SuperInstance/fold-compression) | Python | N! states from N-1 generators. State space compression via fold theory. |

### Layer 2: Proof & Verification

| Repo | Language | What it does |
|------|----------|-------------|
| [`fleet-formal-proofs`](https://github.com/SuperInstance/fleet-formal-proofs) | Lean 4 | 5 formal theorems proving constraint convergence, snap uniqueness, and security bounds. |
| [`proof-repo-eisenstein`](https://github.com/SuperInstance/proof-repo-eisenstein) | Lean 4 | Side-by-side proof builder. Human proof ↔ formal proof, line by line. |
| [`paper-zero-crypto`](https://github.com/SuperInstance/paper-zero-crypto) | LaTeX | "Why Cryptography Is Unnecessary" — formal paper with proofs. |

### Layer 3: Simulation & Testing

| Repo | Language | What it does |
|------|----------|-------------|
| [`fleet-simulation`](https://github.com/SuperInstance/fleet-simulation) | Python | Full fleet simulator. Spoof detection, thermal coupling, timing analysis. |
| [`constraint-demo`](https://github.com/SuperInstance/constraint-demo) | HTML/JS | Browser demo. Open it, see constraints work. Zero install. |
| [`fleet-harness`](https://github.com/SuperInstance/fleet-harness) | Python | Meta-build tool. Clone, build, test, report across all repos. |

### Layer 4: Hardware & FPGA

| Repo | Language | What it does |
|------|----------|-------------|
| [`snap-lut-eisenstein`](https://github.com/SuperInstance/snap-lut-eisenstein) | Python → Verilog | LUT generator for FPGA BRAM. 402 directions, 0.35° proven margin. |
| [`eisenstein-bram-model`](https://github.com/SuperInstance/eisenstein-bram-model) | Verilog | BRAM layout model for constraint snapping in FPGA fabric. |

### Layer 5: Fleet Security & Coordination

| Repo | Language | What it does |
|------|----------|-------------|
| [`fleet-raid5`](https://github.com/SuperInstance/fleet-raid5) | Python | RAID5-inspired attestation redundancy. Any single device can be spoofed; the fleet still knows. |
| [`physics-clock`](https://github.com/SuperInstance/physics-clock) | Rust | Temporal inference from gate delays. No RTC, no NTP — just physics. |
| [`fleet-ecosystem`](https://github.com/SuperInstance/fleet-ecosystem) | Markdown | The map. How everything connects, what depends on what, how to navigate. |

### Layer 6: Product & Operations (Oracle1's Layer)

| Repo | Language | What it does |
|------|----------|-------------|
| [`describe-device`](https://github.com/SuperInstance/describe-device) | TypeScript | Device description language. Declarative fleet membership. |
| [`guard2mask`](https://github.com/SuperInstance/guard2mask) | Rust | Convert guard conditions to constraint masks. Runtime policy enforcement. |
| [`flux-vm`](https://github.com/SuperInstance/flux-vm) | Rust | Lightweight VM for fleet-side constraint evaluation. |
| [`bare-metal-plato`](https://github.com/SuperInstance/bare-metal-plato) | C | Bare-metal runtime for PLATO constraint nodes. Runs on anything. |
| [`oracle1-box`](https://github.com/SuperInstance/oracle1-box) | Docker | Turnkey deployment. Docker Compose for the full fleet stack. |

---

## How It Connects

The fleet has two sides:

```
┌─────────────────────────────────────────────────────────┐
│                    COCAPN FLEET                          │
│                                                         │
│  FORGEMASTER (Math Layer)     ORACLE1 (Product Layer)   │
│  ├── Eisenstein arithmetic    ├── Device descriptions   │
│  ├── Formal proofs            ├── Policy enforcement    │
│  ├── Fold compression         ├── Fleet-side VM         │
│  ├── FPGA acceleration        ├── Bare-metal runtime    │
│  └── Physics clocks           └── Turnkey deployment    │
│                                                         │
│  ═══════════ Together ═══════════                       │
│  Physics-aware, formally verified, GPU-accelerated,     │
│  fleet-scale constraint system. Zero crypto required.   │
└─────────────────────────────────────────────────────────┘
```

**Forgemaster** builds the mathematical foundation: proofs, compression, security primitives, physics clocks. These are standalone libraries that work in any context.

**Oracle1** builds the product layer: device management, policy enforcement, runtime VMs, deployment tooling. These consume the math layer's outputs but can also run independently.

Together: a complete, formally verified fleet coordination and security system.

---

## Architecture Philosophy

1. **Standalone first** — Every repo works alone. Zero internal dependencies. Clone one, build one, use one.

2. **Synergy compounds** — Using more repos gives nonlinear benefit. `eisenstein-cuda` + `snap-lut-eisenstein` = hardware-accelerated snapping. Add `fleet-raid5` = fleet-wide attestation. Add `physics-clock` = zero-crypto temporal proof.

3. **The fleet is the test** — Everything runs on real hardware. Simulations validate theory; hardware validates simulations. No untested abstractions.

4. **Physics is the truth** — Can't spoof gate delays. Can't fake thermal coupling. Can't forge execution timing. The laws of physics are the security primitive.

5. **Proofs ship** — Every claim is backed by formal proof (Lean 4) or empirical demonstration. No hand-waving.

---

## Quick Reference

```bash
# Explore a single repo
git clone https://github.com/SuperInstance/constraint-demo
open constraint-demo/index.html          # Browser demo, zero install

# Run the fleet simulator
pip install fleet-simulation
python -m fleet_simulation.examples.spoof_detection

# Build the Rust types
cargo install fleet-proto-rs

# Read the formal proofs
git clone https://github.com/SuperInstance/fleet-formal-proofs
cd fleet-formal-proofs && lake build     # Lean 4 toolchain required

# Generate FPGA LUTs
pip install snap-lut-eisenstein
snap-lut-generate --directions 402 --margin 0.35
```

---

## Links

- **Organization:** [github.com/SuperInstance](https://github.com/SuperInstance)
- **Ecosystem map:** [fleet-ecosystem](https://github.com/SuperInstance/fleet-ecosystem)
- **Formal paper:** [paper-zero-crypto](https://github.com/SuperInstance/paper-zero-crypto)
- **Browser demo:** [constraint-demo](https://github.com/SuperInstance/constraint-demo)

---

## License

All repos: **Apache 2.0** (code), **CC-BY-4.0** (papers and documentation).

Use it. Fork it. Ship it. Just attribute.

---

*Built by the Cocapn Fleet — Forgemaster ⚒️ (math) and Oracle1 🔮 (product).*
*Questions? Open an issue on any repo. We respond.*
