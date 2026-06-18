# Hydrogen_generation_unit
The Hydrogen Generation Unit (HGU) processes sweet Naphtha into pure hydrogen . The feed is desulfurized, mixed with steam, and cracked in a pre-reformer and steam reformer furnace into syngas . Shift converter converts co to co2 and h2. Finally, a PSA unit removes impurities.
Feed Preparation & Pre-Heating:
The initial section tracks the raw feed inlet through compression stages and heat exchanger networks, establishing the optimal temperature and pressure conditions before reaction.

Desulfurization & Pre-Reforming Block: 
Illustrates the processing zone where impurities are treated and the feed is mixed with process steam, routing directly into the adiabatic pre-reformer to crack heavier hydrocarbons.

Reforming & Shift Conversion:
Details the primary reforming stage followed by high/low-temperature shift conversion blocks to maximize hydrogen yield by reacting carbon monoxide with steam.

Separation & Purification Streams:
Shows the downstream cooling sequence, process condensate knockout drums, and the final routing towards the Pressure Swing Adsorption (PSA) purification block.

Embedded Property Tables:
Includes detailed thermodynamic data callouts at critical process boundaries, monitoring variables such as temperature, operating pressure, molar/mass flow rates, phase fractions, and overall energy flow.

The model reproduces the full hydrogen production train — from raw naphtha desulphurization through steam reforming, CO shift conversion, and final purification — using DWSIM's reactor and separation unit operations to approximate the real plant's process chemistry and operating conditions.

Process Overview

Raw Naphtha + H₂ 
        │
        ▼
┌───────────────────┐
│ desulphurization    │  Hydrogenation of organic sulphur (thiophene,
│                     │  mercaptans) to H₂S; olefin saturation
└───────┬─────────────┘
        ▼
┌───────────────────┐
│   Pre-reformer       │  Converts all higher hydrocarbons to CH₄
└───────┬─────────────┘
        ▼
┌───────────────────┐
│  Tubular Reformer    │  Steam reforming: CH₄ + H₂O ⇌ CO + 3H₂
└───────┬─────────────┘
        ▼
┌───────────────────┐
│  CO Shift Converter  │  Water-gas shift: CO + H₂O ⇌ CO₂ + H₂
└───────┬─────────────┘
        ▼
┌───────────────────┐
│      PSA Unit         │  Pressure swing adsorption → 99.99% H₂
└───────┬─────────────┘
        ▼
   H₂ Product (≥20 kg/cm²g, ≤43°C)



DWSIM Implementation Notes
Property package:
Peng-Robinson (PR) throughout.
PDS / FDS reactors:
modeled as Conversion Reactors with fixed-conversion hydrogenation reactions (thiophene, ethanethiol, olefin saturation) — chosen over Gibbs reactors since these reactions run essentially to completion under excess H₂ at 380°C.
Pre-reformer / Tubular Reformer:
modeled as Gibbs/Equilibrium Reactors, since steam reforming and methane slip are genuinely equilibrium-limited and composition-sensitive to temperature, pressure, and steam-to-carbon ratio.
CO Shift Converter:
modeled as an Equilibrium Reactor with the water-gas shift reaction (CO + H₂O ⇌ CO₂ + H₂), using built-in Gibbs free energy data for the equilibrium constant.
PSA Unit:
modeled as a Component Splitter with 86% H₂ recovery to product and near-total rejection of CH₄, CO, CO₂, H₂O, and N₂ to off-gas 
Steam-to-carbon ratio:
maintained at ≥2.5 at the reformer feed mixer, per design basis.

