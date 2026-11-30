# CLAUDE.md — Project Context & Engineering Guidelines for `fresnel-arch`

## 1. Project Overview
`fresnel-arch` (**FresnelArch**) is an R&D and engineering repository for an **ultra-thin (`<3.0 inches` / `<75 mm`) hardtop-integrated solar thermal concentrator** and **high-temperature (`115°C–170°C`) marine phase-change thermal battery** powering liquid-desiccant regeneration (`XeroDorade`), zero-high-pressure-pump thermal desalination (`MED`/`AGMD`), and `>100°C` sanitization.

Primary reference document: [`hardtop-fresnel-ht-battery-guide.md`](hardtop-fresnel-ht-battery-guide.md).

---

## 2. Core Optical, Thermal & Marine Safety Rules (Do Not Violate)

1. **Hard `<75 mm` (`<3.0"`) Thickness & Optical Aperture Constraint:**
   * Practical Fresnel lenses require $f/\# \approx 0.75–1.0$. Never specify a wide single Fresnel sheet inside a `<3"` cavity.
   * Always segment the aperture into a **micro-array of narrow strips (`W = 50–65 mm`, `f = 45–50 mm`)** so total cassette height (`5 mm` top glazing + `46 mm` focal cavity + `10 mm` absorber/carriage + `12 mm` silica aerogel rear insulation) stays **`≤73 mm` (`2.87"`)**.
2. **Silicone-on-Glass (`SoG`) Optics Only for Production Marine Hardtops:**
   * Exposed top-side `PMMA`/`PVC` Fresnel grooves trap salt/dirt and melt (`HDT ~95°C`) under stagnation. Always specify **low-iron tempered glass exterior** with **underside molded optical silicone (`LSR`) Fresnel prisms** sealed inside the dry cavity (`220°C+` rated).
3. **Mandatory Sliding Walkable PV Shutter + Passive Stagnation Safety:**
   * Primary stagnation protection and dual-mode harvesting uses a **sliding walkable `HelioStrake` solar PV panel** on low-profile marine tracks (`316` stainless / `Delrin` sliders) that closes completely over the Fresnel skylight when the `118°C` battery hits `100%` charge, during overcast weather (converting the aperture to diffuse PV generation), underway offshore, or on pump fault—and cantilevers aft as a cockpit helm sunshade when open so both PV and Fresnel harvest simultaneously.
   * Maintain a secondary passive fail-safe (spring-return shutter latch or internal `160°C` wax-actuator defocus onto a reflective ceramic strip) so power loss can never cause hardtop overheating.
4. **Honest 360° Anchor-Swing & Diffuse-Light Trade-Off:**
   * Linear 1-axis Fresnel strips suffer end-cosine loss when a boat swings `90°` at anchor and produce minimal output under overcast diffuse skies. Always evaluate **2-axis point-focus micro-Fresnel (`X-Y` `±22 mm` receiver)** AND **static `<3"` mini-evacuated-tube `CPC` (`38 mm` OD heat-pipe tubes)** side-by-side during Phase 1 bench testing.
5. **Zero-Pressure Non-Toxic Heat-Transfer Fluid (`HTF`):**
   * Prefer **food-grade `PDMS` silicone oil (`5–10 cSt`)** or **NSF H1 white mineral thermal oil (`Paratherm NF` / `Duratherm FG`)** running at **`0 bar` atmospheric pressure** up to `180°C` (zero flash-steam burst hazard inside the vessel).
   * **Seal Compatibility Rule:** When using `PDMS` silicone oil, **never specify silicone O-rings or silicone tubing** (silicone oil swells silicone rubber!); always specify **`Viton` (`FKM`), `PTFE`, or `EPDM`/braided `316L` stainless**.
6. **High-Temperature PCM Battery Rules (`118°C` Erythritol / `130°C` HDPE):**
   * Pure **Erythritol (`118°C`, `339 kJ/kg`)** severely supercools (`50°C–80°C`) unless compounded with **Expanded Graphite (`10–18 wt%`) + nucleator (`Al2O3`/Cu)** or equipped with an intentional trigger seed/ultrasonic nucleator.
   * All high-temp batteries (`>100°C`) must use **Vacuum Insulation Panels (`VIPs`) + silica aerogel (`Pyrogel`)** (never standard `70°C` PVC/EPS/XPS foam insulation!) and account for `+10%–12%` melt expansion via expanded-graphite pore absorption or a `15%` nitrogen ullage headspace.
