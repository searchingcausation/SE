---
title: Domain-Driven Design (DDD)
aliases:
  - DDD
  - Domain-Driven Design
tags:
  - software-architecture
  - domain-driven-design
  - modular-monolith
  - python
  - ai-engineering
status: evergreen
---

# Domain-Driven Design (DDD)

> [!abstract] Kerngedanke
> **Domain-Driven Design hilft dabei, Software entlang fachlicher Zusammenhänge zu modellieren – statt ihre Grenzen ausschließlich aus technischen Schichten abzuleiten.** Fachsprache, Regeln und Verantwortlichkeiten bestimmen die Struktur.
>
> Diese Notiz vertieft besonders die Frage **„Wo ziehe ich Modul- und Servicegrenzen?“**. Grundlagen zu Packages und Coupling stehen in [[1. Codeorganisation - Grundlagen|Codeorganisation – Grundlagen]], technische Umsetzung in [[4. Feature-based Architecture|Feature-based Architecture]] und [[5. Modularer Monolith|Modular Monolith]].

## 1. Warum DDD? Ein Problem aus Document AI

Stell dir eine Anwendung vor, die Versicherungsdokumente verarbeitet:

1. Nutzer laden Dokumente hoch.
2. OCR und LLM extrahieren Felder.
3. Fachliche Regeln entscheiden, ob ein Fall automatisch verarbeitet werden darf.
4. Mitarbeiter prüfen problematische Fälle.

Ein rein technischer Schnitt in `ocr/`, `llm/`, `database/` erklärt noch nicht, **wem die fachliche Bedeutung** von „Dokument“, „Extraktion“, „Prüffall“ oder „Freigabe“ gehört.

> [!question] Die zentrale DDD-Frage
> Welche fachlichen Fähigkeiten gibt es, welche Begriffe bedeuten innerhalb dieser Fähigkeiten etwas Bestimmtes und welche Regeln müssen gemeinsam konsistent bleiben?

DDD hat zwei wesentliche Perspektiven:

| Perspektive | Fokus | Typische Konzepte |
|---|---|---|
| **Strategic Design** | Fachliche Grenzen *zwischen* Bereichen finden | Subdomains, Bounded Contexts, Context Map, Ubiquitous Language |
| **Tactical Design** | Fachlogik *innerhalb* eines Bereichs modellieren | Entity, Value Object, Aggregate, Repository, Domain Service, Domain Event |

**Wichtig:** DDD ist weder ein bestimmtes Verzeichnislayout noch ein Synonym für Clean Architecture oder Microservices. Es lässt sich mit diesen Ansätzen kombinieren.

---

## 2. Strategic Design: Wo verlaufen fachliche Grenzen?

### 2.1 Subdomains: Welche fachlichen Problemfelder gibt es?

Für unser Beispiel könnten wir unterscheiden:

- **Document Management:** Upload, Speicherung, Versionen, Metadaten.
- **Information Extraction:** Aus Dokumentinhalten strukturierte Daten gewinnen und Extraktionsqualität bewerten.
- **Case Review:** Prüfaufgaben zuweisen, Entscheidungen dokumentieren, Fälle freigeben.

Eine *Subdomain* ist ein Teilgebiet des Geschäftsproblems, unabhängig davon, wie wir den Code aufteilen.

Außerdem unterscheidet DDD häufig **Core**, **Supporting** und **Generic Subdomains**: Was schafft unsere eigentliche Differenzierung, was unterstützt sie, und was ist austauschbare Standardfähigkeit? Die Zuordnung ist eine Geschäftsentscheidung, keine technische Eigenschaft.

### 2.2 Bounded Context: Wo gilt welches Modell?

Ein **Bounded Context** ist die explizite Grenze, innerhalb der Begriffe und Regeln eine einheitliche Bedeutung haben.

Das Wort `Document` kann beispielsweise Unterschiedliches bedeuten:

| Context | „Dokument“ bedeutet hier … |
|---|---|
| Document Management | Gespeicherte Datei mit ID, MIME-Typ und Version |
| Information Extraction | Zu analysierender Inhalt mit Seiten und extrahierten Feldern |
| Case Review | Beweismittel, auf das sich ein Prüfentscheid bezieht |

