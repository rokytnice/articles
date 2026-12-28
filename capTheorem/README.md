# Das CAP-Theorem für jedermann: Von drei Shop-Situationen zur Datenbank-Architektur

Warum keine verteilte Datenbank alles kann: Consistency, Availability und Partition Tolerance, die drei Technologieklassen CA, CP und AP und ihre typischen Produkte.

![CAP-Theorem: Warum keine Datenbank alles kann](bilder/infografik-cap-theorem.jpeg)

## Drei Shop-Situationen

1. **Der Dorfladen:** eine Filiale, ein Kassenbuch. Jede Zahl stimmt sofort, jeder wird sofort bedient. Fällt der Laden aus, kann niemand mehr einkaufen. Er ist nicht dafür gemacht, sich über die Welt zu verteilen.
2. **Der strenge Luxus-Shop mit Einzelstücken:** Mehrere Filialen verkaufen limitierte Stücke und müssen sich ständig absprechen. Fällt die Leitung aus, heißt es: „Kassensystem gestört, ich kann die Tasche jetzt nicht verkaufen.“ Lieber geschlossen als doppelt verkauft.
3. **Der globale Online-Shop:** Filialen weltweit arbeiten selbstständig, auch bei unterbrochenen Leitungen. Der Warenkorb ist anderswo vielleicht erst später sichtbar, aber niemand bekommt eine Fehlermeldung. Abgeglichen wird im Hintergrund.

## Das CAP-Theorem

Ein verteiltes Datensystem kann nie alle drei Eigenschaften gleichzeitig garantieren:

1. **Consistency (C):** Alle Knoten sehen zur selben Zeit dieselben Daten.
2. **Availability (A):** Jede Anfrage an einen funktionierenden Knoten erhält eine gültige Antwort, auch wenn die Daten nicht ganz aktuell sind.
3. **Partition Tolerance (P):** Das System arbeitet weiter, wenn die Verbindung zwischen Knoten unterbrochen ist.

Netzwerkstörungen sind in verteilten Systemen unvermeidbar. Jede Technologieklasse opfert deshalb genau eine Eigenschaft.

### CA-Systeme (der Dorfladen)

Consistency + Availability, ohne Partition Tolerance. Vertreter: PostgreSQL, MySQL, Oracle (Single-Node-Betrieb). Strikte ACID-Transaktionen auf einem zentralen Server oder in einem stabilen lokalen Netz. Reißt bei verteiltem Betrieb die Verbindung ab, wird das System unerreichbar oder verliert die Konsistenzgarantie.

### CP-Systeme (der Luxus-Shop)

Consistency + Partition Tolerance, Availability wird geopfert. Vertreter: MongoDB, Redis (Cluster), Apache HBase. Primary/Leader-Architektur oder Quorum. Ein isolierter Knoten lehnt Anfragen mit einer Fehlermeldung ab, statt veraltete Daten zu liefern. Geeignet für Finanztransaktionen, Kontostände und Buchungssysteme.

### AP-Systeme (der globale Online-Shop)

Availability + Partition Tolerance, strikte Consistency wird geopfert. Vertreter: Apache Cassandra, Amazon DynamoDB, Couchbase. Dezentral, masterless, jeder Knoten nimmt Anfragen an. Statt strikter Konsistenz gilt Eventual Consistency: Nach der Wiederverbindung gleichen sich die Knoten ab und lösen Konflikte nachträglich auf.

## Die drei Klassen im Überblick

| Shop-Analogie | Klasse | Typische Produkte | Verhalten bei Netzwerkbruch | Primäres Ziel |
|---|---|---|---|---|
| Dorfladen | CA | PostgreSQL, MySQL | Bricht zusammen, nicht erreichbar | Transaktionale Integrität |
| Luxus-Shop | CP | MongoDB, Redis | Blockiert Anfragen (Fehlermeldung) | Kompromisslose Datenwahrheit |
| Online-Shop | AP | Cassandra, DynamoDB | Arbeitet normal weiter (Eventual Consistency) | 100 % Erreichbarkeit und Skalierung |

## Fazit

Es geht nicht um „besser“ oder „schlechter“, sondern um eine Architekturfrage: Darf das System im Fehlerfall kurz die Kasse schließen, damit jede Zahl stimmt (CP)? Oder muss der Shop offen bleiben, auch wenn der Abgleich im Hintergrund ein paar Sekunden braucht (AP)?

LinkedIn-Post: https://www.linkedin.com/feed/update/urn:li:activity:7543179151000629248/
Publikationen auf der Website: https://rochlitz.consulting/publikationen/
