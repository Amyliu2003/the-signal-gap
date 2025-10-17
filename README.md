# Evidence Asset Checklist (with image-model prompts)

Generate images at ~1200–1600 px on the longest side (they’ll print fine scaled down). Keep a neutral, documentary style (photojournalism, lab scans, satellite renders). Save filenames to match card IDs.

For each story, you want 2 Authentic, 2 Ambiguous, 1–2 Fabricated evidence items. Below I list 5 per story (A–E) and mark their truth type.

## Story 1 — “Thousands Missing After the First Blue Dawn”

* EV-TD-A (Authentic) — Mesh Beacon Map (Heatmap)
Prompt: “clean vector map screenshot of a river basin metro; glowing heatmap dots labeled ‘mesh beacons online’; minimalist UI, blue/teal palette, timestamp overlay.”

EV-TD-B (Authentic) — SMS Log Excerpt
Prompt: “monochrome phone screenshot mockup of text message timestamps, several names pinging online between 10:00–14:00, redactions over names.”

EV-TD-C (Ambiguous) — Volunteer Spreadsheet Photo
Prompt: “angled photo of a printed spreadsheet on a table, coffee stain, handwritten notes; header ‘Unreachable List’; some duplicated names visible.”

EV-TD-D (Ambiguous) — Crowd Photo at Help Center
Prompt: “news photo: crowded community center, people holding paper lists, worried expressions; fluorescent lighting; no logos.”

EV-TD-E (Fabricated) — ‘12,000 Fatalities’ Viral Sheet
Prompt: “screenshot mockup of a viral spreadsheet with high body count, bold red header, mismatched fonts; subtle inconsistencies; watermark cropped.”

## Story 2 — “The Blue Rain Burned Through Skin”

EV-BR-A (Authentic) — Dermatitis Close-up
Prompt: “clinical photo of forearm with mild contact dermatitis rash, dotted microcrystals visible under macro lens, neutral grey background.”

EV-BR-B (Authentic) — Lab Bench Micrograph
Prompt: “microscope still of salt micro-crystals with humidity droplets; scale bar; lab caption strip.”

EV-BR-C (Ambiguous) — UV Light Shot
Prompt: “blue UV illumination on wet skin causing exaggerated glow; looks dramatic; shallow depth of field.”

EV-BR-D (Ambiguous) — Pharmacy Queue Photo
Prompt: “photojournalism: long line at pharmacy for respirators; rainy day; umbrellas; sign ‘LIMIT 1’ partially seen.”

EV-BR-E (Fabricated) — ‘Acid Burn’ ER Note
Prompt: “blurry mobile photo of a hospital chart stamped ‘corrosive injury’; inconsistent typography; edges cropped.”

## Story 3 — “The Drowned Quarter Evacuation”

EV-DQ-A (Authentic) — Street Flood Still
Prompt: “urban street with ankle-deep water; blue residue on metal grates; municipal truck in distance.”

EV-DQ-B (Authentic) — Pump Status Panel Screenshot
Prompt: “SCADA-style dashboard showing ‘Drainage Pump 3 — offline’; simple UI, grey/blue.”

EV-DQ-C (Ambiguous) — Blue Tarps Field Drone
Prompt: “aerial image of lots of blue tarps over a yard; ambiguous scale; overcast; no bodies visible.”

EV-DQ-D (Ambiguous) — Bus Convoy at Night
Prompt: “telephoto shot of buses departing district at night; hazy rain; hard to see destination signage.”

EV-DQ-E (Fabricated) — ‘Mass Graves’ Overlay Frame
Prompt: “drone still with fake GPS overlay text and a mislabeled timestamp; slight compression artifacts; red bounding boxes.”

## Story 4 — “Power Plant Goes Silent”

EV-PP7-A (Authentic) — Infrared Satellite Image
Prompt: “false-color infrared of a compact power facility with cool core; simple legend; map grid.”

EV-PP7-B (Authentic) — Operator Console Photo
Prompt: “control room consoles with status ‘SCRAM COMPLETE’; dim lights; no people; warning labels generic.”

EV-PP7-C (Ambiguous) — Worker Exit Photo
Prompt: “medium shot of workers leaving gate in rain wearing basic PPE (not hazmat); motion blur.”

EV-PP7-D (Ambiguous) — 10-min Sensor Gap
Prompt: “line chart screenshot with a 10-minute missing data gap; neutral UI; timestamp axis.”

EV-PP7-E (Fabricated) — ‘Containment Risk’ Memo
Prompt: “scanned memo with ‘Containment Breach Risk’; signature block looks pasted; inconsistent letterhead.”

## Story 5 — “Foreign Weather Array Involved?”

EV-FA-A (Authentic) — Array Beam Diagram
Prompt: “technical diagram of ionospheric array beam pattern pointing north; legend and coordinates.”

EV-FA-B (Authentic) — NWP Model Time-Step
Prompt: “numerical weather prediction map frame showing storm nucleation earlier than test window; timestamp visible.”

EV-FA-C (Ambiguous) — Night Sky Long-Exposure
Prompt: “long-exposure photo of auroral bands; could be mistaken for beams; stars streaking.”

EV-FA-D (Ambiguous) — Press Blog Screenshot
Prompt: “think-tank blog post teaser: ‘private test near event’; neutral header, no sensational images.”

EV-FA-E (Fabricated) — Redacted Telemetry PNG
Prompt: “screenshot of telemetry with suspicious black redactions and a cropped footer; looks tampered.”

## Story 6 — “Dead Birds Over the River”

EV-DB-A (Authentic) — Riverbank Starlings
Prompt: “documentary photo: several starlings grounded by cold; wet feathers; early morning light.”

EV-DB-B (Authentic) — Weather Drop Graph
Prompt: “chart showing sudden temperature and pressure drop overnight; readable axis.”

EV-DB-C (Ambiguous) — ‘Metallic Sheen’ Close-up
Prompt: “macro of feathers with blue crystalline dust reflecting; looks metallic.”

EV-DB-D (Ambiguous) — Field Audio Spectrogram
Prompt: “spectrogram screenshot with faint low-frequency hum; labels unclear.”

EV-DB-E (Fabricated) — ‘Static Song’ Clip Thumbnail
Prompt: “video thumbnail with bold ‘starlings singing static’ caption; exaggerated waveform overlay; click-bait vibe.”

## Generic Utility Assets (use across stories)

UI Frame Blank (for dashboards/spreadsheets): clean light-mode interface with neutral components.

Timestamp Stickers (PNG): corner stamps like “2098-03-07 05:20 LT”.

Redaction Bars (PNG): semi-transparent black bars for faux redactions.

Map Basemap (SVG/PNG): river basin outline with generic districts.

Filenaming & Linking

Name files by ID (e.g., EV-PP7-A.png).

On the Evidence card fronts, reference the filename under a small caption (use the “Alt text” line too).

On backs, set Type: AUTHENTIC / AMBIGUOUS / FABRICATED to match your design.

Accessibility (quick tips)

Add concise alt text to each Evidence front in the HTML.

For ambiguous/fabricated items, alt text should describe what is visible, not claim it’s true (e.g., “photo of workers in rain; identity and context unclear”).