Daraus folgt **nicht**, dass drei identische Datenkopien oder drei Microservices entstehen müssen. Verschiedene fachliche Modelle können im selben Deployment existieren und über explizite Schnittstellen Daten austauschen.

```mermaid
flowchart LR
  subgraph DM[Document Management Context]
    D[Document / FileVersion]
  end
  subgraph EX[Extraction Context]
    E[ExtractionJob / ExtractedField]
  end
  subgraph RV[Case Review Context]
    R[ReviewCase / Decision]
  end
  DM -->|DocumentReady + file reference| EX
  EX -->|ExtractionCompleted + result reference| RV
```

> [!important] Kontextgrenze ≠ Deploymentgrenze
> Ein Bounded Context ist zunächst eine **Modell- und Sprachgrenze**. Ob daraus ein Package, Modul oder eigenständiger Service wird, entscheiden Teamstruktur, Änderungsbedarf, Skalierung und Betrieb.

### 2.3 Ubiquitous Language: Dieselben Begriffe im Code und im Fachgespräch

Die **Ubiquitous Language** ist eine gemeinsam gepflegte Fachsprache zwischen Entwicklern und Domänenexperten – jeweils **innerhalb** eines Bounded Contexts.

Beispiel:

- `ExtractionCompleted` = Ein Extraktionslauf hat ein Ergebnis erzeugt.
- `ReviewApproved` = Ein Prüfer hat einen Prüfentscheid freigegeben.
- `DocumentUploaded` = Eine neue Dateiversion wurde aufgenommen.

Schlechte Namensgebung wäre eine unscharfe `process()`-Methode, die gleichzeitig Extraktionsqualität bewertet und einen Geschäftsfall freigibt. Beide Tätigkeiten haben unterschiedliche fachliche Bedeutungen.

### 2.4 Context Map: Wie arbeiten die Bereiche zusammen?

Sobald Kontexte feststehen, dokumentiert eine **Context Map** die Beziehungen zwischen ihnen: Wer liefert welche Daten? Wer ist von wem abhängig? Wo werden fremde Modelle übersetzt?

Für unsere Beispielanwendung:

```mermaid
flowchart TD
  DOC[Document Management] -->|DocumentReady event| EXT[Information Extraction]
  EXT -->|ExtractionResult DTO| AD[Translation / ACL]
  AD --> REV[Case Review]
```

`Case Review` sollte idealerweise nicht die internen `ExtractionJob`-Tabellen lesen. Eine bewusst definierte Schnittstelle oder Übersetzungsschicht (Anti-Corruption Layer, **ACL**) verhindert, dass fremde Fachmodelle unkontrolliert übernommen werden.

---

## 3. Tactical Design: Wie modelliert man einen Bounded Context?

Wir betrachten jetzt ausschließlich den **Case Review Context**. Hier wird entschieden, ob eine extrahierte Rechnung fachlich akzeptiert werden darf.

### 3.1 Entity: Identität bleibt trotz Zustandsänderung

Eine **Entity** besitzt eine fachliche Identität. Zwei Prüfaufgaben mit demselben Inhalt sind nicht automatisch dieselbe Prüfaufgabe.

```python
from dataclasses import dataclass
from enum import Enum

class ReviewStatus(str, Enum):
    OPEN = "open"
    APPROVED = "approved"

@dataclass
class ReviewCase:
    case_id: str
    status: ReviewStatus = ReviewStatus.OPEN

    def approve(self) -> None:
        if self.status != ReviewStatus.OPEN:
            raise ValueError("Nur offene Prüffälle dürfen freigegeben werden")
        self.status = ReviewStatus.APPROVED
```

Die `case_id` bestimmt die Identität; der Status kann sich ändern.

### 3.2 Value Object: Bedeutung durch Wert, nicht Identität

Ein **Value Object** wird durch seine Werte beschrieben und ist typischerweise unveränderlich.

```python
from dataclasses import dataclass
from decimal import Decimal

@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str

    def __post_init__(self) -> None:
        if len(self.currency) != 3:
            raise ValueError("Währung muss ein dreistelliger Code sein")
```

