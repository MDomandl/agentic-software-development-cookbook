# AO-Sicherheitsroadmap

## Ziel und Einordnung

Diese Roadmap dokumentiert den erreichten Stand der AO-Isolationsarbeit, die nächsten Entwicklungsschritte und die noch offenen Sicherheitsrisiken.

Praktisch validierte Prototypen sind noch kein Nachweis einer produktiv durchgesetzten Isolation. Insbesondere ist der Go-Docker-Lifecycle-Prototyp noch nicht in die produktive AO-Runtime integriert.

## Verbindliche Entwicklungsregel: AO Capability First

Vor jeder Erweiterung müssen der aktuelle AO-Upstream und die bereits vorhandenen AO-Funktionen geprüft werden.

Dabei gilt:

* vorhandene Runtime-, Lifecycle-, Adapter- und Cleanup-Funktionen zuerst erfassen
* bestehende Schnittstellen wiederverwenden und erweitern, wenn sie den Sicherheitsbedarf tragen können
* eine neue Implementierung nur für eine konkret belegte Funktionslücke vorsehen
* parallele oder doppelte Implementierungen vermeiden
* Abweichungen vom AO-Upstream und ihre Notwendigkeit ausdrücklich dokumentieren

Diese Prüfung ist ein verbindliches Eingangskriterium für jeden weiteren Roadmap-Schritt.

## Roadmap

### H1 – Bubblewrap-Prototyp

Status: implementiert und validiert

Der Bubblewrap-Prototyp wurde implementiert und validiert. Draft-PR #1 bleibt unverändert.

### H2 – systemd-Adapter

Status: Design vorhanden, Implementierung zurückgestellt

Das Design für einen systemd-Adapter liegt vor. Die Implementierung ist zurückgestellt und darf erst nach einer erneuten Prüfung des aktuellen AO-Upstreams und der vorhandenen AO-Schnittstellen aufgenommen werden.

### H3 – Docker-Isolation unter Windows

Status: praktisch validiert

Die Docker-Isolation wurde unter Windows mit Docker Desktop erfolgreich praktisch validiert. Diese Validierung belegt die grundsätzliche technische Umsetzbarkeit in dieser Umgebung, aber noch keine vollständige Sicherheitsdurchsetzung in einer produktiven AO-Integration.

### H4 – AO-Runtime und Lifecycle

Status: untersucht

Die AO-Runtime, ihr Lifecycle und der bereits vorhandene Docker-`ContainerReaper` wurden untersucht. Diese Bestandsaufnahme ist die Grundlage für die weitere Integration; vorhandene Lifecycle- und Cleanup-Funktionen sind gemäß **AO Capability First** wiederzuverwenden.

### H5.1 – Go-Docker-Lifecycle-Prototyp

Status: implementiert und technisch geprüft

Der Go-Docker-Lifecycle-Prototyp wurde implementiert. Dabei wurden folgende Prüfungen erfolgreich abgeschlossen:

* 19 Haupttests bestanden
* `gofmt` erfolgreich
* `go vet` erfolgreich

Referenzstand:

* Branch: `h5/docker-lifecycle`
* Commit: `5ce68ca32c5c1815f81efbed3bdc7a176816dd77`

Der Prototyp ist noch nicht produktiv in AO integriert. Der Referenzstand beschreibt daher einen geprüften Entwicklungsstand, nicht den Abschluss der Sicherheitsarbeit.

### H5.2 – Docker-Integration in AO

Status: geplant

Der Docker-Lifecycle soll später über vorhandene AO-Schnittstellen in die Runtime integriert werden. Vor der Umsetzung sind AO-Upstream, bestehende Adapter- und Lifecycle-Funktionen sowie der `ContainerReaper` erneut abzugleichen. Die Integration muss Start, Überwachung, Beendigung, Fehlerbehandlung und Cleanup als zusammenhängenden Lifecycle behandeln.

### H6 – Kontrollierter Codex-Worker

Status: geplant

Auf Basis der integrierten Docker-Isolation soll ein kontrollierter Codex-Worker entstehen. Der Worker darf erst als sicherheitsrelevant belastbar gelten, wenn Credentials, Git-Arbeitsbereiche, Ressourcen, Logs, Recovery und die tatsächlich wirksame Containerkonfiguration kontrolliert und geprüft sind.

