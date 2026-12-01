# gut9-map

Scripts that built and check the map of the nine-species gut community, `models/published/steadycom-gut-nine/map.json`. The snapshots in `docs/gut9-map/maps` record the map after each build phase, and the tests read them. The scripts need Python 3.7 or later, and `build_phase2b.py` also needs numpy. They run from the repository root.

The build phases also need intermediate inputs and logs of the development repository, which are not distributed here. From this repository, the checks below run on the published map.

```bash
python tools/gut9-map/validate_map.py models/published/steadycom-gut-nine/map.json
python tools/gut9-map/audit.py models/published/steadycom-gut-nine/map.json
```

The species codes are Ba (*Bifidobacterium adolescentis*), Bt (*Bacteroides thetaiotaomicron*), Ec (*Escherichia coli*), Ef (*Enterococcus faecalis*), Er (*Eubacterium rectale*), Fp (*Faecalibacterium prausnitzii*), Kp (*Klebsiella pneumoniae*), Lc (*Lactobacillus casei*) and St (*Streptococcus thermophilus*).

| Script | Function |
| --- | --- |
| `coxmap.py` | Library for the later phases. It reduces the four identifier namespaces of the models to one, detects cofactors, writes nodes, reactions and transport reactions in the Coxeter-MFV format, checks each insertion against its model, measures crossings and clearance with a spatial index, and rolls back failed steps. |
| `build_phase3a_v2.py` | Redraws the phase 3a map at the scale of the hand-drawn map. It copies the hand-drawn reactions, lays out the new ones at the reference length and resizes bands and exchanges. It changes geometry only. |
| `build_phase2b.py` | Places the species on a 3 × 3 grid, scoring all 9! assignments by cross-feeding weight times distance, crossings and links through other cells, and turns each exchange towards its partners. Flows are abundance times flux. It changes geometry only. |
| `build_phase3b.py` | Adds the pyruvate outlets and the acetate branch of Bt, nine reactions added one at a time and each checked against the model. It moves the glycolysis module next to the exchanges it feeds and writes an insertion log. |
| `build_phase3c.py` | Adds the threonine and glycine sources of acetyl-CoA in Bt at μ = 0.079 h⁻¹ (THRt2r, THRD, GLYAT, GLYt2r and THRAr) with the builder of phase 3b. |
| `build_phase4_resize.py` | Shrinks the cells to about 6000 × 5500 on the same grid, moves their content with each corner and places the other exchanges around each perimeter, facing their partners and in order. |
| `build_phase5_transport.py` | Adds the transport reactions of one species. For every exchange it draws the model reactions with the largest flux that carry the metabolite into the cytosol, through the periplasm in Ec and Kp, in line with the exchange. |
| `build_phase6_grow.py` | Grows the internal network of a species from what is drawn. It adds active reactions by flux and places new metabolites 1 to 1.5 reference lengths away along their pathway, joining them only when they are close and the path is clear. |
| `phase6_driver.py` | Runs phase 6 in batches and commits each batch that passes the validator and the audit. |
| `build_phase7_substrate_first.py` | Removes the internal reactions of a species and draws its central metabolism again from a plan. Each substrate pathway starts at its transport reaction and runs inward, products are drawn where they are made as additional metabolite nodes of their exit, and each pathway gets a text label. A plan exists for St. |
| `build_phase7_spines.py` | Does the same automatically for the other species. Pathways run inward from every substrate taken up, along the largest carbon flux through central metabolism, one step at a time and turning 90 degrees only when blocked. Products end at their exit when it is close and otherwise as additional metabolite nodes. Biomass precursors appear only as short branches at the end, and each main pathway gets one label. The hand-drawn reactions of phases 3a to 3c are kept. |
| `pathways.py` | The conceptual pathways (glycolysis, pentose phosphate pathway, fermentations, TCA cycle, nitrogen, Leloir pathway, maltodextrins, fructans, uronic acids, butyrate and propanediol), written once with BiGG names, and the search for each step in any of the nine models by metabolite identity, with ModelSEED identifiers matched through a name table. |
| `build_phase7_pathways.py` | Completes these pathways in every species that uses them. It draws first the main route with every step the model has, active or not, then the active bypasses as parallel arcs beside the step they replace, and an additional metabolite node of an intermediate when there is no room around it. Each pathway gets one label. |
| `build_phase7_ba.py` | Draws the bifid shunt of Ba from a plan, although it carries no flux. Three transport reactions of the model anchor the shunt, acetate and lower glycolysis to lactate. The log records the gaps of the model, which has no xylulose 5-phosphate phosphoketolase and no phosphofructokinase. |
| `build_phase7_bt_band.py` | Widens the left side of the envelope band of Bt outward, moves the exchanges on that side with it, orders its fructan exchanges by pathway and draws their extracellular hydrolysis. |
| `check_biology.py` | Reads flux tables exported from Coxeter-MFV as CSV and checks each solution against the biology of the nine species, including composition, short-chain fatty acids, butyrate from acetate in Fp, no lactate use in Er or Bt, lactate from the lactic acid bacteria, oxygen release, fluxes at a bound, total flux and loops between members. It writes one Markdown column per table. |
| `validate_map.py` | Checks compartments, overlaps, segment ends and lengths. With a reference map, it also checks that identifiers, equations, bounds and connectivity are unchanged. |
| `audit.py` | Counts crossings and crowded nodes over the whole map, cell by cell, and exits with status 1 if it finds any. |
| `crossings.py` | Runs the same check for one region, without the spatial index. |
| `crossfeeding_metrics.py` | Measures the length and crossings of the links between donors and receivers, to compare two layouts. |
| `publish.py` | Makes a map the default map of the community, also inside `coxeter_mfv.html`, and optionally adds a log section and a snapshot. |
