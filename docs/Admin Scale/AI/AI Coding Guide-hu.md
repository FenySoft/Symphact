---
doc_id: symphact.admin-scale.ai-coding-guide
lang: hu
title_hu: AI kódolási útmutató
audience: human, ai-assistant
---

# AI kódolási útmutató

1. Olvasd el a skálaindexet, `CLAUDE.md`, roadmapet, érintett OSREQ/ADR-t és trust modelt.
2. Ne kezeld a visiont vagy roadmap jövőbeli fázisát implementált tényként.
3. Core maradjon platformfüggetlen; CFPU-specifikus művelet a Platform.Cfpu határon legyen.
4. Állapotmódosítás soros actor-kezelését és journal commit szemantikáját explicit módon írd le.
5. Az actor modellen belüli biztonsági korlátot ne állítsd hardveres garanciának .NET-en.
6. Obsivel-adapter csak akkor kerüljön ide, ha persistence API és atomicitás-szerződés megfelel; a backend ne szivárogjon Core-ba.
7. Rendelkezést csak jóváhagyott, konkrét munkára nyiss.
8. Actorok közötti kommunikációt aszinkron mailbox-üzenetként tervezz; ne használj közvetlen actor-hívást. Különítsd el az enqueue-t, feldolgozást, tartós commitot és választ.
9. Hot Code Swappinget kezeld célkövetelményként, ne jelenlegi képességként. Kódcserénél vizsgáld az aláírás-ellenőrzést, atomi aktiválást, state/mailbox migrációt, kompatibilitást, rollbacket és a trust modelt.