`Money(Decimal("149.99"), "EUR")` beschreibt einen Wert; wir müssen nicht jede Instanz mit einer ID versehen. Das Beispiel prüft nur das Format des Währungscodes, nicht seine tatsächliche Gültigkeit.

### 3.3 Aggregate: Eine Grenze für konsistente Änderungen

Ein **Aggregate** fasst fachliche Objekte zusammen, deren **Invarianten** gemeinsam geschützt werden müssen. Von außen werden Änderungen über die **Aggregate Root** vorgenommen.

Beispiel: Ein `ReviewCase` darf nur einmal abschließend entschieden werden; seine Entscheidung und sein Status müssen konsistent bleiben.

```python
from dataclasses import dataclass
from enum import Enum

class Status(str, Enum):
    OPEN = "open"
    APPROVED = "approved"
    REJECTED = "rejected"

@dataclass
class ReviewCase:
    case_id: str
    status: Status = Status.OPEN
    decided_by: str | None = None

    def decide(self, *, approve: bool, reviewer_id: str) -> None:
        if self.status != Status.OPEN:
            raise ValueError("Der Prüffall ist bereits entschieden")
        if not reviewer_id:
            raise ValueError("Ein Prüfer muss angegeben werden")
        self.status = Status.APPROVED if approve else Status.REJECTED
        self.decided_by = reviewer_id
```

`ReviewCase` ist hier die Aggregate Root. Ihr Methodenaufruf schützt die Regel, statt dass fremder Code Status und Entscheider beliebig setzt.

> [!tip] Aggregate nicht mit großen Objektbäumen verwechseln
> Ein Aggregate sollte **nur das bündeln, was zusammen konsistent sein muss**. OCR-Ergebnisse, Datei-Bytes und Prüfhistorien gehören nicht automatisch in ein einziges großes `Document`-Aggregate.

### 3.4 Repository: Fachlicher Zugriff auf Aggregates

Ein Repository stellt fachlich orientierte Lade- und Speichermethoden bereit. Ein Interface kann im Anwendungskern liegen, die SQL-Implementierung in der Infrastruktur.

```python
from typing import Protocol

class ReviewCaseRepository(Protocol):
    def get(self, case_id: str) -> ReviewCase: ...
    def save(self, case: ReviewCase) -> None: ...
```

Repository bedeutet nicht „jede SQL-Tabelle bekommt zwangsläufig eine eigene Repository-Klasse“. Häufig richtet es sich nach Aggregate Roots.

### 3.5 Application Service vs. Domain Service

Ein **Application Service** koordiniert einen Use Case, Transaktionen und Infrastrukturzugriffe. Ein **Domain Service** kapselt eine fachliche Operation, die sinnvollerweise keiner einzelnen Entity oder keinem Value Object gehört.

```python
class DecideReviewCase:
    def __init__(self, repository: ReviewCaseRepository):
        self.repository = repository

    def execute(self, case_id: str, reviewer_id: str, approve: bool) -> None:
        case = self.repository.get(case_id)
        case.decide(approve=approve, reviewer_id=reviewer_id)
        self.repository.save(case)
```

Der Use Case **orchestriert**; die Entity `ReviewCase` **erzwingt** die fachliche Regel. Für einfache Regeln genügt eine Entity-Methode; nicht jede Regel braucht einen separaten Domain Service.

In echten Anwendungen müssen konkurrierende Updates zusätzlich etwa durch optimistisches Locking oder Transaktionen geschützt werden; die In-Memory-Prüfung alleine verhindert kein gleichzeitiges Freigeben.

### 3.6 Domain Events: Was ist fachlich geschehen?

Ein **Domain Event** bezeichnet eine bereits eingetretene fachliche Tatsache.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class ReviewApproved:
    case_id: str
    reviewer_id: str
