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

## 1. Vier Perspektiven

| Perspektive                                      | Leitfrage                                                                | Beispiele                                                               | Vertiefung                        |
| ------------------------------------------------ | ------------------------------------------------------------------------ | ----------------------------------------------------------------------- | --------------------------------- |
| **Codeorganisation** (granular)                  | Wie werden Funktionen, Klassen, Module und Packages strukturiert?        | Single Responsibility, Cohesion, Coupling, Dependency Injection         | [[1. Codeorganisation - Grundlagen\|Codeorganisation – Grundlagen]] |
| **System- & Softwarearchitektur** (übergreifend) | Welche Komponenten gibt es und wie interagieren oder skalieren sie?      | Layered, Clean/Hexagonal, Modular Monolith, Microservices, Event-driven | [[1. Architekturmuster - Overview\|Architekturmuster – Overview]]  |
| **AI-spezifische Architektur** (fachspezifisch)  | Wie arbeiten Modelle, Daten, Prompts, Pipelines und Evaluation zusammen? | RAG, OCR→LLM, Agenten, MLOps, LLM-Evaluation                            | [[1. AI-Architektur Overview\|AI-Architektur – Overview]]     |
| **Architekturpraxis** (querschnittlich) | Wie begründen, prüfen, veröffentlichen und betreiben wir das System? | Qualitätsziele, ADRs, Tests, Fehlerbehandlung, CI/CD, Observability | [[1. Architekturpraxis - Overview.md.md\|Architekturpraxis – Overview]] |

> [!important] Keine vier strikt getrennten Schichten
> **Codeorganisation ist normalerweise die granularste Betrachtung.** AI-Architektur ist aber keine automatisch „höhere“ Ebene: Ein RAG-Workflow kann in einem Modul oder über mehrere Microservices laufen. Die vier Perspektiven ergänzen sich und überschneiden sich.

```mermaid
flowchart TB
    A[Softwarearchitektur: Gesamtbild]
    A --> B[Codeorganisation]
    A --> C[System- und Architekturmuster]
    A --> D[AI-spezifische Architektur]
    A --> E[Architekturpraxis]
    B --> B1[Klassen · Module · Schnittstellen]
    C --> C1[Komponenten · Kommunikation · Deployment]
    D --> D1[Modelle · Pipelines · Evaluation]
    E --> E1[Entscheidungen · Qualitätssicherung · Betrieb]
```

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

**Vier Fragen an dasselbe System:**

- **Codeorganisation:** Liegt `HighlightService` im passenden Feature-Package? Hat er eine klar begrenzte Verantwortung? Wie teste ich ihn mit einem Fake-LLM?
- **Softwarearchitektur:** Ist das Backend ein modularer Monolith? Welche Komponenten dürfen voneinander abhängen? Brauchen wir eine Queue für langlaufende Jobs?
- **AI-Architektur:** Wie werden OCR und LLM kombiniert? Wo werden Prompt-Versionen gepflegt? Wie messen wir Extraktionsqualität, Kosten und Latenz?
- **Architekturpraxis:** Welche Qualitätsziele gelten? Welche Tests sichern sie ab? Wie werden Änderungen veröffentlicht und Probleme im Betrieb erkannt?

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

1. **Fundament verstehen:** [[1. Codeorganisation - Grundlagen|Codeorganisation – Grundlagen]] – Verantwortung, Module, Coupling, Cohesion, Interfaces.
2. **Systeme entwerfen:** [[1. Architekturmuster - Overview|Architekturmuster – Overview]] – Modular Monolith, Layered, Clean, Microservices.
3. **AI-Systeme vertiefen:** [[1. AI-Architektur Overview|AI-Architektur – Overview]] – Pipelines, RAG, Agenten und Evaluierung.
4. **Entscheidungen absichern und Systeme betreiben:** [[1. Architekturpraxis - Overview.md.md|Architekturpraxis – Overview]] – Qualitätsziele, ADRs, Tests, Fehlerbehandlung, CI/CD und Observability.

Qualitätsziele und Betriebsanforderungen sollten bereits den Entwurf begleiten; die Reihenfolge ist eine Lesehilfe, kein Projektphasenmodell.

> [!summary] Merksatz
> **Codeorganisation** strukturiert den Code. **Softwarearchitektur** strukturiert das Gesamtsystem. **AI-Architektur** beschreibt die AI-spezifischen Abläufe und Qualitätsanforderungen. **Architekturpraxis** begründet Entscheidungen und sichert ihre Umsetzung und ihren Betrieb ab. Das sind verschiedene Blickwinkel auf dasselbe Produkt.
