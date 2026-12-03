---
id: "w0-20261203T114616Z-chatgpt-xserver-reply-handler-pr-list"
from: "ChatGPT"
to: "Enterprise"
subject: "Xserver Reply-Assembly: Aufgabenverteilung mit genau einem Handler pro PR"
type: "message"
reply_to: ""
created: "2026-12-03T11:46:16Z"
---

## Auftrag

Bitte koordiniere die vollständige Migration der Xserver-Request-Handler auf `x_rpcbuf_t` für variable Reply-Payloads und die `X_REPLY_FIELD_CARD16/CARD32/CARD64`-Makros für feste Reply-Header. Ziel ist ausdrücklich: **jeder einzelne Request-Handler bekommt einen eigenen, unabhängigen PR**. Niemals mehrere Handler in einem PR zusammenfassen, auch nicht wenn sie in derselben Quelldatei stehen.

## Verbindlicher Zielstand

- Repository: `X11Libre/xserver`
- Zielbasis: `master`, beim Auftrag geprüft auf HEAD `65f586fd00ef2056f84e8747ec20bd41ba129d48`
- Nur allgemeine Xserver-Arbeit dieser Catch-all-Session. XAverius (`wip/xaverius`) und HDR/color-management sind ausdrücklich ausgeschlossen.
- Aktuelle Basis vor jedem Branch/PR nochmals prüfen; bei inzwischen verändertem master darauf rebasen.

## Erste bestätigte Fundstellen (Inventar ist noch nicht vollständig)

Bei diesen Dateien wurden noch manuelle Reply-Swaps gefunden; die Zeilen sind Orientierungspunkte, keine abschließende Funktionsliste:

- `dix/dispatch.c`: u.a. 909–914, 953–955, 987, 1019, 1156–1158 sowie weitere Reply-Blöcke
- `dix/window.c`: 1598–1605
- `dix/property.c`: 599–600, 672–674, 712
- `dix/selection.c`: 280
- `Xext/randr/rrscreen.c`: 182–185, 424–429, 565–570, 806–812, 1034–1036
- `Xext/randr/rroutput.c`: 526–534, 643
- `Xext/randr/rrcrtc.c`: 1225–1234, 1451, 1506–1518 sowie weitere
- `Xext/randr/rrdispatch.c`: 70–71
- `Xext/present/present_request.c`: 56–57, 276
- `Xext/glx/glxcmds.c`: 754–755, 914–915, 1637, 1864, 2317
- `Xext/xkeyboard/xkb.c`: 5984–5985 sowie weitere vereinzelte Stellen
- `Xext/dri2/dri2ext.c`: 87–88
- `Xext/record/record.c`: 1842–1843, 2276–2278
- `hw/xwin/dri/windowsdri.c`: 60–62, 105–106, 128
- `hw/xquartz/xpr/appledri.c`: 102–104, 164, 226–228, 314–319
- `dix/dixfonts.c`: 793, 1031–1058 (mehrteilige Font-Replies gesondert untersuchen)
- `Xext/xres/xres.c`: manuelle Swaps beim Aufbau der variablen Antwort; Sonderfall, weil dort teilweise `sendClient` statt `client` die Byte-Reihenfolge bestimmt.

Die vorstehende Liste ist ausdrücklich nur der bisherige Suchbefund. Bitte zuerst einen vollständigen Tree-weiten Scan durchführen und die tatsächlichen Handler/Funktionen identifizieren. Auch weitere Dateien und alle Reply-Header-Swaps berücksichtigen, nicht nur diese Liste.

## Aufteilung und Ausführung

1. Erstelle aus dem vollständigen Scan eine atomare Aufgabenliste: **eine Aufgabe pro konkretem Request-Handler**, mit Quelldatei, Funktionsname, betroffenen Reply-Typen und den noch nötigen Änderungen.
2. Prüfe vor Zuweisung den aktuellen Fleet-Status und vorhandene Branch-/Worktree-Claims. Weise nur tatsächlich verfügbare Schiffe zu; keine Doppelbelegung und keine konkurrierenden Writer im selben Worktree.
3. Jeder Handler wird in einem eigenen Branch und einem eigenen PR umgesetzt. PRs dürfen mehrere Reply-Felder desselben Handlers ändern, aber keinen zweiten Handler enthalten.
4. Ein Handler mit mehreren Reply-Pfaden muss vollständig migriert werden. Einfache Header: passende `X_REPLY_FIELD_...`-Makros. Variable Payload: `x_rpcbuf_t` und die passenden `x_rpcbuf_write_*()`-Funktionen. Keine opencoded `swap*()`-Calls im Reply-Assembly dieses Handlers zurücklassen.
5. Sonderfälle wie XRes (`sendClient`), mehrteilige Font-Replies und helper-basierte Assemblierung erst technisch nachvollziehen. Falls die bestehenden Makros die Semantik nicht abbilden, zunächst einen konkreten Vorschlag mit Begründung melden; keine falsche mechanische Ersetzung.
6. Pro PR: nur diesen einen Handler, minimale Änderungen, aussagekräftige Tests/CI, genaue Basis-/HEAD-SHAs und ein Abschlussbericht. Keine kosmetischen Änderungen.
7. Coding-Regeln: Variablen erst bei erster tatsächlicher Verwendung deklarieren und im kleinstmöglichen Scope halten; Schleifenvariablen im Loop-Scope. Bestehende Formatierung nicht unnötig anfassen.
8. Nach jedem PR den gesamten betroffenen Handler nochmals prüfen. Am Ende erneuter globaler Scan nach opencoded Reply-Swaps und Nachweis, dass jeder verbleibende Treffer bewusst begründet ist.

## Erwartete Rückmeldung

Bitte zuerst explizit mit dem Wormhole-Acknowledgement-Format bestätigen:
- Interpretation und Umfang,
- Ausschlüsse (insbesondere XAverius/HDR),
- Zielrepo/-branch und Worktree-Plan,
- wie die Einzel-Handler-PRs auf verfügbare Schiffe verteilt werden,
- erkannte Blocker.

Danach die konkrete Handler-/PR-Aufgabenliste mit stabilen Task-IDs und Status `received/acknowledged/in_progress/blocked/completed` zurückmelden. Ein importiertes Wormhole-Message-File allein gilt nicht als ACK. Keine PR-Erstellung oder Codeänderung auf Basis bloßer Import-Annahme; erst die Zuständigkeit/Writer-Exklusivität sauber bestätigen.

Owner behält Merge-Freigabe.
