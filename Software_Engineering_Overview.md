---
tags:
  - software-engineering
  - software-architecture
  - software-design
aliases:
  - Softwaregestaltung
  - Software Engineering Overview
---

# Software Engineering – Overview

Software Engineering beschäftigt sich mit der systematischen Entwicklung, Bereitstellung, Qualitätssicherung und Weiterentwicklung von Software.

Diese Übersicht dient als mentales Modell, um die unterschiedlichen Disziplinen, Gestaltungsebenen, Architekturentscheidungen und Prinzipien einzuordnen. Die Einteilung ist eine Lern- und Orientierungshilfe, keine universell standardisierte Taxonomie.

## 1. Software Engineering als übergeordnete Disziplin

| Disziplin | Zentrale Fragestellung |
| --- | --- |
| **Requirements Engineering** | Was soll die Software leisten und welche Anforderungen und Rahmenbedingungen bestehen? |
| **Softwarearchitektur** | Wie strukturieren wir das Gesamtsystem? |
| **Software Design** | Wie gestalten wir einzelne Komponenten und ihre Schnittstellen? |
| **Implementation & Clean Code** | Wie implementieren wir verständlichen, korrekten und robusten Code? |
| **Testing & Quality Assurance** | Wie überprüfen und sichern wir Korrektheit und Qualität? |
| **Configuration & Version Management** | Wie verwalten wir Konfigurationen, Änderungen und Versionen? |
| **Build, CI/CD & Release Engineering** | Wie bauen, integrieren und veröffentlichen wir Software zuverlässig? |
| **Operations & Observability** | Wie betreiben, überwachen und verstehen wir das laufende System? |
| **Maintenance & Evolution** | Wie erhalten und entwickeln wir bestehende Software nachhaltig weiter? |

Die Bereiche sind miteinander verzahnt und keine strikt aufeinanderfolgenden Entwicklungsphasen. Security ist beispielsweise ein Querschnittsthema von den Anforderungen über die Architektur bis zum Betrieb.

## 2. Drei Ebenen der Softwaregestaltung

Innerhalb des Software Engineering lassen sich drei eng verwandte Gestaltungsebenen unterscheiden. Sie beantworten Fragen auf unterschiedlichen Abstraktionsebenen.

```text
Software Engineering
├── Requirements Engineering
├── Softwaregestaltung
│   ├── Softwarearchitektur          (Makroebene)
│   ├── Software Design              (Mesoebene)
│   └── Implementation & Clean Code  (Mikroebene)
├── Testing & Quality Assurance
├── Configuration & Version Management
├── Build, CI/CD & Release Engineering
├── Operations & Observability
└── Maintenance & Evolution
```

### 2.1 Abgrenzung der Gestaltungsebenen

| Aspekt | Softwarearchitektur | Software Design | Implementation & Clean Code |
| --- | --- | --- | --- |
| **Betrachtungsobjekt** | Gesamtsystem und Subsysteme | Komponenten, Klassen und Schnittstellen | Konkreter Quellcode, Funktionen und Ausdrücke |
| **Zentrale Frage** | Wie strukturieren wir das System? | Wie gestalten wir die Bausteine? | Wie implementieren wir sie verständlich und robust? |
| **Abstraktionsgrad** | Hoch (Makro) | Mittel (Meso) | Niedrig (Mikro) |
| **Typische Konzepte** | Modularisierung, Architekturgrenzen, Hexagonal Architecture | SOLID, Design Patterns, Komposition, Schnittstellendesign | Naming, Typisierung, DRY, KISS, lokale Fehlerbehandlung |

> [!note] Abgrenzung
> Softwarearchitektur ist im weiteren Sinne eine Form von Software Design. Clean Code ist wiederum eine Sammlung von Qualitätsprinzipien für die Implementierung. Die Trennung in drei Ebenen ist bewusst didaktisch: Sie hilft, den Betrachtungsgegenstand einer Entscheidung zu erkennen, ohne künstlich scharfe Grenzen zu ziehen.

