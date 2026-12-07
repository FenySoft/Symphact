---
doc_id: symphact.admin-scale.actor-messaging-hot-swap
lang: hu
status: draft
audience: human, ai-assistant
---

# Aszinkron actor-üzenetküldés és Hot Code Swapping

## Cél

A Symphact actor-közi kommunikációja mindig mailboxon át történik. A send nem közvetlen függvényhívás: aszinkron módon átadja az immutable üzenetet, a fogadó actor a saját ütemezésekor feldolgozza, a válasz/hiba pedig újabb üzenet. Egy core több actor végrehajtását ütemezheti; az actor/core leképezés N:M, nem egy-az-egyhez. A mailbox platformabsztrakció később hardveres FIFO-ra képezhető.

Az actoronkénti state és végrehajtási kontextus core-on belüli elkülönítése, veremméret, ütemezési fairness, yield/preemption és aktorszám-korlát külön OS/hardver-szerződés. A jelenlegi `TDedicatedThreadScheduler` egy OS threadet ad actoronként tesztelési/reference célra; ez nem állítja, hogy a CFPU-n is minden actor külön core-on fut.

## Aszinkron üzenetprotokoll

- Az aktor feldolgozó ciklusa nem blokkolhat egy másik actor válaszára várva; a folytatást későbbi válaszüzenet indítja.
- A `Send`/post elfogadása csak a mailbox átvételéről szól, nem a feldolgozásról vagy tartós commitról.
- Üzenetek legyenek immutable, verziózott és platformfüggetlenül szerializálható típusok. Válaszhoz és hibához korrelációs azonosító kell.
- Az actor mailboxán belüli FIFO-sorrend definiálandó. Globális, több küldő közötti sorrendet a rendszer nem ígér külön protokoll nélkül.
- Korlátos mailboxnál a telítődés explicit aszinkron backpressure; üzenet nem veszhet el csendben. Retry/duplikáció és tartóssági szemantika még külön specifikálandó.
- .NET API támogathat awaitelhető küldőoldali completiont, de actor-kódon belül az `await` nem tarthat fenn rejtett blokkoló/részleges állapotot; a folytatás üzenetvezérelt maradjon.

## Hot Code Swapping

A roadmap Phase 4-ben szereplő Hot Code Loading/Swapping célja, hogy futó actor-rendszer leállítás nélkül frissíthesse egy vagy több actor implementációját. A kód actor-verzióhoz tartozik, a futtatási kontextus és az actor állapota a frissítés alatt elkülönülten kezelendő.

1. Az új actor-verzió immutable artifactként, aláírással és verzió/ISA/capability metaadattal érkezik. Betöltését dedikált, privilegizált control message kéri a trustelt loader aktortól; normál actor nem módosíthat futtatható kódot.
2. A runtime ellenőrzi a trust chain-t, visszavonást, engedélyezett képességeket és a célplatform kompatibilitását; ellenőrzés előtt nem futtatható.
3. Az új verzió stagingben indul vagy validálódik. Az aktiválás actor-határon atomi: egy üzenet teljes egészében régi vagy teljes egészében új kód alatt fut.
4. A state migration explicit, verziózott és hibánál visszagörgethető. A függő mailbox-üzeneteket kompatibilitási szabály vagy verziózott átalakító kezeli.
5. Supervisor/health döntés után a korábbi kódverzió megőrizhető rollbackhez. Hibás vagy aláíratlan csomag nem változtatja meg a futó actorokat.

## Státusz és nyitott kérdések

A jelenlegi Symphact .NET referencia-runtime pre-alpha; a README a hot code loadinget későbbi pályázatra halasztott tervezett képességként jelöli. Ez a dokumentum célirányt rögzítő draft, nem implementációs tény. Nyitott: `Tell`/`Request` API, ack rétegek, kézbesítési/retry garanciák, bounded mailbox protokoll, actor/core N:M scheduler, context-switch állapot és actoronkénti memória, actor-state formátum és migráció, in-flight üzenetek, több actor atomikus rolloutja, aláírás- és kulcsrotáció, revokáció, rollback és .NET–CFPU konformancia.
