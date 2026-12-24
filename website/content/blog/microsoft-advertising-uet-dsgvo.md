---
titel: Microsoft Advertising (Bing UET) und DSGVO – so setzt du das Tag richtig ein
datum: 2026-12-24
tag: Basics
beschreibung: Das UET-Tag von Microsoft Advertising misst Conversions aus Bing-Anzeigen. Ohne Einwilligung darf es nicht laden. So bindest du es sauber ein und prüfst es.
bild: /img/blog/microsoft-advertising-uet-dsgvo.jpg
bild_alt: Laptop mit geöffneter Suchmaschine auf einem Schreibtisch
bild_suche: laptop search engine desk
dienste: [bing]
---

Wer Anzeigen über Microsoft Advertising schaltet, also auf Bing, Yahoo oder DuckDuckGo, will wissen, ob sie zu Anfragen oder Käufen führen. Dafür gibt es das Universal Event Tracking, kurz UET. Es ist das Gegenstück zum Conversion-Tracking von Google Ads und genauso heikel.

## Was das UET-Tag macht

Das Tag lädt ein Skript von `bat.bing.com` und meldet jeden Seitenaufruf an Microsoft. Dabei setzt es Cookies wie `_uetsid` und `_uetvid` auf deiner Domain. Dazu kommt oft das Cookie `MUID`, mit dem Microsoft Browser über viele Websites hinweg wiedererkennt. Klickt jemand auf eine Anzeige, hängt Microsoft außerdem eine Klick-Kennung (`msclkid`) an die Adresse deiner Seite.

Aus diesen Daten baut Microsoft Zielgruppen für Remarketing und ordnet Conversions den Anzeigen zu. Mit dem Betrieb deiner Website hat das nichts zu tun.

## Ohne Einwilligung geht es nicht

Das Tag speichert und liest Informationen im Browser. Dafür brauchst du nach § 25 Abs. 1 TDDDG eine Einwilligung. Die Ausnahme für „unbedingt erforderliche“ Cookies greift nicht, denn Werbemessung braucht deine Website nicht. Für die Weitergabe der Daten an Microsoft gilt zusätzlich die DSGVO. Hier kommt nur die Einwilligung nach Art. 6 Abs. 1 lit. a DSGVO in Frage.

Die Einwilligung muss aktiv erteilt werden. Ein vorausgewähltes Häkchen reicht nicht, das hat der Europäische Gerichtshof klargestellt (Urteil vom 01.10.2019, Az. C-673/17, „Planet49“). Der Bundesgerichtshof hat das für Deutschland übernommen (Urteil vom 28.05.2020, Az. I ZR 7/16).

Microsoft ist unter dem EU-US Data Privacy Framework zertifiziert. Das regelt die Übermittlung in die USA, ersetzt aber keine Einwilligung für das Tag selbst.

## Der UET-Einwilligungsmodus

Microsoft bietet einen eigenen Einwilligungsmodus an, ähnlich dem Consent Mode von Google. Dein Consent-Tool übergibt dem Tag dabei, ob jemand zugestimmt hat:

```js
window.uetq = window.uetq || [];
window.uetq.push('consent', 'default', { ad_storage: 'denied' });
```

Nach der Zustimmung meldet das Consent-Tool `granted`. Microsoft verlangt diese Signale für Besucher aus dem EWR, Großbritannien und der Schweiz. Wichtig: Auch mit `denied` lädt das Skript und baut eine Verbindung zu Microsoft auf. Am sichersten ist es, das Tag erst nach der Zustimmung zu laden und den Einwilligungsmodus zusätzlich zu nutzen.

## So setzt du das Tag sauber ein

- Lade das UET-Tag nur über dein Consent-Tool und erst nach Zustimmung.
- Nenne Microsoft Advertising im Cookie-Banner und in der Datenschutzerklärung.
- Prüfe den Google Tag Manager: Dort steckt das UET-Tag oft ohne passenden Auslöser.
- Schalte Remarketing in Microsoft Advertising nur ein, wenn deine Einwilligung es abdeckt.

## So prüfst du es

Öffne deine Website, klicke auf den DSGVO-Scanner und nutze „Erstbesuch simulieren“. Taucht „Microsoft Advertising (Bing UET)“ unter den Drittanbietern auf, bevor du zugestimmt hast, lädt das Tag zu früh. In der Cookie-Liste erkennst du die Cookies `_uet…` und `MUID` und siehst, ob sie schon vor der Einwilligung gesetzt werden.

## Häufige Fragen

### Reicht ein Hinweis in der Datenschutzerklärung?

Nein. Ein Hinweis informiert nur. Das Tag darf erst laden, wenn jemand im Cookie-Banner aktiv zugestimmt hat.

### Ich schalte keine Bing-Anzeigen mehr. Was tun?

Entferne das Tag vollständig, auch aus dem Tag Manager und aus Plugins. Ein vergessenes Tag sammelt weiter Daten, ohne dass du davon etwas hast.

### Ersetzt der Einwilligungsmodus den Cookie-Banner?

Nein. Er gibt nur weiter, was der Besucher im Banner gewählt hat. Ohne Banner gibt es keine Entscheidung, die er weitergeben könnte.
