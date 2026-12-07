---
doc_id: symphact.admin-scale.index
lang: hu
scale_level: 0
scale_key: index
title_hu: Symphact Admin-Skála
status: draft
audience: human, ai-assistant
---

# Symphact Admin-Skála

## Cél

A skála a Symphact actor runtime és a későbbi actor-alapú OS célját, szabályait, terveit és átadható eredményeit rendezi az AiCorpex mintája szerint. Nem írja felül a `docs/roadmap-hu.md`, `docs/vision-hu.md`, `docs/trust-model-hu.md`, a CLI-CPU OSREQ-k és a tesztek autoritását.

## Skála térkép

1. [Célok](Goals-hu.md) · 2. [Célkitűzések](Purposes-hu.md) · 3. [Irányelvek](Policy-hu.md) · 4. [Tervek](Plans-hu.md) · 5. [Programok](Programs-hu.md) · 6. [Projektek](Projects-hu.md) · 7. [Rendelkezések](Orders-hu.md) · 8. [Ideális jelenetek](Ideal Scenes-hu.md) · 9. [Statisztikák](Statistics-hu.md) · 10. [Értékes végtermékek](Valuable Final Products-hu.md).

Kiegészítők: [Státusz és változások](Status and Revisions-hu.md), [AI kódolási útmutató](AI/AI Coding Guide-hu.md), gépi rekordok: `AI/Records.yaml`.

Keresztmetszeti cél: [Aszinkron üzenetküldés és Hot Code Swapping](Actor Messaging and Hot Code Swapping-hu.md).

## Státusz és bizonyíték

README/roadmap szerint a Core actor primitívek, supervision, .NET platform és memóriabeli persistence szeletek megvalósultak; a CAS persistence folyamatban, remoting és CFPU-integráció későbbi mérföldkő. A capability registry, hardware enforcement és hot code loading nem tekinthető késznek, ha ezt a kód, teszt és aktuális roadmap nem igazolja.

## Kapcsolat a testvérprojektekkel

CLI-CPU/CFPU: hardveres mailbox, core, memória, CST és trust chain szerződések. Obsivel: lehetséges tartós tárolómotor, külön projekt- és integrációs döntés. AiCorpex: actoros üzleti alkalmazás és valós workload. Egyik projekt README-je vagy víziója sem helyettesíti a másikban jóváhagyott döntést.
