# Open Source Underwater Acoustic Modem (Rover–Base Telemetry & Diver Safety)
### Módem Acústico Subacuático Open Source (Telemetría Rover–Base y Seguridad en Buceo)

> **Project Status / Estado del proyecto:** **Active Development (Phase 1 & 2)** — *Work in progress. New stages, schematics, and field test logs are added progressively as each milestone is validated.*  
> **Desarrollo activo (Fases 1 y 2)** — *Proyecto en curso. Se irán incorporando nuevas etapas, esquemas y pruebas de campo conforme se complete cada hito.*

---

## 1. Description & Objectives | Descripción y Objetivos

**EN:** This open-source hardware and DSP project aims to design, build, and validate a reliable **underwater acoustic modem** capable of transmitting bidirectional telemetry and safety-critical data between a submerged unit (**Rover**) and a surface control station (**Base**).  
The core mission is **diver safety**: enabling real-time monitoring of depth, status alerts, emergency notifications, and basic messaging through the water column where RF signals cannot propagate.

**ES:** Este proyecto de hardware y procesamiento de señal de código abierto tiene como objetivo desarrollar, construir y validar un **módem acústico subacuático** fiable, capaz de transmitir telemetría bidireccional y datos críticos de seguridad entre una unidad sumergida (**Rover**) y una estación de control en superficie (**Base**).  
El propósito principal es la **seguridad de los buceadores**: permitir la supervisión en tiempo real de profundidad, alertas de estado, avisos de emergencia y mensajería básica a través de la columna de agua, donde las señales de radiofrecuencia no se propagan.

---

## 2. Project Phases & Roadmap | Fases del Proyecto

The development is structured into modular stages so contributors can audit, test, or improve specific blocks independently:

1. **Phase 1 — System Architecture & Link Budget** *(Current)*: General block diagram, carrier frequency selection, half-duplex / duplex operating modes, and acoustic channel constraints.
2. **Phase 2 — Transmitter Stage (TX) & Transducers** *(In Progress)*: Power amplifier topology, impedance matching network, piezoelectric transducer characterization, and potting/waterproof encapsulation.
3. **Phase 3 — Receiver Stage (RX) & Signal Conditioning** *(Planned)*: Low-noise preamplifier (LNA), bandpass filtering, automatic gain control (AGC), and ADC interface.
4. **Phase 4 — Modulation & Digital Signal Processing (DSP)** *(Planned)*: FSK/PSK modulation schemes, multipath mitigation, synchronization, and microcontroller/DSP firmware.
5. **Phase 5 — Diver Safety Telemetry Protocol** *(Planned)*: Packet framing, checksum/FEC error correction, and Rover–Base polling/alert logic.
6. **Phase 6 — Pool & Open-Water Validation** *(Planned)*: Range benchmarks, bit error rate (BER) logs, and pressure/waterproofing tests.

---

## 3. Repository Structure | Estructura del Repositorio

* `01-overview-and-architecture/` — System block diagrams, duplex operation, and technical specifications.
* `02-tx-stage-and-transducers/` — TX electronics, matching transformers, transducers, and encapsulation methods.
* `03-rx-stage-and-dsp/` — RX analog front-end and demodulation firmware.
* `04-telemetry-protocol/` — Diver safety telemetry frames and communication states.
* `05-pcb-and-mechanical-cad/` — KiCad schematics, PCB layouts, BOM, and waterproof housing CAD.
* `06-bench-and-water-tests/` — Oscilloscope captures, hydrophone measurements, and sea/pool trial logs.

---

## 4. How to Collaborate | Cómo Colaborar

This is an open, evolving engineering notebook. Whether you have experience in **underwater acoustics, piezoelectric transducers, analog front-ends, KiCad PCB design, DSP, or technical diving**, your feedback is welcome:

* **Join the conversation:** Open a topic in the **Discussions** tab to share ideas, suggest improvements, or ask questions.
* **Review & Test:** Check the schematics and logs in each folder and report findings or suggestions via **Issues**.
* **Adapt & Reuse:** All documentation is shared openly so others can learn from, replicate, or build upon this work.
