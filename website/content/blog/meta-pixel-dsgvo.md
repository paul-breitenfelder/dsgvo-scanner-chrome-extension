---
titel: Meta Pixel und DSGVO – was Website-Betreiber wissen müssen
datum: 2026-12-17
tag: Basics
beschreibung: Der Meta Pixel meldet Besuche deiner Website an Facebook und Instagram. Ohne Einwilligung darf er nicht laden. So setzt du ihn sauber ein und prüfst es.
bild: /img/blog/meta-pixel-dsgvo.jpg
bild_alt: Smartphone mit Social-Media-Apps neben einem Glas Kaffee auf einem Holztisch
bild_credit: Nathan Dumlao
bild_quelle: https://unsplash.com/photos/kLmt1mpGJVg
unsplash_id: kLmt1mpGJVg
bild_original: https://images.unsplash.com/photo-1603145733146-ae562a55031e
bild_suche: smartphone social media apps
---

Wer Werbung auf Facebook oder Instagram schaltet, will wissen, ob sie wirkt. Dafür gibt es den Meta Pixel. Ein kleines Skript auf der eigenen Website meldet Besuche und Käufe an Meta. Genau deshalb ist er aus Datenschutzsicht heikel.

## Was der Pixel macht

Der Pixel lädt ein Skript von `connect.facebook.net` und schickt Ereignisse an `facebook.com/tr`. Dazu gehören aufgerufene Seiten, Klicks auf „In den Warenkorb“ oder ein abgeschlossener Kauf. Dabei werden Cookies gesetzt und die IP-Adresse übertragen. Meta kann die Daten mit Konten auf Facebook und Instagram verknüpfen und für eigene Werbezwecke nutzen.

## Ohne Einwilligung geht es nicht

Der Pixel speichert und liest Informationen im Browser. Dafür brauchst du nach § 25 TDDDG eine Einwilligung. Für die Weitergabe der Daten an Meta gilt zusätzlich die DSGVO, hier kommt nur die Einwilligung nach Art. 6 Abs. 1 lit. a DSGVO in Frage. Der Pixel darf also erst laden, wenn jemand im Cookie-Banner zugestimmt hat.

Dazu kommt die Frage der Verantwortung. Der Europäische Gerichtshof hat 2019 entschieden, dass ein Websitebetreiber, der den Facebook-„Gefällt mir“-Button einbindet, für das Erheben und Übermitteln der Daten gemeinsam mit Facebook verantwortlich ist (Urteil vom 29.07.2019, Az. C-40/17, „Fashion ID“). Das lässt sich auf den Pixel übertragen. Du brauchst deshalb eine Vereinbarung nach Art. 26 DSGVO. Meta stellt dafür eine Zusatzvereinbarung zu den Nutzungsbedingungen der Business Tools bereit.

## Was die Gerichte gerade sagen

Am 17.12.2026 hat der Bundesgerichtshof entschieden, dass auch Drittanbieter von Cookies selbst an § 25 TDDDG gebunden sind (Az. I ZR 5/26). Sie können also auf Unterlassung und Schadensersatz haften, nicht nur der Websitebetreiber. Der Fall geht zurück an das Oberlandesgericht Frankfurt am Main. Für dich ändert das wenig: Deine eigene Pflicht, vorher eine Einwilligung einzuholen, bleibt bestehen.

Kurz zuvor, am 09.12.2026, hat das Gericht der Europäischen Union eine Klage von Meta gegen den Europäischen Datenschutzausschuss abgewiesen (Az. T-8/24). Es ging um ein Verbot bestimmter Datenverarbeitung für personalisierte Werbung. Das Thema bleibt also in Bewegung.

## Vorsicht bei der Conversions API

Viele Shops nutzen neben dem Pixel die Conversions API. Sie schickt die Daten direkt von deinem Server an Meta, nicht über den Browser des Besuchers. Ein Cookie-Banner blockiert das nicht automatisch. Du musst selbst dafür sorgen, dass dein Server nur Daten sendet, wenn eine Einwilligung vorliegt.

## So setzt du den Pixel sauber ein

- Lade den Pixel nur über dein Consent-Tool und erst nach Zustimmung.
- Nenne Meta im Cookie-Banner und in der Datenschutzerklärung.
- Verknüpfe die Conversions API mit dem Einwilligungsstatus.
- Schließe die Vereinbarung zur gemeinsamen Verantwortung ab.

## So prüfst du es

Öffne deine Website, klicke auf den DSGVO-Scanner und nutze „Erstbesuch simulieren“. Taucht „Meta Pixel (Facebook)“ unter den Drittanbietern auf, bevor du zugestimmt hast, lädt der Pixel zu früh. Der Scanner erkennt auch einen Pixel, der direkt im Quelltext mit `fbq('init'` gestartet wird. Server-seitige Übertragungen über die Conversions API sieht er nicht, weil sie den Browser nicht berühren.

## Häufige Fragen

### Reicht ein Hinweis in der Datenschutzerklärung?

Nein. Ein Hinweis informiert, ersetzt aber keine Einwilligung. Der Pixel darf erst laden, wenn jemand aktiv zugestimmt hat.

### Darf ich den Pixel als „technisch notwendig“ einstufen?

Nein. Der Pixel dient der Werbung und der Erfolgsmessung. Für den Betrieb deiner Website ist er nicht nötig.

### Gilt das auch für den „Gefällt mir“-Button?

Ja. Auch Social Plugins von Facebook übertragen Daten an Meta, sobald sie laden. Genau darum ging es im Urteil „Fashion ID“.
