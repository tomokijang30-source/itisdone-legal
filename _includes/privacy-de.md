# Datenschutzerklärung

Diese Erklärung beschreibt, wie **It Is Done** (die „App“), betrieben von **Ring** (Einzelunternehmen, vertreten durch Yuseung Jang, „wir“), mit deinen Daten umgeht.

Gültig ab: **2026-12-23** (vorherige Fassung: 2026-12-19)

## 1. Zusammenfassung

- Die App hat **keine Registrierung und keine Anmeldung.** Wir erheben weder deine E-Mail-Adresse noch Telefonnummer, deinen Standort, deine Kontakte oder Fotos. Der Name, den du in der App angibst, verlässt dein Gerät nie. Einzige Ausnahme: Wenn du in einer Antwort selbst einen Platzhalter wie „(mein Name)“ schreibst, setzt die App deinen Namen dort ein, und dieser Szenentext wird wie unter Punkt 1 unten beschrieben übermittelt.
- Deine Affirmation, dein Name, deine Szene, die Audiodatei deiner Szene und deine täglichen Einträge werden **auf deinem iPhone gespeichert.** Wir bewahren keine Kopie auf einem Server auf. (Ist das iCloud-Backup aktiviert, sind diese Daten in deinem Apple-Backup enthalten.)
- Daten verlassen dein Gerät nur in zwei Fällen, und zwar nur dann, wenn du dich dafür entscheidest:
  1. **Deine Szene schreiben und mit Stimme hören.** Nur wenn du auf **Ja, lies sie mir vor** tippst: Deine Antworten im Onboarding (nie dein Name) gehen über unseren Relay-Server an die Claude API von Anthropic. Sie schreibt die Nachfragen, deine Szene und die Affirmation in einem Satz, die du jeden Tag sprichst. Wenn deine Antworten andere Menschen mit Namen nennen, werden auch diese Namen übermittelt; ein Wort wie „Mama“ oder „eine Freundin“ funktioniert genauso gut. Danach geht der Szenentext an Typecast, einen Sprachdienst von Neosapience, der daraus die Stimme macht. Mit „Szenentext“ sind im Folgenden die Szene und die Affirmation gemeint. Tippst du auf **Nichts senden, ich schreibe selbst**, verlässt nichts dein Gerät: Du schreibst selbst einen Satz und kannst ihn mit deiner eigenen Stimme aufnehmen. Aufnahmen deiner eigenen Stimme, die du in der App machst (dann oder später), bleiben auf deinem iPhone und werden nie hochgeladen. Die App fragt erst nach dem Mikrofonzugriff, wenn du zum ersten Mal eine Aufnahme startest, und du kannst die Aufnahme in den Einstellungen löschen. Die in der App enthaltenen Sprachaufnahmen der Anleitung werden nur auf deinem Gerät abgespielt.
  2. **Backups, die du exportierst.** Unter **Einstellungen > Einträge exportieren und wiederherstellen** erstellt ein Export eine Datei mit deiner Szene, deinen Einträgen und deinen Audiodateien. Über das Teilen-Menü geht sie an den Ort, den du auswählst (Dateien, AirDrop, Mail usw.). Wir erhalten diese Datei nie.
- Wir verwenden keine Werbe-SDKs und kein App-Tracking (App Tracking Transparency), und wir verfolgen dich nicht über Apps oder Websites anderer Unternehmen hinweg.
- **Anonyme Nutzungsdaten und Fehlerberichte** werden **nur gesendet, wenn du in der App auf Erlauben tippst.** Lehnst du ab, funktionieren alle Funktionen und Käufe genau gleich.
- Anonyme Nutzungsdaten enthalten nie, was du eingibst, und auch nicht den Inhalt deiner Antworten im Onboarding. Einige wenige Ereignisse enthalten nur einen Ja/Nein-Wert (zum Beispiel, ob ein graues Beispielwort in deiner Antwort gelandet ist) oder einen Längenbereich (zum Beispiel, wie lang eine neu geschriebene Szene ist).

## 2. Welche Daten wir verarbeiten und warum

