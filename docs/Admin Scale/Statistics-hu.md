---
doc_id: symphact.admin-scale.statistics
lang: hu
scale_level: 9
scale_key: statistics
title_hu: Statisztikák
status: draft
audience: human, ai-assistant
---

# Statisztikák

- Aktorok száma, üzenet/second, p50/p95/p99 mailbox latency.
- Mailbox mélység, telítettség, eldobás és backpressure arány.
- Scheduler fairness, aktív actor/core és core kihasználtság.
- Aktor/core arány, context switch, actor-state/stack memória, async send–reply késleltetés és mailbox telítettség.
- Restart, recovery, replay sebesség és elveszett/duplikált üzenetek száma.
- Snapshot/journal commit késleltetés és tartóssági hibaarány.
- .NET és szimulátor/CFPU platform közti szemantikai eltérések.
- Capability elutasítások, kódfrissítési siker/rollback, ha e funkciók elkészülnek.
- Hot Code Swapping validálási/aktiválási idő, update hiba, actoronkénti downtime és visszaállási siker.

Minden méréshez workload, platform, verzió, konfiguráció és eredményfájl kell; becslés nem mérés.
