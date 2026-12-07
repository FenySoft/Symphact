---
doc_id: symphact.admin-scale.goals
lang: hu
scale_level: 1
scale_key: goals
title_hu: Célok
status: draft
audience: human, ai-assistant
---

# Célok

## Cél

Capability-alapú actor runtime és OS létrehozása, ahol az állapottartó entitások elkülönített actorok, egymással aszinkron mailbox-üzenetekkel kommunikálnak, felügyeletük hibából való helyreállítást támogat, és a platform absztrakció később CFPU hardveres mailboxokra/core-okra képezhető le. A futó rendszer actor-kódja Hot Code Swappinggel cserélhető, ellenőrzött és aláírt csomagokból.

## Határ

A .NET referencia-platform szoftveres modell, nem hardveres izoláció bizonyítéka. A sokcore-os, hot-code-cserés, formálisan verifikált OS jövőbeli cél, nem a jelenlegi pre-alpha runtime kész képessége.