### 2.2 Klassische Fragen auf den drei Ebenen

Die folgenden Beispiele beziehen sich auf das Visual-Grounding-Projekt: Ein PDF wird gerendert, ein multimodales Modell lokalisiert relevante Bildregionen und die Ergebnisse werden als Markierungen im PDF dargestellt.

| Ebene | Klassische Frage | Beispiel aus Visual Grounding |
| --- | --- | --- |
| **Softwarearchitektur** | In welche Module zerlegen wir das System und welche Verantwortung hat jedes? | Sind Rendering, Grounding und Highlighting eigenständige Module? |
| | Wie bilden wir die Module im Quellcode ab? | Gibt es pro Modul ein Package oder verteilen sich die Funktionen auf technische Schichten? |
| | Welche Abhängigkeiten zwischen Modulen sind erlaubt? | Darf Grounding das Highlighting-Modul kennen? |
| | Wo verlaufen Systemgrenzen und wie kommunizieren die Teile? | Läuft die Modellinferenz im selben Prozess oder hinter einer separaten API? |
| | Wie wird das System bereitgestellt und skaliert? | Werden API und Modellinferenz gemeinsam oder unabhängig deployt? |
| | Wo liegen die Daten und wer verwaltet sie? | Wo speichern wir Dokumente, Vorhersagen und fertige PDFs? |
| **Software Design** | Welche Klassen und Funktionen brauchen wir und wie verteilen wir Verantwortlichkeiten? | Übernimmt `GroundingService` die Verarbeitung mehrerer Seiten? |
| | Welche Schnittstellen bieten Komponenten an? | Welche Eingaben und Rückgaben hat `GroundingModel.predict()`? |
| | Wie arbeiten Objekte zusammen und wie erhalten sie ihre Abhängigkeiten? | Bekommt der Service das Modell im Konstruktor übergeben? |
| | Wie ermöglichen wir unterschiedliche Implementierungen? | Implementieren Gemini und Qwen dieselbe Modellschnittstelle? |
| | Wie modellieren wir Daten und Zustände? | Wie bilden wir Bounding Boxes, Vorhersagen und fehlgeschlagene Läufe ab? |
| **Implementation & Clean Code** | Welche Namen machen die Bedeutung deutlich? | Heißt die Variable `duration_seconds` oder nur `duration`? |
| | Wie gestalten wir Funktionen verständlich und überschaubar? | Sollte das Speichern von JSON in eine eigene Hilfsfunktion ausgelagert werden? |
| | Welche Typen machen Erwartungen eindeutig? | Verwenden wir `Path` statt `str` für Dateipfade? |
| | Wie behandeln wir konkrete Fehler? | Welche Exception fangen wir beim Lesen einer Datei ab? |
| | Welche Wiederholungen sollten wir zusammenführen? | Nutzen mehrere Speicherfunktionen dieselbe Funktion zum atomaren Schreiben? |

## 3. Softwarearchitektur

Softwarearchitektur beschreibt grundlegende strukturelle Entscheidungen über das System. Sie bestimmt unter anderem die logischen Bausteine, ihre Beziehungen, die Laufzeitstruktur und die Organisation von Daten. Welche Architektur geeignet ist, hängt von den Anforderungen, Qualitätszielen und Rahmenbedingungen ab.

### 3.1 Architekturziele (Quality Attributes)

Architekturziele beschreiben die gewünschten Eigenschaften eines Systems. Sie beantworten die Frage, **warum** bestimmte Architekturentscheidungen getroffen werden.

