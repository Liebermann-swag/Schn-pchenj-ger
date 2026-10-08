# Builder CPU database

Files: 8 CSVs (`;` separated, UTF-8) and `builder_cpu.db` (SQLite, same content, with foreign keys and a compatibility view).

## Conventions
- Booleans are `true`/`false` (1/0 in SQLite). Numbers are plain, no units.
- **Empty = unknown.** `pcie_ssd = 0` means "no CPU NVMe lanes". `ram_max_ddr4_mts` empty means DDR4 not supported.
- `bios_update` enum: `nein | ja | moeglich | unbekannt`. `moeglich` = depends on board production batch, show a warning.
- `sicherheit` (hoch/mittel/niedrig) = how sure the entry is. The builder can show "please verify" for `niedrig`.
- `geprueft` is `false` everywhere: nothing was checked against the manufacturer pages in this build.
- The builder never reads text fields (`hinweis`) for logic. They are display only.

## Tables
| Table | Purpose |
|---|---|
| `cpus` | CPU master data. `familie` drives the chipset rules. |
| `kuehler_boxed` | Boxed coolers (`cpus.kuehler_id`). Cooler capacity can be added later. |
| `warnungen` | Display texts for `cpus.warnung_code`. |
| `chipsaetze` | Chipset → socket, DDR support, max GPU PCIe, CPU overclocking. |
| `familie_chipsatz` | Default rule per CPU family × chipset. A row exists = compatible. |
| `cpu_chipsatz_override` | Per-CPU exceptions (X3D models etc.). Checked first. |
| `cpu_suchbegriffe`, `cpu_ausschluss` | Matching ad titles to CPUs. |

## Compatibility check (CPU ↔ chipset)
Use the view `v_cpu_chipsatz`: it joins on socket, takes the override if present, else the family rule,
and returns `pcie_gpu_effektiv_max` = min(CPU, chipset max). A board-level check (`mainboard_cpu_support`) will later override this.

## Ad matching
1. Normalise the title: lower case, replace `- _ / , ( )` with a space, collapse spaces.
2. Skip the CPU if any `ausschluss` entry matches as a **whole word/phrase**.
3. Match if any `suchbegriff` matches as a whole word/phrase (regex `(?<![a-z0-9])term(?![a-z0-9])`).
Bare model numbers (`5600`) are deliberately not used for AMD non-X models, to avoid GPU hits like "RX 5600 XT".
Known gap: the non-F Intel models (e.g. 12400, 13600KF) are not in the database, so they are not matched.

## Not verified, please check (estimated from general knowledge)
- `max_leistung_w` for AMD (PPT) and Intel 9th gen (PL2 = 1.25 × TDP) are not on the official pages. Flagged by `max_leistung_geschaetzt = true`.
- `status` values are estimates.
- BIOS rules for Zen 3 on 500-series, Zen 5 on 600/800-series, Raptor Lake Refresh on 700-series, and A520/B840 PCIe values (`sicherheit` mittel/niedrig).
- `hersteller_freigabe_noetig` for Zen 2/3 on A320/B350/X370.
- Release years of 5500, 5600G, 7500F.

## Mainboard tables (added)
| Table | Purpose |
|---|---|
| `mainboards` | One row per board: socket, chipset, format, RAM, BIOS flashback, ports, WLAN, video. `id` is the key. |
| `mainboard_pcie` | PCIe slots per board (version, lanes, CPU or chipset, which slot is the graphics-card slot). |
| `mainboard_m2` | M.2 slots per board (PCIe version, lanes, CPU or chipset, SATA possible, underside). |
| `mainboard_m2_formate` | Which M.2 lengths each slot takes (2242 … 22110). |
| `mainboard_regeln` | Interactions: "if M2_1 is used, SATA5 is off", "x16 slot drops to x8", "slot only works with 11th gen". |

A board is shown for a CPU when socket, chipset rule and RAM type fit. BIOS-update status comes from the chipset rules
(`familie_chipsatz`), not from a per-board CPU list: `cpu_support_vollstaendig` is `false` for all boards.
"No rules" for a board does not mean "no interactions": `regeln_vollstaendig` is `false` for all boards.

## LGA1200 (added by me, not from your files)
8 CPUs (Comet Lake 10th gen, Rocket Lake 11th gen) and 8 chipsets (400/500 series) were added so the five LGA1200 boards
have CPUs. The Intel product-page links are empty on purpose (not known). Check these first: PCIe 4.0 on 400-series boards,
BIOS rules for Rocket Lake on 400-series, power values.

## Memory tables (added)
| Table | Purpose |
|---|---|
| `ram` | One row per kit: DDR type, modules, capacity, advertised speed, height, RGB, ranks. |
| `ram_profile` | JEDEC default plus XMP/EXPO profiles per kit (speed, CL/tRCD/tRP/tRAS, voltage). Was `ram_profile_1_.csv`. |
| `ram_suchbegriffe` | Search terms. `artikelnummer` = identifies exactly one kit. `kandidat` = may fit several kits. |

How the builder computes what a kit runs at: JEDEC profile = min(profile, CPU spec, board spec). XMP/EXPO profile
= min(profile, board OC limit), only if the board can overclock memory (`ram_oc`). The fastest result wins; at equal
speed EXPO is preferred on AMD and XMP on Intel. Speeds above the CPU spec are flagged as overclocking.
Only 20 kits (18 Kingston FURY Beast, 2 Corsair Vengeance LPX) so far.

## GPU table (added)
`gpus.csv`: 39 partner cards (30 MSI, 9 ASUS) for NVIDIA RTX 20/30/40 and AMD RX 6000/7000 (RTX 50 not included).
Columns follow the request (`id;chip;hersteller;modell;vram_gb;laenge_mm;hoehe_mm;dicke_mm;slots;pcie_version;pcie_lanes;leistung_w;empfohlenes_netzteil_w;stromanschluss;videoausgaenge;beleuchtung;suchbegriffe;quelle;quelle2;geprueft;pruefstatus;hinweis`).
- Values come only from the manufacturer spec pages (MSI "Specification", ASUS "techspec"). Empty = not stated there.
- `laenge_mm`/`hoehe_mm`/`dicke_mm` = the manufacturer's "length x height x thickness" of the partner card.
- `slots` is only filled where the manufacturer states it (ASUS rows). For MSI rows use `dicke_mm`.
- `leistung_w` = MSI "Power consumption" / not stated by ASUS. Empty when the manufacturer gives two values (e.g. "115 W or 120 W").
- `pcie_lanes` = only where the page states the link width (e.g. x8 on RTX 4060/4060 Ti and RX 6600/7600).
- `stromanschluss`: "16-pin" is what MSI writes; 12VHPWR vs 12V-2x6 is not stated.
- `videoausgaenge` on ASUS rows is empty: the ASUS US pages list the ports incompletely.
- `beleuchtung` is empty everywhere (not in the spec tables).
- `geprueft = true` means the numbers were copied from the source and re-checked against it; `pruefstatus = teilweise` because fields are empty.
