---
title: Event-driven Architecture
aliases:
  - Event-driven Architecture
  - Ereignisgetriebene Architektur
  - EDA
tags:
  - software-architecture
  - architecture-patterns
  - event-driven
  - ai-engineering
status: evergreen
---

# Event-driven Architecture

> [!abstract] Kerngedanke
> In einer **Event-driven Architecture (EDA)** veröffentlichen Komponenten Ereignisse darüber, **was bereits passiert ist**. Andere Komponenten reagieren darauf, ohne dass der Absender sie direkt aufrufen muss.
>
> Beispiel: Nach abgeschlossener OCR wird `document.text_extracted` veröffentlicht; Highlighting oder Indexierung können darauf reagieren.

**Einordnung:** [[1. Architekturmuster - Overview|Architekturmuster – Overview]] · [[6. Microservices|Microservices]] · [[5. Modularer Monolith|Modular Monolith]]  
**Vorkenntnisse:** [[3. Coupling and Cohesion|Coupling & Cohesion]] · [[4. Dependency Injection|Dependency Injection]]  
**Nächste Themen:** [[Domain-Driven Design]] · [[2. Pipeline Architecture|Pipeline Architecture]] · [[4. Architecture Testing|Architecture Testing]]

---

## 1. Warum Events? Ein Vergleich

Bei einem synchronen Workflow ruft der Dokumentservice andere Komponenten nacheinander auf:

```mermaid
sequenceDiagram
    participant API
    participant D as DocumentService
    participant O as OCRService
    participant H as HighlightService
    API->>D: upload(pdf)
    D->>O: extract(pdf)
    O-->>D: extracted_text
    D->>H: highlight(text)
    H-->>D: highlights
    D-->>API: result
```

Das ist **nicht automatisch schlecht**: Für einen kleinen, schnellen Workflow ist diese Umsetzung häufig einfacher.

Bei einer eventgetriebenen Variante entsteht ein expliziter Zustandswechsel:

```mermaid
flowchart LR
    D[Document Service] -->|publishes: document.uploaded| B[(Event Broker)]
    B --> O[OCR Worker]
    O -->|publishes: document.text_extracted| B
    B --> H[Highlight Worker]
    B --> I[Indexing Worker]
```

> [!important] Zwei verschiedene Arten von Kopplung
> Events reduzieren die **direkte Aufrufkopplung**: Der Publisher muss seine Consumer nicht kennen. Trotzdem bleiben die Komponenten über Event-Schema, Bedeutung und zeitlichen Ablauf gekoppelt. Asynchronität beseitigt Kopplung nicht vollständig.

### Wann ist die asynchrone Verarbeitung hilfreich?

- OCR/LLM-Aufrufe dauern länger oder schwanken stark in der Latenz.
- Ein Ereignis soll mehrere unabhängige Folgeprozesse auslösen (Highlighting, Suche, Audit).
- Consumer sollen unabhängig skalieren oder temporäre Ausfälle abfangen können.
- Ein sofortiges Endergebnis innerhalb desselben HTTP-Requests ist nicht erforderlich.

**Trade-off:** Statt sofortiger Ergebnisse brauchst du typischerweise Job-IDs, Statusabfragen oder Benachrichtigungen sowie Fehler- und Wiederholungslogik.

---

## 2. Event, Command und Query unterscheiden

| Nachrichtentyp | Bedeutung | Beispiel | Erwartung |
|---|---|---|---|
| **Event** | Etwas **ist passiert** | `document.uploaded` | Null bis viele Interessenten können reagieren |
| **Command** | Jemand **soll etwas tun** | `ExtractDocument(document_id)` | Ein zuständiger Handler führt eine Aktion aus |
| **Query** | Jemand **möchte Daten lesen** | `GetDocumentStatus(id)` | Ergebnis wird zurückgegeben |

```text
Event:   DocumentUploaded  → Tatsache in der Vergangenheit
Command: ExtractDocument  → Aufforderung zu einer Aktion
Query:   GetDocumentStatus → Informationsabfrage
```

> [!tip] Benennung
> Events oft in der Vergangenheitsform (`InvoiceValidated`), Commands häufig imperativ (`ValidateInvoice`). Das ist eine Konvention, kein technisches Gesetz.

**Wichtige Abgrenzung:** Nur weil eine Nachricht über Kafka oder eine Queue läuft, ist sie nicht automatisch ein Event. Auch Commands können asynchron transportiert werden.

---

## 3. Queue vs. Publish/Subscribe vs. Event Log

### A. Queue – Arbeit verteilen

```mermaid
flowchart LR
    P[Producer] --> Q[(Work Queue)]
    Q --> W1[OCR Worker 1]
    Q --> W2[OCR Worker 2]
```

