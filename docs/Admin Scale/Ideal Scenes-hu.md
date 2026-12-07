---
doc_id: symphact.admin-scale.ideal-scenes
lang: hu
scale_level: 8
scale_key: ideal-scenes
title_hu: Ideális jelenetek
status: draft
audience: human, ai-assistant
---

# Ideális jelenetek

- Fejlesztő ír egy stateful actort, és ugyanaz az immutable üzenetsor determinisztikus eredményt ad a reference schedulerben.
- Actor hiba esetén supervisor helyreállít; tartós módban a journalból visszaállítás nem veszít commitolt állapotot.
- Az AiCorpex domain actorai csak üzenetszerződésen át kommunikálnak a persistence actorokkal; egyetlen Actor API-hoz sem szivárog át storage-specifikus kulcs.
- A workload .NET platformon fejleszthető, szimulátorral validálható, majd CFPU platformon ugyanazon szemantika szerint fut.
- Actor kód csak ellenőrzött, aláírt csomagból frissül, állapotmigrációval és rollbackkel; ez jelenleg céljelenet, amíg nincs kész feature.
- Terhelés alatt a scheduler és mailbox korlátai mérhetők, és backpressure megakadályozza a korlátlan sorfelhalmozódást.
- Actor üzenetküldése nem blokkolja a küldő aktort; fogadási, feldolgozási vagy hibaválasz külön üzenetben érkezik, megőrizve a dokumentált sorrendet és kézbesítési garanciát.
- Futó rendszer új, aláírt actor-verziót tölthet be és atomikusan aktiválhat. A régi vagy új kód fut az actor teljes üzenetfeldolgozása alatt; kompatibilis állapot és függő üzenetek megmaradnak, rollback lehetséges.
