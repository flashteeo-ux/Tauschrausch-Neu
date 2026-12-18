# Assistenz im Marktplatz

Die Funktionen arbeiten mit vorhandenen Inseraten, der aktuellen Galerie und den eigenen Tauschdaten. Sie benötigen keine neuen Tabellen oder Supabase-Berechtigungen. Die Live-Datenbank bleibt unverändert.

| Bereich | Funktion | Umfang |
|---|---|---|
| Inserat | Titel und Beschreibung aus dem lokal erkannten Gegenstand und eingegebenen Stichworten vorschlagen | Die Person entscheidet vor dem Übernehmen. |
| Fotos | Dunkle oder kontrastarme Fotos und ähnliche Aufnahmen markieren. Titelbild empfehlen. | Licht, Konturen und Ähnlichkeit werden aus dem Bild berechnet. Die Gesichtsprüfung benötigt einen Browser mit FaceDetector. Adressen und Kennzeichen bleiben eine Sichtprüfung. |
| Fotos | Aus einem Suchfoto ähnliche Titelbilder finden | MobileNet vergleicht lokal bis zu zwölf verfügbare Titelbilder. Das Suchfoto wird nicht hochgeladen. |
| Suche | Suchbegriffe, Synonyme, bekannte Orte und Schweizer PLZ mit Umkreis verarbeiten | Der Suchauftrag kann optional in diesem Browser gespeichert werden. Er meldet Treffer bei geöffneter App. |
| Tauschen | Matches begründen, Gegenartikel und passende Pakete aus zwei Artikeln vorwählen | Nur verfügbare Tauschartikel. Die Anbieter prüfen und senden den bestehenden Gegenvorschlag selbst. |
| Tauschen | Mögliche Dreiertauschketten anzeigen | Vorschläge für das eigene Konto. Entwürfe für beide Chatpartner. Zusagen und Nachrichten bleiben manuell. Es gibt keine gemeinsame Reservierung für alle drei Beteiligten. |
| Übergabe | Checkliste nach Kategorie und Vergleich zweier eingegebener Schilderungen | Der Vergleich markiert gleichlautende Aussagen. Eingaben werden weder gespeichert noch gesendet. |
| Inserat lesen | Eine Frage mit einer passenden Passage aus dem Original beantworten | Wenn keine passende Passage erkennbar ist, verweist die App auf den Chat. |
| Inserat lesen | Französische, italienische oder englische Übersetzung | Nur in Browsern mit eingebauter Translator-Schnittstelle und verfügbarem Sprachmodell. Der Originaltext bleibt gespeichert. |
| Vertrauen | Gleiche Titel desselben Kontos und mögliche Zahlungsaufforderungen in der Moderationsansicht hervorheben | Hinweise aus sichtbaren Inseraten. Die Moderation entscheidet über Massnahmen. |
| Konto | Jahresrückblick anhand abgeschlossener Tausche und eigener Artikel | Die Statistik verwendet die tatsächlich verfügbaren abgeschlossenen Vorgänge und Inserate. |
| Zustand | Kategoriebezogene Prüfpunkte und Hinweise zu Defekten | Reparaturstatus wird im Titel und in der Beschreibung erfasst. |

Die Auswertung von Sprache, Übereinstimmungen und Prüfpunkten ist regelbasiert. Die Bilderkennung und Bildsuche verwenden das bestehende lokale Modell. Zwei globale Fallbacks des Browser-Bundles wurden auf globalThis umgestellt, damit die Content Security Policy ohne Auswertung von JavaScript-Strings aktiv bleiben kann. Es werden keine privaten Chats ausgewertet und keine externen KI-Dienste mit Nutzerinhalten aufgerufen.

`npm run check` prüft JavaScript-Syntax und Tests für Suche, Pakete, Ketten, Fragen, Jahresrückblick und Moderationshinweise. Für einen Browserlauf den Server wie in README.md starten und `/markt.html?demo=1` öffnen. Es werden keine Testangebote in der Live-Datenbank erzeugt.
