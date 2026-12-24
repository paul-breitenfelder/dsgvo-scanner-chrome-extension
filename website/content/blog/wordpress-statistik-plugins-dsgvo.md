---
titel: WordPress-Statistik ohne Cookie-Banner? Koko, Burst, Statify und Independent Analytics im Check
datum: 2026-12-24
tag: Analyse
beschreibung: Statistik-Plugins wie Statify oder Koko Analytics laufen auf deinem eigenen Server. Wann du dafür keine Einwilligung brauchst und worauf du achten musst.
bild: /img/blog/wordpress-statistik-plugins-dsgvo.jpg
bild_alt: Bildschirm mit einfachen Balkendiagrammen einer Besucherstatistik
bild_suche: website statistics dashboard
dienste: [koko, burst, statify, independentanalytics]
---

Viele WordPress-Seiten brauchen kein Google Analytics. Sie wollen nur wissen, wie viele Besucher kommen und welche Seiten gelesen werden. Dafür gibt es Statistik-Plugins, die direkt in WordPress laufen. Die bekanntesten sind Statify, Koko Analytics, Burst Statistics und Independent Analytics.

## Der große Vorteil: keine Drittanbieter

Diese Plugins speichern die Zahlen in deiner eigenen WordPress-Datenbank. Kein Skript lädt von fremden Servern, keine Daten gehen an einen Anbieter in den USA. Damit entfallen die schwierigsten Fragen, die Google Analytics aufwirft: Übermittlung in Drittländer, gemeinsame Verantwortung und Auftragsverarbeitung.

Das heißt aber nicht automatisch, dass du keinen Cookie-Banner brauchst.

## Die entscheidende Frage: Wird etwas im Browser gespeichert?

Nach § 25 Abs. 1 TDDDG brauchst du eine Einwilligung, sobald eine Website Informationen im Endgerät speichert oder dort ausliest. Das gilt für Cookies und für den lokalen Speicher des Browsers, egal ob die Daten auf deinem Server bleiben. Ausnahmen gibt es nur für Speicherungen, die für den Dienst unbedingt erforderlich sind (§ 25 Abs. 2 Nr. 2 TDDDG). Eine Besucherstatistik gehört nicht dazu.

Für die Plugins heißt das:

- **Statify** zählt nur Seitenaufrufe. Es setzt keine Cookies und speichert keine IP-Adressen. Damit ist es die sparsamste Variante.
- **Koko Analytics** und **Burst Statistics** können je nach Einstellung Cookies setzen, um wiederkehrende Besucher zu erkennen. Beide lassen sich so einstellen, dass sie ohne Cookies arbeiten.
- **Independent Analytics** wirbt damit, ohne Cookies auszukommen. Prüfe trotzdem nach jedem größeren Update, was im Browser landet.

Läuft ein Plugin ohne Speicherung im Browser, ist § 25 TDDDG nicht berührt. Bleibt die DSGVO: Auch dein Server verarbeitet beim Zählen kurz die IP-Adresse. Dafür kommt das berechtigte Interesse nach Art. 6 Abs. 1 lit. f DSGVO in Frage, wenn das Plugin sparsam arbeitet und keine Profile bildet.

## So richtest du es sauber ein

- Schalte in den Einstellungen alle Optionen ab, die Cookies setzen oder Besucher wiedererkennen.
- Lass IP-Adressen nicht oder nur gekürzt speichern.
- Lösche Rohdaten nach einer festen Frist, wenn das Plugin das anbietet.
- Nenne das Plugin in deiner Datenschutzerklärung, auch wenn es ohne Einwilligung läuft.
- Nutze nur ein Statistik-Plugin. Zwei parallel laufende Tools machen die Prüfung unnötig schwer.

## So prüfst du es

Öffne deine Website, klicke auf den DSGVO-Scanner und nutze „Erstbesuch simulieren“. Der Scanner erkennt die vier Plugins an ihren Dateien auf deinem Server und führt sie als Statistik auf deinem eigenen Server auf. Wichtiger ist die Cookie-Liste: Steht dort ein Cookie oder ein Eintrag im lokalen Speicher, den das Plugin vor der Einwilligung setzt, musst du nachbessern.

## Häufige Fragen

### Brauche ich für Statify einen Cookie-Banner?

Für Statify allein nicht, weil es nichts im Browser speichert. Andere Dienste auf deiner Seite können trotzdem einen Banner nötig machen.

### Reicht es, wenn die Daten auf meinem Server bleiben?

Nein. § 25 TDDDG fragt nicht, wo die Daten landen, sondern ob etwas im Browser gespeichert oder ausgelesen wird. Ein Cookie auf deiner eigenen Domain braucht genauso eine Einwilligung.

### Kann ich Google Analytics einfach durch ein Plugin ersetzen?

Für einfache Besucherzahlen ja. Wer Kampagnen auswerten oder Werbung messen will, kommt mit diesen Plugins nicht weit. Dafür bleibt dann nur ein Tool mit Einwilligung.
