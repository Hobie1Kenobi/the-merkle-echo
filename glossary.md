# World Glossary — *The Merkle Echo*

*A spoiler-free guide to the people, physics, and cryptography of Book One of* The Retrocausal Ledger. *Definitions draw on the novel's opening chapter, its published blurb, and the author's note on the real science behind the story.*

---

## Characters

**Evan Mercer** — A thirty-six-year-old RF (radio-frequency) engineer working out of a rented, unheated industrial bay on Kinzie Street in Chicago's West Loop. He studied electromagnetics at Illinois, spent six years designing phased-array radar front-ends for a defense contractor, and now scrapes by on subcontract work with surplus hardware. Deep in debt, with his mortgage and his father's assisted-living bills overdue.

**Maya Mercer** — Evan's thirty-one-year-old sister, a financial journalist who still believes that proving a spreadsheet is crooked means someone goes to jail.

**Dr. Nadia Okafor** — A physicist whose 2019 preprint, *Localized Absorber Asymmetry and Non-Zero Advanced-Wave Coupling in High-Q Superconducting Cavities*, predicted time-reversed electromagnetic echoes. The paper was cited four times in seven years, two of them polite rebuttals.

**Julian Vance** — A former NSA cryptanalyst running a shadow forensic watchtower out of Zurich and Virginia, watching the Bitcoin ledger for signs that someone has edited the past.

---

## Places & Organizations

**Evan's bay** — A nine-hundred-square-foot rented industrial space wedged between a bakery supply depot and a ComEd substation, holding a salvaged cryostat, secondhand test gear, and six capacitor racks bought for scrap from a decommissioned cellular switching center in Gary.

**Oakridge Memory & Assisted Living** — The Evanston care facility where Evan's father lives.

**Continuity** and **Helvetia Meridian Clearing AG** — Fictional organizations in the world of the novel.

---

## Physics

**Advanced wave** — A solution to Maxwell's equations in which an electromagnetic wave travels *backward* in time, from a future absorber to an emitter. The familiar forward-in-time solution is the **retarded wave**.

**Retarded wave** — An electromagnetic wave that radiates forward in time from an emitter to a receiver: ordinary radio, light, and every signal engineers normally measure.

**Wheeler–Feynman absorber theory** — A 1945 formulation of electrodynamics by John Archibald Wheeler and Richard P. Feynman in which advanced waves physically exist but ordinarily cancel out across the universe's boundary conditions, leaving only the forward arrow of radiation.

**Absorber** — In absorber theory, anything that receives and absorbs electromagnetic radiation. An advanced wave propagates along the past light cone until it meets a matched electromagnetic absorber.

**Past light cone** — The set of all points in space and time from which a signal traveling at or below the speed of light could have reached a given event. In the novel, the path an advanced wave follows backward.

**Retrocausal** — Influenced by a cause that lies in the future; the core idea behind the series title, *The Retrocausal Ledger*.

**Superconducting niobium cavity** — A resonant microwave cavity lined with niobium, which becomes superconducting below about 9.25 Kelvin. Cooled in liquid helium (around 4.2 K), such cavities reach extremely high quality factors.

**Quality factor (Q-factor)** — A measure of how long a resonator holds energy before it leaks away. Higher Q means a longer, cleaner ring-down.

**Phase-conjugate mirror** — A reflector that returns a wave back along its incoming path with its phase reversed. In Evan's rig, a custom phase-conjugate mirror hacked from leftover radar ferrite was meant to cancel thermal backscatter and flatten the cavity's noise floor.

**Pre-arrival waveform** — A signal that appears on a receiver *before* the transmission that produced it. Evan's oscilloscope shows one at `−2.40 ms`, sitting two point four milliseconds ahead of the trigger.

**Barker code** — A short binary phase sequence used in pulse-compression radar because random noise almost never mimics it. Evan uses a 7-bit Barker code (`+ + + − − + −`) and an 11-bit Barker code (`+ + + − − − + − − + −`) to test whether the pre-arrival signal carries the exact pattern he is about to send.

**Noise floor** — The background level of thermal and electronic noise in a receiver, below which signals are lost.

**Quench** — A sudden loss of superconductivity in a cooled cavity, which can flash-boil liquid helium in milliseconds.

**Leidenfrost effect** — The vapor cushion that lets a drop of liquid nitrogen skitter across warm skin before it bites. The novel's opening image.

**dBm** — A unit of power relative to one milliwatt, used throughout the novel's bench measurements.

---

## Cryptography & the Ledger

**SHA-256** — The cryptographic hash function used by Bitcoin. It shows the *avalanche effect*: flipping a single input bit changes roughly half the output bits unpredictably.

**Hash chain** — A sequence in which each block records the hash of the one before it (`prev_block_hash`), so altering any earlier block invalidates every block that follows.

**Merkle tree** — A binary tree of hashes in which every transaction in a block is paired and hashed upward until a single value remains.

**Merkle root** — The single 256-bit fingerprint of all transactions in a block, stored in the block header. It is the source of the novel's title: change one transaction in the past, and the echo ripples forward through every later block.

**Block 118,412** — The April 2011 Bitcoin block named in the novel's blurb.

**Temporal tamper-evident seal** — The novel's term for what the public blockchain accidentally becomes: a record in which any edit to the past leaves a cryptographic trace.

**Genesis Block (Block Zero)** — Bitcoin's first block, mined on January 3, 2009, embedding the headline from *The Times* of London: *"Chancellor on brink of second bailout for banks."*

---

[← Back to README](README.md) · [Read Chapter 1 →](chapter-1.md)

*Copyright © 2027 Hobie Cunningham. All rights reserved. Published by Hobie Cunningham.*
