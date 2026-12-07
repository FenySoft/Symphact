---
doc_id: symphact.admin-scale.purposes
lang: hu
scale_level: 2
scale_key: purposes
title_hu: Célkitűzések
status: draft
audience: human, ai-assistant
---

# Célkitűzések

- Stabil, kis actor API fenntartása: spawn, üzenetküldés, FIFO feldolgozás és supervisor-életciklus.
- A scheduler, mailbox, platform/HAL és persistence szerződések szétválasztása.
- Determinisztikus tesztelhetőség és hibából való helyreállítás biztosítása.
- Capability-alapú hozzáférés, delegálás és visszavonás kidolgozása.
- Journal/snapshot/replay és tárolóplatform kialakítása actorállapot-visszaállításhoz.
- CLI-CPU-val közösen specifikálni a mailbox-, memória-, reset-, DMA- és actor-ref szerződéseket.
- Ugyanazon actor workload futtatása .NET referencia, szimulátor és később CFPU platformon.
- Kódcsere és elosztott futtatás csak biztonságos migrációs és kompatibilitási szerződéssel.
