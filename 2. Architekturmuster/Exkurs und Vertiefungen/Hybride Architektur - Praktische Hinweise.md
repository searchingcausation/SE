---
title: Hybride Architektur – Praktische Hinweise
aliases:
  - Hybride Architektur
  - Feature-based mit selektiven Ports und Adaptern
tags:
  - software-architecture
  - architecture-patterns
  - ai-engineering
  - architecture-practice
status: evergreen
---

# Hybride Architektur – Praktische Hinweise

> [!abstract] Kerngedanke
> **Feature-based gibt die übergeordnete Codeorganisation vor. Innerhalb jedes Features wählen wir die benötigte Struktur.** Ein einfacher Service und ein Feature mit Ports & Adapters können problemlos nebeneinander bestehen.
>
> Entscheidend sind klare öffentliche Verträge und kontrollierte Abhängigkeiten. Nicht jedes Feature braucht dieselben Ordner oder Abstraktionen.

**Einordnung:** [[1. Architekturmuster - Overview|Architekturmuster – Overview]] → **Praktische Kombination von Mustern**. Grundlagen: [[4. Feature-based Architecture|Feature-based Architecture]], [[3. Clean and Hexagonal Architecture|Clean & Hexagonal Architecture]] und [[5. Modularer Monolith|Modular Monolith]].

## 1. Vier Entscheidungen, die zusammenpassen

| Dimension | Entscheidung für unsere Document-AI-Anwendung |
|---|---|
| Codeorganisation | Feature-Packages für Texterkennung, Klassifikation und Highlighting |
| Abhängigkeiten | Einfache Services für OCR und Classification; Ports & Adapters innerhalb von Highlighting, wenn nötig |
| Deployment & Systemstruktur | Modularer Monolith mit gemeinsamem Deployment und überprüften Modulgrenzen |
| Kommunikation & Verarbeitung | Ein Workflow ruft öffentliche Feature-Schnittstellen auf; Hintergrund-Jobs oder Queues bei Bedarf |

Das ist eine **Kombination von Entwurfsentscheidungen**, kein zusätzliches Muster, das überall dieselbe Struktur vorschreibt.

### Auf welchen Bereich beziehen sich die hexagonalen Prinzipien?

Wir wählen zunächst den **Kern, den wir von technischen Details unabhängig halten wollen**. Das kann die gesamte Anwendung, ein Feature oder eine Komponente mit eigenem Ablauf sein. Für diesen Bereich beschreiben Ports die angebotenen und benötigten Fähigkeiten; Adapter verbinden ihn mit seiner Umgebung.

Bei **Feature-based + Hexagonal** liegt diese Trennung beispielsweise innerhalb des Highlighting-Features: Matching, Prüfung und Ablaufsteuerung bilden den Kern, die Bedrock-Anbindung ist ein Adapter. Die öffentliche Schnittstelle kapselt das Feature gegenüber anderen Modulen; der LLM-Port entkoppelt seine Kernlogik vom konkreten Provider. Das sind zwei unterschiedliche Grenzen.

Bei **Layered + Hexagonal** kann der Kern aus `application/` und `domain/` bestehen. HTTP-Adapter liegen in `api/`, Datenbank- und Provider-Adapter in `infrastructure/`. Die Anwendung nutzt Ports, die aus Sicht des Kerns definiert sind; Infrastrukturadapter implementieren diese. **Die Schichtengliederung bleibt erkennbar, während die Code-Abhängigkeiten auf den Kern ausgerichtet werden.** Die hexagonale Grenze verläuft hier über mehrere Schichten hinweg.

Auch in einer technischen Komponente, etwa einem Dokumentkonverter, können solche Prinzipien sinnvoll sein: Ein unabhängiger Konvertierungsablauf nutzt einen Port für die konkrete Rendering-Engine. Besteht die Komponente lediglich aus einem SDK-Wrapper, genügt meist diese Kapselung. Eine hexagonale Struktur braucht einen sinnvollen Kern und eine bewusst gestaltete Grenze zur Umgebung.

**Merksatz:** Die Codeorganisation hilft zu beantworten, *wo zusammengehöriger Code liegt*. Hexagonale Prinzipien ergänzen, *welcher Kern von welchen technischen Details unabhängig bleiben soll und wie beide verbunden werden*.

## 2. Beispiel einer hybriden Struktur

