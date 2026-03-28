# NeoSparc

NeoSparc is an open-source CPU project inspired by the OpenSparc T1. Rather than forking the original, we are conducting a clean-room re-engineering effort — rebuilding the architecture from the ground up while staying true to its design principles.

## Why OpenSparc?

OpenSparc was a technically remarkable project that Oracle quietly abandoned without reason. We believe it deserves a second life. NeoSparc exists to carry that torch forward and demonstrate the lasting value of the original architecture.

## Architecture Overview

NeoSparc draws its inspiration from the OpenSparc T1, a 64-bit SPARC v9 multi-threaded processor. The goal is to re-engineer its core concepts with modern tooling and practices.

Key architectural targets:

- **ISA:** SPARC v9 (64-bit)
- **Pipeline:** In-order, multi-threaded execution
- **Cores:** Multi-core design (exact count TBD)
- **HDL:** Verilog / SystemVerilog (subject to change)
- **Target:** FPGA prototyping, with potential ASIC tapeout as a long-term goal

> ⚠️ This is an early-stage project. Architectural decisions are still being researched and are subject to change.

## Roadmap

A formal development roadmap is coming. The project is currently in its early ideation and research phase — we're taking the time to experiment and plan properly before committing to a development timeline. Watch this space.

## Contributing

NeoSparc is in its concept stage, but contributions and interest are welcome. Here's how you can get involved right now:

- **Research & Discussion** — Open an issue to discuss architectural ideas, reference materials, or design decisions
- **Documentation** — Help research SPARC v9 specs, OpenSparc internals, or related prior art
- **Feedback** — Review early design proposals and share your thoughts

As the project matures, we'll add formal contribution guidelines, coding standards, and a structured issue tracker. For now, feel free to open an issue or start a discussion on GitHub.

## License & Credits

NeoSparc is released under the **MIT License** — see [`LICENSE`](./LICENSE) for details.

**Credits:**
- Inspired by [OpenSparc T1](https://www.oracle.com/servers/technologies/opensparc-t1-page.html), originally developed by Sun Microsystems
- Built by the NeoSparc contributors

---

> NeoSparc is an independent project and is not affiliated with Oracle, Sun Microsystems, or the SPARC International organization.