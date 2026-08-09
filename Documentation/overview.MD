# NeoSparc — Project Overview

NeoSparc is an open-source CPU project inspired by the OpenSparc T1, a 64-bit SPARC v9 processor originally developed by Sun Microsystems. Rather than forking the original codebase, NeoSparc is a clean-room re-engineering effort — rebuilding the architecture from the ground up using modern tooling and practices, while staying true to the original design philosophy.

---

## Background

The OpenSparc T1 was a technically remarkable processor. It introduced aggressive hardware multithreading and was one of the first major open-source CPU designs. Oracle, after acquiring Sun Microsystems, quietly discontinued the project — leaving a capable and well-designed architecture without a future.

NeoSparc exists to change that. We believe the SPARC v9 architecture has lasting technical merit, and that the spirit of the OpenSparc project deserves to be carried forward by the open-source community.

---

## Goals

- **Clean-room reimplementation** — NeoSparc is not a copy or fork of OpenSparc. It is independently developed, using the SPARC v9 specification and the OpenSparc T1 as architectural inspiration only.
- **Modern practices** — The project aims to use contemporary HDL workflows, simulation tooling, and verification methods.
- **Open and collaborative** — Every design decision will be documented and open to community input.
- **FPGA-first** — The initial target is FPGA prototyping, making the design accessible without requiring custom silicon.

---

## Current Status

> ⚠️ NeoSparc is in its earliest concept stage possible.

The project is currently focused on research, architectural experimentation, and laying the groundwork for structured development. No RTL code has been committed yet. A formal roadmap is in progress.

| Area               | Status          |
|--------------------|-----------------|
| Architecture       | 🔬 Researching  |
| RTL / HDL          | 🚧 Not started  |
| Simulation         | 🚧 Not started  |
| FPGA Targeting     | 🚧 Not started  |
| Documentation      | 📝 In progress  |

---

## Relationship to OpenSparc

NeoSparc draws inspiration from the OpenSparc T1 but is **not** a derivative work. We study its architecture as a reference, in the same way any engineer might study prior art. The NeoSparc HDL, documentation, and tooling are written independently from scratch.

NeoSparc is *not* affiliated with Oracle, Sun Microsystems, or SPARC International.

---

## Next Steps

- Finalize core architectural decisions (pipeline stages, thread model, cache hierarchy)
- Establish HDL conventions and project structure
- Begin RTL implementation of the integer pipeline

For more detail, see the [Architecture Overview](./architecture/overview.md) or jump into the [Documentation Index](./index.md).