```text
src/document_app/
├── bootstrap.py                # Composition Root: konkrete Abhängigkeiten verdrahten
├── features/
│   ├── ocr/
│   │   ├── public.py            # Öffentliche Operation und Ergebnisvertrag
│   │   └── service.py           # Textract aufrufen, Antwort aufbereiten
│   ├── classification/
│   │   ├── public.py
│   │   ├── service.py           # Prompt senden, Antwort validieren
│   │   └── prompts.py
│   └── highlighting/
│       ├── public.py
│       ├── application/
│       │   └── service.py       # Identifizieren → zuordnen → prüfen
│       ├── domain/
│       │   ├── models.py
│       │   └── rules.py
│       ├── ports/
│       │   └── llm.py          # Benötigte LLM-Fähigkeit
│       └── adapters/
│           └── bedrock.py      # Implementiert den Port
├── infrastructure/
│   └── aws/
│       ├── textract.py         # Technischer Client / SDK-Anbindung
│       └── bedrock.py          # Technischer Client / SDK-Anbindung
└── workflows/
    └── document_pipeline.py    # Orchestriert öffentliche Feature-Operationen
```

Die Struktur ist beispielhaft; Python-Package-Dateien sind zur Übersicht weggelassen. `ports.py` und `adapters.py` können anfangs einzelne Dateien sein. Für wenige Klassen braucht es keine Verzeichnishierarchie.

Hier steht `ocr` für die Fähigkeit **Dokumenttext samt Positionen bereitstellen**. Ist OCR nur ein technischer Hilfsschritt eines anderen Features, kann es auch dort oder in der Infrastruktur liegen. Nicht jeder Provider bekommt ein eigenes Feature.

### OCR: Ein einfacher Service kann reichen

Wir verwenden auf absehbare Zeit AWS Textract. Der Service nimmt ein Dokument entgegen, ruft den Textract-Client auf und übersetzt dessen Antwort in ein eigenes Ergebnisformat, etwa Textblöcke mit Seitenzahlen und Koordinaten.

Ein zusätzlicher `OCRProvider`-Port bietet möglicherweise wenig Nutzen, solange der Ablauf klein bleibt und keine unabhängige Fachlogik vom SDK getrennt werden muss. **Die bewusste Kopplung an Textract bleibt innerhalb des Features.** Andere Features erhalten weder rohe Textract-Antworten noch SDK-Objekte.

> [!note] Fester Provider ist nur ein Entscheidungskriterium
> Auch mit dauerhaftem Textract-Einsatz kann eine kleine Schnittstelle sinnvoll sein, etwa für Tests ohne Netzwerk oder die Simulation von Fehlern. Dafür reichen häufig ein injizierter Client oder eine Funktion. Dependency Injection verlangt keine vollständige hexagonale Architektur.

### Classification: Prompt, Aufruf, Validierung

Wenn das Feature nur einen Prompt erstellt, Bedrock aufruft und die Antwort in eine validierte Klassifikation übersetzt, können `service.py` und `prompts.py` genügen. Klassen, erlaubte Werte und Fehler gehören zum eigenen Vertrag; die Antwort des Modells wird vor der Rückgabe geprüft.

Zusätzliche Entscheidungsregeln, mehrere Modelle oder wiederkehrende Probleme mit isolierten Tests können später eine stärkere Trennung rechtfertigen.

### Highlighting: Erst Komponenten, dann gezielte Entkopplung

Ein möglicher Ablauf besteht aus mehreren Schritten:

1. Ein LLM identifiziert relevante Textstellen.
2. Ein Matcher ordnet sie den tatsächlichen Textblöcken und Dokumentpositionen zu.
3. Ein Verifier prüft die Zuordnung anhand definierter Regeln.
4. Bei bestimmten Qualitätsfehlern wird ein weiterer LLM-Aufruf ausgeführt, mit begrenzter Versuchszahl.

Zunächst können Matcher, Verifier und Ablaufsteuerung normale interne Komponenten sein. **Komplexität allein begründet noch keine Hexagonal Architecture.**

Ein LLM-Port wird nützlich, wenn wir den Ablauf unabhängig von Bedrock testen, Fehlantworten gezielt simulieren oder verschiedene Implementierungen anbinden wollen. Der Application-Service nutzt dann den Port; der Bedrock-Adapter setzt ihn technisch um. Die Domain kennt weder den AWS-Client noch den Adapter.

## 3. Was gehört in die gemeinsame Infrastruktur?

`infrastructure/aws/bedrock.py` kapselt technische Details wie Client-Erzeugung und SDK-Aufrufe. `features/highlighting/adapters/bedrock.py` übersetzt dagegen den **vom Highlighting benötigten Vertrag** in diese Aufrufe und die Antworten zurück in eigene Modelle.

Die Adapter-Schicht hat damit einen konkreten Zweck. Sie sollte nicht bloß jede Methode eines ohnehin passenden Clients unverändert weiterreichen. Wird der technische Client nur an einer Stelle benötigt, kann er auch direkt beim Adapter liegen.

**Fachregeln und Feature-Prompts bleiben im jeweiligen Feature.** Gemeinsame Infrastruktur importiert keine Feature-Interna. Der Composition Root darf konkrete Implementierungen kennen und verbindet beim Start den Highlighting-Service mit seinem Adapter; siehe [[4. Dependency Injection|Dependency Injection]].