Mehrere Worker können sich Arbeit teilen. In einem typischen *Competing-Consumers*-Modell wird eine Nachricht innerhalb einer Consumer-Gruppe von einem Worker verarbeitet (bei Fehlern oder Wiederholungen ggf. erneut).

**Beispiel:** 10.000 Dokumente sollen parallel per OCR verarbeitet werden.

### B. Pub/Sub – mehrere unabhängige Reaktionen

```mermaid
flowchart LR
    P[Publisher] --> T[(Topic: text_extracted)]
    T --> H[Highlighting]
    T --> S[Search Index]
    T --> A[Audit]
```

Alle interessierten Subscriber können dieselbe fachliche Information erhalten. Die konkrete Zustellsemantik hängt vom Broker und der Subscription-Konfiguration ab.

### C. Persistentes Event Log – Ereignisse erneut lesen

Kafka speichert Records in partitionierten Topics mit konfigurierbarer Retention. Consumer-Gruppen verfolgen ihre Position über Offsets; verschiedene Gruppen können dasselbe Topic unabhängig lesen.

```mermaid
flowchart LR
    T[(Kafka Topic)] --> G1[Consumer Group: Highlighting]
    T --> G2[Consumer Group: Indexing]
```

**Achtung:** Kafka ist nicht einfach eine „Queue mit mehreren Empfängern“. Partitionierung, Reihenfolge, Consumer Groups, Retention und Offsets sind zentrale Konzepte.

| Anforderung | Naheliegende Technik |
|---|---|
| Hintergrundjobs verteilen | Work Queue, z. B. SQS |
| Ein Event an mehrere Systeme senden | SNS + SQS, EventBridge oder Kafka |
| Persistente Event-Streams mit Replay | Kafka |

Das sind Beispiele, keine allgemeingültige Produktauswahl. Auch SQS, SNS, EventBridge und Kafka unterscheiden sich in Zustellung, Filterung, Operationsaufwand und Skalierung.

---

## 4. Durchgehendes Beispiel: Document AI

### Ausgangslage

Ein Nutzer lädt ein PDF hoch. Anschließend sollen OCR, Highlighting und Indexierung ablaufen. Der Nutzer erhält zunächst eine `document_id` und sieht den Fortschritt über einen Status-Endpunkt.

```mermaid
flowchart TD
    API[POST /documents] --> D[Document Service]
    D --> DB[(Document DB)]
    D --> E1[Event: document.uploaded]
    E1 --> O[OCR Worker]
    O --> E2[Event: document.text_extracted]
    E2 --> H[Highlight Worker]
    E2 --> I[Index Worker]
    H --> E3[Event: document.highlighted]
    I --> E4[Event: document.indexed]
    E3 --> S[Status / Projection]
    E4 --> S
```

### Event-Vertrag

Events sollten die zur Verarbeitung nötigen Informationen transportieren, ohne riesige PDFs oder vertrauliche Rohdaten unnötig durch den Broker zu schicken.

```json
{
  "event_id": "e-8472",
  "event_type": "document.text_extracted",
  "event_version": 1,
  "occurred_at": "2026-10-24T12:00:00Z",
  "document_id": "doc-123",
  "text_object_key": "documents/doc-123/ocr.txt",
  "correlation_id": "request-456"
}
```

Das ist ein **illustratives Schema**; IDs und Zeitstempel sind Beispiele. Ein Object-Storage-Key erlaubt es dem Consumer, große Textdaten bei Bedarf gezielt nachzuladen. Zugriffskontrollen bleiben erforderlich.

### Event-Handler in Python

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class TextExtracted:
    event_id: str
    document_id: str
    text_object_key: str


class HighlightHandler:
    def __init__(self, text_store, highlighter, repository):
        self.text_store = text_store
        self.highlighter = highlighter
        self.repository = repository

    def handle(self, event: TextExtracted) -> None:
        text = self.text_store.load(event.text_object_key)
        highlights = self.highlighter.generate(text)
        self.repository.save(event.document_id, highlights)
```

Hier wird bewusst **kein konkretes Broker-SDK** in die fachliche Logik eingebaut: Ein SQS-, Kafka- oder EventBridge-Adapter kann die Nachricht empfangen, validieren und an `handle()` übergeben.

> [!note] Designentscheidung
> Bei einem einfachen System kann der Handler auch direkt Teil eines Workers sein. Separate Handler und Brokeradapter lohnen sich besonders, wenn Testbarkeit und Austauschbarkeit wichtig werden.

---

## 5. Das zentrale Problem: Zustellung ist nicht dasselbe wie Verarbeitung

Eine Nachricht kann mehrfach geliefert werden – beispielsweise, weil ein Worker den Effekt bereits ausgeführt hat, aber vor dem Acknowledgement abstürzt.

```mermaid
sequenceDiagram
    participant B as Broker
    participant W as Worker
    participant DB as Database
    B->>W: event-123
    W->>DB: Ergebnis speichern
    DB-->>W: OK
    Note over W: Crash vor Ack
    B->>W: event-123 erneut