| Architekturziel | Zentrale Frage |
| --- | --- |
| **Maintainability** | Wie einfach lässt sich die Software analysieren, warten und korrigieren? |
| **Modifiability** | Wie einfach lassen sich Änderungen vornehmen, ohne andere Teile unbeabsichtigt zu beeinflussen? |
| **Scalability** | Wie gut lässt sich das System an wachsende Last und Datenmengen anpassen? |
| **Reliability** | Wie zuverlässig erfüllt das System seine Funktion unter den vorgesehenen Bedingungen? |
| **Performance** | Wie schnell und ressourceneffizient verarbeitet das System Anfragen? |
| **Testability** | Wie einfach lassen sich Verhalten und Korrektheit des Systems überprüfen? |
| **Security** | Wie schützen wir Daten und Funktionen vor unberechtigten Zugriffen, Veränderungen und Angriffen? |
| **Observability** | Wie gut lässt sich der interne Zustand anhand der erzeugten Signale verstehen? |
| **Deployability** | Wie einfach, sicher und zuverlässig lassen sich Änderungen ausrollen? |

Qualitätsziele können miteinander konkurrieren. Eine separate Modellinferenz als Service kann unabhängige Skalierung ermöglichen, führt aber zusätzliche Netzwerkkommunikation, Fehlerfälle und Betriebsaufwand ein. Eine gute Architektur priorisiert daher Ziele im jeweiligen Kontext, statt jedes Ziel isoliert zu maximieren.

### 3.2 Sechs Kerndimensionen von Softwarearchitektur

Die Dimensionen beschreiben unterschiedliche strukturelle Fragen. Sie sind analytisch unterscheidbar, aber nicht vollständig unabhängig voneinander.

| Dimension | Zentrale Fragestellung | Beispiele |
| --- | --- | --- |
| **A. Modularisierung** | In welche logischen Einheiten zerlegen wir das System, welche Verantwortung tragen sie und was kapseln sie? | Fachliche Module, Bounded Contexts, technische Komponenten, Schichten, Subsysteme |
| **B. Codeorganisation** | Wie bilden wir diese logischen Einheiten und ihre internen Verantwortlichkeiten in der physischen Codestruktur ab? | Package by Feature, Package by Layer, Vertical Slice |
| **C. Abhängigkeitsstruktur** | Welche Komponenten dürfen aufeinander zugreifen, in welche Richtung verlaufen Abhängigkeiten und über welche Schnittstellen erfolgen Zugriffe? | Layered Dependency Rules, Dependency Inversion, Ports & Adapters, Clean/Hexagonal/Onion Architecture |
| **D. Deployment & Systemstruktur** | Wie werden die logischen Einheiten zu ausführbaren Einheiten zusammengefasst, bereitgestellt und skaliert? | Monolith, Modular Monolith, Microservices |
| **E. Kommunikation & Verarbeitung** | Wie interagieren die Komponenten zur Laufzeit und wie werden Daten- und Kontrollflüsse verarbeitet? | Request/Response, Event-driven, Message Queues, Pipes and Filters, Pipeline |
| **F. Datenarchitektur** | Wie werden Daten modelliert, gespeichert, verwaltet und zwischen Komponenten geteilt? Wem gehören welche Daten? | Shared Database, Database per Service, CQRS, Event Sourcing |

**Mentales Modell:**

```text
A. Modularisierung       → Was sind unsere logischen Bausteine?
B. Codeorganisation      → Wo befindet sich welcher Code?
C. Abhängigkeiten        → Wer darf auf wen zugreifen?
D. Deployment            → Was wird gemeinsam ausgeführt und deployt?
E. Kommunikation         → Wie arbeiten die Bausteine zur Laufzeit zusammen?
F. Datenarchitektur      → Wo liegen die Daten und wem gehören sie?
```

### 3.3 Besonders wichtige Abgrenzungen

**Modularisierung vs. Codeorganisation vs. Abhängigkeiten**

