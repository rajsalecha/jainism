# Jainism Interactive Flows (`rajsalecha/jainism`)

An interactive GitHub Pages hub hosting standalone, single-file HTML visualizations and doctrinal exploration tools for Jain philosophy, Agamic classifications (*Thokadas*), and Jain cosmology.

## Overview

The repository is structured around a clean **landing page (`index.html`)** that acts as a launcher for independent HTML flow pages:

* **Hub & Launcher (`index.html`):** Light/Dark mode toggle (with `localStorage` persistence and system preference fallback), instant live search, category/tag filtering, and a `FLOW_REGISTRY` array so new HTML flows can be added by appending an entry.
* **Standalone Flow Pages:** Self-contained HTML/CSS/JS visualizations linked directly from `index.html` for GitHub Pages and accompanied by direct GitHub source links.

## Flows in the Hub

* **Gati & Agati Thokada — Interactive Graph**
  * **File / Link:** `./gati_agati_thokada_interactive_graph.html` ([GitHub Source](https://github.com/rajsalecha/jainism/blob/main/gati_agati_thokada_interactive_graph.html))
  * **Tag & Category:** `Gati-Agati · 563 Bheda` (`Thokada`)
  * **Purpose:** Interactive directed node graph and 563-*bheda* matrix where selecting a variation (such as `1st Naraki + Aparyapta`) highlights its **Agati** (incoming origins) and **Gati** (outgoing destinations) across **Paryapta** (`P`) and **Aparyapta** (`Ap`) states.
* **Jain Cosmology — Loka & Aloka — Interactive Map**
  * **Target Link:** `./Interactive_Jain_Cosmology_Map_Loka_Aloka.html` ([GitHub Source](https://github.com/rajsalecha/jainism/blob/main/interactive_jain_cosmology_map_loka_aloka.html))
  * **Tag & Category:** `Loka-Aloka · Jain-Cosmology` (`Maps`)
  * **Purpose:** Planned/added interactive map covering *Alokakasha*, the 14-*Raju* *Lok-Purusha* structure, celestial *Vimans*, *Jambudvipa* and concentric continents, the 7 descending *Narakas*, and *Nigod* clusters.

## Gati & Agati Thokada Notes (From Repository Sources)

* **Core Definitions:** *Agati* is the realm/state (*gati* or *bheda*) a *jiva* comes from into a birth/state; *Gati* is the realm/state a *jiva* goes to upon death from that state.
* **563 Samsaric Bhedas:** Across the four *gatis* (*Narak*, *Tiryanch*, *Manushya*, *Dev*), totals noted in the source material include:
  * *Narak gati*: 14 *bhedas* (across 1st–7th *Narak*, with *1st Naraki (Ghamma)* referenced as a starting state in the graph)
  * *Tiryanch gati*: 48 *bhedas* (or 148 in one transcript note)
  * *Manushya gati*: 303 *bhedas*
  * *Dev gati*: 198 *bhedas*
* **Paryapta & Aparyapta Variations:** States are examined across *Paryapta* and *Aparyapta* conditions, tracking incoming (*Agati*) and outgoing (*Gati*) *bheda* counts, *Paryapt* vs. *Aparyapt* splits, and *Amar* (no death in state) or *Moksha* (liberation) conditions where applicable.

## Adding a New HTML Flow

1. Add the standalone `.html` file to the root of the repository.
2. Append a new object to `FLOW_REGISTRY` in `index.html` (making sure objects are separated by commas and `href` matches the exact case-sensitive filename on GitHub Pages):

```javascript
{
  id: "your-flow-id",
  title: "Flow Title",
  tag: "Short Tag",
  category: "Category Name",
  description: "Concise description of what the interactive flow explores.",
  href: "./your_flow_file.html",
  githubUrl: "[https://github.com/rajsalecha/jainism/blob/main/your_flow_file.html](https://github.com/rajsalecha/jainism/blob/main/your_flow_file.html)",
  featured: false
}
