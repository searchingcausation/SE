---
title: Softwarearchitektur – Overview
aliases:
  - Softwarearchitektur – Overview
  - Software Architecture
  - Softwarearchitektur Überblick
tags:
  - software-engineering
  - software-architecture
type: overview
---

# Softwarearchitektur – Overview

> [!abstract] Grundidee
> **Softwarearchitektur beschreibt die wesentlichen Bausteine eines Softwaresystems, ihre Verantwortlichkeiten, Schnittstellen und Abhängigkeiten.** Gute Architektur hilft, ein System verständlich, veränderbar, testbar und betreibbar zu halten.

## 1. Softwarearchitektur vs. Software Engineering

**Software Engineering** umfasst die systematische Entwicklung und Wartung von Software. **Softwarearchitektur ist ein Teil davon:** Sie beantwortet die Frage, wie wir das System gestalten – seine Bausteine, Grenzen, Beziehungen, Laufzeitstruktur und Datenhaltung.

| Bereich | Leitfrage | Themen |
|---|---|---|
| **Softwarearchitektur** | Wie gestalten wir das System? | Modularisierung, Codeorganisation, Abhängigkeitsstruktur, Deployment & Systemstruktur, Kommunikation & Verarbeitung, Datenarchitektur |
| **Weitere Engineering-Disziplinen** | Wie entwickeln und sichern wir das System? | Requirements Engineering, Testing & Quality Assurance, Software Design & Clean Code, CI/CD, Version Control, Monitoring & Operations |

Die Bereiche greifen ineinander: Anforderungen und Qualitätsziele prägen die Architektur; Tests prüfen ihre Regeln; Erfahrungen aus dem Betrieb führen zu Anpassungen. Software Design und Codeorganisation überschneiden sich ebenfalls mit Architektur. Nicht jede lokale Codeentscheidung ist deshalb schon eine Architekturentscheidung – entscheidend ist ihre Bedeutung für das Gesamtsystem.

```mermaid
flowchart TB
    SE[Software Engineering: systematische Entwicklung und Wartung]
    SE --> SA[Softwarearchitektur: Wie gestalten wir das System?]
    SE --> EN[Weitere Engineering-Disziplinen]
    SA --> A[Modularisierung]
    SA --> B[Codeorganisation]
    SA --> C[Abhängigkeitsstruktur]
    SA --> D[Deployment und Systemstruktur]
    SA --> E[Kommunikation und Verarbeitung]
    SA --> F[Datenarchitektur]
    EN --> R[Requirements Engineering]
    EN --> T[Testing und Quality Assurance]
    EN --> S[Software Design und Clean Code]
    EN --> CI[CI/CD]
    EN --> VC[Version Control]
    EN --> O[Monitoring und Operations]
```

### 1.1 Sechs Dimensionen von Softwarearchitektur

| Dimension | Zentrale Fragestellung | Beispiele |
|---|---|---|
| **A. Modularisierung** | In welche logischen Einheiten zerlegen wir das System, welche Verantwortlichkeiten besitzen diese und was kapseln sie? | Feature-based, Domain-based, Layer-based, Component-based |
| **B. Codeorganisation** | Wie bilden wir diese logischen Einheiten und ihre internen Verantwortlichkeiten in der physischen Codestruktur ab? | Package by Feature, Package by Layer, Vertical Slice |
| **C. Abhängigkeitsstruktur** | Welche Komponenten dürfen aufeinander zugreifen, in welche Richtung verlaufen Abhängigkeiten und über welche Schnittstellen erfolgen Zugriffe? | Clean Architecture, Hexagonal Architecture, Onion Architecture |
| **D. Deployment & Systemstruktur** | Wie werden die logischen Einheiten zu ausführbaren und deploybaren Systemen zusammengefasst? | Monolith, Modular Monolith, Microservices |
| **E. Kommunikation & Verarbeitung** | Wie interagieren die Komponenten zur Laufzeit und wie werden Daten und Kontrollflüsse verarbeitet? | Request/Response, Event-driven, Message Queues, Pipeline |
| **F. Datenarchitektur** | Wie werden Daten modelliert, gespeichert, verwaltet und zwischen Komponenten geteilt? | Shared Database, Database per Service, CQRS, Event Sourcing |