```

### Idempotenz

**Idempotent** heißt: Eine wiederholte Verarbeitung derselben Nachricht erzeugt keine unerwünschten zusätzlichen fachlichen Effekte.

```python
class HighlightHandler:
    def __init__(self, processed_events, highlighter, repository):
        self.processed_events = processed_events
        self.highlighter = highlighter
        self.repository = repository

    def handle(self, event):
        # Konzept: Prüfen + Markieren müssen atomar mit dem
        # fachlichen DB-Effekt erfolgen, sonst entsteht ein Race.
        with self.repository.transaction() as tx:
            if tx.event_already_processed(event.event_id):
                return
            highlights = self.highlighter.generate(event.document_id)
            tx.save_highlights(event.document_id, highlights)
            tx.mark_event_processed(event.event_id)
```

**Nuance:** Das Beispiel schützt eine Datenbankänderung, aber nicht automatisch vor einem **doppelten externen LLM-Aufruf** vor dem Commit. Wenn auch dessen Kosten oder externe Effekte problematisch sind, brauchst du zusätzlich geeignete Zustandsübergänge, Caching oder providerseitige Idempotenzmechanismen (soweit unterstützt).

Weitere mögliche Techniken sind eindeutige Constraints, Upserts oder fachliche Idempotency Keys.

### Retries und Dead-Letter Queues (DLQ)

```mermaid
flowchart LR
    E[Message] --> W[Worker]
    W --> Q{Success?}
    Q -->|Yes| ACK[Acknowledge]
    Q -->|Temporary error| R[Retry + Backoff]
    R --> W
    Q -->|Repeated failure| D[Dead-Letter Queue]
```

- **Retry** bei temporären Fehlern, etwa Netzwerkproblemen oder Rate Limits.
- **Backoff mit Jitter** verhindert, dass viele Worker gleichzeitig erneut anfragen.
- **DLQ** für Nachrichten, die nach definierten Versuchen nicht verarbeitet werden konnten.
- **Poison Messages** (z. B. ungültiges Schema) sollten nicht endlos wiederholt werden.

---

## 6. Konsistenz: Datenbank und Event zuverlässig verbinden

### Problem: Dual Write

```python
repository.save_document(document)
event_bus.publish(DocumentUploaded(document.id))
```

**Was passiert, wenn der Prozess zwischen diesen beiden Aufrufen abstürzt?** Das Dokument wurde gespeichert, aber niemand erfährt vom Upload.

### Transactional Outbox Pattern

Die fachliche Änderung und ein Outbox-Eintrag werden **innerhalb derselben Datenbanktransaktion** gespeichert. Ein separater Publisher veröffentlicht die Outbox-Ereignisse.

```mermaid
flowchart LR
    A[Application] --> TX[(DB Transaction)]
    TX --> D[Document Record]
    TX --> O[Outbox Record]
    O --> P[Outbox Publisher]
    P --> B[(Broker)]
```

```python
with database.transaction() as tx:
    tx.insert_document(document)
    tx.insert_outbox_event({
        "event_type": "document.uploaded",
        "document_id": document.id,
    })
