---
title: "Bunan 1lb combat robot"
github: "https://github.com/martinssilis/bunan"
description: "Bunan is a 1lb (454g) combat robot I'm building to compete in the 1lb class — maybe 3lb later — at Robochallenge, Latvijas Robotikas Čempionāts, and Lithuanian events.\n\nI want it small but made of aluminium for strength: 6mm aluminium side rails (37x112mm) and forks (16x54mm), a 2mm bottom plate (70x87mm) and 2mm top plates. The weapon is steel (2x 5mm, 30x45mm parts) driven by a 1507 motor through a GT2 belt. Wheels are 30mm diameter. Some parts are TPU 72D, which I already own.\n\nFusion history: v1-v2 on 12 Oct, v3 on 13 Oct, v4-v5 on 14 Oct (Add 7075 side armor and mounted fork pair), v6-v8 on 16-18 Oct, v9-v10 on 22-23 Oct, v11-v12 on 26/29 Oct (broken, won't open). On 21 Dec I promoted v10 to v13 and Fusion auto-repair saved v14. Four sketches have lost references but still work from cache. Most CAD parts are still set to Steel (Fusion says 1.9kg) — I need to set real materials and check I'm under 454g.\n\nIn v1 I CNC'd aluminium side rails and tapping threads in them was hard. I tested 600rpm N20 motors with a Malenki Nano, but they weren't strong enough — the Malenki is made for robots of 150g or less, 1.8A per channel.\n\nNew electronics (decided 21 Dec): 4S battery (motors/weapon ESC can't take more), Repeat Tangent Drive 1406 drive motors, AM32 dual ESC + ELRS receiver (cheaper than Catalyst and works with a RadioMaster Pocket), Surpass 1507 weapon motor. I already own a charger, belts/pulleys and TPU 72D; I have no remote yet. BOM so far: EUR 271.66. GitHub: github.com/martinssilis/bunan"
created_at: "2026-12-21"
total_time: "18h"
---

# December 21, 2026: Started Bunan in Fusion: v1-v2 (12 Oct)
<!-- fabricate:entry 7221 -->

Started Bunan in Fusion 360 (12 Oct, v1-v2). Small 1lb combat robot, small but aluminium for strength: 6mm side rails (37x112mm, about 35g each) and a 2mm bottom plate. I CNC'd the first aluminium side rails for v1 and tapping threads in them was hard — that lesson stayed with the design. Early CAD also had the N20 mount, 1507 weapon motor body and 30mm wheels. This journal entry is dated today (21 Dec) because the Fabricate project and repo were only created today; the Fusion dates here are the real save dates. Hours are my real estimate, capped at 5h per entry.

![](https://fabricate.hackclub-assets.com/afe747e39e59806ddd3cd4b4b43352858b9d74d38909e64050a19cb19cd2c833/image-png/v01_2026-10-12.png)

**Total time spent: 4h**

# December 21, 2026 (entry 2): v3-v5: 7075 side armor, forks, N20 tests
<!-- fabricate:entry 7222 -->

Worked on v3-v5 (13-14 Oct). v4 note: "Add 7075 side armor and mounted fork pair" — so I added 7075 side armor and a mounted pair of 6mm forks (16x54mm) to get under opponents, plus the 2mm top plates. I also tested the plan with 600rpm N20 motors and a Malenki Nano, but they were not strong enough: the Malenki is made for robots of 150g or less, 1.8A per channel. That test is why the drive later changed to brushless Tangent Drive 1406 motors. Image is my Fusion preview of the v4 armor/forks revision. Entry logged today (21 Dec) for the October work, real hours only, max 5h.

![](https://fabricate.hackclub-assets.com/4d3e958a1f3aa59487cbeb47f221893f88bb9790df45b75dc3fde606f100b83a/image-png/armor-forks-preview.png)

**Total time spent: 5h**

# December 21, 2026 (entry 3): v6-v10 weapon drive, then v11-v14 repair
<!-- fabricate:entry 7223 -->

v6-v8 on 16-18 Oct, v9-v10 on 22-23 Oct: worked on the weapon drive and bottom/top plates. CAD has 2x 5mm 30x45mm steel weapon parts, GT2 belt with 34T/40T/45T idlers, 23mm motor pulley, 51x3mm axle and 6x3x3 bearing, 4x 30mm wheels, TPU 72D parts (2x 18x100mm "bruna" + 10x66mm motor spacer), parts guard and front spacer. Most parts are still set to Steel so Fusion says 1.9kg — I still need real materials to check under 454g. v11 (26 Oct) and v12 (29 Oct) broke and won't open. Today (21 Dec) I promoted v10 to v13, then Fusion auto-repair saved v14. Four sketches lost references but still work from cache. Image is my v10 CAD screenshot. Logged today for real October/December work, max 5h — no YouTube time counted.

![](https://fabricate.hackclub-assets.com/d14702cc7fbf7fbdcdbe8de274f67916386c84acd57e3d7e23805adc28350b95/image-png/bunan-v10-iso.png)

**Total time spent: 5h**

# December 21, 2026 (entry 4): 21 Dec: new brushless electronics + BOM
<!-- fabricate:entry 7224 -->

Today (21 Dec) I created the Fabricate project and GitHub repo, fixed Fusion (v10 promoted to v13, auto-repair saved v14), and decided the new electronics: 4S battery because the motors and weapon ESC can't take more than 4S; Repeat Tangent Drive 1406 drive motors; AM32 dual ESC plus ELRS receiver instead of the Catalyst (cheaper and works with the Pocket); Surpass 1507 weapon motor with GT2 belt drive. I made the wiring diagram (made with AI help — saying so honestly). BOM so far is EUR 271.66. I already own a charger, belts/pulleys and TPU 72D; I have no remote yet, so the RadioMaster Pocket ELRS is in the plan. Watching videos doesn't count — hours here are real work only, max 5h.

![](https://fabricate.hackclub-assets.com/683768115ab82f85e002b6e85d6fad5707abaf1fc2511d4164b1cc39ccbc4daf/image-png/wiring.png)

**Total time spent: 4h**