**Modularisierung steht bewusst zuerst:** Konzeptionell definieren wir zunächst logische Einheiten und ihre Verantwortlichkeiten, bevor wir sie im Quellcode abbilden. In der Praxis werden diese Entscheidungen iterativ verfeinert; die Reihenfolge ist kein starres Vorgehensmodell.

> [!important] Modulgrenze und Ordnerstruktur unterscheiden
> **Modularisierung** legt beispielsweise fest, dass `Documents` Dokumente verwaltet und `Extraction` deren Inhalte extrahiert. **Codeorganisation** entscheidet, ob der zugehörige Code etwa unter `documents/` und `extraction/` oder in technischen Schichtordnern liegt. Ein Ordner allein schafft noch keine gekapselte Modulgrenze; dazu gehören klare Verantwortlichkeiten, Schnittstellen und eingehaltene Abhängigkeitsregeln.

### 1.2 Die sechs Dimensionen als mentales Modell

| Dimension | Merksatz als Frage |
|---|---|
| **A. Modularisierung** | Was sind unsere logischen Bausteine? |
| **B. Codeorganisation** | Wo befindet sich welcher Code? |
| **C. Abhängigkeitsstruktur** | Wer darf auf wen zugreifen? |
| **D. Deployment & Systemstruktur** | Was wird gemeinsam ausgeführt und deployt? |
| **E. Kommunikation & Verarbeitung** | Wie arbeiten die Bausteine zur Laufzeit zusammen? |
| **F. Datenarchitektur** | Wo liegen die Daten und wem gehören sie? |

Die Dimensionen sind eine **Orientierungshilfe, keine strikt getrennten Kategorien**. Ein Muster kann mehrere Dimensionen beeinflussen: Layered betrifft etwa Verantwortlichkeiten und Abhängigkeiten; Vertical Slice bündelt Code und Logik entlang eines Use Cases. AI-Architektur wendet diese Dimensionen auf Modelle, Prompts und AI-Workflows an. Architekturpraxis begleitet ihre Gestaltung und Absicherung.

**Vertiefung:** [[1. Architekturmuster - Overview|Architekturmuster – Overview]] ordnet die Ansätze den sechs Dimensionen zu und erläutert ihre Kombination.

## 2. Anschauliches Beispiel: Document AI

Eine Anwendung nimmt ein PDF entgegen, führt OCR aus, extrahiert mit einem LLM Informationen und liefert validierte Ergebnisse zurück.

```mermaid
flowchart LR
    U[Client] --> API[FastAPI]
    API --> W[Document Workflow]
    W --> OCR[OCR Adapter]
    OCR --> T[AWS Textract]
    W --> LLM[LLM Adapter]
    LLM --> B[Bedrock]
    W --> V[Domain-Validierung]
    V --> API
```

**Sechs Fragen an dasselbe System:**

- **A. Modularisierung:** Welche Verantwortung tragen Documents, Extraction und Highlighting? Welche Details kapselt jedes Modul?
- **B. Codeorganisation:** Liegt der Code unter `documents/`, `extraction/` und `highlighting/`? Wie sind Domain, Use Cases und Adapter darin angeordnet?
- **C. Abhängigkeitsstruktur:** Welche öffentlichen Modulverträge dürfen andere Module nutzen? Hängt die Extraktionslogik von einem LLM-Port statt direkt vom Bedrock-SDK ab?
- **D. Deployment & Systemstruktur:** Werden die Module als modularer Monolith gemeinsam deployt oder als unabhängige Services?
- **E. Kommunikation & Verarbeitung:** Läuft PDF → OCR → LLM → Validierung synchron im Request oder als Hintergrund-Pipeline über eine Queue?
- **F. Datenarchitektur:** Wo liegen PDFs, Jobzustände und Extraktionsergebnisse? Welches Modul verantwortet welche Daten und wie erhalten andere Module Zugriff?

