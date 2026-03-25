# Contributing to BioSync

Thank you for your interest in contributing to BioSync. This is an open source project built to make fatigue prediction accessible to everyone on earth.

---

## Ways to Contribute

- **Hardware** — improve the sensor suite, design better enclosures, test alternative components
- **Firmware** — optimize ESP32 signal acquisition, improve BLE stack, reduce power consumption
- **AI/ML** — improve model accuracy, add new signal features, reduce inference latency
- **Dashboard** — improve the browser UI, build mobile app, add new visualizations
- **Documentation** — improve setup guides, add translations, write tutorials
- **Testing** — test on different body types, activity levels, environments

---

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/biosync`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Commit: `git commit -m "feat: describe your change"`
6. Push: `git push origin feature/your-feature-name`
7. Open a Pull Request

---

## Commit Message Format

Use conventional commits:

```
feat: add GSR baseline calibration
fix: correct EMG sampling rate on ESP32-S3
docs: update wiring diagram for AD8232
test: add simulation for Warning threshold
```

---

## Branch Naming

```
feature/  — new functionality
fix/      — bug fixes
docs/     — documentation only
test/     — test additions
hw/       — hardware changes
```

---

## Pull Request Rules

- One feature or fix per PR
- Include a description of what changed and why
- Reference any related issues
- Add photos or video if hardware is involved
- All firmware changes must compile cleanly in PlatformIO

---

## Hardware Contributions

If you're contributing hardware changes:
- Export updated Fritzing diagrams to `hardware/schematics/`
- Export updated STL files to `hardware/cad/`
- Update the BOM in `hardware/bom/biosync-bom.csv` with new pricing

---

## Code of Conduct

- Be respectful and constructive
- Assume good intent
- Help beginners — this project is built for makers at all levels
- No gatekeeping on hardware skill level

---

## Questions

Open an issue with the `question` label. Response time target: 48 hours.

---

*Every part replaceable. Every module upgradeable. Fully reproducible.*