```

Nach einer Freigabe kann die Anwendung ein solches Event erzeugen. Andere Komponenten könnten dann Benachrichtigungen oder Folgeprozesse ausführen.

**Nicht verwechseln:** Ein Domain Event muss nicht sofort als Kafka-Nachricht veröffentlicht werden. Es kann zunächst vollständig innerhalb einer Anwendung verarbeitet werden. Für zuverlässige externe Veröffentlichung ist beispielsweise das Transactional-Outbox-Muster relevant; siehe [[Event-drive Architecture|Event-driven Architecture]].

---

## 4. Wie sieht das als Python-Projekt aus?

DDD schreibt keine Ordnerstruktur vor. Eine mögliche Umsetzung in einem modularen Monolithen sieht so aus:

```text
document_app/
├── document_management/            # Bounded Context
│   ├── domain/
│   ├── application/
│   └── infrastructure/
├── extraction/                     # Bounded Context
│   ├── domain/
│   ├── application/
│   └── infrastructure/
├── case_review/                    # Bounded Context
│   ├── domain/
│   │   ├── review_case.py          # Aggregate Root
│   │   ├── money.py                # Value Object
│   │   └── events.py               # Domain Events
│   ├── application/
│   │   ├── decide_case.py          # Use Case
│   │   └── ports.py               # Repository-Vertrag
│   ├── infrastructure/
│   │   └── sqlalchemy_repository.py
│   └── api/
│       └── routes.py
└── main.py                          # Composition Root
```

Dies kombiniert **fachliche Gruppierung** mit **internen Layern**:

- [[4. Feature-based Architecture|Feature-based Architecture]] legt zusammengehörige Fähigkeiten nebeneinander.
- [[3. Clean and Hexagonal Architecture|Clean & Hexagonal Architecture]] schützt fachliche Logik vor Infrastrukturdetails.
- [[5. Modularer Monolith|Modular Monolith]] ermöglicht fachliche Trennung innerhalb eines Deployments.
- DDD liefert die **fachlichen Kriterien**, nach denen wir diese Grenzen suchen.

> [!warning] Feature ≠ Bounded Context
> Ein Feature ist oft ein konkreter Anwendungsfall oder eine nutzerseitige Fähigkeit. Ein Bounded Context bezeichnet dagegen einen Bereich mit eigenem konsistentem Fachmodell. Ein Context kann mehrere Features enthalten; ein Feature kann auch über Context-Grenzen hinweg orchestriert werden.

---

## 5. Ein Schnitt, der zunächst plausibel wirkt – aber problematisch sein kann

Angenommen, du gruppierst alles nach Technologien:

```text
ocr/
llm/
database/
validation/
```

Eine neue Anforderung „Prüfer dürfen nur offene Fälle freigeben“ berührt dann möglicherweise beliebige `validation`- und `database`-Module, ohne dass ein klarer fachlicher Besitzer erkennbar ist.

Mit einem `case_review/`-Modul liegen die Entscheidungsregeln im passenden fachlichen Kontext; OCR und LLM sind **Datenlieferanten**, nicht die Besitzer der Freigabeentscheidung.

**Aber:** Wenn OCR und LLM eigenständige komplexe Betriebsfähigkeiten darstellen, können technologiezentrierte Infrastrukturpakete zusätzlich sinnvoll sein. DDD verbietet technische Module nicht.

## 6. Wann lohnt sich DDD – und wann nicht?

| Situation | Einschätzung |
|---|---|
| Umfangreiche Geschäftsregeln, unterschiedliche Begriffe, mehrere Fachabteilungen | DDD besonders hilfreich |
| Größerer Modular Monolith oder Microservices mit unklaren Service-Grenzen | Strategic DDD sehr wertvoll |
| AI-App mit Review, Audit, Freigaben und fachlichen Zuständen | DDD hilft, KI-Inferenz von fachlichen Entscheidungen zu trennen |
| Kleiner RAG-Prototyp mit einem Endpoint und kaum Fachregeln | Vollständiges taktisches DDD oft übertrieben |
| Reine Modelltrainingspipeline ohne komplexe Fachdomäne | Pipeline-/MLOps-Struktur meist wichtiger |

Du kannst **Strategic DDD nutzen, ohne** überall Entities, Aggregates und Repositories zu bauen.

---

## 7. Häufige Missverständnisse

| Missverständnis | Präzisere Einordnung |
|---|---|
| „Jedes Feature ist ein Bounded Context.“ | Feature- und Modellgrenzen können verschieden sein. |
| „Jeder Bounded Context muss ein Microservice sein.“ | Er kann auch ein Package in einem modularen Monolithen sein. |
| „Alle Daten müssen in einer großen Domain-Klasse landen.“ | Aggregate sollten klein genug bleiben, um gezielte Konsistenz zu ermöglichen. |
| „DDD bedeutet viel OOP und viele Interfaces.“ | Das Ziel ist das fachlich passende Modell, nicht maximale Abstraktion. |
| „Domain Events sind immer Kafka-Events.“ | Fachliche Ereignisse sind zunächst ein Modellkonzept; Messaging ist eine technische Option. |
| „Das LLM entscheidet über die Domäne.“ | Das LLM kann Informationen liefern; verbindliche Geschäftsregeln gehören in nachvollziehbare fachliche Logik. |

---

## 8. Übung: Grenzen selbst finden

Ein Document-AI-System soll:

1. Ein PDF mit einer neuen Versionsnummer speichern.
2. Rechnungsbetrag und Rechnungsnummer extrahieren.
3. Einen Prüfauftrag erzeugen, wenn die Extraktion unsicher ist.
4. Eine einmal getroffene Freigabe gegen spätere Änderungen schützen.

**Fragen:**

- Welche Bounded Contexts würdest du vermuten?
- Wem gehört die Regel „ein Fall darf nur einmal entschieden werden“?
- Ist die extrahierte Rechnungsnummer ein eigener Aggregate Root?
- Welches fachliche Event könnte nach der Freigabe entstehen?

> [!example]- Mögliche Lösung
> **Document Management**, **Extraction** und **Case Review** sind plausible Contexts. Die Einmal-Entscheidungsregel gehört in das `ReviewCase`-Aggregate des Review-Contexts. Eine Rechnungsnummer ist in diesem Szenario eher ein Feld oder Value Object, kein Aggregate Root mit eigener Identität und eigenem Lebenszyklus. Nach einer Freigabe könnte `ReviewApproved` entstehen. Andere Schnitte können sinnvoll sein, wenn Domänenexperten andere fachliche Grenzen beschreiben.

---

## 9. Entscheidungscheckliste für dein eigenes Projekt

- [ ] Kann ich die fachlichen Fähigkeiten benennen, ohne technische Tools zu nennen?
- [ ] Haben zentrale Begriffe innerhalb einer Grenze eine eindeutige Bedeutung?
- [ ] Ist festgelegt, welches Modul welche Geschäftsregel besitzt?
- [ ] Nutzen andere Kontexte öffentliche Verträge statt interne Tabellen/Klassen?
- [ ] Sind Konsistenzanforderungen und Aggregate-Grenzen bewusst gewählt?
- [ ] Sind Application-Orchestrierung und Fachregeln sinnvoll getrennt?
- [ ] Vermeiden wir taktische DDD-Abstraktionen, die dem Projekt keinen Nutzen bringen?

## 10. Zusammenfassung

> [!success] Fünf Merksätze
> 1. **DDD beginnt beim Fachproblem, nicht beim Klassenmodell.**
> 2. **Bounded Contexts sind Grenzen eines konsistenten Fachmodells.**
> 3. **Entities haben Identität; Value Objects sind durch ihre Werte definiert.**
> 4. **Aggregates schützen fachliche Invarianten bei Änderungen.**
> 5. **DDD ergänzt Feature-based, Clean Architecture und Modular Monolith – es ersetzt sie nicht.**

### Weiterführende Obsidian-Notizen

- [[Softwarearchitektur - Overview.md.md|Softwarearchitektur – Overview]]
- [[1. Architekturmuster - Overview|Architekturmuster – Overview]]
- [[1. Codeorganisation - Grundlagen|Codeorganisation – Grundlagen]]
- [[4. Feature-based Architecture|Feature-based Architecture]]
- [[5. Modularer Monolith|Modular Monolith]]
- [[3. Clean and Hexagonal Architecture|Clean & Hexagonal Architecture]]
- [[Event-drive Architecture|Event-driven Architecture]]
- [[4. Architecture Testing|Architecture Testing]]

### Weiterführende Quellen

- Eric Evans: *Domain-Driven Design: Tackling Complexity in the Heart of Software* (2003)
- Vaughn Vernon: *Implementing Domain-Driven Design* (2013)
- Martin Fowler: *Bounded Context*, *Aggregate*, *Value Object* (martinfowler.com)