```

Das verhindert die Lücke zwischen dem Datenbank-Commit und dem Aufzeichnen des Events. **Doppelte Publikation bleibt möglich**, daher benötigen Consumer weiterhin Idempotenz.

### Eventual Consistency

Highlighting und Suchindex können einige Sekunden hinter dem Dokumentstatus zurückliegen. Das System ist dann **eventually consistent**.

> [!warning] Fachliche Frage
> Ist es akzeptabel, dass ein Nutzer sein Dokument bereits sieht, während Highlights noch fehlen? Wenn nein, brauchst du eine andere Interaktions- oder Konsistenzstrategie – nicht automatisch „mehr Events“.

---

## 7. Reihenfolge, Partitionierung und Versionierung

### Reihenfolge

Globale Reihenfolge über ein verteiltes System ist oft teuer oder nicht garantiert. Bei Kafka ist die Reihenfolge **innerhalb einer Partition** relevant. Wenn Ereignisse eines Dokuments in Reihenfolge verarbeitet werden müssen, bietet sich `document_id` als Partition Key an; das allein löst jedoch keine Versions- oder Mehrproducer-Probleme.

### Schema-Versionierung

```json
{
  "event_type": "document.text_extracted",
  "event_version": 2,
  "document_id": "doc-123",
  "language": "de",
  "text_object_key": "documents/doc-123/ocr.txt"
}
```

Beim Ändern von Events auf **Backward Compatibility** achten: neue optionale Felder sind meist leichter zu handhaben als das Umbenennen oder Entfernen vorhandener Felder. Besonders bei langlebigen Topics können alte und neue Consumer parallel laufen.

### Events sind öffentliche Verträge

Nicht direkt interne ORM-Objekte oder Datenbankschemas serialisieren. Definiere bewusst, welche fachlichen Informationen du nach außen veröffentlichst.

---

## 8. Event-driven Architecture ist nicht Event Sourcing

| Konzept | Zweck |
|---|---|
| **Event-driven Architecture** | Komponenten reagieren auf Ereignisse |
| **Event Sourcing** | Der maßgebliche Zustand wird aus einer Folge gespeicherter Domain Events rekonstruiert |
| **CQRS** | Schreib- und Lesemodelle werden getrennt |

EDA funktioniert **ohne** Event Sourcing oder CQRS. Diese Muster sind optional und lösen andere Probleme.

Ebenso wichtig: Eine Event-driven Architecture lässt sich sowohl innerhalb eines **Modular Monolith** (interner Event Bus) als auch über **Microservices** (externer Broker) einsetzen.

---

## 9. Wann würde ich Events einsetzen – und wann nicht?

| Situation | Tendenz |
|---|---|
| Nutzer braucht sofort ein einfaches Ergebnis | Synchroner API-/Funktionsaufruf |
| OCR dauert lange und kann asynchron erfolgen | Queue + Worker |
| Mehrere unabhängige Systeme reagieren auf „Text extrahiert“ | Pub/Sub / Events |
| Ein einzelner Python-Prozess mit wenigen Verarbeitungsschritten | Zunächst direkter Workflow |
| Unabhängige Skalierung und robuste Entkopplung nötig | Event-driven ernsthaft prüfen |
| Strikte sofortige Konsistenz über mehrere Systeme erforderlich | EDA allein löst das Problem nicht |

**Häufiger Fehler:** Eine einfache lineare Dokument-Pipeline unnötig über viele Topics und Consumer verteilen. Das erhöht Observability-, Debugging- und Betriebsaufwand erheblich.

### Architektur-Checkliste

- [ ] Ist dies wirklich ein Event (Vergangenheit) oder eigentlich ein Command?
- [ ] Wer besitzt das Event-Schema und dessen Versionierung?
- [ ] Ist der Consumer gegen doppelte Zustellung abgesichert?
- [ ] Sind Timeouts, Retries, Backoff und DLQ geregelt?
- [ ] Sind Datenbankänderung und Event-Erzeugung konsistent (z. B. Outbox)?
- [ ] Brauchen Events eine definierte Reihenfolge oder Partitionierung?
- [ ] Gibt es Korrelation/Tracing über Servicegrenzen hinweg?
- [ ] Ist Eventual Consistency für den Anwendungsfall akzeptabel?
- [ ] Werden personenbezogene Dokumentinhalte in Events minimiert und geschützt?

---

## 10. Mini-Übung: Den richtigen Kommunikationsstil wählen

Dein Document-AI-System hat drei neue Anforderungen:

1. Nach Upload muss innerhalb von 200 ms eine `document_id` zurückkommen; OCR dauert bis zu 40 Sekunden.
2. Nach OCR sollen Highlighting und Suchindex unabhängig voneinander starten.
3. Für eine kleine interne Hilfsfunktion soll ein Betrag formatiert werden.

> [!example]- Mögliche Lösung
> 1. Asynchronen OCR-Job über eine Queue starten und direkt eine ID zurückgeben.
> 2. Nach erfolgreicher OCR `document.text_extracted` publizieren; Highlighting und Indexierung abonnieren es unabhängig.
> 3. Normalen synchronen Funktionsaufruf verwenden. Eine Event-Infrastruktur wäre dafür unnötig.

---

## 11. Merksätze

> [!summary] Das Wichtigste
> - **Events beschreiben Tatsachen**, Commands fordern Aktionen an.
> - **Queue** verteilt Arbeit; **Pub/Sub** informiert mehrere unabhängige Consumer.
> - Events reduzieren direkte Aufrufkopplung, schaffen aber **Schema- und Zeitkopplung**.
> - **At-least-once** ist in der Praxis häufig; Consumer brauchen deshalb Idempotenz.
> - **Outbox** schützt vor verlorenen Events beim Datenbank-Commit; Consumer müssen trotzdem Duplikate behandeln.
> - **EDA ≠ Event Sourcing** und **EDA ≠ Microservices**.
> - Beginne mit synchroner Verarbeitung, solange sie die Anforderungen einfach und zuverlässig erfüllt.

### Weiterführende Obsidian-Notizen

- [[1. Architekturmuster - Overview|Architekturmuster – Overview]]
- [[5. Modularer Monolith|Modular Monolith]]
- [[6. Microservices|Microservices]]
- [[Domain-Driven Design]]
- [[2. Pipeline Architecture|Pipeline Architecture]]
- [[4. Architecture Testing|Architecture Testing]]