| Kategorie | Daten | Zweck | Wann |
|---|---|---|---|
| Anonyme Nutzungsdaten | Eine zufällige anonyme ID; ein festgelegter Satz von Ereignissen (etwa der Fortschritt im Onboarding oder das Aufrufen des Kaufbildschirms) und ihre Werte (etwa Schrittnummer, Ja/Nein-Werte, Längenbereiche, gekauftes Produkt, Preis und Währung); App-Version; Gerätetyp und Betriebssystemversion; Sprache; ungefähres Land bzw. ungefähre Stadt, abgeleitet aus der IP-Adresse | Herausfinden, wo Nutzer hängen bleiben, und die App verbessern | **Nur mit deiner Einwilligung** |
| Fehlerberichte | Fehlername und Fehlermeldung (nur der Name, wenn die Meldung lang ist oder deine Eingaben enthalten könnte), Stelle im Code, App- und Betriebssystemversion | Abstürze und Fehler finden und beheben | **Nur mit deiner Einwilligung** |
| Kaufstatus | Anonyme Käufer-ID; Kauf- und Abo-Verlauf (Produkt, Zeitraum, Testphase, Status von Verlängerung bzw. Kündigung); Land des Stores | Freischalten, was du gekauft hast, und Käufe wiederherstellen | Wenn du kaufst oder wiederherstellst (unabhängig vom Einwilligungsschalter) |
| Support-E-Mail | Deine E-Mail-Adresse und Nachricht sowie die am Ende der E-Mail angefügte App-Version und Build-Nummer, iOS-Version, Gerätemodell und Sprache | Deine Nachricht beantworten | Wenn du uns über Einstellungen > Kontakt schreibst |
| Szene schreiben | Deine Antworten im Onboarding (was du dir wünschst, was du als Erstes tun willst, wenn es so weit ist, die gewählten Gefühlswörter, deine ersten Worte, wenn es passiert, deine Antworten auf Nachfragen sowie die Person, die sich am meisten freuen würde (so, wie du sie nennst, z. B. „Mama“), mit den Worten, die du von ihr hörst; nie dein Name), Sprache, eine zufällige Geräte-ID für das Tageslimit, deine IP-Adresse | Die Nachfragen, deine Szene und deine tägliche Affirmation in einem Satz schreiben | **Nur wenn du es in der App erlaubst**, während du im Onboarding antwortest und wenn deine Szene entsteht |
| Szenenstimme | Der Szenentext, seine Sprache, eine zufällige Geräte-ID für das Tageslimit, deine IP-Adresse | Deine Szene in eine Audiodatei umwandeln, die auf deinem Gerät gespeichert wird | **Nur wenn du es in der App erlaubst**, sobald deine Szene erstmals entsteht oder sich ändert |

- Zahlungsdaten (etwa Kartennummern) verarbeitet Apple. Wir erhalten sie nie.
- Eine Backup-Datei wird auf deinem Gerät erstellt und geht nur dorthin, wohin du sie sendest; wir verarbeiten sie also nicht. Sie enthält deine eigenen Worte und Audiodateien. Bewahre sie so auf, wie du ein privates Dokument aufbewahren würdest.
- Wir versuchen nicht, dich anhand dieser Daten persönlich zu identifizieren.

## 3. Dienstleister und Übermittlung ins Ausland

Wir setzen die folgenden Dienstleister ein. Jeder von ihnen schützt deine Daten nach seiner eigenen Datenschutzerklärung und vertraglichen Vereinbarungen (etwa einem Auftragsverarbeitungsvertrag).

| Empfänger | Zweck | Daten | Ort · Zeitpunkt · Weg | Speicherdauer |
|---|---|---|---|---|
| PostHog, Inc. | Speicherung und Auswertung anonymer Nutzungsdaten und Fehler | Nutzungsdaten und Fehlerberichte (Abschnitt 2) | USA · während du die App nutzt · verschlüsselt über das Internet | Abschnitt 4 |
| RevenueCat, Inc. | Kaufstatus prüfen und wiederherstellen | Kaufstatus (Abschnitt 2) | USA · beim Kauf oder Wiederherstellen · verschlüsselt über das Internet | Abschnitt 4 |
| Apple Inc. | Zahlungen, Vertrieb der App, Bewertungsabfrage | Zahlungs- und Abodaten (an deinen Apple Account gebunden) | USA und weitere Länder · bei der Zahlung · Apples Zahlungssystem | Nach Apples Richtlinien |
| Google LLC (Gmail) | Empfang von Support-E-Mails | Support-E-Mail (Abschnitt 2) | USA und weitere Länder · wenn du uns schreibst · E-Mail | Abschnitt 4 |
| Anthropic, PBC (Claude API) | Nachfragen, Szenentext und Affirmation schreiben | Antworten im Onboarding (Abschnitt 2, nie dein Name), Sprache | USA und weitere Länder · wenn Fragen oder eine Szene entstehen · verschlüsselt über das Internet | Innerhalb von 30 Tagen gelöscht (Abschnitt 4) |
| Neosapience, Inc. (Typecast) | Sprachsynthese aus deinem Szenentext | Szenentext, Sprache | Republik Korea und weitere Länder · wenn eine Szenenstimme erstellt wird · verschlüsselt über das Internet | Nach den Richtlinien von Typecast |
| Cloudflare, Inc. | Relay-Server zwischen der App und Anthropic sowie Typecast (von uns betrieben), Tageslimit | Antworten im Onboarding und Szenentext (nur weitergeleitet, nicht gespeichert); Einweg-Hashes der zufälligen Geräte-ID und der IP-Adresse mit der Anzahl des Tages | USA und weitere Länder · wenn Fragen, eine Szene oder eine Szenenstimme entstehen · verschlüsselt über das Internet | Zählerstände: 2 Tage |

