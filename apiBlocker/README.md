# Wie agile Teams trotz blockierter Upstream-APIs produktiv liefern

Ein Praxis-Leitfaden für Microservice-Architekturen.

## Management Summary

Externe API-Blockaden sind in Microservice-Architekturen kein unvermeidbares Lieferhindernis, sondern ein beherrschbares Architektur- und Risikomanagement-Problem. Teams können auch dann Sprint für Sprint produktionsreife Inkremente an ihre Abnehmer (Downstream) ausliefern, wenn vorgelagerte Systeme (Upstream) instabil sind oder hinterherhinken.

1. **Entkopplung & Perspektivwechsel:** Datenbedarfe von den Downstream-Schnittstellen her ableiten (Working Backwards). Ein Anti-Corruption Layer (ACL) schirmt die eigene Geschäftslogik vor fehlerhaften oder unvollständigen Fremddaten ab.
2. **Frühe End-to-End-Validierung & Verträge:** Walking Skeleton und Consumer-Driven Contracts beweisen ab Sprint 1 die Durchgängigkeit und sichern Schnittstellen maschinenlesbar ab. Realistische Mocks (API Virtualization) ermöglichen parallele Weiterentwicklung.
3. **Systematisches Risikomanagement statt Stillstand:** Vermeidung (Vertical Slicing), Minderung (ACL & Contracts), Teilung (Inner-Sourcing via Pull Requests) und kontrollierte Akzeptanz (Feature Toggles & Fallback-Payloads).

## Upstream und Downstream

- **Upstream (flussaufwärts):** Systeme, APIs oder Teams vor dem eigenen Service. Sie liefern Daten, Events oder Funktionen.
- **Downstream (flussabwärts):** Systeme oder Konsumenten hinter dem eigenen Service. Sie empfangen die Ergebnisse.

## Das Szenario

Ein Team entwickelt den **Order-Fulfillment-Service**. Upstream ist der **Inventory-Service** eines anderen Teams: instabile REST-API, es fehlen Felder (z. B. Lagerplatz-Koordinaten), fertig erst in drei Sprints. Downstream warten der **Shipping-Label-Service** und das **Customer-Notification-System** auf Events. Ziel: ab Sprint 1 lauffähige Inkremente liefern.

## Schritt 1: Walking Skeleton & Tracer Bullets

Im ersten Sprint entsteht eine winzige, vollständige End-to-End-Implementierung über alle Schichten bis zum ausgehenden Event (`OrderReadyForShipping`). Die Verbindung zum Inventory-Service wird zunächst durch einen Platzhalter überbrückt. Downstream-Teams können sich ab Woche 2 gegen echte Events in Staging anbinden.

## Schritt 2: Anforderungen von hinten aufrollen

- **Schnittstellen- und Schema-Analyse** (OpenAPI, AsyncAPI, GraphQL): Was ist bei den Abnehmern Pflichtfeld, was optional?
- **Consumer-Driven Contracts in Richtung Downstream:** Oft liest der Abnehmer ein vermeintlich kritisches Upstream-Feld (z. B. die Regalnummer) im aktuellen Ausbauschritt gar nicht. Die Blockade löst sich auf.
- **Distributed Tracing & Log-Auswertung** (OpenTelemetry, Jaeger): Welche Payloads kommen real an, wo gibt es Alternativquellen?
- **Event Storming:** Datenfluss rückwärts vom Ergebnis (gedrucktes Versandetikett) bis zur Quelle modellieren.

## Schritt 3: Ports & Adapters und Anti-Corruption Layer

Ein interner Port (`InventoryReservationPort`) beschreibt, was die Domäne braucht. Der ACL-Adapter übersetzt das fremde Modell und reichert fehlende Felder vorübergehend an (z. B. `DEFAULT-WAREHOUSE-A`). Ist die API fertig, ändert sich nur der Adapter.

## Schritt 4: Consumer-Driven Contract Testing & API Virtualization

1. Gemeinsam mit dem Upstream-Team einen maschinenlesbaren Vertrag definieren (z. B. Pact).
2. Daraus einen zustandsbehafteten Mock bauen (z. B. WireMock): ausverkaufte Artikel, Timeouts, Erfolgsfälle.
3. Den Vertrag als Akzeptanztest in die Pipeline des Upstream-Teams geben.

## Schritt 5: Branch by Abstraction & Feature Toggles

`MockInventoryAdapter` und `RealInventoryAdapter` hinter demselben Port. Ein Toggle schaltet in Produktion den Fallback, in Test und Staging läuft bereits die echte Integration. Per **Vertical Slicing** gehen zuerst die Fälle live, die keine Lagerplatz-Koordinaten brauchen. Das Feld ist im Downstream-Event vorübergehend nullable.

## Schritt 6: Zusammenarbeit über Teamgrenzen

- **Inner-Sourcing:** Statt auf ein Ticket zu warten, fertigen Pull Request für den Endpunkt anbieten.
- **Transparenz im Sprint Review:** Inkrement live gegen den Contract-Mock zeigen. Den Wechsel auf die echte API als Enabler-Story im Backlog festhalten.

## Schritt 7: Blocker als Risikomanagement

| Strategie | Umsetzung |
|---|---|
| Vermeiden | Vertical Slicing |
| Mindern | Hexagonale Architektur, ACL, Consumer-Driven Contracts, API Virtualization |
| Teilen | Inner-Sourcing, gemeinsame Contract-Tests in der CI des Lieferanten |
| Akzeptieren | Branch by Abstraction, Feature Toggles, Synthetic Payloads |

**Überwachen:** automatisierte Contract-Tests in der CI/CD erkennen schleichende Breaking Changes. Offene Provisorien bleiben als Enabler-Stories im Backlog sichtbar.

## Fazit

Wer früh ein Walking Skeleton baut, Datenbedarfe von den Downstream-Schnittstellen ableitet, die eigene Domäne per ACL schützt, Schnittstellen über Contracts absichert und alles als Risikomanagement steuert, verwandelt blockierende Abhängigkeiten in kontrollierbare Lieferschritte.

## Quellen

- [Hexagonale Architektur (Cockburn)](https://alistair.cockburn.us/hexagonal-architecture)
- [Anti-Corruption Layer (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)
- [Consumer-Driven Contracts (Fowler)](https://martinfowler.com/articles/consumerDrivenContracts.html)
- [Branch by Abstraction (Fowler)](https://martinfowler.com/bliki/BranchByAbstraction.html)
- [Walking Skeleton (Cockburn)](https://alistair.cockburn.us/walking-skeleton)

LinkedIn-Post: https://www.linkedin.com/feed/update/urn:li:activity:7543179315706929152/
Publikationen auf der Website: https://andrerochlitz.wordpress.com/publikationen/