**Ergänzende Engineering-Fragen:** Welche Anforderungen und Qualitätsziele gelten? Wie testen und evaluieren wir die Extraktion, versionieren Prompts, liefern Änderungen aus und erkennen Fehler im Betrieb?

## 3. Typische Architekturmuster – knapp eingeordnet

| Muster | Kernidee | Wann relevant? |
|---|---|---|
| **Layered** | Trennung nach technischen Verantwortlichkeiten (API, Service, Domain, Infrastructure) | Verständlicher Startpunkt |
| **Feature-based** | Fachlich zusammengehöriger Code wird gruppiert | Viele Features, größere Codebasis |
| **Clean / Hexagonal** | Fachlicher Kern von Infrastruktur entkoppelt, z. B. per Ports & Adapters | Mehrere externe Provider, hohe Testbarkeit |
| **Modular Monolith** | Ein Deployment, intern klar getrennte Module | Häufig guter Standard für wachsende Anwendungen |
| **Microservices** | Unabhängig deploybare Services | Eigenständige Teams oder unterschiedliche Skalierungsanforderungen |
| **Event-driven** | Asynchrone Kommunikation durch Ereignisse | Lange Jobs, lose gekoppelte Verarbeitung |
| **Pipeline / Workflow** | Verarbeitung als definierte bzw. zustandsabhängige Schritte | ETL, ML, RAG, agentische Workflows |

> [!tip] Kombinierbar statt exklusiv
> Ein **modularer Monolith** kann **featurebasiert** organisiert sein, innerhalb der Features **Clean-Architecture-Prinzipien** nutzen und eine **OCR→LLM-Pipeline** ausführen.

## 4. Querschnittsthemen

Architektur umfasst nicht nur die Struktur von Code. Bei produktiven AI-Systemen müssen unter anderem **Testing & Evaluation**, **Security & Guardrails**, **Observability**, **Konfiguration**, **CI/CD**, **Deployment**, **Performance**, **Kosten** und **Fehlerbehandlung** mitgedacht werden.

Die Umsetzung dieser Querschnittsthemen ist unter [[1. Architekturpraxis - Overview.md.md|Architekturpraxis – Overview]] gebündelt. Die Sammlung konzentriert sich auf **Softwarearchitektur und Engineering-Praxis für Python-/AI-Anwendungen**; sie ist kein vollständiger Lehrplan aller Software-Engineering-Disziplinen.

## 5. Was brauche ich, und wo gehört es hin?

Die Tabelle verbindet Verantwortlichkeiten mit möglichen Ablageorten. Pfade sind Beispiele relativ zum Projekt-Repository; Anwendungsdateien liegen hier unter `src/document_app/`. Kleine Projekte können mehrere Rollen in einer Datei bündeln.

