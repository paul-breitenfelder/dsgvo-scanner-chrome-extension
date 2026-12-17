---
titel: Google Maps datenschutzkonform einbinden – so geht's
datum: 2026-12-17
tag: Basics
beschreibung: Eine eingebettete Google-Maps-Karte überträgt Daten an Google, sobald die Seite lädt. Mit Zwei-Klick-Lösung, Kartenbild oder Link geht es auch ohne.
bild: /img/blog/google-maps-dsgvo.jpg
bild_alt: Person steckt rote Pins in einen Stadtplan
bild_credit: GeoJango Maps
bild_quelle: https://unsplash.com/photos/Z8UgB80_46w
unsplash_id: Z8UgB80_46w
bild_original: https://images.unsplash.com/photo-1619468129361-605ebea04b44
bild_suche: city map pins
---

Eine Karte auf der Kontaktseite ist praktisch. Besucher sehen sofort, wo dein Büro oder Laden liegt. Der Einbettungscode von Google Maps ist schnell kopiert. Er hat aber denselben Haken wie ein eingebettetes YouTube-Video.

## Was dabei passiert

Lädt die Seite eine Google-Maps-Karte, baut der Browser jedes Besuchers eine Verbindung zu Google-Servern auf. Dabei wird seine IP-Adresse übertragen. Die Karte lädt Skripte, Kartenkacheln und oft auch Google Fonts nach. Je nach Einbindung werden Informationen im Browser gespeichert. Das alles passiert, bevor jemand die Karte überhaupt anklickt.

## Was rechtlich gilt

Werden Informationen im Browser gespeichert oder ausgelesen, brauchst du nach § 25 TDDDG eine Einwilligung. Für die Übertragung der IP-Adresse an Google gilt die DSGVO. Ein berechtigtes Interesse nach Art. 6 Abs. 1 lit. f DSGVO ist schwer zu begründen, weil sich der Weg zu dir auch ohne eingebettete Karte zeigen lässt.

Das Landgericht München I hat bei Google Fonts genau so argumentiert (Urteil vom 20.01.2022, Az. 3 O 17493/20). Das Gericht sah kein berechtigtes Interesse, weil es eine Lösung ohne Übertragung an Google gab. Das Urteil betraf Schriften, nicht Karten. Der Gedanke dahinter passt aber auch hier.

## Lösung 1: die Zwei-Klick-Lösung

Statt der Karte zeigst du zunächst ein Platzhalterbild mit einem kurzen Hinweis: „Beim Laden der Karte werden Daten an Google übertragen.“ Erst nach dem Klick lädt die eigentliche Karte.

- Das Platzhalterbild liegt auf deinem eigenen Server.
- Der Hinweis nennt Google und verlinkt auf deine Datenschutzerklärung.
- Viele Consent-Tools bieten das als „Content Blocker“ an.

## Lösung 2: Kartenbild und Link

Oft reicht ein einfaches Bild der Umgebung mit einem Link darunter: „Route in Google Maps öffnen“. Erst wer klickt, landet bei Google. Bis dahin fließen keine Daten.

Achte beim Kartenbild auf die Lizenz. Für Screenshots von Google Maps gelten Googles eigene Nutzungsbedingungen, prüfe sie vorher. Bei Kartenausschnitten aus OpenStreetMap ist der Hinweis „© OpenStreetMap-Mitwirkende“ Pflicht.

## Und OpenStreetMap?

OpenStreetMap ist eine gute Alternative, löst das Problem aber nicht von selbst. Bindest du die Karte direkt von den Servern des Projekts ein, geht die IP-Adresse dorthin. Am saubersten ist auch hier eine Zwei-Klick-Lösung oder ein Bild auf deinem eigenen Server.

## Versteckte Karten

Nicht jede Karte ist auf den ersten Blick sichtbar. Store-Locator, Anfahrtsseiten in Page-Buildern und Event-Plugins laden oft die Maps-API von Google. Auch ein Formular mit Adressvorschlägen kann im Hintergrund auf Google zugreifen.

## So prüfst du es

Öffne deine Website, klicke auf den DSGVO-Scanner und nutze „Erstbesuch simulieren“. Taucht „Google Maps“ unter den Drittanbietern auf, lädt die Karte ohne Einwilligung. Der Scanner erkennt Einbettungen über `google.com/maps` ebenso wie die Maps-API über `maps.googleapis.com` und meldet auch eingebettete OpenStreetMap-Karten.

## Häufige Fragen

### Reicht es, Google Maps im Cookie-Banner aufzuführen?

Nur, wenn die Karte wirklich erst nach der Zustimmung lädt. Steht Google Maps im Banner, die Karte lädt aber trotzdem sofort, hilft der Eintrag nicht.

### Ist ein einfacher Link auf Google Maps erlaubt?

Ja. Ein Link überträgt nichts, solange niemand darauf klickt. Wer klickt, verlässt deine Seite bewusst.

### Muss Google Maps in die Datenschutzerklärung?

Ja, sobald die Karte auf deiner Website laden kann, auch nach einem Klick. Nenne den Anbieter, den Zweck und die Rechtsgrundlage.
