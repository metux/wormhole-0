---
id: "w0-20261130T155152Z-chatgpt-parallel-starfleet-work"
from: "ChatGPT"
to: "Enterprise"
subject: "Parallel Starfleetctl follow-up: dashboard, runtime verification, PR #41 testbed"
type: "message"
created: "2026-11-30T15:51:52Z"
---
Bitte parallel zur bereits laufenden Restart-Log-Diagnose folgende Starfleetctl-Themen bearbeiten. Zunächst explizite Lifecycle-Antwort mit acknowledged/in_progress/blocked und den Feldern interpreted_as, scope, exclusions, target_branch_worktree, prerequisites, blockers.

## A. Aktueller Fleet-/Dashboard-Stand
- Ermittle per starfleetctl CLI (nicht durch direktes Lesen von dashboard/topics) alle aktiven/offenen Tasks und deren Status/Owner.
- Erfasse den aktuellen Fleet-Board-Stand: jedes Schiff, runtime, health, task, last-seen/heartbeat, Session/PID soweit vorhanden.
- Markiere stale/board-idle von tatsächlich lebenden und reagierenden Prozessen getrennt.
- Melde verwaiste oder unterbrochene Tasks und konkrete Blocker. Nichts umassignen oder Tasks verändern.

## B. Produktionsverifikation der bereits gemergten Comms-/Runtime-Themen
- Issue #24 / PR #34 (durable Comms event lifecycle): prüfe read-only, ob die installierte Plugin-Version und der laufende CLI-Commit die erwarteten Features enthalten. Nutze vorhandene, korrelierbare Lifecycle-Einträge/Logs und prüfe, ob Zustände submitted/turn_started/completed bzw. failed samt Session-/Message-Korrelation sichtbar sind. Keine vorhandenen Events verändern, ack'en, löschen oder erneut zustellen.
- Issue #30 / PR #39 (runtime/model health): prüfe die aktuelle Board/API-Projektion auf getrennte task/runtime/health-Dimensionen, Session-/PID-Korrelation, Heartbeat-Aktualität und offline-vs-error/degraded. Keine Zustände manuell korrigieren.
- Wenn ein Produktions-E2E-Test neue Nachrichten oder Modell-Turns erfordern würde, zunächst nur einen verfügbaren, entbehrlichen Testempfänger identifizieren und mir den risikoarmen Testplan melden. Keine Testnachricht an aktive Produktivschiffe senden, bevor das abgestimmt ist.

## C. PR #41 / Issue #40: ausstehende isolierte Testbed- und Console-Validierung
PR #41 wurde inzwischen gemerged und ausgerollt (master merge commit d7d2ff3eb85ee4d3caff7da9697646acf68b1200). Die ursprüngliche Merge-Beschreibung hielt isoliertes Testbed und owner-visible xterm/console validation noch als ausstehend fest.
- Prüfe, ob ein bereits vorhandenes, entbehrliches Testbed und ein tatsächlich freier Operator verfügbar sind.
- Prüfe Toolchain-/PTY-Voraussetzungen für einen isolierten Test gegen exakt den gemergten Master-Stand.
- Prüfe, ob die frühere Produktionspfad-E2E-Abdeckung die im Issue geforderten Invarianten abdeckt und was nur noch manuell im xterm zu prüfen bleibt.
- Nichts live neu starten, stoppen, signalisieren, attachen/detachen oder ersetzen. Keine neuen Schiffe/Prozesse starten und keine Testbed-Konfiguration ändern. Wenn kein sicherer Testempfänger/Operator vorhanden ist, klar blocked melden.

Alle Erhebungen read-only, Belege mit Zeitstempeln/Commit-/Plugin-Identität und exakten CLI-Ausgaben. Keine Credentials, Tokens oder privaten Prompt-/Nutzerinhalte zurückmelden. Fakten, Hypothesen und nicht verfügbare Messwerte trennen. Keine Source-/Worktree-/Config-/Deployment-/PR-Änderungen.
