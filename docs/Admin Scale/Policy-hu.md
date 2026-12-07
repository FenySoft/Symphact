---
doc_id: symphact.admin-scale.policy
lang: hu
scale_level: 3
scale_key: policy
title_hu: Irányelvek
status: draft
audience: human, ai-assistant
---

# Irányelvek

- Ne állíts shared-memory izolációt .NET hoston; ott ez runtime-konvenció és platformimplementáció.
- Core API ne függjön konkrét OS threadtől, .NET hosttól, tárolótól vagy CFPU MMIO-címtől.
- Üzenetek legyenek immutable, korlátozható és szerializálható szerződések.
- Actorok között az üzenetküldés aszinkron legyen; actor ne hívja közvetlenül egy másik actor kódját és ne blokkolja a saját feldolgozását a fogadó válaszára. Válasz is üzenetként érkezzen.
- A mailbox legyen korlátos vagy rendelkezzen megadott kapacitáskezeléssel; telítődésre explicit, aszinkron backpressure legyen. Az enqueue-elfogadás ne jelentsen feldolgozási/durability nyugtát.
- Egy actor feldolgozása soros; rendszer-szintű párhuzamosság actorok és partíciók között keletkezik.
- Üzenetfeldolgozás/állapot/journal atomi garanciáit dokumentáld; egyszerű mailbox nem jelent tartós kézbesítést.
- Capability referencia autoritását és visszavonását kód és teszt bizonyítsa; ne csak dokumentáció.
- Hot code loading, actor migration és remoting nem része a kész runtime-nak, amíg roadmap és teszt ezt nem igazolja.
- Hot Code Swapping cél: futó actor-kód cseréje leállás nélkül. Csak aláírt/engedélyezett verzió aktiválható; staging, atomi váltás, állapot- és mailbox-kompatibilitás, supervisor ellenőrzés és rollback szükséges. A pontos protokoll még specifikálandó.
- CFPU-követelményt OSREQ-n keresztül egyeztess; elavult/obsoleted OSREQ-t ne élessz újra.
- Obsivel backend bekötése csak külön adapterrel és persistence-szerződés vizsgálata után.