- Modularisierung ist die logische Zerlegung des Systems in Einheiten mit definierten Verantwortlichkeiten und Grenzen. Sie muss nicht feature-based erfolgen: Auch fachliche Domänen, technische Komponenten oder Schichten können als Zerlegungsprinzip dienen.
- Codeorganisation ist die physische Abbildung dieser Einheiten in Packages, Ordnern und Dateien. Bei Package by Feature liegt zusammengehöriger Code typischerweise gemeinsam in einem Package; bei Package by Layer wird er nach technischen Verantwortlichkeiten gruppiert.
- Die Abhängigkeitsstruktur legt fest, welche Zugriffe auf andere Einheiten und ihre Schnittstellen zulässig sind. Eine Ordnerstruktur allein garantiert noch keine wirksame Kapselung. Umgekehrt können fachliche Verantwortlichkeiten auch bei einer nach technischen Schichten organisierten Ordnerstruktur logisch abgegrenzt werden.

**Modularisierung vs. Deployment**

Ein modularer Monolith kombiniert klar abgegrenzte interne Module mit einer gemeinsamen deploybaren Anwendung. Ein Monolith ist also nicht automatisch unstrukturiert. Microservices verschieben Teile der Modularisierung zusätzlich auf die Ebene separat deploybarer Services.

**Abhängigkeiten vs. Kommunikation**

Die Abhängigkeitsstruktur betrifft insbesondere Beziehungen im Code (z. B. Imports und Schnittstellen). Kommunikation beschreibt das tatsächliche Zusammenspiel zur Laufzeit (z. B. Funktionsaufruf, HTTP-Request oder Nachricht). Beides hängt zusammen, ist aber nicht identisch.

### 3.4 Von Architekturzielen zur Implementierung

```text
Architekturziele und Rahmenbedingungen
  Warum wählen wir eine bestimmte Architektur?
  Wartbarkeit, Testbarkeit, Performance, Sicherheit, Ressourcen
                            ↓
Architekturdimensionen
  Welche strukturellen Entscheidungen müssen wir treffen?
  Modularisierung, Codeorganisation, Abhängigkeiten,
  Deployment, Kommunikation, Datenarchitektur
                            ↓
Architekturmuster und -stile
  Wie setzen wir die Entscheidungen grundsätzlich um?
  Hexagonal, Feature-based, Monolith, Event-driven, CQRS
                            ↓
Konkrete technische Realisierung
  Wie wird die Architektur im System umgesetzt?
  Packages, Interfaces, Klassen, APIs, Datenbanken
```

Die Pfeile zeigen eine gedankliche Ableitung, keinen starren Entwicklungsprozess. Prototypen, Tests und Betriebserfahrungen liefern Rückkopplung für Architekturentscheidungen. Ein Architekturstil kann zudem mehrere Dimensionen gleichzeitig beeinflussen; die Beispiele sind keine disjunkten Kategorien.

## 4. Software Design

Software Design konkretisiert die Architektur auf Ebene einzelner Komponenten und ihrer Zusammenarbeit. Im Mittelpunkt stehen insbesondere die Verteilung von Verantwortlichkeiten, Schnittstellen und die Beherrschung von Abhängigkeiten.

| Gestaltungsbereich | Typische Konzepte |
| --- | --- |
| **Verantwortlichkeiten und Kapselung** | Separation of Concerns, Single Responsibility Principle, Information Hiding |
| **Schnittstellendesign** | Abstraktionen, Contracts, Interface Segregation |
| **Zusammenarbeit von Komponenten** | Komposition, Dependency Injection, Dependency Inversion |
| **Wiederverwendbare Lösungsmuster** | Strategy, Adapter, Factory und weitere Design Patterns |
| **Daten- und Zustandsmodellierung** | Value Objects, Datenmodelle, Zustandsübergänge, Fehlerverträge |

## 5. Implementation & Clean Code

Die Implementierung überführt Architektur und Design in ausführbaren Code. Clean Code ist dabei eine Qualitätsorientierung: Code soll für andere Entwickler verständlich, überprüfbar und veränderbar sein, ohne unnötige Komplexität zu erzeugen.

