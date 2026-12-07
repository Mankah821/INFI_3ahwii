# Aufgabe — SA-01: Blockchain als Datenbank

**Mitarbeit:** Die drei Beispiele sind Teil deiner Mitarbeitsnote. Beispiel 1
ist die Kernübung, Beispiel 2 ein Selbsttest, Beispiel 3 der Transfer auf eine
neue Situation. Abgabe nach Vorgabe deiner Lehrperson.

---

## Beispiel 1: Eine Kette Block für Block prüfen

Diese Kette liegt in einer Datenbank (Hashes gekürzt, Nonces erfunden):

| idx | prev_hash | merkle_root | nonce | hash     |
| --- | --------- | ----------- | ----- | -------- |
| 0   | `000…000` | `a41f…`     | 9812  | `000945…` |
| 1   | `000945…` | `7c02…`     | 856   | `0001b6…` |
| 2   | `0001b6…` | `e9d3…`     | 4791  | `0006a0…` |
| 3   | `0001b6…` | `51aa…`     | 2205  | `000d45…` |

**a)** Prüfe die Verweise: Welcher Block ist defekt, und woran genau sieht man
das ohne jedes Vorwissen über Kryptografie? Formuliere die Prüfregel in einem
Satz.

- Block 3 ist defekt, da sein prev_hash (0001b6…) nicht mit dem Hash von Block 2 (0006a0…) übereinstimmt. Dadurch ist die Kette ab 
  Block 3 ungültig.

- Prüfregel: Der prev_hash eines Blocks muss mit dem hash seines direkten Vorgängerblocks übereinstimmen.

**b)** Jemand korrigiert `prev_hash` in Block 3 auf den richtigen Wert. Welche
zwei weiteren Felder dieses Blocks müssen danach neu berechnet werden, und
warum folgt daraus, dass auch Block 2 nicht mehr passt? Zeichne die
Abhängigkeitskette als Pfeile.

- Wenn sich prev_hash verändert, verändert sich auch der Hash von Block 3. Da der Hash mit 000 beginnen muss, muss die Nonce      
  solange angepasst werden, bis ein gültiger Hash gefunden wird. Hätte es einen Block 4 gegeben, wäre dieser nach der Änderung 
  ebenfalls defekt. Da es aber keinen weiteren Block gibt und sich die Änderungen nicht auf vorherige Blöcke auswirken, ist die 
  Kette nach der Korrektur wieder gültig. Block 2 bleibt unverändert.

- prev_hash von Block 3 korrigieren--> Nonce neu bestimmen (Mining)--> Neuer gültiger Hash von Block 3 --> Kette wieder gültig

**c)** In einer relationalen Tabelle ändert ein `UPDATE` genau eine Zeile.
Erkläre in zwei bis drei Sätzen, warum in dieser Kette ein `UPDATE` auf
`betrag` in `tx` **nie** eine lokale Angelegenheit bleibt.

- Durch die Änderung eines Transaktionsbetrags verändert sich der Hash dieser Transaktion.
  Wird beispielsweise Transaktion 1 verändert, ändern sich auch der gemeinsame Hash von Transaktion 1 und 2 sowie die 
  Merkle-Wurzel, während die übrigen Transaktions-Hashes unverändert bleiben. Da sich durch die Änderung auch der Block-Hash 
  verändert, entsteht dasselbe Problem wie im vorherigen Beispiel: 
  Die prev_hash-Werte, Nonces und Hashes aller nachfolgenden Blöcke müssen neu bestimmt werden.

- optionale Code ausgabe: Die Ausgabe bestätigt, dass nach der Änderung eines 
  Transaktionsbetrags zunächst die Merkle-Wurzel nicht mehr übereinstimmt. Nach dem erneuten 
  Mining von Block 1 stimmt auch der prev_hash von Block 2 nicht mehr überein. im screenshot 
  sichtbar

---

## Beispiel 2: Selbsttest im WÜ-Format

Vier Aussagen zur Blockchain als Datenbank. Kreuze **alle** zutreffenden an —
es können null bis vier sein.

| # | Aussage |
| - | ------- |
| A | Eine Blockchain ist eine append-only Datenbank: Zeilen werden angehängt, nicht geändert. |
| B | Ein Block-Hash sichert die Transaktionsdaten, weil im Hash die Beträge im Klartext stehen. |
| C | Die Merkle-Wurzel eines Blocks ändert sich, sobald ein einziger Betrag im Block geändert wird. |
| D | Ein 51-%-Angreifer muss nur einen Block neu minen, danach ist die Kette wieder gültig. |

- A und C sind richtig

**Musterlösung:** A und C sind richtig.

- **A richtig:** Die Kette wächst durch neue Blöcke; es gibt kein legitimes
  `UPDATE`/`DELETE`, nur ein Anhängen.