- Richtlinien der Dienstleister: PostHog <https://posthog.com/privacy>, RevenueCat <https://www.revenuecat.com/privacy>, Apple <https://www.apple.com/legal/privacy/>, Google <https://policies.google.com/privacy>, Anthropic <https://privacy.claude.com/en/articles/7996866>, Typecast <https://typecast.ai>, Cloudflare <https://www.cloudflare.com/privacypolicy/>
- Unser Relay-Server protokolliert und speichert weder deine Antworten noch deinen Szenentext; er leitet sie nur an Anthropic und Typecast weiter. Die zurückgegebene Szene und die Audiodatei werden nur auf deinem iPhone gespeichert.
- Wenn diese Daten dein Gerät nicht verlassen sollen, schalte in den Einstellungen den Schalter für Nutzungsdaten und den Schalter für die Stimme aus. Der Kaufstatus ist für die kostenpflichtigen Funktionen erforderlich.

## 4. Speicherdauer und Löschung

- Anonyme Nutzungsdaten und Fehlerberichte: werden **1 Jahr** gespeichert und dann bei PostHog automatisch gelöscht.
- Kaufstatus: wird gespeichert, solange dein Kauf oder Abo besteht, sowie für die gesetzlich vorgeschriebene Dauer (z. B. 5 Jahre für Zahlungsbelege nach koreanischem Verbraucherschutzrecht).
- Support-E-Mails: werden nach unserer Antwort **1 Jahr** gespeichert und dann gelöscht.
- Antworten im Onboarding und Szenentext: werden weder von uns noch vom Relay-Server gespeichert. Anthropic löscht Eingaben und Ausgaben der API standardmäßig **innerhalb von 30 Tagen** automatisch und nutzt sie standardmäßig nicht zum Training seiner Modelle (Inhalte, die seine automatischen Systeme als Verstoß gegen die Nutzungsrichtlinie markieren, können bis zu 2 Jahre aufbewahrt werden, und länger, wenn das Gesetz es verlangt). Für Typecast gelten dessen Richtlinien. Die Tageszähler (gehashte Werte) werden nach **2 Tagen** automatisch gelöscht.
- Daten auf deinem Gerät (Affirmation, Szene, Einträge, Audiodateien, Aufnahmen deiner eigenen Stimme, deine Einwilligungsentscheidungen) werden gelöscht, wenn du die App löschst. Eine Backup-Datei, die du exportiert hast, bleibt dort, wo du sie gespeichert hast, bis du sie löschst.
- Art der Löschung: Elektronische Dateien werden so gelöscht, dass sie nicht wiederhergestellt werden können. Papierunterlagen führen wir nicht.

## 5. Widerruf der Einwilligung und deine Rechte

- **Nutzungsdaten:** Gehe in der App zu **Einstellungen > Anonyme Nutzungsdaten senden** und schalte es aus. Das Senden endet sofort. Schaltest du es wieder ein, wird wieder gesendet. Alles, auch Käufe, funktioniert in beiden Fällen gleich.
- **Szene schreiben und Szenenstimme:** Gehe in der App zu **Einstellungen > Stimme > Gesprochene Fassung erstellen** und schalte es aus. Danach werden deine Antworten und dein Szenentext nicht mehr gesendet; eine neue Szene entsteht auf deinem Gerät und erscheint ohne Stimme als Text. Alles, auch Käufe, funktioniert gleich.
- Du kannst per E-Mail (Abschnitt 7) Auskunft über deine Daten verlangen sowie deren Berichtigung, Löschung oder die Einschränkung der Verarbeitung. Wir antworten unverzüglich (innerhalb von 10 Tagen). Da Daten nur unter einer zufälligen anonymen ID gespeichert werden, können wir Daten, die wir dir nicht zuordnen können, unter Umständen nicht finden. Wenn du die App löschst, wird die anonyme ID von deinem Gerät entfernt; spätere Daten werden dann nicht mit früheren verknüpft.
- Abos kündigst du und Erstattungen beantragst du über Apple (iPhone-Einstellungen > Apple Account > Abonnements oder in der App unter Einstellungen > Abo verwalten; Erstattungen unter <https://reportaproblem.apple.com>).

## 6. Cookies, Kinder, Sicherheit

- Die App verwendet keine Cookies. Nutzungsdaten werden über eine zufällige ID zusammengefasst, die auf deinem Gerät erstellt wird, und nicht gesendet, wenn du ablehnst.
- Die App richtet sich nicht an Kinder unter 14 Jahren (bzw. unter dem Mindestalter in deinem Land), und wir erheben wissentlich keine Daten von ihnen.
- Sicherheit: verschlüsselte Übertragung (HTTPS), Zugriff nach dem Prinzip der minimalen Rechte mit Zwei-Faktor-Authentifizierung bei den Konten unserer Dienstleister, und wir erheben nur, was wir brauchen.

## 7. Kontakt

- Verantwortlich für den Datenschutz: Yuseung Jang, Inhaber
- E-Mail: <tomokijang30@gmail.com>
- Betreiber: Ring (Einzelunternehmen) · vertreten durch: Yuseung Jang

## 8. Änderungen

Wenn wir diese Erklärung ändern, veröffentlichen wir die neue Fassung mit ihrem Gültigkeitsdatum auf dieser Seite. Bei wichtigen Änderungen, etwa wenn wir neue Arten von Daten erheben, informieren wir dich mindestens 7 Tage im Voraus.