| Verantwortung | Typischer Ablageort | Zuständige Vertiefung |
|---|---|---|
| HTTP-Anfragen und Antworten | `src/document_app/api/` oder `<feature>/api.py` | [[2. Layered Architecture\|Layered Architecture]] |
| Fachregeln und fachliche Datenmodelle | `<feature>/domain.py` bzw. `<feature>/domain/` | [[Domain-Driven Design]] |
| Einen Use Case ausführen | `<feature>/service.py` bzw. `<feature>/application/` | [[3. Clean and Hexagonal Architecture\|Clean & Hexagonal Architecture]] |
| Mehrere Features koordinieren | `src/document_app/workflows/` | [[2. Pipeline Architecture\|Pipeline Architecture]] |
| Öffentliche Modulverträge und benötigte Schnittstellen | `<feature>/public.py`, `<feature>/ports.py` | [[5. Modularer Monolith\|Modular Monolith]], [[3. Clean and Hexagonal Architecture\|Clean & Hexagonal Architecture]] |
| Externe APIs und Persistenz anbinden | `<feature>/adapters/`; Repository-Vertrag beim Konsumenten | [[3. Clean and Hexagonal Architecture\|Clean & Hexagonal Architecture]] |
| Komponenten erzeugen und verbinden | `src/document_app/main.py` oder `dependencies.py` | [[4. Dependency Injection\|Dependency Injection]] |
| Hintergrundjobs und Wiederaufnahme | `src/document_app/workers/`; Jobzustand in dauerhaftem Speicher | [[Event-drive Architecture\|Event-driven Architecture]], [[6. Resilience Patterns\|Resilience Patterns]] |
| Fehler übersetzen und behandeln | Feature-nahe Exceptions; HTTP-/Worker-Grenzen | [[5. Error Handling\|Error Handling]] |
| Tests und Architekturregeln | `tests/unit/`, `tests/integration/`, `tests/architecture/` | [[4. Architecture Testing\|Architecture Testing]]; allgemeine Teststrategie noch nicht zusammenhängend vertieft |
| AI-Verhalten bewerten | `evals/`; große oder sensible Referenzdaten in geschütztem Speicher | [[6. LLM Evaluation\|LLM Evaluation]] |
| Prompts und Release-Konfiguration versionieren | Feature-nahe Prompt-Dateien oder `prompts/`; versionierte Konfiguration bzw. Registry | [[5. MLOps and LLMOps\|MLOps & LLMOps]] |
| Logs, Metriken und Traces erfassen | Instrumentierung beim Feature; gemeinsame Initialisierung zentral | [[8. Observability\|Observability]] |
| Entscheidungen und Auslieferung dokumentieren | `docs/adr/`, `.github/workflows/`, `Dockerfile` | [[3. Architecture Decision Records\|Architecture Decision Records]], [[7. CI-CD\|CI-CD]] |

**Ablage im Code und Speicherung zur Laufzeit sind unterschiedliche Fragen.** Ein Datenbankadapter liegt im Repository; die Daten selbst liegen in der Datenbank. Offene Vertiefungen zu Datenhaltung, Konfiguration/Secrets, Security, Teststrategie und Deployment stehen in [[1. Architekturpraxis - Overview.md.md#7. Offene Vertiefungen|Architekturpraxis: offene Vertiefungen]].

## 6. Lernpfad / Navigation

Die vier Themenbereiche der Sammlung sind **Lern- und Navigationsbereiche**, nicht die sechs Architekturdimensionen. Eine Dimension kann in mehreren Bereichen behandelt werden.

1. **Fundament verstehen:** [[1. Codeorganisation - Grundlagen|Codeorganisation – Grundlagen]] – Verantwortung, Module, Coupling, Cohesion, Interfaces.
2. **Systeme entwerfen:** [[1. Architekturmuster - Overview|Architekturmuster – Overview]] – Modular Monolith, Layered, Clean, Microservices.
3. **AI-Systeme vertiefen:** [[1. AI-Architektur Overview|AI-Architektur – Overview]] – Pipelines, RAG, Agenten und Evaluierung.
4. **Entscheidungen absichern und Systeme betreiben:** [[1. Architekturpraxis - Overview.md.md|Architekturpraxis – Overview]] – Qualitätsziele, ADRs, Tests, Fehlerbehandlung, CI/CD und Observability.

Qualitätsziele und Betriebsanforderungen sollten bereits den Entwurf begleiten; die Reihenfolge ist eine Lesehilfe, kein Projektphasenmodell.

> [!summary] Merksatz
> **Software Engineering** umfasst Entwicklung und Wartung. **Softwarearchitektur** gestaltet das System entlang von sechs Dimensionen: logische Bausteine, Codeablage, Abhängigkeiten, Deployment, Laufzeitkommunikation und Daten. **AI-Architektur** vertieft deren AI-spezifische Ausprägung; **Architekturpraxis** begründet und überprüft Entscheidungen und begleitet Umsetzung und Betrieb.