| Gestaltungsbereich | Typische Fragestellungen |
| --- | --- |
| **Naming** | Sind Bedeutung, Einheiten und Verantwortlichkeiten aus den Namen ersichtlich? |
| **Funktionsgestaltung** | Ist die Logik kohäsiv, nachvollziehbar und sinnvoll aufgeteilt? |
| **Typisierung** | Sind Erwartungen an Eingaben, Rückgaben und Datenstrukturen explizit? |
| **Fehlerbehandlung** | Werden Fehler gezielt behandelt und mit sinnvollem Kontext weitergegeben? |
| **Einfachheit und Redundanz** | Vermeiden wir unnötige Abstraktion, Komplexität und dupliziertes Wissen? |
| **Konsistenz** | Folgt der Code einheitlichen Konventionen und einer nachvollziehbaren Formatierung? |

## 6. Ebenenübergreifende Gestaltungsprinzipien

Viele Prinzipien lassen sich nicht eindeutig nur einer Ebene zuordnen. Ihr Anwendungsgegenstand verändert sich mit der Granularität: Kopplung und Kohäsion betreffen beispielsweise Module ebenso wie Klassen und Funktionen.

| Prinzip | Primärer Anwendungsbereich | Kerngedanke |
| --- | --- | --- |
| **Separation of Concerns** | Alle drei Ebenen | Unterschiedliche Belange und Verantwortlichkeiten trennen. |
| **Information Hiding** | Architektur & Design | Veränderliche Implementierungsentscheidungen hinter stabilen Schnittstellen verbergen. |
| **Encapsulation** | Architektur & Design | Zusammengehörigen Zustand und Verhalten kapseln und Zugriffe kontrollieren. |
| **Loose Coupling** | Architektur & Design | Unnötige Abhängigkeiten und Änderungsauswirkungen reduzieren. |
| **High Cohesion** | Alle drei Ebenen | Eng zusammengehörige Verantwortlichkeiten in einer Einheit bündeln. |
| **SOLID** | Software Design | Komponenten mit klaren Verantwortlichkeiten und beherrschbaren Abhängigkeiten gestalten. |
| **Design Patterns (GoF)** | Software Design | Bewährte Lösungsstrukturen für wiederkehrende Designprobleme nutzen. |
| **Composition over Inheritance** | Software Design | Verhalten bevorzugt durch Komposition statt tiefe Vererbung kombinieren, wenn das besser passt. |
| **Dependency Injection** | Architektur & Design | Abhängigkeiten von außen bereitstellen, statt sie intern fest zu erzeugen. |
| **Meaningful Names** | Clean Code | Absicht und Bedeutung durch verständliche Bezeichnungen ausdrücken. |
| **DRY – Don't Repeat Yourself** | Alle drei Ebenen | Dieselbe fachliche Regel bzw. dasselbe Wissen nicht mehrfach unabhängig repräsentieren. |
| **KISS – Keep It Simple** | Alle drei Ebenen | Die einfachste angemessene Lösung wählen. |
| **YAGNI – You Aren't Gonna Need It** | Alle drei Ebenen | Keine spekulative Funktionalität ohne konkreten Bedarf implementieren. |

Die Zuordnung gibt den typischen Schwerpunkt an. Prinzipien sind keine absoluten Regeln; sie müssen gegen Kosten, Anforderungen und andere Qualitätsziele abgewogen werden.

## 7. Beispiele aus dem Visual-Grounding-Projekt

### 7.1 Beispiel 1 – Eine Anwendung auf drei Gestaltungsebenen

#### Softwarearchitektur: Gestaltung des Gesamtsystems

Die Anwendung lässt sich anhand der bisher beschriebenen Projektstruktur vereinfacht folgendermaßen einordnen (keine Prüfung des aktuellen Repositorys):

