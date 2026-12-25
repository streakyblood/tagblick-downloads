# Tagblick Kalender

Deine iCloud-Kalender auf dem Windows-PC, in der Bedienung angelehnt an das iPhone.

**[Tagblick für Windows herunterladen](https://github.com/streakyblood/tagblick-downloads/releases/latest/download/Tagblick-Setup.exe)**

![Monatsansicht mit farbigen Terminen aus fünf Kalendern](bilder/monat.png)

Alle Termine in den Bildern sind erfunden. Die App ist ein privates Projekt und stammt nicht von Apple oder Anthropic.

**Inhalt:** [So sieht es aus](#so-sieht-es-aus) · [So funktioniert es](#so-funktioniert-es) · [Installieren](#installieren) · [Aufbau](#aufbau) · [Updates](#updates) · [Datenschutz](#datenschutz) · [Gut zu wissen](#gut-zu-wissen)

## So sieht es aus

### Die Woche im Blick
Jeder Kalender behält seine Farbe aus iCloud. Mehrtägige Termine und Feiertage stehen oben, die rote Linie zeigt die aktuelle Uhrzeit. Oben rechts wechselst du zwischen Tag, Woche und Monat. Der runde Knopf unten links zeigt das heutige Datum und bringt dich zu heute zurück.

![Wochenansicht mit ganztägigen Terminen, Feiertagen und aktueller Uhrzeit](bilder/woche.png)

### Hell oder dunkel
Die App folgt der Einstellung von Windows.

![Dieselbe Woche in dunkler Darstellung](bilder/woche-dunkel.png)

### Termine anlegen
Ein Klick auf das Plus unten rechts öffnet das Formular. Mit dem roten Haken wird gespeichert, danach steht der Termin auch auf deinem iPhone. Wie lang ein neuer Termin zuerst ist, wählst du in den Einstellungen (Zahnrad oben rechts).

Du kannst auch einen Link eintragen. Im Termin öffnest du ihn mit einem Klick, ebenso den Ort in Apple Karten. Wegzeit, Anhänge, Eingeladene und Wiederholung zeigt die App an.

![Formular für ein neues Ereignis mit Zeit, Wiederholung, Kalender und Hinweis](bilder/neuer-termin.png)

### Karte im Termin
Hat ein Termin einen Ort, siehst du ihn auf einer kleinen Karte mit Stecknadel. Du kannst sie verschieben und mit Plus und Minus vergrößern. Orte, die du am iPhone aus den Vorschlägen gewählt hast, erscheinen sofort. Bei selbst getippten Orten klickst du auf „Auf Karte zeigen“. Die Karte lässt sich in den Einstellungen ausschalten.

![Termin mit kleiner Karte und roter Stecknadel in der Leipziger Innenstadt](bilder/karte.png)

### Termine verschieben
Zieh einen Termin mit der Maus an eine andere Stelle. Er folgt dem Zeiger und rastet auf die Viertelstunde ein. Hältst du ihn kurz gedrückt, erscheinen zwei Punkte: Mit dem oberen änderst du den Beginn, mit dem unteren das Ende. Am Touchbildschirm zuerst halten, dann ziehen. Direkt danach kannst du alles rückgängig machen.

![Ausgewählter Termin in kräftiger Farbe mit zwei Punkten und Menü](bilder/verschieben.png)

### Personen einladen
Öffne einen eigenen Termin und klicke auf **Personen einladen**. Tippe einen Namen aus deinen iCloud-Kontakten und wähle die Person aus der Liste, oder gib eine E-Mail-Adresse ein. Klicke dann auf **Einladung senden**. Erst dann verschickt iCloud die Einladung in deinem Namen, zurückholen lässt sie sich nicht. Im Termin siehst du danach, wer zugesagt hat. Über das ✕ neben einem Namen lädst du jemanden wieder aus.

Bei einer Serie gilt die Einladung für alle Termine. In schreibgeschützten Kalendern, bei fremden Einladungen und bei Terminen mit Anhang, deren Hinweise iCloud nicht weitergibt, lädst du bitte am iPhone ein. Claude kann niemanden einladen und sieht deine Kontakte nicht.

Steht bei einer Person „Keine E-Mail-Adresse gespeichert“, ergänze sie in den Kontakten am iPhone.

### Einladungen beantworten
Legt iCloud eine Einladung in deinen Kalender, zeigt der Eingang unten in der Mitte eine Zahl. Dort kannst du annehmen, „Vielleicht“ wählen oder ablehnen. Offene Einladungen sind im Kalender gestrichelt, abgelehnte stehen nur noch im Eingang. Einladungen, die nur als E-Mail ankommen, beantwortest du weiter in deinem E-Mail-Programm.

![Eingang mit zwei offenen Einladungen und den Knöpfen Annehmen, Vielleicht und Ablehnen](bilder/eingang.png)

### Kalender ein- und ausblenden
Das Kalendersymbol unten in der Mitte zeigt alle deine Kalender. Steht „Nur lesen“ dabei, kann die App dort nichts ändern.

![Liste der Kalender mit Häkchen in den Kalenderfarben](bilder/kalenderliste.png)

### Claude fragen (freiwillig)
Im Feld unten kannst du Termine auch per Text suchen oder vorschlagen lassen. Eingetragen wird erst, wenn du auf „Übernehmen“ klickst.

![Claude schlägt einen Termin vor, darunter die Knöpfe Verwerfen und Übernehmen](bilder/claude.png)

## So funktioniert es
Deine Termine liegen weiterhin bei Apple in iCloud. iPhone und Tagblick greifen auf denselben Stand zu, deshalb erscheinen Änderungen auf beiden Geräten.

![iPhone, iCloud und Tagblick tauschen Termine aus, Claude ist freiwillig](bilder/schema-ueberblick.svg)

## Installieren

**Das brauchst du:** Windows 11, Microsoft Edge oder Google Chrome und einen Apple Account mit Zwei-Faktor-Anmeldung und iCloud-Kalendern.

1. Lade [Tagblick-Setup.exe](https://github.com/streakyblood/tagblick-downloads/releases/latest/download/Tagblick-Setup.exe) herunter und öffne sie.
2. Windows warnt vermutlich, weil die App kein gekauftes Zertifikat hat. Klick auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“. Mach das nur, wenn du die Datei von dieser Seite hast.
3. Es öffnet sich ein Fenster, das dich durch die Einrichtung führt.

![Willkommensfenster der Einrichtung](bilder/einrichtung.png)

### Mit Apple verbinden
Du brauchst ein **app-spezifisches Passwort**, nicht dein normales Apple-Passwort:

1. Öffne [account.apple.com](https://account.apple.com) und melde dich an.
2. Geh auf „Anmeldung und Sicherheit“, dann „App-spezifische Passwörter“.
3. Erzeuge ein neues mit dem Namen „Tagblick“ und trag es in der App ein.

Das Passwort bleibt verschlüsselt auf deinem PC und geht nur an Apple. Du kannst es dort jederzeit widerrufen.

### Claude einrichten (freiwillig)
Du kannst den Schritt überspringen. Für Claude brauchst du einen eigenen API-Schlüssel aus der Claude Console. Das kostet Guthaben, und die für deine Frage nötigen Termine gehen an Anthropic.

## Aufbau
Tagblick besteht aus drei Teilen, die alle auf deinem PC laufen:

![Startprogramm, Kalenderfenster, Kalenderdienst und Datenordner auf dem PC, daneben iCloud, Claude und GitHub](bilder/schema-aufbau.svg)

| Teil | Aufgabe |
| --- | --- |
| **Startprogramm** | Zeigt das Symbol neben der Uhr, startet die anderen Teile und sucht nach Updates. |
| **Kalenderfenster** | Das, was du siehst. Es läuft in Edge oder Chrome, aber als eigenes Fenster ohne Browserleiste. |
| **Kalenderdienst** | Holt Termine aus iCloud und speichert deine Änderungen dort. Von anderen Geräten aus ist er nicht erreichbar. |
| **Datenordner** | Enthält Zugang, Einstellungen und den letzten Terminstand. Passwort und Termine sind mit deinem Windows-Konto verschlüsselt. |

## Updates
Die App sucht beim Start und danach einmal am Tag nach einer neuen Version. Gibt es eine, erscheint dieses Fenster:

![Fenster „Update verfügbar“ mit den Knöpfen Überspringen, Später erinnern und Herunterladen](bilder/update.png)

- **Herunterladen** lädt die neue Version, prüft und installiert sie. Die App startet dabei kurz neu.
- **Später erinnern** fragt beim nächsten Start oder am nächsten Tag wieder.
- **Überspringen** lässt diese eine Version aus. Bei der nächsten meldet sich die App wieder.

Solange ein Update offen ist, hat das Symbol neben der Uhr und in der Taskleiste einen orangefarbenen Punkt. Im Menü neben der Uhr steht dann „Update verfügbar“.

![Update in vier Schritten: suchen, laden, prüfen, neu starten](bilder/schema-update.svg)

Von Hand geht es per Rechtsklick auf das Symbol neben der Uhr und „Nach Updates suchen“. Im selben Menü steht deine Version.

## Datenschutz
Deine Termine liegen in deiner iCloud und verschlüsselt auf deinem PC. Der Entwickler bekommt keine Daten, und es gibt keine Nutzungsstatistik. Mit diesen Stellen spricht die App:

| Wohin | Was | Wann |
| --- | --- | --- |
| **Apple (iCloud)** | Anmeldung mit dem app-spezifischen Passwort, Termine, Namen und Geburtstage aus den Kontakten, beim Einladen auch E-Mail-Adressen | Solange die App läuft, die E-Mail-Adressen erst, wenn du „Personen einladen“ öffnest. Kontakte werden nur gelesen und nicht gespeichert. |
| **Apple Karten** | Der Ort des Termins | Nur wenn du auf „In Apple Karten öffnen“ klickst |
| **OpenFreeMap (Karte)** | Deine Internetadresse und der Kartenausschnitt um den Ort, nicht der Termin | Wenn du einen Termin mit Karte öffnest. Abschaltbar in den Einstellungen |
| **Photon von komoot (Ortssuche)** | Deine Internetadresse, der Text im Feld „Ort“ und deine grobe Gegend, auf etwa 100 km gerundet | Nur wenn du auf „Auf Karte zeigen“ klickst |
| **Einladende und Eingeladene** | Deine Antwort, deine Einladung mit Titel, Zeit, Ort und Notizen oder eine Änderung, verschickt von iCloud | Nur wenn du jemanden einlädst oder auslädst, auf eine Einladung antwortest oder einen Termin mit Eingeladenen änderst oder löschst |
| **Anthropic (Claude)** | Deine Frage, die letzten Fragen und Antworten, Kalendernamen und die Termine, die Claude dafür nachschlägt | Nur wenn du Claude eingerichtet hast und etwas fragst |
| **Microsoft oder Google** | Die Tonaufnahme deiner Spracheingabe, je nachdem ob das Fenster in Edge oder Chrome läuft | Nur nach deiner Zustimmung und solange du sprichst |
| **GitHub** | Die Abfrage nach einer neuen Version, dabei sieht GitHub wie jede Webseite deine Internetadresse | Beim Start, danach einmal am Tag und beim Herunterladen |

Der Fehlerbericht aus den Einstellungen wird nur auf deinem PC gespeichert. Titel, Kalendernamen, E-Mail-Adressen und Passwörter nimmt die App vorher heraus. Schau trotzdem kurz hinein, bevor du ihn weitergibst.

## Gut zu wissen
- Was in jeder Version neu ist, steht in der [Versionsliste](VERSIONEN.md).
- Bei manchen Terminen mit Anhang gibt iCloud Hinweise und Wegzeit nicht weiter. Damit nichts verloren geht, lassen sie sich hier nur ansehen, kopieren und löschen. Ändern kannst du sie am iPhone.
- Änderungen vom iPhone erscheinen meist nach wenigen Sekunden, solange das Fenster zu sehen ist. Beim Zurückkehren ins Fenster fragt die App sofort nach.
- Gelöschte Termine sind auch auf dem iPhone weg.
- Zum Beenden klickst du mit der rechten Maustaste auf das Symbol neben der Uhr und dann auf „Beenden“.
- Entfernen kannst du die App in den Windows-Einstellungen unter „Apps“ bei „Tagblick Kalender“. Dabei wählst du, ob auch deine Daten gelöscht werden.