- **B falsch:** Im Hash stehen keine Beträge, sondern eine Prüfsumme über den
  Block-Header. Genau deshalb ist er eine Prüfsumme und kein Datenspeicher.
- **C richtig:** Die Wurzel wird aus allen Transaktions-Hashes gebildet; ein
  geänderter Betrag ändert sein Blatt und damit die Wurzel.
- **D falsch:** Der Folgeblock verweist auf den alten Hash. Wer einen Block
  ändert, muss ihn **und alle folgenden** neu minen — und dabei gegen die
  längste Kette der anderen antreten.

---

## Beispiel 3: Transfer — Blockchain oder relationale Datenbank?

Ein Sportverein will seine Mitgliedsbeiträge, Bankverbindungen und
Trainingsanwesenheit verwalten — 4.000 Mitglieder, ein Büro, eine
Steuerberaterin. Ein Logistikverband will dagegen belegen, dass eine
Kühlkette lückenlos eingehalten wurde — beteiligt sind 40 Speditionen, die
einander nicht trauen.

**a)** Entscheide für **beide** Fälle begründet: relationale Datenbank oder
Blockchain? Nenne je zwei Kriterien (z. B. Schreibrechte, Löschpflicht,
Konfliktparteien, Datenmenge) und begründe damit deine Wahl.

- Für den Sportverein würde ich eine relationale Datenbank verwenden, da die Daten zentral von einem Büro verwaltet werden und 
  somit keine dezentrale Speicherung notwendig ist. Außerdem müssen personenbezogene Daten, wie Bankverbindungen oder 
  Mitgliederdaten, geändert oder bei Bedarf gelöscht werden können.

- Für den Logistikverband würde ich eine Blockchain verwenden, damit kein Unternehmen die gespeicherten Werte unbemerkt zu seinem 
  eigenen Vorteil verändern kann. Wenn beispielsweise während des Transports die Temperatur auf 20 °C steigt, könnte ein 
  Unternehmen versuchen, den gespeicherten Wert nachträglich auf 4 °C zu ändern, um keine Verantwortung für den Schaden tragen zu 
  müssen. Da die Unternehmen miteinander konkurrieren und somit das gegenseitige Vertrauen fehlt, wäre eine zentrale Verwaltung 
  problematisch. 
  Eine Permissioned Chain wäre hier sinnvoll, da nur die zugelassenen Unternehmen (40 Speditionen) mitschreiben dürfen.

**b)** Im zweiten Fall schlägt jemand vor, die Temperaturmessungen „direkt
on-chain" zu speichern. Nenne das Kernproblem dieses Vorschlags (Stichwort:
Herkunft der Daten) und eine Alternative, die die Unveränderlichkeit trotzdem
nutzt.

- Das Kernproblem ist das sogenannte Oracle-Problem. Die Blockchain kann 
  zwar erkennen, ob gespeicherte Daten nachträglich verändert wurden, aber 
  nicht, ob die Daten von Anfang an richtig waren. Liefert beispielsweise 
  ein defekter oder manipulierter Sensor falsche Temperaturwerte, werden 
  auch diese gespeichert.

- Als Alternative könnte man die Messwerte außerhalb der Blockchain 
  speichern (Off-Chain) und nur deren Hashes und Zeitstempel in der 
  Blockchain hinterlegen (On-Chain). Dadurch bleiben nachträgliche 
  Veränderungen erkennbar. Zusätzlich könnte man mehrere unabhängige 
  Sensoren verwenden und deren Messwerte vergleichen, um das Risiko falscher 
  Daten zu verringern.

**c)** Ein Angreifer kontrolliert 30 % der Rechenleistung. Erkläre, warum eine
Transaktion mit sechs Bestätigungen für ihn praktisch unumkehrbar ist — und
welche Bedingung sich ändert, wenn er 51 % erreicht.

- Der Angreifer versucht, mit seiner eigenen Kette die ursprüngliche Kette 
  zu überholen, damit seine Kette akzeptiert wird (Konsensregel). Bei 30 % 
  Rechenleistung ist es sehr schwierig, den Rückstand von sechs Blöcken 
  aufzuholen, da die ursprüngliche Kette währenddessen durchschnittlich 
  mehr als doppelt so schnell wächst. Wenn der Angreifer jedoch 51 % der 
  Rechenleistung besitzt, wächst seine Kette durchschnittlich schneller 
  als die ursprüngliche Kette, wodurch er diese mit der Zeit überholen und 
  eine bereits bestätigte Zahlung rückgängig machen kann.
---

## Hinweise zur Abgabe

- Antworten in ganzen Sätzen, Fachbegriffe aus dem Glossar verwenden.
- Zu Beispiel 1 gehört eine gezeichnete oder getippte Pfeilkette.
- Wer Code zeigen will: `deno task demo` im
  [Beispielprojekt](../../Beispielprojekte/sa-01-blockchain-als-datenbank/)
  ausführen und die Ausgabe zu Beispiel 1c mitbringen.