| Dimension | Architektur des Projekts |
| --- | --- |
| **A. Modularisierung** | Rendering, Grounding und Highlighting als zentrale funktionale Module |
| **B. Codeorganisation** | Überwiegend Package by Feature; interne Struktur des Grounding-Moduls nach technischen Verantwortlichkeiten |
| **C. Abhängigkeitsstruktur** | Hexagonal-inspiriert, insbesondere im Grounding-Modul (Ports & Adapters); öffentliche Modulschnittstellen |
| **D. Deployment & Systemstruktur** | Eine gemeinsam deploybare FastAPI-Anwendung mit modularer interner Struktur; je nach Adapter lokale Inferenz oder externe Modell-API |
| **E. Kommunikation & Verarbeitung** | Synchrones HTTP-Request/Response und intern orchestrierte Pipeline-Verarbeitung |
| **F. Datenarchitektur** | Dateisystembasierte Persistenz mit PDF- und JSON-Artefakten pro Lauf bzw. Experiment |

Schematische, vereinfachte Codestruktur:

```text
visual_grounding/
├── rendering/
├── grounding/
│   ├── models.py
│   ├── ports.py
│   ├── service.py
│   ├── adapters/
│   └── public.py
├── highlighting/
├── api/
├── bootstrap.py
└── pipeline.py
```

Die Pipeline orchestriert die Verarbeitung `Rendering → Grounding → Highlighting`. Die funktionalen Module bleiben logisch abgegrenzt. Es ist möglich, mehrere Architekturmuster zu kombinieren: etwa einen modular aufgebauten Monolithen mit Feature-based Codeorganisation und Ports & Adapters innerhalb eines Moduls.

#### Software Design: Gestaltung des Grounding-Moduls

- `GroundingModel` definiert die gemeinsame Schnittstelle für Modellimplementierungen.
- `GroundingService` kapselt die Verarbeitungslogik und arbeitet gegen diese Schnittstelle.
- Qwen- und Gemini-Adapter implementieren die Schnittstelle, ohne dass der Service ihre konkreten Implementierungsdetails kennen muss.
- Dependency Injection stellt dem Service das gewünschte Modell von außen zur Verfügung.

```text
GroundingService ──depends on──> GroundingModel (Port)
                                      ▲
                                      │ implements
                             ┌────────┴────────┐
                       QwenAdapter       GeminiAdapter
```

#### Implementation & Clean Code: Konkrete Realisierung

Ein bewusst vereinfachter Python-Ausschnitt illustriert das Zusammenspiel aus Design und Implementierung (die Signaturen dienen als Beispiel):

```python
class GroundingService:
    def __init__(self, model: GroundingModel) -> None:
        self.model = model

    def ground(
        self,
        pages: list[RenderedPage],
        query: str,
    ) -> GroundingResult:
        predictions = self.model.predict(pages, query)
        return GroundingResult(predictions=predictions)
```

Auf Designebene geht es um die Abstraktion `GroundingModel` und die Übergabe der Abhängigkeit. Auf Implementierungsebene geht es um aussagekräftige Namen, explizite Typen, einen klaren Kontrollfluss und konsistente Formatierung.

Die Austauschbarkeit der Implementierungen ist eine Designentscheidung, die zugleich das Architekturziel der Modifiability unterstützt: Ein Modellwechsel soll möglichst wenig Auswirkungen auf das übrige System haben. Beide unterstützen außerdem die Testbarkeit, da ein Test-Double statt des tatsächlichen Modells injiziert werden kann.

### 7.2 Beispiel 2 – Fehlerbehandlung auf allen drei Ebenen

