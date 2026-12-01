# FresnelArch

**Ultra-Thin (`<3"`) Hardtop-Integrated Micro-Fresnel Solar Thermal Concentrator & High-Temperature (`>100°C`) Marine Battery for Dehumidification, Desalination & Sanitization**

![FresnelArch Beneteau 40 Hardtop Dual-Mode Sliding PV Shutter](images/fresnel-arch-hardtop-dualmode.png)

![FresnelArch Exact 73 mm Optical Ray-Trace & Cross-Section](images/fresnel-arch-raytrace-73mm.png)

`fresnel-arch` (**FresnelArch**) is an optical, thermal, and marine integration project focused on fitting a **`<3.0 inch` (`<75 mm`) thick concentrating solar thermal collector** flush into a yacht hardtop bimini or dodger to heat a non-pressurized heat-transfer fluid to **`110°C–175°C`** and charge a compact **high-temperature phase-change thermal battery (`118°C` Erythritol / `130°C` HDPE)**.

---

## Why `>100°C` Heat on a Hardtop?

While flush deck PV/T panels (`HelioStrake`) harvest abundant low-grade heat (`35°C–55°C`), elevating a dedicated `1.5–2.5 m²` section of the hardtop above **`100°C–150°C`** unlocks three high-value marine utilities with near-zero battery draw:
1. **Turbo / Multi-Effect Liquid-Desiccant Regeneration (`XeroDorade`):** Drives `80°C–105°C` moisture stripping at `2×` higher capacity and enables overnight regeneration from stored daytime heat.
2. **Zero-High-Pressure-Pump Thermal Desalination (`MED` / `AGMD`):** Drives a 3-to-5-effect thermal still (`GOR 2.5–4.0`) producing **`4–6 Liters of `<5 ppm TDS` distilled fresh water per `kWh_th`** (`24–36 L/day` from `2 m²`) with **zero `800 PSI` RO pump noise** and `<15 W` of DC feed-pump power.
3. **Chemical-Free Sanitization & Boiling Water:** `85°C` HTST potable water pasteurization (with `90%` recuperation), `100°C` instant galley boiling water, and `115°C–121°C` steam sanitization.

---

## Ultra-Thin (`73 mm` / `2.87"`) Hardtop Architecture

```mermaid
flowchart TD
    L1["1. Smooth Walkable Top Cover (5 mm): 3.2 mm Low-Iron Tempered Glass + Underside Molded Silicone-on-Glass (SoG) Linear Fresnel Strips (W = 55 mm, f = 46 mm)"]
    L2["2. Sealed Optical Cavity (46 mm): Floating Receiver Rack with ±25 mm Internal Micro-Tracking + Passive Spring-Return Stagnation Defocus"]
    L3["3. Absorber Tubes (10 mm): 6 mm OD Selective-Coated (TiNOX) SS316/Ti Tubes in 12 mm Borosilicate Mini-Sleeves + Mini-CPC"]
    L4["4. Rear High-Temp Insulation (12 mm): 10 mm Pyrogel XT-E Silica Aerogel + Reflective Backing"]

    L1 --> L2 --> L3 --> L4
```

### Key Engineering Highlights
* **Breaking the Focal-Length Barrier:** Instead of one giant Fresnel lens (which would require a `500 mm+` tall box), tiling narrow **`55 mm` wide micro-Fresnel strips (`f = 46 mm`)** achieves **`~9×` concentration** inside a **`73 mm` (`2.87"`)** flush cassette.
* **Silicone-on-Glass (`SoG`) Optics:** Tempered low-iron glass exterior stays scratch-proof and easy to wash, while underside optical silicone prisms stay `100%` sealed from salt spray and survive `220°C+` stagnation.
* **Sliding Walkable `HelioStrake` PV Shutter (Dual-Mode Roof & Bulletproof Stagnation Shutoff):** A walkable solar PV panel on low-profile marine tracks slides directly over the Fresnel skylight to **block `100%` of sunlight** whenever the `118°C` battery is full, a pump trips, skies are overcast (harvesting diffuse PV electricity instead of `0 W`!), or crew walk on the hardtop under sail. When slid open at anchor, the PV panel cantilevers aft as an **extra cockpit helm sunshade**—putting *both* the PV panel and Fresnel lens in full sun simultaneously!
* **0-Bar Non-Toxic Fluid & `118°C` Sugar-Alcohol Battery:** Circulates food-grade **`PDMS` silicone oil** (`boiling point >250°C`, **zero steam pressure!**) to charge a compact **`118°C` Erythritol + Expanded Graphite (`339 kJ/kg`, `136 Wh_th/L` — `2.7×` paraffin density)** or **`130°C` HDPE** thermal battery.
* **Honest Marine Comparison Included:** Benchmarks active `<3"` micro-Fresnel optics head-to-head against a **zero-moving-parts `<3"` Static Mini-Evacuated-Tube `CPC` array** (`105°C–145°C`, immune to `360°` anchor swing and overcast haze).

---

## Repository Contents

* **[`hardtop-fresnel-ht-battery-guide.md`](hardtop-fresnel-ht-battery-guide.md)** — Complete optical thickness budget, `SoG` Fresnel design, internal `±25 mm` micro-tracking & fail-safe defocus, head-to-head comparison vs. `<3"` static mini-evacuated-tube `CPC`, `0-bar` silicone oil HTF, `118°C` Erythritol / `130°C` HDPE high-temp battery design, thermal desalination/desiccant/sanitization integration, and Phase 1 `500 × 500 mm` bench prototype plan.
