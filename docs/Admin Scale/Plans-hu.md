---
doc_id: symphact.admin-scale.plans
lang: hu
scale_level: 4
scale_key: plans
title_hu: Tervek
status: draft
audience: human, ai-assistant
---

# Tervek

## Autoritatív terv

A részletes mérföldkövek a `docs/roadmap-hu.md` fájlban vannak. E skála összefoglalja a függőségi ívet, nem másolja a roadmap munkaóráit.

1. Core runtime és scheduler referencia stabilizálása.
2. Tartós journal/snapshot/replay és supervision recovery.
3. Remoting, szerializált üzenetek és capability registry.
4. Kernel-alapok: supervisor, scheduler, router, memória, capability.
5. Eszköz- és I/O actorok, storage service.
6. Kódfrissítés, actor migráció, backpressure, biztonsági ellenőrzés.
7. CFPU integrációs demonstráció, majd termékesítés és keményítés.
8. Aszinkron mailbox-szerződés stabilizálása, majd Hot Code Swapping terv és implementáció a roadmap Phase 4 céljaival összehangolva.

## Függőség

Hardver-integráció előtt a core platform határt, üzenetformátumot, actor-ref/CST-t és mailbox viselkedést a CLI-CPU aktuális specifikációival kell egyeztetni. Hot code update előtt kell state migration, rollback, trust-chain és kompatibilitási protokoll.