| Ebene | Fragestellung | Mögliche Entscheidung |
| --- | --- | --- |
| **Softwarearchitektur** | Was geschieht, wenn der externe Inferenzdienst ausfällt? | Timeouts, begrenzte Wiederholungen bei temporären Fehlern und eine definierte Ausfallstrategie vorsehen. |
| **Software Design** | Wie geben Adapter, Service und Pipeline Fehler weiter? | Einen gemeinsamen Fehlervertrag definieren; providerspezifische Fehler innerhalb der Adapter in eigene Fehlertypen übersetzen. |
| **Implementation & Clean Code** | Welche Exception wird an dieser Stelle abgefangen und wie wird sie weitergegeben? | Einen konkreten Timeout abfangen und mit `raise ... from exc` als passenden Anwendungsfehler weitergeben. |
| **Testing & Quality Assurance** | Wie überprüfen wir, dass diese Entscheidungen funktionieren? | Mit einem Test-Double einen Timeout simulieren und Fehlerweitergabe bzw. Retry-Verhalten prüfen. |

Dasselbe Thema kann unterschiedliche Gestaltungsebenen betreffen. Entscheidend ist, **auf welcher Ebene die konkrete Frage gestellt wird**, nicht allein das Schlagwort (hier: Fehlerbehandlung).

## 8. Zusammenfassung – mentales Modell

| Frage | Einordnung |
| --- | --- |
| Was soll das System leisten? | Requirements Engineering |
| Welche Eigenschaften soll es besitzen? | Qualitätsanforderungen und Architekturziele |
| Wie strukturieren wir das Gesamtsystem? | Softwarearchitektur (sechs Kerndimensionen) |
| Wie gestalten wir seine Bausteine? | Software Design |
| Wie implementieren wir diese verständlich und robust? | Implementation & Clean Code |
| Wie überprüfen wir Korrektheit und Qualität? | Testing & Quality Assurance |
| Wie liefern, betreiben und entwickeln wir es weiter? | Version Management, CI/CD, Operations & Maintenance |

> [!abstract] Kerngedanke
> Architektur, Design und Implementierung betrachten dieselbe Software aus unterschiedlichen Abstraktionsebenen. Übergreifende Prinzipien wie Separation of Concerns, Loose Coupling und High Cohesion helfen auf mehreren Ebenen. Welche Lösungen sinnvoll sind, bestimmen Anforderungen, Qualitätsziele und konkrete Trade-offs – nicht die Anzahl eingesetzter Muster.

### 8.1 Anwendung in der Praxis – relevante Konzepte im Working Memory

Nicht alle Konzepte müssen beim Schreiben von Code gleichzeitig aktiv im Arbeitsgedächtnis gehalten werden. Stattdessen sollten abhängig von der aktuellen Tätigkeit und Gestaltungsebene die jeweils relevanten Prinzipien bewusst angewendet werden.

| Aktuelle Tätigkeit | Relevante Konzepte im Working Memory |
| --- | --- |
| **System strukturieren** | Modularisierung, Systemgrenzen, Abhängigkeitsrichtungen |
| **Neues Modul erstellen** | High Cohesion, Loose Coupling, Information Hiding |
| **Klasse gestalten** | SOLID, Encapsulation, Composition |
| **Schnittstelle definieren** | Abstraktion, Interface Segregation, explizite Verträge |
| **Funktion schreiben** | Single Responsibility, Naming, KISS, DRY |
| **Code überprüfen** | Lesbarkeit, Robustheit, Testbarkeit, unnötige Komplexität |

Die Zuordnung dient als Orientierung und ist nicht exklusiv. Lokale Entscheidungen können Auswirkungen auf höhere Gestaltungsebenen haben. Prinzipien sollten zudem nicht isoliert maximiert, sondern im Kontext der Anforderungen und ihrer Trade-offs angewendet werden.

> [!tip] Langfristiges Lernziel
> Konzepte zunächst verstehen, anschließend bewusst anwenden und durch wiederholte Anwendung, Code Reviews und Refactoring internalisieren. Das Ziel ist nicht, alle Prinzipien gleichzeitig im Kopf zu behalten, sondern intuitiv zu erkennen, welche Prinzipien in einer konkreten Situation relevant sind und wie sie gegeneinander abgewogen werden sollten.