### H7 – Sicherheitsnachweise und optionale Claude-Code-Integration

Status: geplant

Für den produktiven Einsatz sind reproduzierbare Sicherheitsnachweise zu erstellen. Sie müssen sowohl erlaubte Arbeitsabläufe als auch erwartete Abweisungen und Fehlerfälle abdecken.

Eine Claude-Code-Integration ist optional und nachgelagert. Sie darf vorhandene AO- und Worker-Schnittstellen nutzen, aber keine zweite Lifecycle- oder Isolationsimplementierung einführen.

## Offene Sicherheitsrisiken

### Credential-Isolation

Es ist noch nachzuweisen, dass ein Worker ausschließlich die für seinen Auftrag notwendigen Credentials erhält. Host-Credentials, nicht benötigte Tokens und Secrets anderer Läufe dürfen weder im Container noch über Umgebungsvariablen, Mounts, Prozessinformationen, Artefakte oder Logs zugänglich sein. Ausgabe-Redaktion, begrenzte Gültigkeit und Widerruf müssen Teil des Konzepts sein.

### Git-Worktree-Trennung

Parallele oder aufeinanderfolgende Worker benötigen eindeutig getrennte Git-Worktrees, Branches und Schreibbereiche. Zu verhindern sind Zugriffe auf fremde Arbeitsstände, unbeabsichtigte Änderungen am Haupt-Worktree sowie Kollisionen bei Branch-, Lock- und Cleanup-Vorgängen. Anlage, Zuordnung und Entfernung eines Worktrees müssen auch nach Abbrüchen nachvollziehbar bleiben.

### Container-Recovery

Nach Prozessabstürzen, AO-Neustarts, Docker-Daemon-Ausfällen oder abgebrochenen Läufen können verwaiste Container und Ressourcen verbleiben. Die Recovery muss den tatsächlichen Docker-Zustand mit dem AO-Zustand abgleichen und Cleanup wiederholbar sowie sicher ausführen. Der vorhandene `ContainerReaper` ist dabei einzubeziehen und darf nicht durch eine konkurrierende Cleanup-Logik dupliziert werden.

### Tatsächliche Docker-Sicherheitsdurchsetzung

Die erfolgreiche praktische Validierung beweist noch nicht, dass die vorgesehene Sicherheitskonfiguration in jedem produktiven Startpfad wirksam ist. Nachzuweisen sind die effektiv angewendeten Rechte, Capabilities, Mounts, Netzwerkregeln, Benutzerzuordnungen und Dateisystemgrenzen. Tests müssen außerdem zeigen, dass unzulässige Konfigurationen abgewiesen werden und kein unsicherer Fallback erfolgt.

### Ressourcen- und Logbegrenzung

Für CPU, Arbeitsspeicher, Prozesse, Laufzeit, Speicherplatz und Logvolumen fehlen noch belastbare Grenzwerte und Nachweise. Limits müssen nicht nur konfiguriert, sondern zur Laufzeit durchgesetzt werden. Logs brauchen Größenbegrenzung, Rotation beziehungsweise kontrollierte Aufbewahrung und Schutz vor der Ausgabe von Credentials oder anderen sensiblen Daten.

### Offenes Git-Konfigurationsfinding im Python-Validator

Das Git-Konfigurationsfinding im Python-Validator ist weiterhin offen. Ursache, Tragweite und Behebung müssen geklärt und anschließend durch einen Regressionstest abgesichert werden. Bis dahin kann der Validator nicht als vollständiger Sicherheitsnachweis für die Git-Isolation gelten.

## Abschlusskriterien

Die Roadmap ist sicherheitstechnisch erst abgeschlossen, wenn:

* die produktive AO-Integration vorhandene AO-Funktionen nachweislich wiederverwendet
* alle oben genannten Risiken durch Implementierung und reproduzierbare Negativ- wie Positivtests abgedeckt sind
* Recovery und Cleanup auch nach erzwungenen Abbrüchen funktionieren
* die effektive Containerkonfiguration geprüft und nicht nur als Soll-Konfiguration dokumentiert ist
* das Git-Konfigurationsfinding im Python-Validator geschlossen ist
* Sicherheitsgrenzen, bekannte Restrisiken und Betriebsanforderungen aktuell dokumentiert sind
