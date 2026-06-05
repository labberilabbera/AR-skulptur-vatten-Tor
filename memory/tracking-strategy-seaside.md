---
name: tracking-strategy-seaside
description: AR-skulpturerna ska stå vid havet → SLAM opålitlig → markör-primär tracking, men placering ej bestämd (väntar på konstnär)
metadata:
  type: project
---

Skulpturerna ska placeras **vid havet** (mest öppet hav/himmel i kamerabild). Det
gör **world tracking (SLAM) opålitligt** — öppet vatten/himmel/sand ger inga fasta
features. Därför är den **frusna SLAM-varianten** (scene.attach efter scan, dagens
`world-anchor`) sannolikt FEL här: den driver iväg när SLAM inte har något att haka i.

**Beslutad inriktning:** för havsmiljö ska vi gå **markör-primärt** — behåll innehållet
kopplat till bildmålet kontinuerligt (ingen frysning), lågpassfiltrera markör-posen
(one-euro/lerp) för att dämpa jitter utan drift. Detta är INTE samma som den floppade
"hybriden" (som lät markören fäkta mot en fryst SLAM-pose och fick objektet att vandra
— återställd 2026-06-05, se commit 75cf69f). Här är markören enda referensen.

**Varför pausat:** markör- och skulpturplacering är **inte bestämd** (per 2026-06-05;
användaren ska kontakta konstnären). Placeringen avgör allt:
- Markören måste vara i kamerabild HELA tiden man ser skulpturen (på sockel/precis intill,
  frontal vy). Stor, **matt** (ej blank → sol-bländning), högkontrast, icke-repetitiv,
  stadigt monterad (vind får ej röra den).
- Öppet hav → ingen SLAM-fallback när markören lämnar bild → frontal tittarplats, ELLER
  flera markörer runt skulpturen om 360°-runtgång önskas.

**Nästa steg:** när placeringen är spikad → bygg markör-primärt läge i `world-anchor.ts`
och tuna på plats. Bekräftat av 8th Wall-docs att SLAM-efter-scan annars är best practice
(gäller feature-rik miljö, inte hav). Se [[[hybrid-tracking-floppade]]] om den finns.