## 4. Was passiert mit `public.py`?

Die öffentliche Feature-Schnittstelle bleibt der Einstieg für andere Module – unabhängig vom inneren Aufbau. Die Pipeline könnte beispielsweise so aussehen:

```python
from document_app.features.ocr.public import extract_text
from document_app.features.classification.public import classify
from document_app.features.highlighting.public import highlight


def process_document(document: bytes):
    extracted = extract_text(document)
    classification = classify(extracted.text)
    return highlight(extracted, classification)
```

Das Beispiel zeigt nur die **Nutzung der öffentlichen Verträge**. Die Funktionen delegieren an zuvor konfigurierte Services; deren Implementierung und Verdrahtung sind hier ausgelassen. Alternativ kann die Pipeline öffentliche Service-Objekte per Dependency Injection erhalten.

Der OCR-Vertrag liefert hier sowohl `.text` als auch die für Highlighting benötigten Positionsdaten. Für solche Ergebnisse eignen sich eigene DTOs oder Dataclasses. Highlighting nutzt den öffentlichen OCR-Vertrag oder übersetzt ihn am Eingang in eigene Modelle; es importiert keine OCR-Interna.

| Bestandteil des Vertrags | Praktische Regel |
|---|---|
| Eingaben und Ergebnisse | Eigene, dokumentierte Modelle; keine Provider-Antworten durchreichen |
| Fehler | Erwartbare Fehler definieren und technische Fehler passend übersetzen |
| Verhalten | Bedeutung von leeren Ergebnissen, Teilresultaten und Wiederholungen festlegen |
| Modulzugriff | Andere Features und Workflows importieren die öffentliche Schnittstelle |

`public.py` ist eine **Konvention**, keine von Python erzwungene Zugriffssperre. Reviews und [[4. Architecture Testing|Architekturtests]] können unerlaubte Imports verhindern. Für die zentrale Verdrahtung braucht es eine bewusst begrenzte Ausnahme oder eine öffentliche Factory.

Solange diese Verträge stabil bleiben, kann hinter `highlight()` zunächst ein einfacher Service und später eine hexagonale Struktur stehen, ohne dass die Pipeline die internen Änderungen kennen muss.

## 5. Wann lohnt sich welche Struktur?

| Beobachtung | Angemessener nächster Schritt |
|---|---|
| Ein Provider, wenig Logik, überschaubare Änderungen | Einfacher Service mit gekapseltem Client und eigenem Ergebnisvertrag |
| Service wird lang, enthält aber klar trennbare Aufgaben | Interne Funktionen oder Komponenten für Parsing, Matching und Validierung herauslösen |
| Fachliche Tests benötigen ständig echte Cloud-Aufrufe | Kleine Abhängigkeit injizieren; bei Bedarf einen Port definieren |
| SDK-Details prägen die Fachlogik oder mehrere Implementierungen werden benötigt | Port aus Sicht des Anwendungsfalls entwerfen und Adapter einsetzen |
| Alle Features erhalten leere Domain-/Ports-/Adapter-Ordner | Struktur reduzieren und nur benötigte Trennungen behalten |
| Andere Features greifen trotz guter Ordnerstruktur auf Interna zu | Öffentliche Verträge und erlaubte Abhängigkeiten klären |

Ein möglicher Entwicklungspfad ist **einfacher Service → getrennte interne Komponenten → gezielte Ports & Adapters**. Jede Stufe kann dauerhaft ausreichen. Ein neues Interface sollte ein konkretes Test-, Änderungs- oder Integrationsproblem lösen.

## 6. Verbindung zum modularen Monolithen

Unterschiedliche interne Strukturen passen gut zu einem modularen Monolithen. Dazu braucht es zusätzlich zum gemeinsamen Deployment **klare Modulverantwortung, Datenhoheit und kontrollierte Abhängigkeiten**. Feature-Ordner allein stellen diese Eigenschaften nicht her.

Die Entscheidung kann kurz in einem [[3. Architecture Decision Records|ADR]] festgehalten werden: „OCR bleibt ein Service mit Textract-Client; Highlighting verwendet einen LLM-Port für isolierte Ablauf- und Fehlertests. Neu bewerten bei weiteren Providern oder wachsender SDK-Kopplung.“

> [!tip] Praktische Leitlinie
> **Öffentliche Grenzen konsequent halten, interne Struktur am konkreten Bedarf ausrichten.** Einheitliche Modulverträge sind wertvoller als überall identische Verzeichnisbäume.

**Weiterführend:** [[2. Pipeline Architecture|Pipeline Architecture]] · [[5. Error Handling|Error Handling]] · [[6. LLM Evaluation|LLM Evaluation]]
