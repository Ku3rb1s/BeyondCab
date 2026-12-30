# Änderungen · Changelog

## 1.6.2

### Neu

- **Italienisch und Niederländisch** (Allgemein › Sprache). Erste Fassung, noch von keinem Muttersprachler geprüft
- **Fahrzeugschein**: mehr Angaben, und jeder Auflieger mit eigenem Kennzeichen hat jetzt seinen eigenen Schein
- **Meilen, Fuß und °F**: In ATS lassen sich die Werte im Menü umstellen (Anzeige › Menü)
- **Reisebus**: Schließt man mit offenen Türen ab, gehen sie zu, und danach verriegelt der Bus, wie beim echten Funkschlüssel
- **Bustüren ohne Zündung**: Der Strom geht dafür kurz an, vorher blieben die Türen zu, und BeyondCab hielt sie für offen
- **Fensterkamera** vom Beifahrersitz oder aus der Liege: bleibt an der Tür und lässt sich drehen
- **HaulMP**: BeyondCab schaltet sich dort ab, wie schon bei TruckersMP
- **Dateiangaben**: Plugin und Setup nennen in ihren Eigenschaften jetzt Name, Version und Herausgeber
- **Mehr Namen**: Beamte, Verlader und Werkstätten haben je Land deutlich mehr Namen, Firmen und Straßen

### Behoben

- **Frachtbrief**: Ein Busauftrag überschrieb den schon unterschriebenen Frachtbrief des Lkw-Auftrags. Nach dem Laden eines Spielstands konnte ein schon abgeholter Frachtbrief wieder auftauchen
- **Road Trip**: Der Lieferschein wird bei einem Abbruch abgeschlossen, und die Unterschrift übersteht einen Neustart
- **Laden beim Einsteigen**: Wurde währenddessen ein Spielstand geladen, blieb das Einsteigen hängen oder das Bild lange schwarz
- **Pause**: Esc und die Anhänger-Taste gehen danach wieder wie gewohnt. Strg + F7 schließt das Menü auch in der Pause
- **Bett**: Wer sich zum Fenster hinauslehnte und nach hinten sah, konnte das Bett anklicken
- **Schlafmenü**: Auf Bank und Campingstuhl zitterte manchmal das Bild, wenn man die Maus bewegte
- **An- und Abkoppeln**: Tieflader ohne Stützen blieben beim Kurbeln hängen. Endet der Auftrag mitten im Abkoppeln, verschwindet die Liste. Nach dem Ankuppeln aus dem Fahrerhaus kommt jetzt auch die Abfahrtskontrolle. Ohne die Spieloption „Fortgeschrittenes Auflieger-Aufsatteln“ war die Anhänger-Taste im Lkw gesperrt, obwohl es nur damit geht
- **Tasten mit Alt, Strg oder Umschalt**: War „Auflieger an-/abkuppeln“ im Spiel z. B. auf Alt + T belegt, drückte BeyondCab nur das T. Zu Fuß ließ sich dann weder an- noch abkuppeln. Dasselbe galt für die Aktionstaste beim Tanken
- **Kuppeln zu Fuß und im Lkw gemischt**: Wer draußen anfing und im Lkw mit der Spieltaste fertig kuppelte, behielt die Liste. Nahm das Spiel das Ankuppeln nicht an, ließ sich danach nicht nochmal kurbeln. Die Lichtprüfung beim Ankuppeln merkt jetzt auch dunkle Blinker
- **Pannendienst**: War der Lkw nicht mehr fahrbereit und man ließ gleich abschleppen, fehlte die Rechnung. Nach einem Werkstattbesuch lässt sich ein neuer Schaden wieder mit dem Pannenkit flicken
- **Mehrere Anhänger**: Schäden am hinteren Anhänger zählen bei Abfahrtskontrolle und Polizei mit
- **Tanken**: Der eingetippte Kilometerstand fehlte manchmal auf dem Beleg. Das Kartenterminal schließt sich, wenn man die Tankkarte im Menü abschaltet. Schaltete man sie erst an der nächsten Tankstelle ein, standen die Liter vom vorigen Halt mit auf dem Beleg
- **Fahrtabrechnung**: Diesel aus dem Reservekanister zählte doppelt. Übernahm das Spiel zwei Beträge kurz nacheinander, fehlte die Summe. War sie eine Weile ausgeschaltet, steht der Hinweis auf fehlende Kosten jetzt auch nach einem Neustart da
- **Frachtbrief und Rechnungen**: Lange Ortsnamen liefen ineinander. Ein unterschriebener Frachtbrief behält nach dem Laden Firma, Fahrer und Kennzeichen, und ein fremder Auflieger ändert ihn nicht mehr. In ATS sind Pannen- und Abschlepprechnungen durchgehend englisch
- **Fahrerkarte und ELD**: Stecken bzw. anmelden geht jetzt auch im Menü (Lkw › Lenk- und Ruhezeit), nicht nur mit dem Blick nach oben. Fehlt die Anmeldung, steht beim Öffnen der Übersicht, wo es geht
- **Fahrtenschreiber**: Wer die Pausenregel unterwegs einschaltete, bekam eine falsche Lenkzeit
- **Funkschlüssel**: Lud man einen Spielstand, während die Fenster fuhren, ging kurz darauf die Zündung aus
- **Lkw-Wechsel an der Tankstelle**: Wer in einer Garage mit Zapfsäule den Lkw wechselte, konnte einen Tankbeleg bekommen, ohne getankt zu haben
- **Unterlegkeile**: Bei zwei Aufträgen kurz nacheinander konnten die Keile des neuen verschwinden. Eigene Keile am abgelieferten Auflieger kommen auch nach einem Neustart zurück, am eigenen Auflieger bleiben sie liegen
- **Tasten**: Stand im Pfad zu den Dokumenten ein Umlaut oder ein kyrillisches Zeichen, bemerkte BeyondCab im Spiel geänderte Tasten erst nach einem Neustart. Beim Reisebus galt das für die Türtaste immer
- **Einstellungen und Papiere**: Hielt ein anderes Programm die Dateien gerade gesperrt, konnte ein Import Einstellungen überschreiben oder ein Beleg doppelt auftauchen
- **Belege und Führerschein**: Netto und MwSt ergeben auf dem Tankbeleg immer die Summe. Der Führerschein ist nie älter als die Klasse, die darauf steht
- **Übersetzungen**: Verstöße auf Bescheiden und die Gefahrgut-Hinweise standen in mehreren Sprachen noch auf Englisch
- **Setup**: Startet man das Spiel während eines Updates sofort wieder, wartet das Setup weiter, statt abzubrechen
- **Busfahrt**: Nach dem Laden eines späteren Spielstands galt sie als abgeschlossen
- **Papiere**: Führerschein und Medical Card zeigen dasselbe Ablaufdatum, das auch die Kontrolle prüft. Der Fahrername ist auf allen Blättern gleich. Auf dem Bill of Lading stehen Straße, Postleitzahl und Vorwahl passend zum Bundesstaat, Benzin heißt dort „Gasoline“. Fahrten in Länder außerhalb der EU laufen auf dem Frachtbrief als „Bilateral“
- **Laufen**: Mit Zoom ließ sich nur ruckartig zielen, wenn man die Maus langsam bewegte. Beim Loslaufen ruckte der Kopf, und an einem Hindernis hörte man Schritte auf der Stelle
- **Reisebus**: Der abgeschlossene Bus öffnete sich trotzdem, wenn man die Taste an der Tür hielt. Beim Ducken in der Tür wurde das Bild schwarz. Der Punkt für das Licht vorne lag bei der Abfahrtskontrolle im Bus
- **Schlafen**: Nach „Nein“ im Schlafmenü kam manchmal trotzdem „Ausgeruht“, und direkt nach dem Schlafen stand kurz „Ruhe überzogen“ da
- **Anschnallen**: Nach einem Wechsel des Lkw oder des Profils blieb der Gurt offen oder zu
- **Papiere ausschalten**: War gerade ein Blatt offen, stand man fest, ohne etwas zu sehen. Am leeren eigenen Auflieger ließ sich dann eine Plombe prüfen
- **Gefahrgut**: Die Karte beim Verlader nannte auch Code 95 oder Medical Card als Grund, keine Papiere zu geben, obwohl man sie bekam
- **Unterlegkeile**: Wer das Spiel mitten im Auftrag neu startete und den Auflieger dann abstellte, hatte vier Keile daran statt zwei
- **Zusatztaste beim Koppeln**: Bei Strg + T duckte man sich beim Kuppeln mit
- **Menü**: Beim Neubelegen des Menü-Kürzels ging das Menü zu. Ein ausgetauschtes Führerschein-Foto erscheint jetzt ohne Neustart
- **ATS**: Öltemperatur in °F, Reichweite des Funkschlüssels in Fuß, die Meldung des Mechanikers war halb englisch
- **Setup**: „Entfernen“ mit dem heruntergeladenen Setup ließ das Deinstallationsprogramm liegen

---

### New

- **Italian and Dutch** (General › Language). First version, not checked by a native speaker yet
- **Vehicle registration**: more details, and every trailer with its own number plate now has its own registration
- **Miles, feet and °F**: in ATS you can switch the values in the menu (Display › Menu)
- **Coach**: if you lock it with the doors open, they close first and then the coach locks, like with a real remote key
- **Coach doors with the ignition off**: the power now comes on briefly, before, the doors stayed closed while BeyondCab thought they were open
- **Window camera** from the passenger seat or the bunk: stays at the door and can be turned
- **HaulMP**: BeyondCab switches itself off there, as it already does with TruckersMP
- **File details**: the plugin and the setup now show name, version and publisher in their properties
- **More names**: officers, loaders and workshops now have many more names, companies and streets per country

### Fixed

- **Consignment note**: a bus job overwrote the already signed consignment note of the truck job. After loading a save, a note that had already been collected could show up again
- **Road Trip**: the delivery note is closed when you cancel the job, and the signature survives a restart
- **Loading while getting in**: if a save was loaded at that moment, getting in got stuck or the screen stayed black for a long time
- **Pause**: Esc and the trailer key work as usual again afterwards. Ctrl + F7 closes the menu while paused too
- **Bed**: when you leaned out of the window and looked back, you could click the bed
- **Sleep menu**: on benches and the camping chair the view sometimes shook when you moved the mouse
- **Coupling and uncoupling**: lowloaders without landing gear got stuck at the crank step. If the job ends while you are uncoupling, the checklist goes away. The departure check now also comes up after coupling from the cab. With the game option “Advanced trailer coupling” off, the trailer key was blocked in the cab, although it is the only way to couple then
- **Keys with Alt, Ctrl or Shift**: if “Attach/detach trailer” was bound to something like Alt + T, BeyondCab only pressed T, so coupling and uncoupling on foot did not work. The same went for the activate key when refuelling
- **Coupling partly on foot, partly from the cab**: if you started outside and finished with the game's key in the cab, the checklist stayed. If the game did not accept the coupling, you could not crank again. The light check while coupling now also notices dark indicators
- **Breakdown service**: if the truck was not roadworthy and you had it towed right away, there was no invoice. After a visit to the workshop, new damage can be patched with the repair kit again
- **Multiple trailers**: damage to the rear trailer now counts in the departure check and for the police
- **Refuelling**: the odometer reading you typed in was sometimes missing on the receipt. The card terminal closes when you turn the fuel card off in the menu. If you turned it on only at the next station, the receipt included the litres from the previous stop
- **Trip statement**: diesel from the fuel can was counted twice. If the game covered two costs shortly after each other, the total was missing. If the statement was off for a while, the note about missing costs now also appears after a restart
- **Consignment note and invoices**: long place names ran into each other. After loading, a signed note keeps its company, driver and number plate, and another trailer no longer changes it. In ATS, breakdown and towing invoices are now entirely in English
- **Driver card and ELD**: you can now also insert the card or log in from the menu (Truck › Driving and rest time), not only by looking up. If you open the record without being logged in, it tells you where to do it
- **Tachograph**: switching on the break rule during a trip gave a wrong driving time
- **Remote key**: loading a save while the windows were moving turned the ignition off shortly afterwards
- **Switching trucks at a pump**: changing trucks in a garage with a fuel pump could give you a fuel receipt although you had not refuelled
- **Wheel chocks**: with two jobs shortly after each other, the chocks of the new one could disappear. Your own chocks at a delivered trailer also come back after a restart; at your own trailer they stay where they are
- **Keys**: if the path to your documents contained an accented or Cyrillic character, BeyondCab only noticed keys changed in the game after a restart. On coaches this was always the case for the door key
- **Settings and papers**: if another program had the files locked, an import could overwrite settings or a receipt could show up twice
- **Receipts and licence**: net and VAT on the fuel receipt always add up to the total. The licence is never older than the class printed on it
- **Translations**: offences on notices of fine and the dangerous goods instructions were still in English in several languages
- **Setup**: if you start the game again right away during an update, the setup keeps waiting instead of giving up
- **Coach trip**: after loading a later save it was shown as finished
- **Papers**: driving licence and medical card show the same expiry date the police check. The driver has the same name on every sheet. The bill of lading has a street, ZIP and area code that fit the state, and petrol is called “Gasoline” there. Trips to countries outside the EU are marked “Bilateral” on the consignment note
- **Walking**: with zoom, aiming was jerky when you moved the mouse slowly. The view jolted when you started walking, and you heard footsteps while stuck against an obstacle
- **Coach**: the locked coach still opened if you held the key at the door. Crouching in the doorway turned the screen black. The front light point of the departure check was inside the coach
- **Sleeping**: after “No” in the sleep menu you sometimes got “Rested” anyway, and right after sleeping it briefly said you were over your limit
- **Seat belt**: it stayed open or closed after changing the truck or the profile
- **Turning papers off**: if a sheet was open at that moment, you were stuck without seeing anything. You could also check a seal on your own empty trailer
- **Dangerous goods**: the card at the shipper also gave code 95 or the medical card as a reason for not handing over the papers, although you did get them
- **Wheel chocks**: if you restarted the game in the middle of a job and then parked the trailer, it had four chocks instead of two
- **Extra key when coupling**: with Ctrl + T you also crouched while coupling
- **Menu**: assigning a new menu shortcut closed the menu. A replaced licence photo now shows up without a restart
- **ATS**: oil temperature in °F, remote key range in feet, and the mechanic's message was half in English in other languages
- **Setup**: “Remove” in the downloaded setup left the uninstaller behind

## 1.6.1

### Neu

- **Fahrzeugschein** für Lkw und Auflieger in der Papiermappe. In Europa richtet sich das Blatt nach dem Land des Kennzeichens, in ATS ist es eine Vehicle Registration. Drin stehen unter anderem Motorleistung in kW und PS, Hubraum, Leermasse, Abgasnorm, Reifengröße und Farbe deines Lkw, beim Auflieger auch Maße und zulässige Gesamtmasse, gelesen aus deinem letzten Spielstand und den Spieldateien. Die Fahrgestellnummer hat 17 Stellen und beginnt mit dem echten Code des Herstellers, der Rest ist erfunden. Was BeyondCab nicht weiß, bleibt leer. Schein und Karte mit Rückseite drehst du per Klick um. Bei einem Auflieger vom Auftrag steht die Firma als Halter darin, bei der du ihn abgeholt hast
- **Brasilianisches Portugiesisch, Tschechisch und Ungarisch** (Allgemein › Sprache). Erste Fassung, noch von keinem Muttersprachler geprüft
- **Datum auf den Papieren** wählbar: Spieldatum wie bisher oder das Datum deines PCs. Schon ausgestellte Papiere behalten ihres
- **Führerschein aus den Ländern deiner Karte**: Auch Länder aus Karten-Mods stehen zur Wahl

### Behoben

- **Umsehen zu Fuß ging nicht**: Mit ReShade und dem Steam-Overlay zusammen erkannte BeyondCab die Maus nicht. Man konnte laufen, aber den Blick nicht drehen. Gemeldet für ATS, der Fehler steckte in beiden Spielen
- **Staukasten**: Lassen sich die eigenen 3D-Modelle nicht lesen, steht das jetzt dort, statt nur „Nicht verfügbar“
- **Tanken**: Die Liste begann nach dem Bezahlen und Tanken von vorn. Der offene Tankdeckel geht jetzt vor den Staukasten, und reine Hinweise wie „Erst bezahlen“ zeigen keine Taste mehr davor
- **Unterlegkeile**: Eben angelegt, sollten sie sofort wieder weg. Wer ohne Keile belädt, bekommt die beiden Zeilen nicht mehr. Beim Ankuppeln stehen sie jetzt vor der Lichtprüfung
- **Rückleuchten** muss man nach dem Ankuppeln nur noch einmal prüfen
- **Auflieger aus Mods**: Der Punkt für die Rückleuchten lag an der Wand dahinter statt am Heck
- **Fahrtenschreiber-Ausdruck**: Spalten verrutschten bei Wörtern mit Akzenten

---

### New

- **Vehicle registration** for truck and trailer in the document folder. In Europe the sheet follows the country of the number plate, in ATS it is a vehicle registration card. It shows engine power, displacement, unladen weight, emission class, tyre size and colour of your truck, plus dimensions and maximum permitted mass for trailers, read from your latest save and the game files. The 17-character VIN starts with the real code of the manufacturer, the rest is made up. Whatever BeyondCab doesn’t know stays blank. Papers with a back side turn over with a click. For a job trailer, the holder is the company you picked it up from
- **Brazilian Portuguese, Czech and Hungarian** (General › Language). First version, not checked by a native speaker yet
- **Date on papers**: choose the game date as before or the date of your PC. Papers already issued keep theirs
- **Driving licence from the countries on your map**: countries added by map mods can be picked too

### Fixed

- **Couldn't look around on foot**: with ReShade and the Steam overlay both active, BeyondCab didn't recognise the mouse. You could walk but not turn the view. Reported for ATS, the bug was in both games
- **Storage box**: if the 3D models can't be read, it now says so instead of just “Not available”
- **Refuelling**: the checklist started over after paying and refuelling. The open fuel cap now comes before the storage box, and plain hints like “Pay first” no longer show a key
- **Wheel chocks**: right after placing them you were told to remove them. If you load without chocks, those two lines no longer appear. When coupling they now come before the light check
- **Rear lights** only need to be checked once after coupling
- **Modded trailers**: the rear light point was on the wall behind instead of at the rear of the trailer
- **Tachograph printout**: columns slipped on words with accents

## 1.6.0

Eine große Durchsicht: 85 Fehler und Unstimmigkeiten behoben, dazu zwei weitere Fehlersuchen. Enthält auch alles aus 1.5.1.2 und 1.5.2, die nicht einzeln erschienen sind.

### Neu

- **Dienste zu Fuß**: parken, hinlaufen, Aktionstaste. An der Arbeitsagentur öffnet sich die Fahrersuche, bei Firmen die Aufträge, beim Lkw-Händler sein Angebot. Geöffnet wird der Bildschirm des Spiels, mit seinen Bedingungen (entdeckt, Öffnungszeiten). Abschaltbar im Menü
- **Polnisch, Türkisch und Französisch** im Menü, in Hinweisen und auf den Papieren (Allgemein › Sprache; „Automatisch“ wählt sie nach der Windows-Sprache). Fachbegriffe wie im Spiel (Auflieger, Feststellbremse, Fortgeschrittenes Auflieger-Aufsatteln …). Erste Fassung ohne Muttersprachler – Korrekturen bitte als Issue
- **Neue Oberfläche**: Alles, was BeyondCab ins Bild zeichnet, ist überarbeitet: Menü, Hinweise, Checkliste, Schnellwahl, Staukasten, Papiermappe und Ladebild. Schrift wie im Spiel, größer und ruhiger, Orange als einzige Akzentfarbe
- **Kartenterminal und Zapfsäule** sehen aus wie echte Geräte, mit richtiger Punktanzeige
- **Führerschein, CDL, Bußgeldbescheid, Strafzettel und Rechnungen neu gestaltet**. Auf Briefen und Rechnungen unterschreiben wechselnde Personen mit Namen, die zum Land passen
- **Figur auf dem Führerschein**: männlich oder weiblich und fünf Hautfarben (Papiermappe › Führerschein › Daten)
- **Ausrüstung in der Hand**: Was du aus dem Staukasten trägst, siehst du jetzt unten im Bild, am Griff gehalten und beim Gehen leicht pendelnd – vom Unterlegkeil bis zum zusammengeklappten Campingstuhl. Linke oder rechte Hand wählst du unter Welt, die Taschenlampe nimmt die andere. Dort auch abschaltbar
- **Größe des Menüs** einstellbar, 60 bis 100 % (Anzeige › Menü). Sie gilt für alles, was BeyondCab anzeigt: Menü, Schnellwahl, Checkliste, Meldungen, Wegweiser, Fahrtenschreiber, Papiermappe und Staukasten. Der Hinweis zur Aktionstaste und die Papiere behalten eigene Regler
- **Papiermappe mit der Maus**: zeigen, klicken, Rechtsklick geht zurück
- **Menü mit Pfeiltasten und Controller**: Steuerkreuz bewegt, A wählt, B schließt, LB/RB blättert die Seiten
- **„Geändert“** steht im Menü bei jeder Einstellung, die vom Standard abweicht
- **Sprache als Liste** mit Namen und Übersetzern, auch gleich im ersten Schritt der Einführung
- **Alle Ausrüstungs-Modelle neu gebaut**: Feuerlöscher, Unterlegkeile, Werkzeugkoffer, Kanister, Campingstuhl, Verbandkasten, Klemmbrett, Taschenlampe, Arbeitsleuchte, Warnleuchte, Pylone und Warndreieck. Mit echtem Metall-, Lack- und Stoffglanz, sauberen Schriften und leichten Gebrauchsspuren
- **Mehr Ausrüstung aufstellen**: Im Staukasten liegen jetzt 8 Pylonen und 6 Warnleuchten (bisher je 4), und alles darf gleichzeitig draußen stehen. Bisher war nach 8 Gegenständen Schluss
- **Bezahlen und Unterschreiben mit dem Controller**: Am Kartenterminal und auf Papieren bewegt der rechte Stick einen Zeiger, A klickt bzw. schreibt. Bisher ging beides nur mit Tastatur und Maus
- **Betrag am Kartenterminal mit der Aktionstaste bestätigen** – wie schon bei PIN und Kilometerstand. Ohne Betrag gibt es kein Limit
- **Tasten abwählen**: Beim Ändern macht Entf eine Taste frei (Taschenlampe, Funkschlüssel, Papiere, Checkliste, Schnellwahl, Gurt)
- **Tastatur-Seite nennt Überschneidungen mit dem Spiel** – für Aktion, Papiere, Gurt und Funkschlüssel, mit verständlichen Namen wie „Hupe“ statt interner Bezeichnungen
- **Hinweis, warum Aussteigen gerade nicht geht**: „erst anhalten“ beim Ausrollen mit Blick zur Tür und „erst die Feststellbremse ziehen“, wenn das eingestellt ist
- **F7 geht zu Fuß ans Spiel** (Hilfe-Dienst), wie es das Menü schon versprach
- **In TruckersMP bleibt BeyondCab aus**: Es erkennt den Client und verändert dann nichts am Spiel. Ein kurzer Hinweis sagt das
- **Updates sind signiert**: BeyondCab installiert ein Update aus dem Spiel nur noch, wenn es nachweislich vom Entwickler stammt und neuer ist. Sonst bleibt alles, wie es ist, und im Menü steht der Grund
- **Rennen und Ducken umschalten**: Unter Tastatur und Controller lässt sich je einstellen, ob man die Taste hält (wie bisher) oder einmal drückt. Rennen endet beim Stehenbleiben; beides endet beim Einsteigen, Hinsetzen, im Menü, bei Papieren und in der Pause
- **Unter niedriger Decke bleibt man geduckt**, bis man darunter hervor ist – etwa unter dem Auflieger. Bisher stand man beim Loslassen durch ihn hindurch auf
- **Spielweise: Entspannt, Realistisch oder Hardcore**: ganz oben auf der Seite Laufen und in der Einführung. Vor dem Übernehmen zeigt BeyondCab, was sich ändert, und legt eine Sicherung an. Betroffen sind nur Abläufe und Pflichten (27 Schalter), nie Persönliches, Tasten, Controller, Lautstärken oder Anzeige. Realistisch entspricht der bisherigen Werkseinstellung; wer schon spielt, behält seine Einstellungen und sieht „Eigene“
- **Eigene Spielweisen**: den jetzigen Stand unter einem Namen speichern, später wählen oder löschen (bis zu 8)
- **Grenzübertritt am Fahrtenschreiber** (ETS2, mit Fahrerkarte): automatisch wie beim Smart Tacho 2 oder von Hand wie bei älteren Geräten – dann beim ersten Halt im neuen Land das Land am Gerät eingeben. Fähre und Zug zählen ab der Ankunft, Werkstatt, Abschleppen und Laden eines Spielstands nicht. Übertritte stehen auf Tagesausdruck und Wochenübersicht; fehlt eine Eingabe, obwohl ein Halt möglich war, kostet das bei einer Kontrolle einmal ein Bußgeld
- **Fahrtabrechnung je Auftrag** in der Papiermappe: Lohn, Maut, Fähre/Zug, Bußgelder und die eigenen Rechnungen (Polizei, Pannendienst, Abschleppen, Kit), dazu Diesel anteilig (verbrauchte Liter × Durchschnittspreis im Tank), Ergebnis der Fahrt und der Woche. Jeder Betrag wird am Kontostand gegengeprüft; passt etwas nicht, steht keine Summe da. Werkstatt des Spiels, Fahrerlöhne, Kredite und Garagen sind nicht sicher zuzuordnen und fehlen bewusst. Abschaltbar unter Auftrag › Abrechnung
- **Lichttest in der Schnellwahl**: Abblendlicht und Warnblinker bleiben an, während du um Lkw und Auflieger läufst. Der Test endet, wenn du ihn beendest, einsteigst, weiter als 40 m weggehst oder nach 90 Sekunden (Funkschlüssel › Lichttest endet nach, 30 bis 300 s). Danach sind Licht, Warnblinker und Zündung genau wie vorher
- **Bremsluft in der Abfahrtskontrolle**: neuer Punkt mit dem Druck aus dem Spiel (ETS2 in bar, ATS in psi). Zu wenig: Motor laufen lassen und erneut prüfen. Nur mit der Spieloption „Druckluftbremsen-Simulation“
- **Polizei prüft den Fahrzeugzustand** (Auftrag › Polizei und Bescheide, ab Werk aus, in „Hardcore“ an): Bußgeld bei stark abgefahrenen Reifen, dieselbe Grenze wie in der Abfahrtskontrolle. Derselbe Mangel kostet frühestens nach 24 Spielstunden und nicht im selben Auftrag noch einmal; fremde Auflieger zählen nicht
- **Seltene Störungen am Kühlgerät** (Menü › Auftrag: Aus, Selten, Normal; ab Werk „Selten“, etwa jeder zwölfte Kühlauftrag ab 200 km): Motor steht, Verdampfer vereist, Tür nicht ganz zu, falscher Sollwert. Unterwegs geht die Alarmleuchte an, am Gerät ansehen und beheben: neu starten, abtauen, Sollwert wie auf dem Frachtbrief, oder die Tür am Heck verriegeln. Danach kühlt es langsam wieder herunter
- **Zu lange zu warm**: Ist die Ladung insgesamt eine Stunde über der Grenze, steht es auf dem Temperaturprotokoll und der Empfänger vermerkt es auf dem Frachtbrief. Lohn und Ladungsschaden bleiben unberührt

### Verbessert

- **HDR**: Das Spiel gibt seit 1.57 auf HDR-Bildschirmen ein HDR-Bild aus. Menü, Papiere, Hinweise und der Lichtkegel der Handlampe werden jetzt dafür umgerechnet (HDR10 und scRGB), statt zu hell oder ausgewaschen zu wirken. Unter Anzeige › HDR: Automatisch, Aus oder fest HDR10/scRGB, dazu die Helligkeit von Weiß (wie Windows oder 80–500 nits). Geht die Umrechnung nicht, sagt BeyondCab das einmal im Spiel
- **Andere Werkzeuge im Spiel (ReShade, OptiScaler, NVIDIA Smooth Motion, Overlays)**: BeyondCab hakt sich jetzt hinter solchen Schichten in Windows selbst ein, auch für Present1 und, bei einer fremden dinput8.dll, für Maus, Tastatur und Controller. Ein Bild wird dabei nur einmal bearbeitet. Swapchains ohne DirectX 11 (OptiScalers Bildgenerierung über DirectX 12) lässt BeyondCab aus. Im Log steht, welche fremden DLLs geladen sind und wie BeyondCab damit umgeht
- **Einheitliche Wörter**: überall „Lkw“ und „Auflieger“ wie im Spiel. Der Hinweis zur Kuppel-Taste nennt jetzt den Namen aus den Spieloptionen („Auflieger an-/abkuppeln“)
- **Eigener Auflieger: Die Liste erklärt das Beladen jetzt genauer** (neranjana95): Bisher stand dort „Beladung abwarten“, auch wenn man noch gar nicht im Ladefeld stand. Jetzt ist „Im markierten Ladefeld parken“ der erste Schritt, danach beide Unterlegkeile. Beginnt das Be- oder Entladen nicht, steht in der Liste, was zu tun ist
- **Suche im Menü** findet jetzt auch Sprache, eingeklappte Lampen-Werte und Zeilen, deren Schalter noch aus ist – und achtet auch auf Russisch und Spanisch nicht auf Groß- und Kleinschreibung
- **Einführung** lässt sich verschieben, liegt dort, wo das Menü liegt (wichtig bei zwei Monitoren), und rollt auf niedrigen Bildschirmen
- **Importieren** lässt Führerschein, Name, Sprache und PIN unberührt und sagt, ob die Einstellungen aus der Zwischenablage oder vom Desktop kamen
- **Gefahrgut aus DLCs** wird erkannt, auch wenn BeyondCab die Ladung noch nicht kennt (Ladungen aus Mods nicht)
- **Meldungen** zum Einsteigen und zu Kurieraufträgen gibt es jetzt in allen Sprachen, mit dem Namen der Taste bzw. des Knopfs im gewählten Stil
- **Papiere mit der Maus schließen**: Unter jedem Blatt sind „Zurück zur Mappe“ und „Wegstecken“ jetzt Knöpfe zum Anklicken (zu Fuß)
- **Übersetzungen gegengelesen**: rund 100 Texte in sieben Sprachen verbessert, einheitliche Anrede und Fachwörter
- **Kühlgerät mit einer Quelle**: Anzeige, Ausdruck und Abfahrtskontrolle zeigen dieselben Werte, auch nach dem Laden. Das Aggregat verbraucht rund 1,8 Liter je Stunde. Erst ansehen, dann drucken
- **Abfahrtskontrolle mit echten Werten**: „Licht und Blinker vorne“ schaltet das Licht wirklich ein und wird nur abgehakt, wenn es leuchtet. Bei den Reifen steht jetzt, dass der Wert für alle Räder gilt. Jeder Mangel nennt, was hilft: Pannenkit, Pannendienst oder Werkstatt
- **Abfahrtskontrolle merkt sich, was geprüft ist**, auch über das Speichern und Laden. Neu beginnt sie nach dem Ankuppeln, mit einem anderen Auflieger und nach dem Schlafen (wenn „Abfahrtskontrolle nach der Pause“ an ist)
- **Weiter tanken ohne wegzufahren**: Wer losgelassen hat, bevor der Tank voll oder der Betrag erreicht war, kann an derselben Säule weitertanken, auch mit wieder geöffnetem Deckel. Die Zahlung gilt weiter, alles steht auf einem Beleg. Bisher stand am Tankdeckel nur noch „Tankdeckel schließen“. Am Kartenterminal heißt es ohne Betrag jetzt „ohne Limit“ statt „volltanken“. Auch kleine Mengen unter 2 Litern zählen jetzt: Sie kommen auf den Beleg, und die Tank-Checkliste wird fertig
- **Rund 500 MB weniger Arbeitsspeicher**: Die chinesischen Schriften von Windows lagen in jeder Sprache zwölfmal im Speicher
- **Dateien und Ordner heißen jetzt einheitlich englisch**: Gespeicherte Papiere liegen unter `Dokumente\BeyondCab\Papers` (bisher „Papiere“, Vorhandenes zieht beim ersten Start mit um), der Prüfbericht heißt `beyondcab_report.txt`, exportierte Einstellungen „BeyondCab Settings.ini“ (die alte Datei lässt sich weiter importieren)
- **Der Ordner BeyondCab räumt sich beim Spielstart auf**: alte Modelle, alte Berichte und die Spiel-Abbilder (je Spiel bis zu 120 MB) verschwinden. Papiere, Aufgestelltes, Fahrerkarte, Abrechnung, Einstellungen und ihre Sicherungen bleiben
- Controller-Seite: Bei PlayStation-Symbolen steht nicht mehr „Standard: Xbox“ darunter, und das Zurücksetzen der Seite lässt sie stehen
- Weniger Ruckeln beim ersten Aussteigen
- Menüsuche findet jetzt auch die Angaben zu Führerschein bzw. CDL (Geburtsdatum, Klassen, Code 95 …)
- „Alle Einstellungen zurücksetzen“ lässt die Knopf-Symbole stehen; „Lkw“ am Wegweiser, „Nr.“ auf dem Wiegeschein und die Foto-Auswahl sind übersetzt

### Behoben

- **Absturz beim Aussteigen**: Sehr selten schloss sich das Spiel, sobald man ausstieg. Die Suche nach dem Boden griff dabei auf eine falsche Speicherstelle zu
- **Be- und Entladen mit eigenem Auflieger**: Ab dem zweiten Auftrag fehlte die Liste an der Rampe. War man länger als 15 Minuten zu Fuß unterwegs, verschwand sie, und Laden bzw. Entladen begann nicht mehr. Ohne Frachtpapiere riet sie zum Abkoppeln. Ein Zeichen ohne Wirkung galt für immer als erledigt
- **Papiere, Lenkzeiten und Pannenkit nach einem älteren Spielstand**: Wer kurz einen alten Stand lud und dann wieder den neuen, verlor alles Spätere. Jetzt bleibt eine Kopie und kommt mit dem neueren Stand zurück
- **Speichern**: Schlägt es fehl (Datei gesperrt, Platte voll), kommt eine Meldung, das Log nennt den Grund, und BeyondCab versucht es weiter. Beschädigte Einstellungen werden aus der letzten Sicherung geholt statt still auf Standard gesetzt
- **Einsteigen**: Wirkt die Taste der Innenkamera nicht, kommt man jetzt trotzdem in den Truck. Geänderte Spieltasten gelten nach der Pause sofort. Ein gehaltenes Strg oder Alt lässt das Bild nicht mehr schwarz
- **„Zurück zum Truck“** wirkte auf vielen Buchstaben nicht
- **Menü über Terminal, Papieren und Unterschrift**: Tasten und Klicks wirkten dahinter mit
- **Aktionstaste und -knopf** lösten beim Aussteigen manchmal zusätzlich etwas im Spiel aus, z. B. den Motor oder den Warnblinker
- **Lenkrad, Pedale und Schalthebel zu Fuß**: Auch später eingesteckte Geräte steuern den leeren Truck nicht mehr. Ein eingelegter Gang bleibt beim Aussteigen eingelegt, Losgelassenes bleibt nicht hängen
- **Lenkzeiten**: War der Fahrtenschreiber zwischendurch aus, galt die ganze Zeit als eine Schicht. Dieselbe überzogene Woche kostet nur noch einmal statt bei jeder Kontrolle
- **Bescheid**: Hat das Spiel einen Teil schon abgebucht, steht nur noch der Rest als offen da
- **Blitzer-Brief** geht beim Beenden nicht mehr verloren
- **Pannendienst**: Der Mechaniker lief durch das vordere Stück des Aufliegers
- **Am Hang**: Boden und Decke im Reisebus, der Platz neben dem Bus und die Arbeitspunkte am Truck stimmen jetzt auch bei Steigung
- **Aussteigen in eine Wand** war ohne Schwarzblende manchmal möglich. Abgebrochenes Aussteigen lässt Gurt und Türen nicht mehr offen
- **Laden zu Fuß**: Im neuen Stand saß man unangeschnallt
- **Checkliste**: Ihre Taste war nach einem Neustart manchmal weg. Sie bleibt jetzt sichtbar, wenn nur „Hinweise im Bild“ aus ist
- **Versteckte Kürzel** (Strg+Alt+G, K, B, Q) verstellten Einstellungen; sie gelten nur noch mit der Forschungs-Option
- **Schranken und Tore** fielen nach einem einzelnen Lesefehler bis zum Neustart aus
- **Kleinigkeiten**: „Zahlung abgebrochen“ nach der Freigabe; Pkw stand auf dem Mautbeleg als Lkw; „Seite zurücksetzen“ konnte die falsche Seite treffen; AltGr ließ sich nicht wählen; Lautstärke-Regler ohne Wirkung; kurzer Ruckler beim Truckwechsel; Update meldete einen Fehler, wenn dasselbe Setup schon wartete
- **„Zum Ankoppeln erst ein Stück vorziehen …“** erscheint nicht mehr, wenn gar kein Auflieger da ist
- **Staukasten neben dem Fahrgestell**: Mit dem Werkzeugkoffer in der Hand ließ er sich kaum treffen. Jetzt zählt, worauf du genauer schaust, und der Kasten zeigt seinen Punkt, solange du etwas trägst
- **Der angeschaute Punkt gilt**: Liegen mehrere Punkte dicht beieinander (Heck, Rahmen, Fahrertür, Tankstelle, Rampe), zählt überall der, auf den du genauer schaust. Eine laufende Aktion bricht dabei nicht mehr ab
- **Ein Tastendruck wirkt nur einmal**: Wer ein Blatt mit der Aktionstaste wegsteckte, stand mit auf oder bediente, was dahinter lag. Am Controller sprang A hinter dem Staukasten, und B schloss ein Fenster und duckte zugleich
- **Staukasten mit Esc oder B schließen**, wie jedes andere Fenster. Am Controller nennen Staukasten und Papiere jetzt dessen Tasten
- **Ankoppeln**: Die Liste sprang nach dem letzten Handgriff kurz an den Anfang. Nach einem Abkoppeln oder Laden konnte eine alte Meldung verhindern, dass der nächste Auflieger ankuppelt. „Abfahrbereit“ steht erst da, wenn auch die Unterlegkeile weg sind
- **Punkte der Abfahrtskontrolle** wandern mit, wenn du dazwischen ein Stück rangierst
- **Mauszeiger**: Er sah in Staukasten, Mappe und auf Papieren aus wie zwei. Im Staukasten beginnt er jetzt in der Mitte statt auf der Warnleuchte, und dahinter scheint keine Marke mehr durch
- **Ring um die Taste am Tankdeckel** steht nicht mehr auf dem Tank- oder Kanisterstand, bevor etwas fließt
- **Handlampe dicht am Lkw**: Licht und Lampe verschwinden nicht mehr im Blech
- **Funkschlüssel**: Wer kurz hintereinander ab- und aufschloss oder einen Spielstand lud, hatte danach das Licht aus. War die Zündung aus und das Abblendlicht eingeschaltet, kam nur das Standlicht zurück. Und mit Esc mitten im Blinken blieb der Warnblinker an. Jetzt ist danach alles wie vorher
- **Kühlgerät in der Abfahrtskontrolle**: Stand der Auflieger beim ersten Mal ungünstig, z. B. dicht an einer Wand, fehlte der Punkt für den ganzen Auftrag. Jetzt wird nach ein paar Metern erneut gemessen
- **Kontrollstelle**: Nach einer Pause dort kontrollierte der Beamte beim Einsteigen gleich noch einmal, oft mit offenem Gurt. Jetzt erst wieder, wenn du die Stelle verlassen hast. Für den Gurt zählt, ob du beim Anhalten angeschnallt warst
- **Derselbe Auftrag noch einmal** (gleiche Ladung, Firmen und Lohn): Nach „Parken überspringen“ galt er sofort als abgegeben. Jetzt beginnt er mit neuen Papieren und eigenem Wiegeschein, am Auflieger liegen wieder Unterlegkeile, und vor dem Abkoppeln werden die Papiere wieder verlangt. Der Frachtbrief des ersten bleibt in der Papiermappe
- Warum ein PDF nicht gespeichert werden konnte, stand in jeder Sprache auf Deutsch da
- Bußgeld wegen Gefahrgut, obwohl der Auflieger noch gar nicht am Lkw war
- Der Verbrauch aus dem Kanister wurde nicht gespeichert, wenn man beim Einfüllen Esc drückte
- Esc schloss ein Blatt und öffnete manchmal zugleich das Spielmenü
- Nach dem Laden war manchmal der Gurt offen oder ein Frachtbrief aus dem verworfenen Spielstand noch da
- Fahrtenschreiber mitten in der Fahrt eingeschaltet: Die Fahrerkarte bleibt stecken
- Nach dem Laden eines Spielstands verschwand die Checkliste für einen Augenblick
- Die Liste „Vor der Abfahrt – Unterlegkeile entfernen“ kam nach dem Ankuppeln zu Fuß nie; mit Abfahrtskontrolle steht der Punkt jetzt dort
- Ein kurzer Druck auf den ersten Abkoppel-Punkt schloss die Abfahrtskontrolle, und beim Losfahren hieß es „Abkoppeln abgebrochen“
- Ging der Kuppel-Ablauf nach „Leitungen anschließen“ verloren (Spielstand geladen, zurückgerollt), war nur noch Abkoppeln möglich. Jetzt geht es bei „Stützen hochkurbeln“ weiter
- Beifahrersitz oder Liege gemerkt und mit Außenkamera losgefahren – „Zurück auf den Fahrersitz“ kam alle paar Sekunden wieder
- Gleich nach dem Speichern geflickt und neu geladen, blieb das Material aus dem Pannenkit verbraucht
- Nach einem fehlgeschlagenen Update sucht „Aktualisieren“ neu bei GitHub, statt dieselbe Datei wieder zu versuchen

---

A big review: 85 bugs and inconsistencies fixed, plus two more rounds of bug hunting. Also includes everything from 1.5.1.2 and 1.5.2, which weren't released separately.

### New

- **Services on foot**: park, walk over, press the action key. The recruitment agency opens the driver search, companies open their jobs, the truck dealer opens the showroom. It is the game's own screen with the game's own conditions (discovered, opening hours). Can be turned off in the menu
- **Polish, Turkish and French** in the menu, hints and papers (General › Language; “Automatic” picks them from the Windows language). Terms as in the game (trailer, parking brake, Advanced trailer coupling …). First version without a native speaker – corrections welcome as an issue
- **New interface**: everything BeyondCab draws has been redesigned: menu, hints, checklist, quick wheel, storage box, paper folder and loading screen. Same typeface as the game, larger and calmer, orange as the only accent colour
- **Card terminal and fuel pump** look like real devices, with a proper dot-matrix display
- **Driving licence, CDL, notice of fine, citation and invoices redesigned**. Letters and invoices are signed by different people with names that fit the country
- **Figure on the licence**: male or female and five skin tones (Paper folder › Driving licence › Details)
- **Equipment in hand**: what you carry from the storage box is now visible at the bottom of the screen, held by its handle and swinging slightly as you walk, from the wheel chock to the folded camping chair. Choose the left or right hand under World; the flashlight takes the other one. Can be turned off there too
- **Menu size** adjustable, 60 to 100 % (Display › Menu). It applies to everything BeyondCab shows: menu, quick menu, checklist, messages, pointers, tachograph, document folder and storage box. The action key hint and the papers keep their own sliders
- **Paper folder with the mouse**: point, click, right-click goes back
- **Menu with arrow keys and controller**: the D-pad moves, A selects, B closes, LB/RB switches pages
- **“Changed”** marks every setting in the menu that differs from its default
- **Language as a list** with names and translators, also in the first step of the introduction
- **All equipment models rebuilt**: fire extinguisher, wheel chocks, tool box, fuel can, camping chair, first aid kit, clipboard, flashlight, work light, warning light, traffic cone and warning triangle. With proper metal, paint and fabric shine, clean lettering and light signs of use
- **Set up more equipment**: the storage box now holds 8 traffic cones and 6 warning lights (4 each before), and everything can stand outside at the same time. Until now you could only set up 8 items
- **Pay and sign with the controller**: at the card terminal and on papers the right stick moves a pointer, A clicks or writes. Until now both needed keyboard and mouse
- **Confirm the amount at the card terminal with the action key**, as with PIN and odometer. With no amount there is no limit
- **Unassign keys**: while changing a key, Del clears it (flashlight, remote key, papers, checklist, quick menu, belt)
- **The keyboard page names overlaps with the game** – for action, papers, belt and remote key, in plain words such as “horn” instead of internal names
- **A hint why you can't get out yet**: “stop first” while rolling to a halt and looking at the door, and “set the parking brake first” if that option is on
- **F7 reaches the game on foot** (assistance service), as the menu already promised
- **BeyondCab stays off in TruckersMP**: it detects the client and then changes nothing in the game. A short notice says so
- **Updates are signed**: BeyondCab only installs an update from the game if it provably comes from the developer and is newer. Otherwise nothing changes, and the menu shows the reason
- **Toggle for running and crouching**: On the Keyboard and Controller pages you can choose for each whether you hold the key (as before) or press it once. Running ends when you stop; both end when you get in, sit down, open the menu or papers, or pause
- **Under a low ceiling you stay crouched** until you are out from under it, for example under the trailer. Before, letting go made you stand up through it
- **Play style: Relaxed, Realistic or Hardcore**: at the top of the Walking page and in the introduction. Before applying, BeyondCab shows what changes and makes a backup. Only procedures and duties are affected (27 switches), never personal data, keys, controller, volumes or display. Realistic matches the previous defaults; existing players keep their settings and see "Own"
- **Own play styles**: save the current state under a name, choose or delete it later (up to 8)
- **Border crossing on the tachograph** (ETS2, with driver card): automatic like the Smart Tacho 2 or by hand like older devices – then enter the country at the device at your first stop in the new country. Ferry and train count from arrival; workshop, towing and loading a save do not. Crossings appear on the daily printout and weekly summary; a missing entry, although a stop was possible, costs a fine once at an inspection
- **Trip statement per job** in the paper folder: pay, tolls, ferry/train, fines and BeyondCab's own invoices (police, breakdown service, towing, kit), plus diesel pro rata (litres used × average price in the tank), the result of the trip and of the week. Every amount is checked against the account; if something does not match, no total is shown. The game's workshop, driver wages, loans and garages cannot be assigned reliably and are left out on purpose. Can be switched off under Job › Statement
- **Light test in the quick menu**: low beam and hazard lights stay on while you walk around the truck and trailer. The test ends when you end it, get in, walk more than 40 m away or after 90 seconds (Remote key › Light test ends after, 30 to 300 s). Afterwards lights, hazard lights and ignition are exactly as before
- **Air pressure in the departure check**: new item with the pressure from the game (bar in ETS2, psi in ATS). Too low: let the engine run and check again. Only with the game option “Air brakes simulation”
- **Police checks the vehicle's condition** (Job › Police and fines, off by default, on in “Hardcore”): fine for badly worn tyres, same limit as in the departure check. The same defect costs again after 24 game hours at the earliest and not within the same job; company trailers don't count
- **Rare faults on the refrigeration unit** (Job page in the menu: Off, Rare, Normal; default “Rare”, about every twelfth refrigerated job from 200 km): engine stopped, evaporator iced up, door not fully closed, wrong setpoint. The alarm light comes on while driving; look at the unit and fix it: restart, defrost, setpoint as on the consignment note, or latch the door at the rear. After that it slowly cools down again
- **Too warm for too long**: if the cargo is above the limit for an hour in total, it shows on the temperature record and the consignee notes it on the consignment note. Pay and cargo damage stay untouched

### Improved

- **HDR**: since 1.57 the game outputs an HDR image on HDR displays. The menu, papers, hints and the flashlight beam are now converted for it (HDR10 and scRGB) instead of looking too bright or washed out. Under Display › HDR: Automatic, Off or fixed HDR10/scRGB, plus the brightness of white (like Windows or 80–500 nits). If the conversion isn't possible, BeyondCab says so once in the game
- **Other tools in the game (ReShade, OptiScaler, NVIDIA Smooth Motion, overlays)**: BeyondCab now hooks in behind such layers in Windows itself, also for Present1 and, with a foreign dinput8.dll, for mouse, keyboard and controller. Each image is handled only once. Swap chains without DirectX 11 (OptiScaler's frame generation via DirectX 12) are skipped. The log lists which foreign DLLs are loaded and how BeyondCab handles them
- **The coupling key hint** now uses the name from the game options (“Trailer Attach/Detach”)
- **Your own trailer: the checklist explains loading better** (neranjana95): it used to say “Wait for loading” even when you weren't in the loading area yet. Now “Park in the marked loading area” is the first step, then both wheel chocks. If loading or unloading doesn't start, the list tells you what to do
- **Menu search** now also finds the language, collapsed flashlight values and rows whose switch is still off – and ignores upper and lower case in Russian and Spanish too
- **The introduction** can be moved, opens where the menu is (important with two monitors) and scrolls on low screens
- **Import** leaves your licence, name, language and PIN alone and says whether the settings came from the clipboard or the desktop
- **Dangerous goods from DLCs** are recognised even if BeyondCab doesn't know the cargo yet (not cargo from mods)
- **Messages** about getting in and courier jobs are now translated, and name the key or button in the chosen style
- **Close papers with the mouse**: below every sheet, “Back to the folder” and “Put away” are now buttons you can click (on foot)
- **Translations proofread**: about 100 texts improved in seven languages, consistent form of address and terms
- **Refrigeration unit with one source**: display, printout and departure check show the same values, also after loading. The unit burns about 1.8 litres per hour. Look at it first, then print
- **Departure check with real values**: “Front lights and indicators” really switches the lights on and is only ticked off when they shine. For the tyres it now says that the value covers all wheels. Every defect names what helps: repair kit, breakdown service or workshop
- **The departure check remembers what you checked**, also across saving and loading. It starts over after coupling, with another trailer and after sleeping (if “Departure check after the break” is on)
- **Keep refuelling without driving away**: if you let go before the tank was full or the amount was reached, you can continue at the same pump, even after closing and reopening the cap. The payment stays valid and everything is on one receipt. Until now the fuel cap only said “Close the fuel cap”. At the card terminal, no amount now reads “no limit” instead of “fill up”. Small amounts below 2 litres now count too: they go on the receipt and the refuelling checklist completes
- **About 500 MB less memory**: the Chinese fonts of Windows were kept in memory twelve times, whatever the language
- **Files and folders now have English names throughout**: saved papers go to `Documents\BeyondCab\Papers` (was “Papiere”; what you have moves along on the first start), the check report is called `beyondcab_report.txt`, exported settings “BeyondCab Settings.ini” (the old file can still be imported)
- **The BeyondCab folder tidies itself when the game starts**: old models, old reports and the game images (up to 120 MB per game) go away. Papers, placed equipment, driver card, statement, settings and their backups stay
- Controller page: with PlayStation symbols it no longer says “Default: Xbox” underneath, and resetting the page keeps them
- Less stutter when getting out for the first time
- The menu search now also finds the licence and CDL details (date of birth, classes, Code 95 …)
- “Reset all settings” keeps the button symbols; “Truck” at the pointer, “No.” on the weighing ticket and the photo dialog are translated

### Fixed

- **Crash when getting out**: very rarely the game closed as soon as you got out. The search for the ground used a wrong memory location
- **Loading and unloading your own trailer**: from the second job on, the list at the dock was missing. After more than 15 minutes on foot it disappeared and loading or unloading didn't start any more. With freight papers off it told you to uncouple. A signal without effect counted as done forever
- **Papers, driving times and breakdown kit after an older save**: briefly loading an old save and then the new one again lost everything later. Now a copy is kept and returns with the newer save
- **Saving**: if it fails (file locked, disk full), you get a message, the log names the reason, and BeyondCab keeps trying. Damaged settings are restored from the last backup instead of silently going back to defaults
- **Getting in**: if the interior camera key has no effect, you still get into the truck. Changed game keys apply right after the pause. Holding Ctrl or Alt no longer keeps the screen black
- **“Back to truck”** didn't work on many letters
- **Menu over the terminal, papers and signature**: keys and clicks also acted behind it
- **Action key and button** sometimes triggered something in the game while getting out, e.g. the engine or the hazard lights
- **Wheel, pedals and shifter on foot**: devices plugged in later no longer control the empty truck either. A selected gear stays selected when you get out, and released buttons don't get stuck
- **Driving times**: if the tachograph was off in between, the whole time counted as one shift. The same exceeded week is now fined once instead of at every check
- **Fine notice**: if the game has already debited part of it, only the rest is shown as open
- **Speed camera letter** is no longer lost when you quit
- **Breakdown service**: the mechanic walked through the front part of the trailer
- **On slopes**: floor and ceiling in the coach, the spot next to the bus and the work points on the truck are now right on a gradient too
- **Getting out into a wall** was sometimes possible with fading off. Cancelled exits no longer leave belt and doors open
- **Loading a save on foot**: you were sitting unbuckled in the new save
- **Checklist**: its key was sometimes gone after a restart. It now stays visible when only “On-screen hints” is off
- **Hidden shortcuts** (Ctrl+Alt+G, K, B, Q) changed settings; they now only work with the research option
- **Barriers and gates** stopped working until restart after a single read error
- **Small things**: “Payment cancelled” after approval; cars shown as trucks on the toll receipt; “Reset page” could hit the wrong page; AltGr couldn't be chosen; volume sliders without effect; a short stutter when changing trucks; the update reported an error when the same setup was already waiting
- **“To couple up, first pull forward …”** no longer appears when there is no trailer at all
- **Storage box next to the chassis**: with the tool case in your hand it was hard to hit. What you look at more closely now wins, and the box shows its dot while you carry something
- **The point you look at counts**: where several points are close together (rear, frame, driver's door, fuel station, ramp), the one you look at more closely now wins everywhere. An action in progress is no longer interrupted
- **One key press does one thing**: putting a sheet away with the action key also made you stand up or used whatever was behind it. On the controller, A jumped behind the storage box, and B closed a window and crouched at the same time
- **Close the storage box with Esc or B**, like every other window. On the controller, the storage box and the papers now name its buttons
- **Coupling**: after the last step the list briefly jumped back to the start. After uncoupling or loading, an old message could keep the next trailer from coupling. “Ready to go” only appears once the wheel chocks are gone too
- **Points of the departure check** move along when you manoeuvre a little in between
- **Mouse pointer**: in the storage box, the folder and on papers it looked like two. In the storage box it now starts in the middle instead of on the warning light, and no marker shines through from behind
- **Ring around the key at the fuel cap** no longer shows the tank or can level before anything flows
- **Handheld flashlight close to the truck**: light and lamp no longer disappear inside the bodywork
- **Remote key**: locking and unlocking in quick succession, or loading a save, left the lights off. With the ignition off and the low beam switched on, only the parking lights came back. And pressing Esc while the lights were flashing left the hazard lights on. Now everything is as before afterwards
- **Refrigeration unit in the departure check**: if the trailer stood in a bad spot the first time, e.g. close to a wall, the item was missing for the whole job. Now it is measured again after a few metres
- **Weigh station**: after a break there, the officer checked you again as soon as you got in, often with the seat belt open. Now only after you have left the place. For the seat belt it counts whether you wore it when stopping
- **The same job again** (same cargo, companies and pay): after “Skip parking” it counted as handed over right away. Now it starts with new papers and its own weighing ticket, wheel chocks are at the trailer again, and the papers are required before uncoupling again. The consignment note of the first one stays in the paper folder
- The reason why a PDF could not be saved was shown in German in every language
- Fine for dangerous goods although the trailer was not on the truck yet
- Fuel poured from the can was not saved if you pressed Esc while pouring
- Esc closed a sheet and sometimes opened the game's menu as well
- After loading, the seatbelt was sometimes open or a consignment note from the discarded save was still there
- Switching the tachograph on during a drive: the driver card stays inserted
- The checklist disappeared for a moment after loading a save
- The list “Before departure – remove wheel chocks” never appeared after coupling on foot; with the departure check on, it is now part of that check
- A short press on the first uncoupling point closed the departure check, and driving off said “uncoupling aborted”
- If the coupling sequence got lost after “connect lines” (save loaded, rolled back), only uncoupling was possible. It now continues at “crank the landing gear up”
- Passenger seat or bunk remembered and driving off with an outside camera – “Back to the driver's seat” came back every few seconds
- Patched right after saving and then reloaded, the material from the repair kit stayed used up
- After a failed update, “Update” now looks at GitHub again instead of trying the same file

## 1.5.1.1

Ersetzt 1.5.1 und enthält alle Änderungen daraus.

### Neu

- **Spanisch** (Issue #17, übersetzt von PottyST): Menü, Hinweise und Papiere gibt es jetzt auf Spanisch – Menü › Allgemein › Sprache › Español. „Auto“ wählt es auf einem spanischen Windows von selbst
- **Nachtanken an derselben Säule** (Issue #14, JerryVay): Ist der vorgewählte Betrag erreicht, Deckel zu und wieder auf – dann am Terminal neu bezahlen (mit neuem Betrag) und weitertanken. Beide Zahlungen stehen auf einem Beleg
- **Tempo beim Tanken** (Issue #14, JerryVay): unter Tanken und Pannen wählbar – wie im Spiel, zügig (etwa 10 l/s) oder echt (etwa 2 l/s)
- **Neue Road-Trip-Autos (ATS)**: BeyondCab erkennt Autos jetzt an den Spieldateien statt an einer festen Liste – damit auch die aus „RAM & Dodge“. Das Pack konnte noch nicht im Spiel geprüft werden
- **Selbst abschnallen** (Issue #14): auf Wunsch – Aussteigen und Platzwechsel gehen erst, wenn der Gurt offen ist
- **Preis am Kartenterminal** (Issue #14): Beim Betrag zeigt das Terminal den Preis dieser Säule je Liter (ATS: je Gallone), in der Währung des Spiels

### Behoben

- **Name der Spieloption zum Ankoppeln**: Checkliste und Hinweis nannten sie „Erweitertes Ankoppeln“, im Spiel heißt sie „Fortgeschrittenes Auflieger-Aufsatteln“ (Optionen › Gameplay). Jetzt steht in allen Sprachen der Name aus dem Spiel
- **Kurieraufträge (ATS)**: Auf Russisch und Chinesisch blieben „the parcel“, „the envelope“ und „the briefcase“ englisch
- **Frachtbrief**: „Ort“, „Land“ und „Datum“ standen in allen Sprachen auf Deutsch
- **Gespeichertes geht nicht mehr verloren, wenn eine Datei gesperrt ist**: Hielt ein anderes Programm (OneDrive, Virenscanner, Sicherung) beim Laden eine Profil-Datei fest, galt sie als leer und wurde überschrieben – Papiere, Frachtbriefe, Lenkzeiten, Pannenkit oder aufgestellte Ausrüstung waren weg. Jetzt wartet BeyondCab, bis sie lesbar ist
- **Truck rollt beim Aussteigen**: Fährt er während der Schwarzblende an oder geht die Feststellbremse auf, bleibt man sitzen. Rollt er weg, während man draußen ist, kommt ein Hinweis – bremsen muss man selbst
- **Lenkrad und Pedale zu Fuß**: Mit ausgeschaltetem Controller lenkten sie weiter den leeren Truck
- **Nach dem Laden eines Spielstands**: Unterlegkeile und Aufgestelltes richteten sich kurz nach der alten Position von Truck und Auflieger – Keile lagen am falschen Platz oder Ausrüstung kam in den Kasten zurück
- **Böschung neben der Fahrertür**: Liegt der Boden dort höher als der Truck, steht man darauf statt darin
- **Kartenterminal**: Der Betrag lässt sich auch mit der Maus eintippen
- **Nachtanken**: Auch wenn man den Deckel sofort nach dem Betrag schließt, kann man neu bezahlen; der eingetippte Kilometerstand bleibt auf dem Beleg
- **Fahrsperre**: Schreibt die Feststellbremse erst, wenn ihre Stelle im Spiel beim Anziehen und beim Lösen gestimmt hat
- **Kurieraufträge nach dem Laden (ATS)**: Nahm man nach einem älteren Spielstand denselben Auftrag noch einmal an, galt die Sendung schon als abgeholt; nach der Übergabe geladen ließ er sich nicht mehr abliefern, und ein offener Lieferschein wanderte in den nächsten Auftrag. Wechselt man direkt nach der Übergabe aus dem Spiel, wird jetzt abgeliefert, sobald man zurück ist
- **Frachtbrief nach dem Laden**: Bußgeld-Vermerk, Unterschrift und Land des Absenders bleiben, wie sie waren, und der Brief fehlt nicht mehr in der Mappe. Nach „Parken überspringen“ und einem älteren Spielstand galt er weiter als abgegeben
- **Polizei**: Nach einem Neustart kosteten schon bezahlte Lenkzeit-Verstöße bei der nächsten Kontrolle noch einmal; ein Blitzer-Brief konnte beim Profilwechsel das falsche Profil treffen
- **Fähre**: Bei der Ausreise aus Dover meldete sich manchmal die Kontrolle für die Einreise nach Großbritannien
- **Belege**: Tankbeleg an der Grenze mit Steuersatz und Land aus dem Spiel statt 19 %; Terminal und Säule zeigen auf Karten-Mods dieselbe Nummer; unbekannte Absender-Städte bekommen kein falsches Land; Verladeschein in ATS in Pfund
- **Kleinigkeiten**: Ein im Truck gehaltener Controller-Knopf löst keinen neu erscheinenden Hinweis mehr aus; nach fehlgeschlagener Update-Suche bietet das Menü nicht mehr dieselbe Version an; Auf- und gleich wieder Abschließen im Dunkeln verstellt das Licht nicht mehr
- **Betrag an der Säule stimmt jetzt genau** (Issue #14, JerryVay): Das Spiel tankt in Portionen von bis zu 16 Litern, der vorgewählte Betrag wurde dadurch deutlich überschritten. Jetzt ist genau am Betrag Schluss, und abgebucht wird genau das Getankte
- **Kuppeln: Die Liste führt jetzt durch den ganzen Ablauf** (Issue #16, neranjana95): Nach Frachtbrief und Plombe verschwand sie, und nirgends stand, wie es weitergeht. Jetzt kommt „Rückwärts unter den Auflieger, bis er einrastet“, danach jeder Handgriff – auch schon vor dem ersten. Ist die Spieloption „Fortgeschrittenes Auflieger-Aufsatteln“ aus, steht das als erster Punkt in der Liste. Am Ziel zeigt sie nach der Übergabe die Schritte zum Abkoppeln
- **Land auf Bescheiden, Rechnungen und Unterschriften aus dem Spiel** (Issue #14, JerryVay): BeyondCab liest jetzt, in welchem Land der Truck laut Spiel steht – auch auf Karten-Mods. Bisher galt das Land der nächsten bekannten Stadt; auf einer Afrika-Karte waren das z. B. immer griechische Namen. Jetzt steht dort etwa „Verkehrspolizei Kenya“, und die Namen passen zum Land (bei Ländern aus Mods gemischt). An Grenzen zählt das Land, in dem man wirklich steht. Kann BeyondCab das Land nicht lesen, steht auf Karten-Mods kein falsches Land mehr, sondern allgemein „Verkehrspolizei“ – auch auf Tank-, Maut-, Pannendienst- und Abschlepp-Belegen. Auf Karten-Mods mit Linksverkehr (z. B. Kenia) stellen Pannenkit und Pannendienst jetzt auf die richtige Straßenseite
- **Nachtanken**: Nach verbrauchtem Betrag zeigte der Hinweis „Tankdeckel schließen“ und die Tank-Liste war abgehakt, obwohl neu bezahlt werden sollte. Stieg man nach erreichtem Betrag gleich ein, blieb die alte Zahlung hängen – jetzt wie beim Schließen von Hand
- **Road-Trip-Auto**: Meldungen sagen „Das Auto rollt noch“ statt „Der Auto …“; im Reisebus „dieses Busses“
- **Road-Trip-Auto, Durchsicht**: keine Liege und keine ELD-Anmeldung mehr im Pkw; Tankdeckel-Punkt am hinteren Kotflügel statt hinter dem Auto; Beleg, Säule und Terminal sagen „Benzin“; auf die Sendung auf dem Beifahrersitz kann man sich nicht mehr setzen; nach dem Laden gilt kein alter, schon quittierter Lieferschein mehr
- **Reisebus-Pannendienst**: Steht man draußen weiter weg, geht der Mechaniker zur Tür rechts statt zur Fahrerseite links
- **Pannenkit und Pannendienst im Road-Trip-Auto und im Reisebus** (Issue #15, Ivvyone677): waren dort bisher gesperrt. Jetzt geht beides auch im Pkw (ATS Road Trip) und in den Reisebussen (Coach-DLC). Die Reparaturstellen richten sich nach dem Fahrzeug: beim Reisebus liegt der Motor hinten und die Stelle für die Kabine an der langen Front; der Platz für den Wagen des Pannendiensts rechnet mit den Überhängen von Pkw und Bus (Maße aus den Spielmodellen)
- **Pannendienst im Reisebus**: Sitzt man am Fahrerplatz oder läuft im Bus, kommt der Mechaniker mit der Rechnung zur Einstiegstür rechts vorn – nicht mehr zu einer Fahrertür, die es beim Bus nicht gibt
- **Im Auto**: Die Fahrgestell-Stelle liegt hinter dem Hinterrad (an der Achsmitte gewann sonst „Einsteigen“), „Karosserie“ statt „Kabine“, „Motorhaube öffnen“; der Mechaniker kniet näher am Rad
- **Meldungen sagen „Auto“ bzw. „Bus“ statt „Truck“** – jetzt auch in den eigenen Einblendungen, nicht nur in der Meldungsbox des Spiels. Der Kanister erscheint im Bus und im Pickup nicht mehr in der Pannenkit-Liste
- **Wand neben der Tür**: Ist neben der Fahrertür kein Platz, steigt man auf der anderen Seite aus statt in die Wand
- **Schranken und Tore**: Was sich für den Fußgänger geöffnet hat, geht hinter dem Zug wieder zu und beim nächsten Mal wieder auf – vorher blieb es offen
- **Esc-Menü**: Fenstermotor und Schnellwahl bleiben nicht mehr hängen, und beim Kuppeln läuft die Zeit während der Pause nicht ab
- **Pedale beim Aussteigen**: Wer mit getretenem Gaspedal ausstieg, ließ den Motor hochdrehen, bis er wieder einstieg
- **Aussteigen bei starkem Ruckeln**: Kam die Entwicklerkamera erst spät, hing man darin fest. Wird während des Aussteigens ein Spielstand geladen, bleibt man sitzen
- **Pannenkit**: Nach dem Laden eines weniger beschädigten Spielstands wurde es wie in der Werkstatt aufgefüllt und berechnet
- **Alt+F4** schließt das Spiel auch beim Laufen und im Menü
- **Tasten beim Beenden**: Vom Plugin gedrückte Tasten (z. B. Enter beim Tanken) bleiben nach dem Schließen des Spiels nicht mehr gedrückt
- **Eigenes Führerscheinfoto** geht auch mit kyrillischen oder chinesischen Zeichen im Ordnernamen
- **Belege und Stempel**: Umlaute und andere Sonderzeichen stehen in Großschrift richtig („KÖLN“)
- **Updateprüfung**: Eine abgebrochene Abfrage meldete „Aktuell“
- **Setup**: Das Fenster schlägt den Ordner vor, in dem BeyondCab schon installiert ist
- **Marken am Auflieger an Steigungen**: Prüfpunkte, Plombe, Stützen und Lichter sitzen jetzt auch am Hang auf der richtigen Höhe – bei 8 % lagen sie am Heck rund 0,6 m daneben
- **Truck versetzt, während man draußen ist** (z. B. mit F7 abgeschleppt): Man steht danach wieder neben dem Truck
- **Lange Überfahrten**: Eine Fähre von über 24 Stunden gilt nicht mehr als geladener Spielstand
- **Nach einem Fehler**: Schaltet sich BeyondCab zu Fuß ab, sitzt man wieder im Truck und bekommt eine Meldung
- **Auftrag endet beim Unterschreiben**: Das Blatt geht weg und blockiert nicht weiter
- **Kleineres**: Menütext zum Pannenkit (das Fahrgestell lässt sich mit Kabelbindern reparieren), Campingstuhl stand beim Anstoßen 9 cm versetzt, Anzeige nach „sdk reinit“, Verkehr hält nach einer Notabschaltung nicht mehr vor nichts, Fehler in Telemetrie-Meldungen beenden das Spiel nicht mehr

---

Replaces 1.5.1 and includes all of its changes.

### New

- **Spanish** (issue #17, translated by PottyST): menu, hints and papers are now available in Spanish – menu › General › Language › Español. “Auto” picks it on a Spanish Windows
- **Refuel again at the same pump** (issue #14, JerryVay): once the preset amount is reached, close the cap and open it again – then pay again at the terminal (with a new amount) and keep refuelling. Both payments end up on one receipt
- **Refuelling speed** (issue #14, JerryVay): under Fuel and breakdowns choose like the game, steady (about 10 l/s) or realistic (about 2 l/s)
- **New Road Trip cars (ATS)**: BeyondCab now recognises cars from the game files instead of a fixed list – including those from “RAM & Dodge”. The pack has not been tested in the game yet
- **Unbuckle yourself** (issue #14): optional – getting out or changing seats only works once you have unbuckled
- **Price on the card terminal** (issue #14): when you enter the amount, the terminal shows this pump’s price per litre (ATS: per gallon) in the game’s currency

### Fixed

- **Name of the game option for coupling**: checklist and hint called it “Trailer advanced coupling”, in the game it is “Advanced trailer coupling” (Options › Gameplay). All languages now use the name from the game
- **Courier jobs (ATS)**: “the parcel”, “the envelope” and “the briefcase” stayed English in Russian and Chinese
- **Consignment note**: “Ort”, “Land” and “Datum” (place, country, date) were German in every language
- **Saved data no longer gets lost when a file is locked**: if another program (OneDrive, virus scanner, backup) held a profile file while loading, it counted as empty and was overwritten – papers, waybills, driving times, repair kit or placed equipment were gone. BeyondCab now waits until it can be read
- **Truck rolling while getting out**: if it starts moving during the fade to black, or the parking brake is released, you stay seated. If it rolls away while you are outside, a hint appears – braking is up to you
- **Wheel and pedals on foot**: with the controller option off, they kept steering the empty truck
- **After loading a save**: wheel chocks and placed equipment briefly used the old position of truck and trailer – chocks ended up in the wrong place or equipment went back into the box
- **Embankment next to the driver's door**: if the ground there is higher than the truck, you stand on it instead of in it
- **Card terminal**: the amount can also be entered with the mouse
- **Refuelling again**: you can pay again even if you close the cap right after the amount is reached; the mileage you typed stays on the receipt
- **Drive lock**: only sets the parking brake once its place in the game has matched both when applied and when released
- **Courier jobs after loading (ATS)**: accepting the same job again from an older save treated the parcel as already picked up; loading after the handover left the job impossible to deliver, and an open delivery note carried over into the next job. If you switch away from the game right after the handover, the job is now delivered once you are back
- **Consignment note after loading**: the fine remark and the sender’s signature and country stay as they were, and the note no longer goes missing from the paper folder. After “skip parking” and an older save it still counted as handed over
- **Police**: after a restart, driving-time offences you had already paid for were charged again at the next check; a speed camera letter could hit the wrong profile when switching profiles
- **Ferry**: leaving Dover sometimes triggered the check for entering Great Britain
- **Receipts**: fuel receipts near a border use the tax rate and country from the game instead of 19 %; terminal and pump show the same number on map mods; unknown sender cities no longer get a wrong country; loading sheet in ATS in pounds
- **Small things**: a controller button held in the truck no longer triggers a prompt that has just appeared; after a failed update check the menu no longer offers the same version; unlocking and locking again in the dark no longer changes your light switch
- **The preset amount at the pump is now exact** (issue #14, JerryVay): the game refuels in portions of up to 16 litres, so it went well past the amount you entered. Now it stops exactly at the amount, and you pay exactly for what you got
- **Coupling: the list now guides you through the whole process** (issue #16, neranjana95): after the consignment note and the seal it disappeared, and nothing said what to do next. Now it shows “Reverse under the trailer until it locks in”, then every step – even before the first one. If the game option “Advanced trailer coupling” is off, that is the first item. At the destination it shows the uncoupling steps after you hand over the papers
- **Country on notices, invoices and signatures from the game** (issue #14, JerryVay): BeyondCab now reads which country the truck is in according to the game – on map mods too. Before, it used the country of the nearest known city; on an Africa map that meant e.g. always Greek names. Now it says e.g. “Kenya Traffic Police”, and names fit the country (mixed for countries from mods). At borders the country you are really in counts. If BeyondCab can’t read the country, map mods no longer get a wrong one, just “Traffic Police” – also on fuel, toll, breakdown service and towing receipts. On map mods with left-hand traffic (e.g. Kenya), the repair kit and breakdown service now use the correct side of the road
- **Refuelling again**: After the preset amount was used up, the hint said “Close the fuel cap” and the fuel checklist was ticked although a new payment was needed. Getting straight in after reaching the amount kept the old payment – now it works like closing the cap by hand
- **Road Trip car**: messages now use correct German grammar for “Auto”; bus messages use the right genitive
- **Road Trip car, review**: no bunk and no ELD login in a car any more; the fuel cap spot is on the rear fender instead of behind the car; receipt, pump and terminal say “gasoline”; you can no longer sit on the parcel on the passenger seat; after loading a save, an old, already signed delivery note is no longer reused
- **Coach breakdown service**: when you stand outside further away, the mechanic now goes to the door on the right instead of the missing driver door on the left
- **Repair kit and breakdown service in the Road Trip car and in coaches** (issue #15, Ivvyone677): they were blocked there so far. Now both work in the car (ATS Road Trip) and in the coaches (Coach DLC). The repair spots follow the vehicle: on a coach the engine is at the rear and the cab spot at the long front; the spot for the breakdown service vehicle takes the overhangs of car and coach into account (dimensions from the game models)
- **Breakdown service in a coach**: if you sit at the wheel or walk inside the coach, the mechanic brings the invoice to the front entrance door on the right – no longer to a driver door that coaches don’t have
- **In the car**: the chassis spot is behind the rear wheel (at mid-wheelbase “Get in” won), “Body” instead of “Cab”, “Opening the hood”; the mechanic kneels closer to the wheel
- **Messages say “car” or “bus” instead of “truck”** – now also in BeyondCab’s own pop-ups, not only in the game’s message box. The fuel can no longer appears in the repair-kit list in a coach or pickup
- **Wall next to the door**: if there is no room next to the driver's door, you get out on the other side instead of into the wall
- **Barriers and gates**: what opened for the pedestrian closes again behind the truck and trailer and opens again next time – before, it stayed open
- **Esc menu**: the window motor and the quick menu no longer get stuck, and the time for coupling doesn't run out during the pause
- **Pedals while getting out**: getting out with the throttle pressed left the engine revving until you got back in
- **Getting out during heavy stutter**: if the developer camera came late, you were stuck in it. If a save is loaded while getting out, you stay seated
- **Repair kit**: after loading a less damaged save it was topped up and charged as if at a workshop
- **Alt+F4** closes the game while walking and in the menu too
- **Keys when quitting**: keys pressed by the plugin (e.g. Enter while refuelling) no longer stay pressed after the game closes
- **Your own licence photo** also works with Cyrillic or Chinese characters in the folder name
- **Receipts and stamps**: accented and other special letters are capitalised correctly ("KÖLN")
- **Update check**: an interrupted request reported "Up to date"
- **Setup**: the window suggests the folder BeyondCab is already installed in
- **Markers on the trailer on slopes**: check points, seal, landing gear and lights are now at the right height on a slope too – at 8 % they were about 0.6 m off at the rear
- **Truck moved while you are outside** (e.g. towed with F7): you are placed next to the truck again
- **Long crossings**: a ferry of more than 24 hours no longer counts as a loaded save
- **After an error**: if BeyondCab switches itself off while you are on foot, you are back in the truck and get a message
- **Job ends while signing**: the sheet goes away and no longer blocks anything
- **Smaller things**: repair kit menu text (the chassis can be fixed with cable ties), the camping chair's obstacle was 9 cm off, display after "sdk reinit", traffic no longer stops for nothing after an emergency shutdown, errors in telemetry messages no longer end the game

## 1.5.0

### Neu

- **Checkliste am Ziel** (Issue #11, JerryVay): wie beim Beladen – Unterlegkeile (nur wenn „Unterlegkeile bei Aufträgen“ an ist), Plombe, Frachtbrief abgeben und beim eigenen Auflieger weiter mit „Zeichen zum Entladen“ und „Entladen abwarten“
- **Listen-Taste G** (zu Fuß): kurz drücken blendet die Checkliste aus bzw. ein, 1 s halten überspringt Be- bzw. Entladen zu Fuß (beim Absender gleich das Zeichen an den Verlader, am Ziel den Frachtbrief gleich abgeben). Unter Tasten änderbar, am Controller Steuerkreuz runter
- **Ein- und Aussteigen zeigen** (Issue #11 und #14, JerryVay): beim Aussteigen kommt man vom Sitz hoch und dreht sich zur Tür, auf dem Weg zur Stufe blendet es ab; draußen steigt man mit Blick zu den Stufen über die untere Stufe auf den Boden (Tritt auf Metall, Einfedern beim Aufsetzen). Beim Einsteigen tritt man zuerst sichtbar auf die erste Stufe und schaut zur Tür hoch, dann blendet es ab; in der Kabine zieht man sich mit Blick in die Kabine hoch, setzt sich, sinkt im Luftsitz ein und federt einmal nach (Blick dabei schon frei). Der Kopf folgt einer weichen Kurve, die Kopfneigung des Spiels zum Fenster wird weich übergeblendet (kein Sprung, wenn man beim Aussteigen aus dem Fenster schaut). Gilt an Fahrer- und Beifahrertür, bei Links- und Rechtslenkern – auch beim Einsteigen an der Beifahrertür (vorher saß man dort ohne Bewegung gleich auf dem Platz); die Tür fällt hörbar auf ihrer Seite zu. Abschaltbar unter Truck
- **Ladebild nach dem Laden** (Issue #11, JerryVay, optional unter Anzeige): nach Spielstart und Spielstand schwarz mit „Welt wird geladen …“, bis das Spiel die Umgebung nachgeladen hat (die Bilder kommen 2 s lang flüssig), höchstens 12 s
- **Reservekanister** (Issue #11, JerryVay): olivgrüner 50-l-Stahlblech-Kanister als eigenes 3D-Modell im Staukasten – herausnehmen, zum Tankdeckel tragen (oder dort abstellen), Deckel kurz öffnen wie an der Säule und einfüllen (halten, 5 l je Sekunde, mit Gluckern), kurz drücken schließt den Deckel, zurück in den Staukasten. An der Tankstelle wird er zum Säulenpreis wieder gefüllt. Im Staukasten auf Taste 0
- **Menü übersichtlicher:** eigene Seite „Tanken und Pannen“ (vorher alles unter Truck); „Auftrag“ (Frachtbrief, Keile, Führerschein prüfen, Bußgeldbescheide, deine Angaben) und „Papiermappe“ (Frachtbriefe, Belege, Bescheide, Führerschein) sind getrennte Seiten; Name und Ort trägst du nur noch einmal unter „Deine Angaben“ ein (gilt auch für den Führerschein); Taschenlampe steht bei Laufen und Welt, „Im Bus mit der Innenansicht laufen“ unter Welt; Schwarzblende und „Ein- und Aussteigen zeigen“ beim Ein- und Aussteigen unter Truck, Anhänger nur noch Kuppeln und Kontrollen; lange Erklärungen stehen unter „So funktioniert's“ statt unter den Schaltern; der Knopf oben heißt „Seite zurücksetzen“; eigene Lautstärke „Kanister (Gluckern)“ unter Geräusche

### Behoben

- **Übersetzungen (Russisch, Chinesisch):** rund 130 Texte zeigten noch Englisch (Hinweise mit Tastennamen, Länder, Wochentage, ADR-Weisungen, Führerscheinklassen, Verlader-Liste, Pannenkit-Schritte) – jetzt übersetzt; dazu etwa 60 Korrekturen (u. a. „Zurück“ als „Rückseite“, Anhänger-Taste als Schlüssel, Controller-Knopf „Start“ übersetzt, falsche Schriftzeichen im traditionellen Chinesisch); die Road-Trip-Meldung „abgeliefert, ohne das Paket zu übergeben“ stand auch auf Deutsch englisch da
- **Lange Übersetzungen im Menü:** Untertitel werden umbrochen statt mit „…“ gekürzt, Beschriftungen neben Knöpfen und Tasten werden kleiner statt in sie hineinzuragen, Einführungs-Kacheln wachsen mit dem Text; „≤“ in der Klasse C1 erschien als „?“. Im Spiel werden Checkliste und Fahrtenschreiber-Anzeige so breit wie ihr Text, lange Hinweise unten und Aktionshinweise kleiner statt über den Bildrand; auf den Papieren passen Gefahrgut-Zeile, Rechnungsfelder und der Kopf der Bill of Lading
- **Mitarbeiter an engen Stellen** (Issue #14, JerryVay): kam der Auftrag, während man im Truck saß, wurde sein Platz mit veralteten Daten gesucht – er stand dann ungeprüft in der Wand oder im Nachbar-Auflieger. Jetzt wird richtig gemessen und, solange nötig, alle 2 s neu gesucht. Weiter entfernte Plätze nur noch, wenn man zu Fuß hinkommt (nicht hinter Zaun oder Mauer), ein Vordach über der Rampe zählt nicht mehr als Hindernis. Ist am Auflieger kein Platz, tritt er neben einen (wenn man zu Fuß dort ist), sonst an Fahrer- oder Beifahrertür
- **Mitarbeiter nicht erreichbar:** läuft man 5 s gegen einen Zaun oder eine Wand auf ihn zu, kommt er jetzt zu einem (vorher nur, wenn er zu hoch stand)
- **Übersetzung:** rund 15 Hinweise erschienen auf Englisch, Russisch und Chinesisch noch deutsch (ATS-ELD, hydraulische Stützen, Ankuppeln, abgebrochenes Ein-/Aussteigen); der Hinweis auf Neuigkeiten kam auf Russisch/Chinesisch englisch
- **ATS:** die Entfernung an den Pfeilen zu Truck, Auflieger und Mitarbeiter steht in ft/mi statt m/km
- **Bußgeldbescheid:** reichte das Geld nach dem Bußgeld nicht mehr für die Gebühr, stand der Bescheid als „offen“, obwohl das Bußgeld abgebucht war
- **Menü:** „Seite zurücksetzen“ auf der Seite „Auftrag“ setzt jetzt auch Führerschein prüfen und Bußgeldbescheide zurück
- **Esc beim Ein- und Aussteigen:** die Bewegung hält im Pausenmenü an und läuft danach weiter – vorher lief die Zeit weiter, und nach dem Pausenmenü war sie vorbei bzw. sprang
- **Einstellungen:** was BeyondCab nebenbei speichert (z. B. Taschenlampen-Modus, Fahrtenschreiber), schreibt nicht mehr gleichzeitig mit einem Textfeld im offenen Menü
- **Kuppeln:** nach der Beleuchtungsprüfung als letztem Schritt kam „angekuppelt“ doppelt und überschrieb das Prüf-Ergebnis; ohne Spiel-Zugriff auf die Stützen bleibt die Beleuchtungsprüfung nach dem Ankoppeln offen statt übersprungen; der Hinweis der Fahrsperre kommt nach dem Einsteigen, wenn er zu Fuß unterdrückt war
- **Fahrtenschreiber:** aus- und wieder eingeschaltet wird die Lücke nicht mehr als Ruhezeit gebucht
- **Pannenkit:** das Nachkaufen an der Kasse bucht im Spiel-Thread und nicht im Pausenmenü; der Pannendienst rechnet nach dem Laden eines Spielstands nicht mehr ab, bevor alles zurückgesetzt ist; nach einem älteren Spielstand gelten Teile nicht mehr als „schon geflickt“
- **Tasten nach dem Einsteigen:** eine Taste, die man beim Einsteigen noch hielt (z. B. W), konnte danach dauerhaft gesperrt bleiben
- **Unterlegkeile am abgestellten Auflieger:** kamen nach einem Auftrag in der Nähe in den Staukasten, und der Auflieger stand ohne Keile da
- **Polizeikontrolle:** nach einer Panne aufgestellte Warndreiecke bzw. -zeichen in der Nähe des Trucks gelten als mitgeführt
- **Kanister:** das Gluckern hört im Esc-Menü auf; nach dem Verstauen wird am offenen Deckel kein Einfüllen mehr angeboten; aus 50 l wurden nicht mehr 51 l
- **Beifahrertür:** kam die Innenkamera erst nach der Aufblende, sah man die Bewegung an der Türverkleidung beginnen – dann sitzt man gleich; die Tür fällt erst zu, wenn man über dem Sitz ist
- **Gurt:** nach dem Laden eines Spielstands gongte es gleich beim Losfahren
- **Kanister-Gluckern:** läuft jetzt genau so lange, wie eingefüllt wird – vorher spielte es 3 s weiter, auch nach dem Loslassen oder bei vollem Tank
- **Einsteigen:** das Einsinken in den Sitz beginnt schon auf den letzten Zentimetern der Bewegung statt erst danach
- **Aussteigen:** der Kopf geht nicht mehr sichtbar weit zur Seite und hinunter – kürzerer Weg, und das Bild wird früher schwarz
- **Beifahrersitz mit seitlicher Sitzverstellung:** wer den Fahrersitz im Spiel zur Seite verstellt hat, saß auf dem Beifahrersitz um das Doppelte daneben (bei 15 cm zum Fenster 30 cm Richtung Mitte), und die Liege rückte mit. Der Beifahrerplatz ist jetzt das Spiegelbild des Fahrerplatzes, die Liege bleibt an ihrer Stelle
- **Truck gewechselt oder Spielstand geladen auf dem Beifahrersitz/der Liege:** die Sitzverstellung des vorigen Trucks wurde in den neuen geschrieben – jetzt sitzt man wieder am Steuer, ohne die Einstellung des neuen Trucks zu ändern
- **Aussteigen:** das Bild bleibt schwarz, bis der Boden draußen gemessen ist – vorher war die Kamera manchmal kurz unter dem Boden
- **Einsteigen:** nach dem Einsteigen konnte der Blick gesperrt bleiben (Rundung am Ende der Bewegung) – gefunden vom neuen Prüfstand
- **Kanister und Staukasten:** der Hinweis „Kanister einfüllen“ am Tankdeckel nur noch mit dem Kanister dort, mit Inhalt und nicht vollem Tank – sonst ließ sich der Staukasten daneben nicht öffnen
- **Listen-Taste:** ohne Checkliste im Bild tut sie nichts mehr (vorher blendete sie unsichtbar alle späteren aus); eine ausgeblendete Liste kommt beim Einsteigen wieder
- **Überspringen:** klappt das Zeichen nicht, kommt ein Hinweis (im Truck Enter drücken); am Ziel ein Hinweis, wenn 10 s nach der Übergabe kein Zeichen zum Entladen kam. Übersprungenes Beladen hakt die Keile ab; eigener Auflieger: nach dem Entladen wieder „Vor der Abfahrt – Unterlegkeile entfernen“
- **Kanister:** bei Bus und Pickup sowie ohne Pannenkit im Staukasten „nicht verfügbar“ (einfüllen ging dort nie); am Truck abgestellt kommt er beim Einsteigen in den Staukasten zurück; woanders zurückgelassen füllt und berechnet ihn die Tankstelle nicht
- **Am Ziel überspringen** (eigener Auflieger): erst im Abladefeld – vorher war der Frachtbrief schon am Tor weg und das Zeichen zum Entladen kam nie. Geht das Zeichen nicht, bleibt der Schritt offen, mit Hinweis (nennt die Taste) und neuem Versuch per Listen-Taste – von Hand nur dort, wo das Spiel Entladen anbietet, sonst sagt der Hinweis, was zu tun ist
- **Beim Absender überspringen**, aber die Beladung begann nicht (Truck nicht im Ladefeld): danach gehen Keile und erneutes Überspringen wieder; geht das automatische Zeichen nicht, kommt ein Hinweis statt nichts
- **Aussteigen ohne „Genauer Untergrund“:** kein 1,5 s schwarzes Bild mehr
- **Checklisten:** liegt das Ziel nah an der Absenderstadt, steht dort „Am Ziel“ statt der Absender-Liste; nach einem Neustart ist „Verladeschein“ abgehakt, wenn der Frachtbrief schon unterschrieben war; ohne „Unterlegkeile bei Aufträgen“ steht an der Rampe „Zeichen an den Verlader (Listen-Taste halten)“ statt Keilen; beim Abkoppeln nie zwei Schritte gleichzeitig als aktuell
- **Rampe erkennen:** sobald das Spiel in der Sitzung eine Lade-Aufforderung gezeigt hat, gilt nur noch sie – Keile an einer Tankstelle in der Absenderstadt drücken dann kein „Aktivieren“ mehr
- **Aussteigen ohne Schwarzblende:** keine Kopfbewegung mehr (der Kopf sprang sichtbar auf den Sitz zurück)
- **Ladebild:** Meldungen beim Spielstart laufen nicht mehr unter dem Schwarz ab; kein Ladebild mitten im Spiel, wenn das Profil erst später erkannt wird
- **Kanister am Tankdeckel:** schaut man auf den Staukasten daneben, geht Verstauen vor (vorher bot der Deckel „einfüllen“ an); beim Losfahren wird ein Kanister neben dem Truck eingepackt (auch ohne Einsteigen über die Tür); beim Truckwechsel kommt er in den Kasten zurück; die Übersicht „Ausrüstung“ zählt ihn nur, wo er nutzbar ist
- **Controller:** einen Knopf doppelt belegen geht nicht mehr – die andere Funktion wird frei; die Checklisten-Taste meldet nichts, wenn die Checkliste in den Einstellungen aus ist
- **Texte:** Begriffe vereinheitlicht (Checkliste, Verlader, 检查清单, 装货人, Russisch „—“ und „гал.“)
- **Kleinigkeiten:** Esc gleich nach dem Aussteigen zeigt das Spielmenü nicht unter Schwarz; passt der Tank eines Trucks nicht zum Kanister, kommt die Meldung nur einmal
- **Frachtbrief:** lädt man einen älteren Spielstand mit einem anderen Auftrag, sind dessen Papiere wieder da (vorher nur ein Platz – sie waren weg, die Kontrolle strafte); Abholort und Bußgeld werden mitgespeichert; keine Mahnung und keine Strafe, wenn der Mitarbeiter mit den Papieren in diesem Auftrag nie erreichbar war
- **Einsteigen:** noch gehaltene Tasten (W, Shift, Leertaste) erreichen das Spiel erst nach dem Loslassen – vorher konnte der Truck nach dem Einsteigen anrollen
- **Kuppeln:** nach drei Fehlschlägen ist die Anhänger-Taste im Truck 2 Minuten frei (vorher schickte die Sperre einen wieder hinaus); Rückgängig nicht mit halb gekurbelten Stützen; nach dem Laden eines Spielstands löst die Fahrsperre die Feststellbremse nicht mehr
- **Laufen:** steile Hänge hinauf bleibt man auf der Oberfläche; „Befreien“ im Bus wird nicht mehr später ungefragt ausgeführt; Kamerawechsel an der Bustür bleibt nicht hängen; beim Pickup beginnt das Aussteigen nicht mehr über dem Dach; im Esc-Menü nie Schwarz darüber
- **Lenkzeiten:** ATS – 7 bis 10 h frei mitten in der Schicht ist kein Ruhe-Verstoß mehr, Fahren nach dem 14-h-Fenster schon; 10-h-Tage an der Wochengrenze zählen in Anzeige und Kontrolle gleich; Hinweis „Ruhezeit überfällig“ beim Losfahren
- **Pannendienst:** die Rechnung kommt zusammen mit der Reparatur (vorher konnte sie bei Profilwechsel oder Spielstand ausbleiben); konnte er nichts reparieren, sagt der Mechaniker das; ein neuerer Spielstand mit späterer Uhr gilt als geladen (keine falsche Abschlepp- oder Tank-Erkennung)
- **Einstellungen:** eine beim Start gesperrte beyondcab.ini (OneDrive, Virenscanner) wird nicht mehr mit Standardwerten überschrieben; AltGr löst keine Strg+Alt-Kürzel mehr aus (z. B. „@“), Kürzel nicht beim Tippen im Menü; Wiederherstellen zeigt Neuigkeiten und Einführung nicht erneut
- **Eigene Unterlegkeile am Lieferplatz:** gab der Auftrag keine Keile und du hast deine eigenen gelegt, bleiben sie nach der Lieferung sichtbar liegen (aufheben geht) – fährst du weg, sind sie wieder im Staukasten. Vorher blieben sie dort und fehlten im Kasten
- **Speicherplatz:** im BeyondCab-Ordner bleiben je Spiel nur noch die zwei neuesten Spiel-Abbilder (walk_exe_*.bin, je ~60 MB) – ältere wurden nie gelöscht
- **Lenkzeiten nach älterem Spielstand:** die Lenkzeit seit der letzten Pause wird aus dem Fahrtenschreiber nachgerechnet – vorher stand sie auf 0, und man konnte wieder 4:30 h ohne Warnung fahren
- **Profil beim Start nicht erkannt:** BeyondCab liest es alle 5 Sekunden nach (vorher erst beim nächsten Truckwechsel oder Werkstattbesuch – bis dahin wurden Fahrtenschreiber, Pannenkit und Papiere nicht gespeichert)
- **Abkoppeln:** „Anhänger abgekoppelt“ erst, wenn das Spiel es bestätigt – vorher kam die Meldung, und scheiterte es, gleich danach „Zapfen ließ sich nicht öffnen“
- **Zurückgelassene Ausrüstung** (Issue #14, JerryVay): ein überfahrener Keil an der Rampe oder ein vergessenes Warndreieck blieb für immer dort und fehlte im Staukasten – mit „Unterlegkeile bei Aufträgen“ ging es an der Rampe dann nicht weiter. Bist du mehr als 300 m weg, liegt es wieder im Staukasten (mit Hinweis); Keile an einem abgestellten Auflieger bleiben dort
- **Abfahrtskontrolle auf engen Plätzen** (Issue #14): rückwärts an der Rampe, mit der Front an einer Wand oder eng neben einem anderen Fahrzeug kam man nicht an die Prüfpunkte (sie lagen 0,9 m neben dem Reifen bzw. 2,6 m hinter dem Heck). Jetzt zählt, was du prüfst: nah genug am Reifen bzw. an den Leuchten und hinschauen – die Marken sitzen dort
- **Kartenterminal** (Issue #14): steht die Zapfsäule auf der anderen Seite als der Tankdeckel, sitzt das Terminal jetzt an ihr (auch, wenn neben dem Deckel eine Dachstütze steht) – vorher schwebte es geschätzt neben dem Deckel auf der freien Fläche bzw. an der Stütze
- **Datum auf Papieren** (Issue #14): Bußgeldbescheide, Rechnungen, Belege, Frachtbriefe, Fahrtenschreiber-Ausdrucke, Führerschein und US-Gesundheitszeugnis tragen das Datum aus der Spielzeit (Spieltag 1 = Montag, 05.01.2026) – vorher das Datum des PCs zur Uhrzeit des Spiels
- **Mitarbeiter am Ziel unsichtbar** (Issue #11 und #14, JerryVay): die Übergabe wurde angeboten, den Mitarbeiter sah man aber erst nach dem Drücken von F. Beim Abholen lädt er mit seinem Klemmbrett, am Ziel kam es erst mit der Übergabe – und erst dann zeigte das Spiel die Figur. Jetzt lädt das Klemmbrett auch am Ziel mit (sichtbar erst nach der Übergabe); das Log sagt, ob das Spiel die Figur fertig geladen hat

- **Entladen mit eigenem Auflieger** (Issue #11, JerryVay): Nach der Übergabe des Frachtbriefs kam kein Zeichen zum Entladen, man musste zurück in den Truck und Enter drücken. BeyondCab wartete auf die Meldung „Enter zum Entladen“ der letzten 5 Sekunden – die kommt aber im Truck, und bis man ausgestiegen und zum Heck gelaufen ist, war sie älter. Jetzt reicht es, dass das Spiel sie an dieser Stelle gemeldet hat und der Truck dort noch steht
- **Gesamtprüfung vor dem Release:** Esc während der Kopfbewegung beim Ein-/Aussteigen ließ den Mauszeiger im Pausenmenü einfrieren; ein Aussteigen, das vor dem Laden eines Spielstands oder einem Truckwechsel begann, lief danach noch zu Ende; ein abgelehntes Aussteigen (ohne Feststellbremse) verlor das Türzuschlagen; die Kopfbewegung beim Einsteigen läuft nicht mehr im Road-Trip-Auto; der Kanister füllt nur nach einem neuen Druck ein (nicht mehr mit gehaltener Taste von einem anderen Schritt herübergeschwenkt), bucht den letzten angefangenen Liter ab und ist nach einem Fehlschlag beim nächsten Truck wieder da; das Bußgeld „ohne Frachtbrief“ bleibt über einen Neustart gespeichert (kam sonst zweimal); ein älterer Spielstand von vor dem Beladen gibt Überspringen und Zeichen an den Verlader wieder frei; abbrechen in einem älteren Spielstand löscht die Papiere des neueren nicht mehr; „Vor der Abfahrt – Unterlegkeile entfernen“ auch ohne Frachtbriefe; die Listen-Taste wird beim Start nicht mehr gelöscht, wenn sie auf der Menütaste liegt (die gilt nur mit Strg); Einstellungen werden nicht mehr gleichzeitig mit dem Spiel-Thread gespeichert; das Gluckern hört auf, wenn sich BeyondCab nach einem Fehler abschaltet

---

### New

- **Checklist at the destination** (issue #11, JerryVay): like at loading – wheel chocks (only with “Wheel chocks with jobs” on), seal, hand over the consignment note, and with your own trailer on to “Signal to unload” and “Wait for unloading”
- **List key G** (on foot): tap to hide/show the checklist, hold 1 s to skip loading/unloading on foot (at the shipper the loader gets the signal right away, at the destination the consignment note is handed over right away). Changeable under Keys, on the controller D-pad down
- **Show getting in and out** (issues #11 and #14, JerryVay): getting out, you rise from the seat and turn to the door, and the screen fades on the way down to the step; outside you climb down over the lower step to the ground, looking at the steps (footstep on metal, knees give a little as you land). Getting in, you first visibly step onto the first step and look up at the door, then the screen fades; in the cab you pull yourself up looking into the cab, sit down, sink into the air seat and bounce back once (you can already look around). The head follows a smooth curve, and the game’s head lean towards the window blends in and out (no jump when you look out of the window as you get out). Works at the driver and passenger door, in left- and right-hand-drive trucks – also getting in at the passenger door (before, you were put straight onto the seat without moving); the door is heard closing on its side. Can be switched off under Truck
- **Loading screen after loading** (issue #11, JerryVay, optional under Display): after game start and loading a save, black with “Loading the world …” until the game has loaded the surroundings (frames come smoothly for 2 s), at most 12 s
- **Spare fuel can** (issue #11, JerryVay): olive-green 50 l steel jerrycan as its own 3D model in the storage box – take it out, carry it to the fuel cap (or put it down there), tap to open the cap like at a pump and pour it in (hold, 5 l per second, with a glugging sound), tap again to close the cap, back into the box. It gets refilled at the pump price at fuel stations. Key 0 in the storage box
- **Clearer menu:** own page “Fuel and breakdowns” (before, all under Truck); “Job” (consignment note, chocks, licence checks, fine notices, your details) and “Paper folder” (consignment notes, receipts, notices, licence) are separate pages; name and town are entered only once under “Your details” (also used for the licence); Flashlight sits with Walking and World, “Walk the bus in interior view” under World; fade to black and “Show getting in and out” with getting in and out under Truck, Trailer only has coupling and checks; long explanations moved from below the switches to “How it works”; the button at the top is now “Reset page”; own volume “Fuel can (glugging)” under Sounds

### Fixed

- **Translations (Russian, Chinese):** about 130 texts still showed English (hints with key names, countries, weekdays, ADR instructions, licence classes, loader checklist, repair kit steps) – now translated; plus about 60 corrections (e.g. “Back” shown as “reverse side”, trailer key translated as a physical key, controller button “Start” translated, wrong characters in Traditional Chinese); the Road Trip message “delivered without handing over the parcel” was English in German too
- **Long translations in the menu:** subtitles wrap instead of being cut with “…”, labels next to buttons and keys shrink instead of running into them, tour tiles grow with their text; “≤” in licence class C1 showed as “?”. In game, the checklist and tachograph display widen to fit their text, long bottom hints and action prompts shrink instead of running off screen; on the papers the dangerous-goods line, invoice fields and the Bill of Lading header fit
- **Warehouse worker in tight places** (issue #14, JerryVay): when the job came while you sat in the truck, his spot was searched with outdated data – he then stood unchecked inside a wall or the neighbouring trailer. Now it is measured properly and searched again every 2 s while needed. Spots further away only if you can walk there (not behind a fence or wall), a canopy over the ramp no longer counts as an obstacle. If there is no room at the trailer, he steps next to you (when you are there on foot), otherwise to the driver or passenger door
- **Worker out of reach:** walking against a fence or wall towards him for 5 s now makes him come to you (before, only when he stood too high)
- **Translation:** about 15 hints still appeared in German in English, Russian and Chinese (ATS ELD, hydraulic landing gear, coupling, cancelled getting in/out); the what's-new hint was English in Russian/Chinese
- **ATS:** the distance at the arrows to truck, trailer and worker is shown in ft/mi instead of m/km
- **Notice of fine:** if the money ran out for the fee after the fine, the notice showed as "unpaid" although the fine had been charged
- **Menu:** "Reset page" on the "Job" page now also resets licence checks and fine notices
- **Esc while getting in or out:** the movement pauses in the pause menu and continues afterwards – before, time kept running and the movement was over or jumped when you came back
- **Settings:** what BeyondCab saves on the side (e.g. flashlight mode, tachograph) no longer writes at the same time as a text field in the open menu
- **Coupling:** with the light check as the last step, “coupled” came twice and overwrote the check result; without game access to the landing gear the light check stays open after coupling instead of being skipped; the drive-lock hint comes after getting in when it was suppressed on foot
- **Tachograph:** turned off and on again, the gap is no longer counted as rest
- **Repair kit:** restocking at the till is booked in the game thread and not in the pause menu; the breakdown service no longer bills after loading a save before everything is reset; after an older save, parts no longer count as “already patched”
- **Keys after getting in:** a key still held while getting in (e.g. W) could stay blocked afterwards
- **Wheel chocks at a parked trailer:** went back into the storage box after a job nearby, leaving the trailer without chocks
- **Police check:** warning triangles/signs set up near the truck after a breakdown count as carried
- **Fuel can:** the glugging stops in the Esc menu; after stowing the can, the open cap no longer offers pouring; 50 l no longer gave 51 l
- **Passenger door:** if the interior camera only came after the fade-in, you saw the movement start at the door panel – now you just sit down; the door only closes once you are above the seat
- **Seatbelt:** after loading a save, the chime started right when driving off
- **Fuel can glugging:** now plays exactly while fuel is flowing – before, it kept going for 3 s, even after letting go or with a full tank
- **Getting in:** sinking into the seat starts on the last few centimetres of the movement instead of after it
- **Getting out:** the head no longer visibly moves far to the side and down – shorter path, and the screen goes black earlier
- **Passenger seat with sideways seat adjustment:** if you had moved the driver seat sideways in the game, you sat twice that far off on the passenger seat (15 cm towards the window gave 30 cm towards the middle), and the bunk moved along. The passenger seat is now the mirror image of the driver seat, and the bunk stays where it is
- **Switched truck or loaded a save on the passenger seat/bunk:** the previous truck’s seat adjustment was written into the new one – now you are back at the wheel without changing the new truck’s setting
- **Getting out:** the screen stays black until the ground outside is measured – before, the camera was sometimes below the ground for a moment
- **Getting in:** after getting in, the view could stay locked (rounding at the end of the movement) – found by the new test bench
- **Fuel can and storage box:** “Pour in fuel can” at the fuel cap only with the can there, something in it and the tank not full – otherwise the storage box next to it couldn’t be opened
- **List key:** does nothing without a checklist on screen (before, it invisibly hid all later ones); a hidden list comes back when you get in
- **Skipping:** if the signal doesn’t work you get a hint (press Enter in the truck); at the destination a hint if no unloading signal came 10 s after the handover. Skipped loading ticks off the chocks; own trailer: after unloading “Before driving off – Remove wheel chocks” again
- **Fuel can:** “not available” in the storage box with a bus or pickup and without the repair kit (pouring never worked there); put down at the truck it goes back into the box when you get in; left somewhere else, fuel stations don’t fill or charge for it
- **Skipping at the destination** (own trailer): only in the unloading area – before, the consignment note was gone at the gate and the unloading signal never came. If the signal fails, the step stays open, with a hint (naming the key) and a new try with the list key – by hand only where the game offers unloading, otherwise the hint says what to do
- **Skipping at the shipper** when loading didn’t start (truck not in the loading area): chocks and skipping work again afterwards; if the automatic signal fails you get a hint instead of nothing
- **Getting out without “Detailed ground”:** no more 1.5 s black screen
- **Checklists:** if the destination is close to the shipper’s city, it shows “At the destination” instead of the shipper list; after a restart “Loading slip” is ticked when the consignment note was already signed; without “Wheel chocks with jobs” the ramp shows “Signal the loader (hold the list key)” instead of chocks; uncoupling never shows two current steps
- **Recognising the ramp:** once the game has shown a loading prompt in the session, only that counts – chocks at a fuel station in the shipper’s city no longer press “Activate”
- **Getting out without fade to black:** no head movement anymore (the head visibly jumped back to the seat)
- **Loading screen:** messages at game start no longer run out under the black screen; no loading screen in the middle of the game when the profile is only detected later
- **Fuel can at the fuel cap:** looking at the storage box next to it, stowing comes first (before, the cap offered “pour in”); driving off packs a fuel can next to the truck away (even without getting in through the door); switching trucks puts it back into the box; the “Equipment” overview only counts it where it can be used
- **Controller:** a button can no longer be bound twice – the other function is cleared; the checklist key says nothing when the checklist is off in the settings
- **Texts:** terms made consistent (checklist, loader, Chinese and Russian wording)
- **Small things:** pressing Esc right after getting out no longer shows the game menu under black; if a truck’s tank doesn’t work with the fuel can, the message comes only once
- **Consignment note:** loading an older save with a different job brings back its papers (before, only one slot – they were gone and inspections fined you); pickup place and fine are saved too; no reminder and no fine if the worker with the papers was never reachable in this job
- **Getting in:** keys still held (W, Shift, Space) reach the game only after you let go – before, the truck could start rolling after getting in
- **Coupling:** after three failed attempts the trailer key is free in the cab for 2 minutes (before, the lock sent you out again); no undo with half-cranked landing gear; after loading a save the drive lock no longer releases the parking brake
- **Walking:** you stay on top of steep slopes; “Free me” in the coach is no longer carried out later unasked; the camera switch at the coach door no longer gets stuck; with the pickup, getting out no longer starts above the roof; never black over the Esc menu
- **Driving times:** ATS – 7 to 10 h off in the middle of a shift is no longer a rest violation, driving after the 14 h window is; 10 h days at the week boundary count the same in display and inspection; “Rest overdue” hint when driving off
- **Breakdown service:** the invoice comes together with the repair (before, it could be skipped by a profile switch or save); if nothing could be repaired the mechanic says so; a newer save with a later clock counts as loaded (no false towing or refuelling detection)
- **Settings:** a beyondcab.ini locked at start (OneDrive, virus scanner) is no longer overwritten with defaults; AltGr no longer triggers Ctrl+Alt shortcuts (e.g. “@”), no shortcuts while typing in the menu; restoring a backup doesn’t show news and intro again
- **Your own wheel chocks at the delivery spot:** if the job gave no chocks and you placed your own, they stay visible after the delivery (you can pick them up) – once you drive off they are back in the storage box. Before, they stayed there and were missing from the box
- **Disk space:** the BeyondCab folder now keeps only the two newest game images per game (walk_exe_*.bin, ~60 MB each) – older ones were never deleted
- **Driving times after an older save:** driving time since the last break is recalculated from the tachograph – before, it was 0 and you could drive another 4:30 h without a warning
- **Profile not detected at start:** BeyondCab reads it again every 5 seconds (before, only at the next truck change or workshop visit – until then tachograph, repair kit and papers weren’t saved)
- **Uncoupling:** “Trailer uncoupled” only once the game confirms it – before, the message came and, if it failed, right after it “The kingpin didn’t open”
- **Equipment left behind** (issue #14, JerryVay): a wheel chock run over at the ramp or a forgotten warning triangle stayed there forever and was missing from the storage box – with “Wheel chocks with jobs” you then couldn’t go on at the ramp. Once you are more than 300 m away it’s back in the storage box (with a notice); chocks at a parked trailer stay there
- **Walk-around check in tight spots** (issue #14): backed up to a ramp, nose against a wall or close next to another vehicle, you couldn’t reach the check points (they were 0.9 m beside the tyre or 2.6 m behind the rear). Now what counts is what you check: close enough to the tyre or the lights and looking at it – the markers are there
- **Card terminal** (issue #14): if the pump is on the other side of the truck from the fuel cap, the terminal is now at the pump (also when there is a roof support next to the cap) – before, it floated next to the cap in the empty space or sat at the support
- **Date on papers** (issue #14): fines, invoices, receipts, consignment notes, tachograph printouts, driving licence and US medical card carry the date from the game time (game day 1 = Monday, 5 Jan 2026) – before, the PC’s date with the game’s clock
- **Worker invisible at the destination** (issues #11 and #14, JerryVay): the handover was offered, but you only saw the worker after pressing F. At pickup he loads together with his clipboard; at the destination the clipboard only came with the handover – and only then did the game show him. Now the clipboard loads at the destination too (visible only after the handover); the log says whether the game finished loading the figure
- **Unloading with your own trailer** (issue #11, JerryVay): after handing over the consignment note no unloading signal came, you had to go back into the truck and press Enter. BeyondCab waited for the game’s “Enter to unload” from the last 5 seconds – but that comes while you sit in the truck, and by the time you got out and walked to the rear it was older. Now it’s enough that the game reported it at this spot and the truck is still standing there
- **Full review before the release:** Esc during the head movement when getting in or out froze the mouse pointer in the pause menu; getting out that started before loading a save or changing trucks still finished afterwards; a refused getting out (no parking brake) lost the door slam; the head movement when getting in no longer runs in the Road Trip car; the fuel can only pours after a new press (no longer when turning over from another step with the key held), debits the last started litre and is back on the next truck after a failure; the “no consignment note” fine stays saved across a restart (it came twice otherwise); an older save from before loading frees skipping and the loader signal again; cancelling in an older save no longer deletes the papers of the newer one; “Before driving off – Remove wheel chocks” also without consignment notes; the list key is no longer cleared at start when it is on the menu key (that one only counts with Ctrl); settings are no longer saved at the same time as the game thread writes them; the glugging stops when BeyondCab switches itself off after an error

## 1.4.12

### Behoben

- **E startet und stoppt den Motor wieder auf einer Taste** (Issue #11, liu-yue-droid): BeyondCab meldete beim Spiel auch „Motor/Elektrik“ an. Das Spiel hielt die Elektrik dadurch für belegt und machte „Motor“ (E) zum reinen Anlasser – ohne eigene Elektrik-Taste tat E gar nichts mehr. Wer „Motor/Elektrik“ selbst belegt hat, bei dem stellt der Funkschlüssel den Motor beim Abschließen jetzt über die Zündung ab (der Anlasser allein stoppt ihn nicht)
- Tagsüber (ohne Follow-me-home) schaltete das Abschließen die Zündung trotzdem aus – jetzt nur mit „Auch die Zündung aus“
- Entladen am Ziel mit eigenem Auflieger (1.4.11): das Zeichen galt gleich wieder als „weit weg“ und der Mitarbeiter kam nicht
- Der Wecker klingelt jetzt wirklich gleich nach dem Schlaf-Dialog (das Spiel pausiert währenddessen – das sah BeyondCab nicht)
- Schlafen, nachdem die Lenkzeit schon überzogen war, zählte oft nicht (kein Wecker, keine Abfahrtskontrolle)
- Unterlegkeile gehen nur noch zurück in den Staukasten, wenn derselbe angekuppelte Auflieger umgesetzt wird – nicht beim Wechsel auf einen anderen
- Truck › Zurücksetzen setzt auch „Abfahrtskontrolle nach der Pause“ zurück
- Frachtbrief nach dem Laden eines Spielstands oder Profilwechsel: wurde teils mit der Uhrzeit des vorigen Stands geprüft und fehlte dann („älter als die Abholung“); auch ein neuerer Stand nach einem älteren bringt die Papiere jetzt zurück
- Verlader-Zeichen auf Karten-Mods (Stadt unbekannt) nur noch, wenn das Spiel die Lade-Aufforderung zeigt – vorher drückte BeyondCab an Tankstellen und Rastplätzen „Aktivieren“
- „Frachtbrief übergeben“ nur noch beim sichtbaren Mitarbeiter
- Stabilität beim Beenden des Spiels: BeyondCab wartet auf laufende Zeichen- und Klang-Aufrufe, bevor es sich entlädt
- Fahrtenschreiber: eine nicht rechtzeitig beendete geteilte Ruhe wurde bei jeder Kontrolle erneut bestraft – jetzt einmal
- Fahrtenschreiber: 10-h-Tage in Restzeit und Wochenblatt gleich gezählt
- Tankbeleg: der am Terminal getippte Kilometerstand galt auch noch beim nächsten Tankhalt
- Abschlepp-Rechnung: eine kurz vorher von BeyondCab gebuchte Rechnung (z. B. Pannendienst) verhinderte sie oder stand mit drauf
- PDF-Export überschreibt keine älteren PDFs mehr (gleicher Name → „ (2)“)
- Abkoppeln angefangen und losgefahren: Stützen und Leitungen kommen wieder hoch bzw. dran; ein halber Kuppel-Ablauf endet jetzt auch beim Laden eines neueren Spielstands
- „Alles zurücksetzen“ behält Werte, die nur je Rechner gelten (Menü-Lage, Zielpunkt, Present-Umweg); Menü- und Aktionstaste können nicht mehr auf „keine“ fallen
- Beifahrersitz/Liege und dann eine Außenkamera: der Truck ließ sich nicht mehr fahren – die Fahrsperre gilt jetzt nur in der Kabinenansicht
- Controller im Schlaf-Dialog und im Esc-Menü (Liege, Beifahrersitz, Bank) wieder bedienbar
- Menü beim Fahren öffnen: Lenkrad und Pedale blieben eingefroren
- „Bergauf langsamer“ wirkte nie – die Steigung wird jetzt über einige Schritte gemessen
- Spielstand laden während der Rast an der Bank bzw. im Bus: Tasten blieben bis zu 3 min gesperrt bzw. man lief am alten Ort weiter
- Schnellwahl-Rad: nach einem Fensterwechsel wurde eine Auswahl ausgeführt – jetzt geht es ohne Auswahl zu
- Bustüren werden nach dem Laden eines Spielstands neu eingeschätzt (vorher schalteten sie teils falsch herum)
- Unterlegkeile des Auftrags: nach dem Laden von „autosave_job“ lagen teils vier am Auflieger
- Motor warmfahren: zusammen mit dem bleibenden Schaden nie über 100 %

---

### Fixed

- **E starts and stops the engine on one key again** (issue #11, liu-yue-droid): BeyondCab also registered “Engine electrics” with the game. The game then treated electrics as bound and turned “Engine” (E) into a starter only – without a key of your own for electrics, E did nothing. If you have bound “Engine electrics” yourself, the remote key now stops the engine via the ignition when locking (the starter alone can’t stop it)
- By day (without follow-me-home), locking still switched the ignition off – now only with “Ignition off too”
- Unloading at the destination with your own trailer (1.4.11): the signal was dropped as “far away” right away and no worker came
- The alarm clock now really rings right after the sleep dialog (the game pauses meanwhile – BeyondCab didn’t see it)
- Sleeping after the driving time had already run out often didn’t count (no alarm, no departure check)
- Wheel chocks only go back into the box when the same coupled trailer is moved – not when switching to another trailer
- Truck › Reset also resets “Departure check after the break”
- Consignment note after loading a save or switching profile: it was sometimes checked against the previous clock and went missing (“older than the pickup”); loading a newer save after an older one now brings the papers back too
- Loader signal on map mods (unknown city) only while the game shows the loading prompt – before, BeyondCab pressed “Activate” at fuel stations and rest areas
- “Hand over consignment note” only at a visible worker
- Stability when quitting the game: BeyondCab waits for running drawing and sound calls before it unloads
- Tachograph: a split rest not finished in time was fined again at every check – now once
- Tachograph: 10-hour days counted the same in remaining time and the weekly sheet
- Fuel receipt: the odometer typed at the terminal was still used at the next fuel stop
- Towing invoice: a bill BeyondCab charged shortly before (e.g. breakdown service) prevented it or was included in it
- PDF export no longer overwrites older PDFs (same name → “ (2)”)
- Started uncoupling and drove off: landing gear goes back up and lines back on; a half-finished coupling sequence now also ends when loading a newer save
- “Reset all” keeps per-PC values (menu position, aim point, Present workaround); menu and action key can no longer end up as “none”
- Passenger seat/bunk and then an outside camera: the truck couldn’t be driven any more – the drive lock now only applies in the cab view
- Controller works again in the sleep dialog and the Esc menu (bunk, passenger seat, bench)
- Opening the menu while driving: steering wheel and pedals stayed frozen
- “Uphill slower” never worked – the slope is now measured over a few steps
- Loading a save while resting at a bench or in the coach: keys stayed blocked for up to 3 min or you kept walking at the old place
- Quick-select wheel: after switching windows a choice was made – now it closes without one
- Coach doors are estimated again after loading a save (before, they sometimes toggled the wrong way)
- Job wheel chocks: after loading “autosave_job” there were sometimes four at the trailer
- Engine warm-up: never above 100 % together with the permanent damage

## 1.4.11

### Neu

- **Zündung beim Abschließen optional** (Issue #11): Ab Werk stellt der Funkschlüssel beim Abschließen nur noch den Motor ab, die Zündung bleibt an. Wer im Spiel eine eigene Taste für die Zündung hat, kann sie unter Funkschlüssel › „Auch die Zündung aus“ wieder mit abschalten lassen
- **Lade-/Entlade-Aufforderung ausblendbar** (Issue #11, JerryVay): mit „Spiel-Hinweise ausblenden“ verschwindet bei Frachtbrief und Kuppeln zu Fuß auch „Enter zum Beladen/Entladen“ des Spiels. Das Zeichen gibt dann BeyondCab
- „Abfahrtskontrolle nach der Pause“ steht jetzt auch unter Truck › Lenk- und Ruhezeit (Issue #11, JerryVay: nicht gefunden)
- Die Lautstärke des Weckers steht unter Geräusche › Lautstärke am Truck jetzt immer, auch wenn der Wecker aus ist

### Behoben

- **Taschenlampe in der Hand leuchtete nicht** (Issue #13, LLBBC, Nica69514, Okyo-Anon): seit Mitte November reichte ihr Licht nur wenige Zentimeter weit – vom Kopf („In der Hand“ aus) ging es. Jetzt leuchtet sie wieder voll, ohne dass die Lampe selbst grell angestrahlt wird
- **E startete den Motor nicht mehr** (Issue #11, liu-yue-droid, JerryVay): Beim Abschließen schaltete BeyondCab auch die Zündung aus, und E (Anlasser) startete danach nicht, bis man die Zündung selbst wieder einschaltete
- Am Ziel kam kein Mitarbeiter für den Frachtbrief, wenn das Spiel nur „Enter zum Entladen“ meldete (eigener Auflieger, oft auf Karten-Mods ohne Navi-Ziel)
- Unterlegkeile blieben unsichtbar am alten Platz, wenn der Auflieger umgesetzt wurde (Einparken überspringen) – jetzt liegen sie wieder im Staukasten
- Der Wecker klingelte erst ein paar Sekunden nach dem Aufwachen – nach dem Schlaf-Dialog des Spiels klingelt er jetzt sofort

---

### New

- **Ignition on locking is optional** (issue #11): by default the remote key now only stops the engine when locking, the ignition stays on. If you have a key of its own for the ignition in the game, switch it off too under Remote key › “Ignition off too”
- **Loading/unloading prompt can be hidden** (issue #11, JerryVay): with “Hide game hints”, the game’s “Enter to load/unload” disappears too when using the CMR and coupling on foot. BeyondCab gives the signal instead
- “Departure check after the break” is now also under Truck › Driving and rest time (issue #11, JerryVay: couldn’t find it)
- The alarm clock volume is now always under Sounds › Volume at the truck, even with the alarm clock off

### Fixed

- **Flashlight in your hand gave no light** (issue #13, LLBBC, Nica69514, Okyo-Anon): since mid-November its light only reached a few centimetres – from the head (“In hand” off) it worked. Now it lights up fully again, without the lamp itself being lit up glaringly
- **E no longer started the engine** (issue #11, liu-yue-droid, JerryVay): locking switched the ignition off too, and E (starter) wouldn’t start the engine afterwards until you switched the ignition back on yourself
- No worker came for the CMR at the destination when the game only reported “Enter to unload” (own trailer, often on map mods without a navigation target)
- Wheel chocks stayed invisible at the old spot when the trailer was moved (skipping parking) – now they’re back in the box
- The alarm clock rang a few seconds after waking up – after the game’s sleep dialog it now rings right away

## 1.4.10

### Neu

- **Motor warmfahren** (Issue #11, JerryVay, optional unter Truck): kalt (Öl unter 50 °C) mit hoher Drehzahl oder Vollgas zu fahren, kostet langsam Motor – sichtbar unter den Schäden des Spiels; beim Kaltstart (Öl unter 40 °C) und beim Quälen kommt ein Hinweis. Das Spiel rechnet die Öl- und Wassertemperatur selbst (im Stand ist der Motor nach 2–3 Minuten warm), kühlt den Motor beim Schlafen aber nicht ab – BeyondCab holt das mit derselben Formel nach, die Temperaturanzeige im Cockpit zeigt es
- **Wecker** (Issue #11, JerryVay): nach dem Schlafen – egal ob mit der Taste des Spiels im Truck, auf der Liege oder an der Bank – klingelt ein Wecker – zwei Töne zur Auswahl (Digital – eine echte Aufnahme – und Sanft), Lautstärke unter Geräusche. Optional, einschalten unter Truck › „Wecker“
- **Abfahrtskontrolle nach Pause und Spielstart** (Issue #11, JerryVay): nicht nur nach dem Ankuppeln, sondern auch nach dem Schlafen und beim Laden eines Spielstands einmal um den Truck (Reifen, Licht …). Optional – einschalten unter Anhänger › Kontrollen › „Auch nach Pause und Spielstart“. Wer gleich losfährt, lässt sie wie bisher verfallen; an der Zapfsäule hat die Tank-Liste Vorrang
- **Tankbeleg in der Hand** (Issue #11, JerryVay): mit P aus der Mappe liegt der Beleg jetzt mitten im Bild wie die anderen Papiere, mit Lupe (rechte Maustaste) – nicht mehr am Rand neben der Scheibe
- **Einstellungen aufgeräumt:** Truck nach Situation (Ein- und Aussteigen, In der Kabine, Lenk- und Ruhezeit mit dem Wecker), Motor warmfahren bei „Motor und Pannen“, Anzeige getrennt in Bild und Hinweise, bei Welt die Hilfe-Knöpfe eigen; Kuppel-Unteroptionen nur, wenn zu Fuß gekuppelt wird
- Log: 3 s nach dem Einschalten der Taschenlampe steht drin, ob das Spiel das Licht bekommt (Issue #13, LLBBC)

### Behoben

- Tankbelege in der Mappe zeigten Beträge über 1.000 falsch („1,120,00 €“)
- Ein erreichter Tankbetrag konnte nach dem Ausschalten der Tankkarte oder dem Laden eines Spielstands das Tanken sperren
- Säulenpreis bei Währungen mit kleinem Kurs (z. B. SEK, PLN, CAD) und ATS-Belege in CAD/MXN/EUR (standen immer in USD)

---

### New

- **Warm up the engine** (issue #11, JerryVay, optional under Truck): driving it cold (oil below 50 °C) at high revs or full throttle slowly wears the engine – visible in the game’s damage; a hint comes on a cold start (oil below 40 °C) and when you push it. The game simulates oil and coolant temperature itself (idling, the engine is warm after 2–3 minutes) but doesn’t cool the engine while you sleep – BeyondCab catches up with the same formula, the temperature gauge in the cab shows it
- **Alarm clock** (issue #11, JerryVay): after sleeping – with the game’s key in the truck, on the bunk or at a bench – an alarm clock rings – two tones to choose from (digital – a real recording – and gentle), volume under Sounds. Optional, switch it on under Truck › “Alarm clock”
- **Departure check after a break and on game start** (issue #11, JerryVay): not only after coupling, but also after sleeping and when loading a save – once around the truck (tyres, lights …). Optional – switch it on under Trailer › Checks › “Also after a break and on game start”. Driving off right away skips it as before; at the pump the refuelling list comes first
- **Fuel receipt in your hand** (issue #11, JerryVay): taken from the folder with P, the receipt now sits in the middle of the screen like the other papers, with the magnifier (right mouse button) – no longer at the edge next to the windscreen
- **Settings tidied up:** Truck by situation (getting in and out, in the cab, driving and rest time with the alarm clock), engine warm-up under “Engine and breakdowns”, Display split into picture and hints, World with its own help buttons; coupling sub-options only when coupling on foot
- Log: 3 s after switching on the flashlight it shows whether the game receives the light (issue #13, LLBBC)

### Fixed

- Fuel receipts in the folder showed amounts above 1,000 wrongly (“1,120,00 €”)
- A reached refuelling amount could block refuelling after switching off the fuel card or loading a save
- Pump price with low-rate currencies (e.g. SEK, PLN, CAD) and ATS receipts in CAD/MXN/EUR (always showed USD)

## 1.4.9

### Neu

- **Zielpunkt verschieben** (Wunsch eines Spielers mit zwei Monitoren – einer vorn, einer links daneben): Läuft das Spiel über zwei Monitore, liegt die Bildmitte auf dem Rand dazwischen. Unter Anzeige › „Zielpunkt waagrecht“ lassen sich Fadenkreuz, Aktions-Hinweis und Richtungspfeile verschieben – +25 % ist die Mitte der rechten Bildhälfte, –25 % die der linken. Die Blickrichtung für alle Aktionen (Aussteigen, Kuppel-Punkte, Tankdeckel, Plombe, Ausrüstung …) und der Lichtkegel der Taschenlampe folgen dem verschobenen Fadenkreuz
- **Währung des Spiels** (Issue #11, JerryVay): Belege, Rechnungen, Bußgelder, Zapfsäule, Maut und Meldungen zeigen Beträge jetzt in der Währung, die im Spiel eingestellt ist – auch aus Wirtschafts-Mods (z. B. Kenia-Schilling „KSh“). BeyondCab liest Kurs und Zeichen direkt aus dem Spiel (def/economy_data.sii samt Mods); bei Euro bzw. Dollar bleibt alles wie bisher
- **Tanken für einen Betrag** (Issue #11, JerryVay): am Kartenterminal nach PIN und Kilometerstand einen Betrag eintippen – das Tanken hört dort auf. Enter ohne Betrag tankt wie bisher voll. Abschaltbar unter Tanken › „Betrag vorwählen“

### Behoben

- **Spiel fror im Road-Trip-DLC ein** (Issue #12, Nica69514): wenige Sekunden nach dem Annehmen eines Auftrags blieb ATS hängen. Ursache: BeyondCab blendete die Sendung auf dem Beifahrersitz bis zum Abholen aus, indem es das „geladen“-Merkmal des Modells löschte – das Spiel lud das Modell daraufhin in jedem Bild neu. Das Ausblenden ist entfernt (die Sendung liegt wie ohne Plugin gleich auf dem Sitz), die Speichersuche dafür ebenfalls
- **Tanken an Tankstellen aus Karten-Mods** (Issue #11, JerryVay): an Tankstellen, die BeyondCab nicht kennt (z. B. AllWorld- oder Afrika-Karten), blieb die Checkliste bei „Tanken“ stehen und es kam kein Beleg. Jetzt zählt auch, dass das Spiel „an der Zapfsäule“ meldet – der Beleg nimmt dann den Preis der Säule und lässt den Ort weg

---

### New

- **Move the aim point** (requested by a player with two monitors – one in front, one to the left): if the game spans two monitors, the centre of the picture is on the bezel between them. Under Display › "Aim point, horizontal" you can move the crosshair, the action hint and the direction arrows – +25 % is the middle of the right half, –25 % the middle of the left half. The view direction for all actions (getting out, coupling points, fuel cap, seal, equipment …) and the flashlight beam follow the moved crosshair
- **The game’s currency** (issue #11, JerryVay): receipts, invoices, fines, the pump display, tolls and messages now show amounts in the currency set in the game – including economy mods (e.g. Kenyan shilling “KSh”). BeyondCab reads rate and signs straight from the game (def/economy_data.sii including mods); with euro or dollar nothing changes
- **Refuel for an amount** (issue #11, JerryVay): at the card terminal, after PIN and odometer, type an amount – refuelling stops there. Enter without an amount fills up as before. Can be switched off under Refuelling › “Preset an amount”

### Fixed

- **Game froze with the Road Trip DLC** (issue #12, Nica69514): ATS hung a few seconds after accepting a job. Cause: BeyondCab hid the parcel on the passenger seat until pick-up by clearing the model’s “loaded” flag – the game then reloaded the model every frame. The hiding is gone (the parcel is on the seat right away, as without the plugin), and so is the memory search for it
- **Refuelling at fuel stations from map mods** (issue #11, JerryVay): at fuel stations BeyondCab doesn’t know (e.g. AllWorld or Africa maps), the checklist stayed at “Refuel” and no receipt came. Now it also counts when the game reports “at the pump” – the receipt then uses the pump’s price and leaves out the town

## 1.4.8

### Neu

- **Chinesisch komplett** (Issue #4, LLBBC): auch die 78 neueren Texte aus 1.4.7 (Ländernamen, Wochentage, ADR-Weisungen, „Controller“ …) sind jetzt übersetzt
- **Zeichen an den Verlader** (Issue #11, JerryVay): mit eigenem Auflieger beim Absender startet die Beladung jetzt zu Fuß – liegen beide Unterlegkeile, drückt BeyondCab einmal „Aktivieren“ des Spiels (vorher musste man dafür zurück in den Truck und Enter drücken). Steht der Truck nicht im Ladefeld, kommt ein Hinweis
- **Zeichen zum Entladen:** am Ziel mit eigenem Auflieger entlädt das Spiel jetzt direkt nach der Frachtbrief-Übergabe zu Fuß – BeyondCab drückt dann einmal „Aktivieren“, sofern das Spiel gerade „Zum Entladen Enter“ anzeigt. Vorher hieß es: zurück in den Truck, Enter
- Log: jeder Wechsel von Motor und Zündung steht drin (Fehlersuche „Motor startet nicht“); einzelne langsame Bilder (über 100 ms) mit dem, was gerade passierte; letzte deutsche Reste übersetzt (Gurt, Schnellwahl, Schlaf-Dialog …); „kommt nicht an den Punkt heran“ nur noch, wenn man wirklich darauf zugeht (vorher schon beim Stehen an der Fahrertür)

### Behoben

- **„Aufs Bett legen“ beim Blick aus dem Fenster** (Issue #11): wer vom Fahrersitz über die eigene Schulter aus dem Fenster zum Auflieger schaute, bekam die Liege angeboten. Jetzt nur beim Blick nach hinten zur Kabinenmitte bzw. über die Beifahrerseite

- **Beifahrersitz während der Fahrt:** Mit dieser Einstellung blieb in 1.4.7 die neue Fahrsperre auch bei rollendem Truck aktiv – Gas und Lenkrad blieben auf dem letzten Stand, die Bremse kam nicht an. Die Sperre gilt jetzt nur im Stand; sobald der Truck rollt, geht alles wieder ans Spiel
- Beifahrersitz/Liege: wer im Spiel keine Tastatur-Fahrtasten hat (nur Lenkrad), behält dort jetzt alle Tasten – vorher wurden ersatzweise W/A/S/D und die Pfeile gesperrt, auch wenn sie anders belegt waren
- Lupe im Truck: sprang beim ersten Ansetzen an den Rand; ein Sitzwechsel und die Lupe hoben sich gegenseitig das Anhalten der Maus auf
- Sicherungen: Zeitstempel in Weltzeit (nach der Zeitumstellung stand „neueste“ sonst falsch), fremde Dateien im Ordner zählen nicht mehr mit, eine von Hand bearbeitete ini lässt sich wiederherstellen

---

### New

- **Chinese complete** (issue #4, LLBBC): the 78 newer texts from 1.4.7 (country names, weekdays, ADR instructions, "Controller" …) are translated now too
- **Signal the loader** (issue #11, JerryVay): with your own trailer at the sender, loading now starts on foot – once both wheel chocks are placed, BeyondCab presses the game's "Activate" once (before, you had to get back in the truck and press Enter). If the truck isn't in the loading area, you get a hint
- **Signal for unloading:** at the destination with your own trailer, the game now unloads right after you hand over the consignment note on foot – BeyondCab presses "Activate" once, as long as the game is showing its "press Enter to unload" prompt. Before, you had to get back in the truck and press Enter
- Log: every change of engine and ignition is logged (to find "engine doesn't start" problems); single slow frames (over 100 ms) with what was happening; last German leftovers translated (seatbelt, quick menu, sleep dialog …); "can't get close to the point" only when you actually walk towards it (before, even while standing at the driver door)

### Fixed

- **"Lie down on the bed" when looking out of the window** (issue #11): looking back over your own shoulder out of the driver's window towards the trailer offered the bunk. Now only when looking back towards the middle of the cab or over the passenger side

- **Passenger seat while driving:** with this setting, the new drive lock in 1.4.7 stayed active while the truck rolled – throttle and wheel stayed at their last position and the brake didn't get through. The lock now only applies while standing; as soon as the truck rolls, everything goes to the game again
- Passenger seat/bunk: if you have no keyboard driving keys in the game (wheel only), you now keep all keys there – before, W/A/S/D and the arrows were blocked as a fallback even if they were bound to something else
- Magnifier in the truck: jumped to the edge when first used; a seat change and the magnifier cancelled each other's mouse hold
- Backups: timestamps in UTC (after the clock change "latest" was wrong otherwise), foreign files in the folder no longer count, a hand-edited ini can be restored

## 1.4.7

### Neu

- **Menü verschiebbar** (Wunsch eines Spielers mit mehreren Monitoren – das Menü lag über dem Rand zwischen den Bildschirmen): an einer freien Stelle anfassen und ziehen. Die Lage bleibt gespeichert und passt sich einer anderen Auflösung an; das Menü bleibt immer ganz im Bild. Doppelklick auf eine freie Stelle holt es zurück in die Mitte
- **Chinesisch vollständig** (Issue #4, Übersetzung von LLBBC): nicht mehr nur das Menü – auch Hinweise, Papiere, Pannenkit und Rechnungen erscheinen jetzt auf 简体中文 / 繁體中文. Rund 80 neuere Texte (z. B. Ländernamen, ADR-Anweisungen) sind noch englisch
- **Sicherungen der Einstellungen:** beim Spielstart, vor dem Importieren und vor dem Wiederherstellen legt BeyondCab eine Sicherung aller Einstellungen an (mit Name und Führerschein, nur auf diesem PC, Ordner `BeyondCab\backups`, die letzten 10). Menü → Allgemein → Sicherungen: einen Stand auswählen und wiederherstellen – der Stand davor bleibt dabei ebenfalls gesichert
- **Lupe auf allen Blättern** (Issue #11, JerryVay): Bußgeldbescheid, Rechnung, Führerschein, Wiegeschein, Ausdrucke und Belege – rechte Maustaste halten vergrößert, die Maus verschiebt die Stelle. Zu Fuß und im stehenden Truck (solange die Lupe hält, dreht die Maus nicht die Kamera)

### Behoben

- **Beifahrersitz und Liege: der Truck fuhr los** (Issue #11, JerryVay): dort sieht das Spiel jetzt Gas, Bremse, Lenken und Controller/Lenkrad nicht mehr – vorher fuhr er mit W an und man saß gleich wieder am Steuer. Die Maus bleibt frei zum Umsehen; zurück auf dem Fahrersitz geht alles wie immer
- **Kuppeln zu Fuß hing in einer Schleife** (Issue #10, LLBBC): fand BeyondCab die Anhänger-Taste des Spiels nicht, verlangte es nach „Stützen hoch“ bzw. am Königszapfen-Hebel immer wieder „nochmal kurbeln/Hebel ziehen“ (beim Ankuppeln blieben dabei die Leitungen ab). Jetzt: Kann die Tastenbelegung gar nicht gelesen werden, drückt BeyondCab die Standardtaste T; liegt „Anhänger“ nur auf Controller oder Lenkrad, endet der Ablauf mit einem Hinweis – im Truck mit der eigenen Taste fertig kuppeln oder unter Optionen › Steuerung eine Tastatur-Taste geben
- Kuppeln zu Fuß: reagiert das Spiel auch auf die gedrückte Anhänger-Taste nicht (z. B. braucht sie im Spiel Strg/Alt), endet der Ablauf nach drei Versuchen mit einem Hinweis statt endlos „nochmal kurbeln“ zu verlangen
- Tanken zu Fuß: liegt „Aktivieren“ im Spiel nicht auf der Tastatur, sagt der Hinweis das jetzt – vorher hieß es fälschlich „der Truck muss an einer Zapfsäule stehen“
- Weniger Speicher: die chinesischen Schriftzeichen werden nur noch geladen, wenn Chinesisch eingestellt ist – und dann nur die gewählte Schrift. Mit der vollen Übersetzung hätte das Overlay sonst für alle 64 MB (in 4K 128 MB) statt 16 MB belegt. Ein Sprachwechsel im Menü lädt die Schrift sofort nach
- 繁體中文: „anschnallen“ einheitlich 繫 (vorher teils 系/係)
- **NVIDIA Smooth Motion, Spielfilter, RTX HDR:** BeyondCab legte beim Start kurz eine eigene Swapchain im Spiel an. Mit NVIDIAs Present-Schicht kann das Spiel danach beim Ändern der Grafik-Einstellungen oder bei Alt+Tab abstürzen (so bei CabPlay, Issue #18). Ist die Schicht aktiv, sucht BeyondCab die Stelle jetzt in einem eigenen kleinen Prozess – im Spiel entsteht keine fremde Swapchain mehr. Ohne NVIDIA-Schicht bleibt alles wie bisher

### Log

- Anhänger-Taste: steht jetzt dabei, warum keine gedrückt wurde (Belegung nicht lesbar, nur Controller, oder unbekannter Tastenname)
- Kuppeln: jeder Fehlversuch mit Zähler („try 1 of 3“); Tanken: welche Taste gehalten wird und warum nichts fließt
- Mit Chinesisch oder Russisch bleibt das Log jetzt ganz englisch (die Frachtbrief-Zeile enthielt Plombe und Papiere in der Spielsprache)

---

### New

- **Movable menu** (requested by a player with several monitors – the menu sat across the bezel between the screens): grab it at an empty spot and drag it. Its position is saved and adapts to another resolution; the menu always stays fully on screen. Double-click an empty spot to centre it again
- **Full Chinese** (issue #4, translation by LLBBC): not just the menu any more – hints, papers, the breakdown kit and invoices now appear in 简体中文 / 繁體中文 too. About 80 newer texts (e.g. country names, ADR instructions) are still English
- **Settings backups:** at game start, before importing and before restoring, BeyondCab backs up all settings (with name and licence, only on this PC, folder `BeyondCab\backups`, the last 10). Menu → General → Backups: pick a state and restore it – the state before it is kept as a backup too
- **Magnifier on every sheet** (issue #11, JerryVay): fine notices, invoices, licence, weighing ticket, printouts and receipts – hold the right mouse button to zoom in, move the mouse to move the spot. On foot and in the stopped truck (while the magnifier is held, the mouse doesn't turn the camera)

### Fixed

- **Passenger seat and bunk: the truck drove off** (issue #11, JerryVay): there the game no longer receives throttle, brake, steering or controller/wheel input – before, W made it move and you were back behind the wheel. The mouse stays free to look around; back in the driver's seat everything works as usual
- **Coupling on foot stuck in a loop** (issue #10, LLBBC): if BeyondCab couldn't find the game's trailer key, it kept asking to crank again / pull the lever again after "landing gear up" or at the kingpin lever (when coupling, the lines stayed disconnected). Now: if the controls can't be read at all, BeyondCab presses the default key T; if "Trailer" is only on a controller or wheel, the sequence ends with a hint – finish coupling from the cab with your own key, or give it a keyboard key under Options › Controls
- Coupling on foot: if the game doesn't react even to the pressed trailer key (e.g. it needs Ctrl/Alt in the game), the sequence ends with a hint after three tries instead of asking to crank again forever
- Refuelling on foot: if "Activate" isn't on the keyboard in the game, the hint now says so – before, it wrongly said "the truck must stand at a pump"
- Less memory: Chinese characters are only loaded when Chinese is selected – and then only the chosen script. With the full translation the overlay would otherwise have used 64 MB (128 MB in 4K) instead of 16 MB for everyone. Switching the language in the menu loads the font right away
- 繁體中文: "buckle up" consistently 繫 (before partly 系/係)
- **NVIDIA Smooth Motion, game filters, RTX HDR:** at startup BeyondCab briefly created its own swap chain inside the game. With NVIDIA's present layer, the game can then crash when graphics settings change or on Alt+Tab (as seen with CabPlay, issue #18). When the layer is active, BeyondCab now finds the spot in a small separate process – no foreign swap chain in the game any more. Without the NVIDIA layer nothing changes

### Log

- Trailer key: the log now says why none was pressed (controls not readable, controller only, or unknown key name)
- Coupling: every failed try with a counter ("try 1 of 3"); refuelling: which key is held and why nothing flows
- With Chinese or Russian the log now stays fully English (the consignment-note line had the seal and papers in the game language)

## 1.4.6

### Geändert

- **Plombe nur noch an Türen** (Issue #9, STyx2909): Koffer, Kühler, Plane und Container sind verplombt wie bisher – Plombe am Heck prüfen, Nummer auf dem Frachtbrief. Tank- und Siloauflieger haben keine Plombe mehr: keine Prüfung, keine Plombennummer auf Frachtbrief und Verladeschein. Wie bisher gibt es dort keinen Verladeschein (die Ladung ist nicht zu sehen), Wiegeschein und Ladungssicherung bleiben. Tieflader, Pritschen und andere offene Aufbauten hatten nie eine Plombe

### Log

- Wird eine Plombenprüfung angeboten, steht der Aufbau des Aufliegers im Log – ein Auflieger mit unbekanntem Aufbau (DLC, Mod) lässt sich so zuordnen

---

### Changed

- **Seals only on doors** (issue #9, STyx2909): box, reefer, curtainsider and container trailers are sealed as before – check the seal at the rear, number on the consignment note. Tank and silo trailers no longer have a seal: no check, no seal number on the consignment note or loading slip. As before there's no loading slip for them (the cargo can't be seen); weighing slip and load securing stay. Low loaders, flatbeds and other open bodies never had a seal

### Log

- When a seal check is offered, the trailer body is logged – a trailer with an unknown body (DLC, mod) can be identified that way

## 1.4.5

### Neu

- **Erst Papiere, dann abkoppeln** (Issue #8, Wunsch von STyx2909): am Ziel wird zu Fuß erst abgekoppelt, wenn der Frachtbrief beim Mitarbeiter abgegeben ist – Hinweis am Auflieger. Ist der Mitarbeiter nicht erreichbar, wird er geholt; geht auch das nicht, ist Abkoppeln wie bisher möglich

### Behoben

- **Mitarbeiter unerreichbar** (Issue #8): er wurde z. B. oben auf eine Laderampe gestellt (bis 1,5 m höher als der Auflieger) – jetzt nur noch auf Boden, den man zu Fuß erreicht. Steht er trotzdem hinter Ladung oder einer Kante und man kommt nicht heran, tritt er neben einen
- Abschlepp-Erkennung: beim Spielstart galt die erste gemeldete Lage als Sprung von über 20 km (nur ein Fehlalarm im Log)
- Daten aus dem Plugin-Ordner (bis 1.4.2 bei nicht darstellbarem Dokumente-Pfad): jetzt wird nur die `beyondcab.ini` übernommen – keine doppelten Kopien mehr, gelöschte Papiere kommen nicht zurück
- Kuppeln zu Fuß: ist die Anhänger-Taste im Spiel nicht belegt, kam beim Stützen-Hochkurbeln und am Königszapfen-Hebel kein Hinweis (das Log behauptete sogar „trailer key pressed“) – jetzt Hinweis „Anhänger-Taste nicht gefunden“ und eine ehrliche Log-Zeile
- Nach einer ordentlichen Übergabe des Frachtbriefs konnte nach der Lieferung der Hinweis „Empfänger: ohne Frachtbrief … unter Vorbehalt“ kommen, solange der Auflieger noch im Lieferfeld stand
- Tankkarte: nach der Freigabe am Terminal ließ sich der Tankdeckel 2 s lang nicht öffnen („E tut nichts“) – jetzt schließt Drücken am Deckel die Anzeige gleich

### Log

- Jeder Druck der Aktionstaste steht im Log, mit der angebotenen Aktion („nothing offered“, „trailer step“ …)
- Beim Laden: eigene Tasten mit der Funktion, die das Spiel auf derselben Taste hat, Modifikator der Anhänger-Taste und die „activate“-Taste
- Log durchgehend englisch (rund 60 Zeilen waren noch deutsch: Warnleuchte, Physik, Kamera, Pause …; dazu Polizeikontrolle, Verkehr, Kuppel-Schritte, Sitzplätze, Tore, Abschließen, Raumklang, Road-Trip-Sendung, Tankbeleg und Maut mit Städtenamen in der Spielsprache, Lesefehler der Spieldateien, abgefangene Fehler); doppelte Anhänger-Zeilen beim Laden entfallen
- Ein über 24 Spielstunden späterer Spielstand steht jetzt im Log (bisher nur das Laden eines älteren)
- Kuppeln (Issue #8): kommt man nicht nah genug an einen Punkt (z. B. Auflieger an einer Mauer), stehen der nächste Abstand und ein versperrter Weg im Log; ist ein Punkt in Reichweite, aber nicht angeboten, steht der Grund dabei
- **Aufzeichnung der letzten Minuten**: beim Beenden des Spiels schreibt BeyondCab `beyondcab_trace.txt` (höchstens 8 MB) – was das Spiel gemeldet hat, damit sich ein Fehler ohne Spiel nachstellen lässt. Bei Fehlermeldungen bitte gezippt mitschicken
- **Selbstprüfungen**: BeyondCab prüft laufend Zustände, die nie vorkommen dürfen (ungültige Position, Tastatur gesperrt ohne zu laufen, Papiere aus der „Zukunft“ nach dem Laden, Pannendienst für einen anderen Truck, kein Profil, Overlay hört auf, ungewöhnlich hohe Abbuchung). Tritt einer auf, steht „Self-check failed“ im Log und die Minuten davor werden sofort in `beyondcab_trace_check.txt` gesichert; eine gesperrte Tastatur wird freigegeben

---

### New

- **Papers first, then uncouple** (issue #8, requested by STyx2909): at the receiver, uncoupling on foot waits until the consignment note is handed to the worker – a hint at the trailer says so. If the worker can't be reached he comes over; if even that fails, uncoupling works as before

### Fixed

- **Worker out of reach** (issue #8): he could be placed e.g. on top of a loading dock (up to 1.5 m above the trailer) – now only on ground you can reach on foot. If he still stands behind cargo or an edge and you can't get to him, he steps next to you
- Tow detection: at game start the first reported position counted as a jump of over 20 km (only a false alarm in the log)
- Data from the plugin folder (until 1.4.2 when the Documents path wasn't usable): now only `beyondcab.ini` is taken over – no duplicate copies, deleted papers don't come back
- Coupling on foot: if the game's attach key isn't bound, cranking the landing gear up and the kingpin lever gave no hint (the log even said "trailer key pressed") – now a "trailer key not found" hint and an honest log line
- After handing in the consignment note properly, the hint "receiver: without a consignment note … with reservation" could appear after delivery while the trailer was still in the delivery spot
- Fuel card: after the terminal approved the payment, the fuel cap couldn't be opened for 2 s ("E does nothing") – pressing at the cap now closes the display right away

### Log

- Every press of the action key is logged with the offered action ("nothing offered", "trailer step" …)
- On loading: own keys with the game function bound to the same key, the attach key's modifier and the "activate" key
- Log fully in English (about 60 lines were still German: warning light, physics, camera, break …; also the police check, traffic, coupling steps, seats, gates, locking, 3D sound, the Road Trip parcel, fuel receipt and toll with city names in the game language, game file read errors, caught errors); duplicate trailer lines on loading are gone
- Loading a save more than 24 game hours later is now logged (so far only loading an older one)
- Coupling (issue #8): if you can't get close enough to a point (e.g. trailer against a wall), the closest distance and a blocked way are logged; if a point is in reach but not offered, the reason is logged
- **Recording of the last minutes**: when the game closes, BeyondCab writes `beyondcab_trace.txt` (8 MB at most) – what the game reported, so a problem can be replayed without the game. Please attach it zipped when you report a problem
- **Self-checks**: BeyondCab keeps checking for states that must never happen (invalid position, keyboard blocked while not walking, papers from the "future" after loading, breakdown service for another truck, no profile, overlay stops, unusually large charge). If one occurs, "Self-check failed" is logged and the minutes before are saved right away to `beyondcab_trace_check.txt`; a blocked keyboard is released

## 1.4.4

### Neu

- **Русский**: Russisch in der Sprachauswahl (Automatisch bei russischem Windows) – Übersetzung von **boss-22-boss** (Issue #7), vielen Dank! Die Sprachauswahl hat jetzt eine eigene Zeile

### Behoben

- **Keine Taste ging** (Issue #6, wohl auch #5): Steht in der `config.cfg` des Spiels `uset g_console_state "1"`, hielt BeyondCab die Konsole für offen und nahm weder Strg + F7 noch E noch die Controller-Taste an. Jetzt zählt dieser gespeicherte Wert erst, wenn die Konsole einmal geschlossen wurde
- Der Hinweis „Entwicklerkamera aus“ kam auch, wenn die `config.cfg` gar nicht gelesen werden konnte; jetzt nur noch, wenn die Zeilen wirklich auf 0 stehen – und erst im laufenden Spiel, 15 Sekunden lang
- Menü in 1440p/4K: Klicks direkt nach einer Mausbewegung landeten manchmal daneben
- Russisch/Chinesisch: Status der Papiere (bezahlt, abgelaufen …) wieder farbig, abgelaufene Nachweise rot; lange Texte nicht mehr abgeschnitten; die US-Bill-of-Lading bleibt englisch; Wochentage, Ländernamen und Sätze mit Tasten jetzt übersetzbar
- Abschnitt „Papiere“ unter Anzeige stand im englischen Menü deutsch
- Log: lange Mod-Listen vollständig, ignorierte Tasten mit Grund, weniger doppelte Zeilen
- **Benutzername mit kyrillischen oder chinesischen Zeichen** (oder OneDrive-Dokumente): BeyondCab fand das Spielprofil nicht – Papiere, Pannenkit und Fahrtenschreiber wurden nie gespeichert, Einstellungen landeten im Plugin-Ordner und die eigenen Modelle (Warnleuchte, Keile …) fehlten. Die bisherigen Einstellungen und Papiere aus dem Plugin-Ordner werden beim ersten Start übernommen
- **Blitzer**: Ein noch ausstehender Bescheid wurde nach einem Profilwechsel im anderen Profil abgebucht
- **Fahrtenschreiber**: Nach dem Laden eines älteren Spielstands blieben Lenkzeit, Pause und Karte auf dem späteren Stand – eine Kontrolle konnte dann zu Unrecht Bußgeld verlangen bzw. Verstöße übersehen
- Maut- und Fährbeleg nannten nach dem Abkoppeln noch den Auflieger
- Konsole: Mit gespeichertem `g_console_state "1"` zählt jetzt auch das erste Öffnen der Konsole (Tippen löst nichts aus)
- Beenden während eines Update-Downloads stürzt nicht mehr ab; lange Fotopfade in den Einstellungen zerschießen die ini nicht mehr
- **Festgesteckt beim Laufen**: Wechselte die Kamera (z. B. Spielstand aus dem Esc-Menü geladen), blieb die Tastatur gesperrt – jetzt endet das Laufen nach 1,5 s von selbst
- **Tasten blieben im Spiel „gedrückt“**: Loslassen geht jetzt immer ans Spiel – vorher fuhr der Truck z. B. weiter, wenn man beim Gasgeben das Menü öffnete, oder Strg hing nach Strg + F7
- Nach einer Abschaltung von BeyondCab (Speicherfehler) bleiben Controller, Esc, Verkehr und Taschenlampe nicht mehr blockiert
- Aussteigen/Einsteigen gibt bei hohen Bildraten nicht mehr nach 0,3 s auf (jetzt 2 s)
- Nach dem Laden eines anderen Spielstands: Boden und Kollision beim nächsten Aussteigen sauber neu, Beifahrersitz/Liege zurück, keine unsichtbaren Wände
- Über einer echten Kante (Kai, Parkdeck) schwebt man nicht mehr endlos – das Halten auf Brückenhöhe endet nach 25 m
- Profilwechsel bzw. älterer Spielstand: Papiere, Aufgestelltes und Fahrtenschreiber des alten Profils werden nicht mehr gekürzt; derselbe Auftrag aus einem älteren Spielstand lädt den Frachtbrief richtig
- Nach dem Übermüdungs-Bußgeld des Spiels kommt bei der Kontrolle nicht noch „Ruhezeit überzogen“ dazu
- Ausrüstung: kein falsches Modell mehr an einem wiederverwendeten Platz, kein Absturzrisiko beim Wegräumen während des Zeichnens; Alt+Tab mitten im Funkschlüssel lässt Shift/Strg nicht mehr hängen
- Menü: Öffnen/Schließen mit Strg + F7 konnte selten abstürzen; Regler ziehen ruckelt nicht mehr (gespeichert wird beim Loslassen); „Alle Einstellungen zurücksetzen“ behält Name, Anschrift, PIN und Führerschein und startet die Einführung nicht neu; eine Taste wird nicht mehr versehentlich belegt, wenn man nach „Ändern“ das Menü schließt oder in der Suche tippt
- Einstellungen: zwei gleichzeitige Speichervorgänge konnten die ini beschädigen
- Installer: schlug das Schreiben bei einem der beiden Spiele fehl, blieb die Installation halb; jetzt werden beide versucht (mit Wiederholung) und das Erfolgreiche eingetragen
- Stabilität: Fahrzeugpositionen, Blitzer-Bescheid und Physik-Suche ohne gleichzeitigen Zugriff; Beenden des Spiels während einer Suche oder mitten im Zeichnen stürzt nicht mehr ab; beschädigte Spielarchive bringen das Spiel nicht mehr zum Absturz
- Nach einem Spiel-Update: die Feststellbremse wird nur noch gesetzt, wenn ihr Speicherwert nachweislich zum Spiel passt
- **Spielstand geladen**: das Pannenkit wurde nicht mehr fälschlich als „in der Werkstatt aufgefüllt“ bezahlt, der Pannendienst rechnet keine Reparatur aus dem verworfenen Spielverlauf mehr ab, es entsteht keine falsche Abschlepprechnung und Tanken vor und nach dem Laden landet nicht mehr auf einem Beleg
- Pannenkit: die Sperre „Auflieger schon geflickt“ geht beim Neustart des Spiels nicht mehr verloren
- Schlafen: blieb der Schlaf-Dialog länger als 3 Minuten offen, gingen danach beim Laufen Tasten ans Spiel
- Profilwechsel: die eigene Bus-Türtaste wird neu gelesen, der unterschriebene Frachtbrief des vorigen Profils liegt nicht mehr bereit
- Das Fensterheber-Geräusch lief endlos, wenn eigene Töne währenddessen ausgeschaltet wurden
- **Blitzer**: Nach dem Laden eines etwas älteren Spielstands kam der Bescheid für ein Foto, das es dort nie gab, trotzdem – mit Abbuchung
- **Fähre**: Der Rundgang am Hafen galt nach dem Laden eines älteren Spielstands bzw. nach einem Profilwechsel weiter; eine Überfahrt aus dem anderen Profil konnte im neuen abgerechnet werden
- Wiegestation: ein gerade gemeldetes Bußgeld des Spiels wurde von der Kontrolle überschrieben (auch die doppelte Ruhezeit-Strafe kam so zurück)
- Papiere: ein älterer Spielstand direkt nach dem Spielstart entfernte die späteren Belege nicht; die zweite Tankseite überschrieb nach dem Löschen des ersten Belegs den Beleg der vorigen Tankstelle; Russisch: Status „quittiert“ und „Polizei“ wieder farbig
- **Frachtbrief nach Abbrechen/Liefern und Neuladen**: Lud man nach dem Abbrechen (oder Liefern) einen Spielstand von davor, waren die schon genommenen Papiere weg – die nächste Kontrolle verlangte Bußgeld für den fehlenden Frachtbrief, die Lieferung lief „unter Vorbehalt“
- Nach dem Laden eines älteren Spielstands: kein halber Kuppel-Ablauf mehr am frisch geladenen Auflieger (sonst kam gleich der Hebel), Tacho-Ausdruck, Tankbeleg sowie Maut- und Fährbeleg aus dem verworfenen Verlauf weg; der Funkschlüssel-Zustand „abgeschlossen“ verhindert das Einsteigen nach dem Laden nicht mehr
- Einsteigen: ein verzögertes Einsteigen (Tür zuerst, Bustüren) zieht einen nicht mehr in die Kabine, wenn man inzwischen weggegangen ist oder das Laufen schon beendet war
- Sitzwechsel: wechselte man währenddessen auf eine Außenkamera, blieb die Maus eingefroren; Esc beim Tanken lässt die Enter-Taste nicht mehr gedrückt
- Pannenkit: nach dem Laden eines älteren Spielstands gilt wieder der Inhalt von damals (vorher blieb ein bezahltes Auffüllen bzw. ein Verbrauch bestehen); Busfahrplan: keine Ankunftszeiten mehr aus dem verworfenen Verlauf
- **Unterlegkeile beim Profilwechsel**: der Auftrag des neuen Profils wurde noch dem alten zugerechnet – dort verschwanden Keile bzw. kamen beim Zurückwechseln doppelt an den Auflieger; beim Spielstart mit laufendem Auftrag wurden fehlende Keile nicht mehr gestellt
- **Funkschlüssel**: nach einer Abschaltung von BeyondCab (Speicherfehler) bzw. beim Beenden blieben vom Schlüssel gedrückte Tasten (Shift, Hupe, Fenster) unten; Alt+Tab beim Halten ließ die Fenster weiterfahren
- Eine Aktionstaste (z. B. E zum Aussteigen), die man nach dem Auslösen noch hält, kommt nicht mehr doch beim Spiel an
- Ausrüstung: konnte ein Modell nicht platziert werden, blieb es belegt (konnte das Beenden aufhalten)
- Menü: Mausbewegung bei offenem Menü und das Zeichnen griffen ohne Absprache auf dieselbe Eingabe-Liste zu (mögliche Abstürze); PIN der Tankkarte nimmt nur noch Ziffern (mit „.“ oder „-“ wurde die Karte an jeder Säule abgelehnt); Namen und Anschrift fassen jetzt auch auf Russisch/Chinesisch die volle Länge; Tasten-Erfassen belegt nicht mehr versehentlich F7/O vom Menü-Kürzel, Controller-Knopf-Erfassen endet beim Seitenwechsel
- Entfernen (Setup): ließ sich die DLL nicht löschen, hieß es trotzdem „entfernt“ und der Eintrag unter Apps war weg – jetzt Meldung mit der Datei, der Eintrag bleibt. Update aus dem Spiel: geht in den selbst gewählten Spielordner statt in eine andere (Steam-)Kopie
- Schlägt ein Update aus dem Spiel fehl, meldet BeyondCab das beim nächsten Start (vorher blieb man unbemerkt auf der alten Version)
- **Niedrige Bildrate**: unter etwa 14 fps schaukelte der Kopf nach einer Landung stark, unter etwa 11 fps konnte die Kamera ganz kaputtgehen – jetzt stabil
- Brücke ohne Fahrbahn: das Halten auf Truck-Höhe galt beim nächsten Aussteigen an einer anderen Brücke noch als „verbraucht“ – man fiel durch
- Strg + F7 sperrt Maus und Tastatur nicht mehr, wenn das Menü gar nicht angezeigt werden kann; Sitz-Sendungssuche braucht nicht mehr Hunderte MB Speicher
- **Ziffernblock**: auf „Num 0“ … „Num 9“ gelegte Tasten gingen bei eingeschaltetem NumLock nicht; Pfeiltasten, Einfg/Entf, Pos1/Ende und Bild auf/ab werden beim Belegen als die richtigen Tasten erkannt (vorher als Ziffernblock)
- Kuppeln: liegt „Ankuppeln“ im Spiel auf Strg/Alt/Shift + Taste, sagt BeyondCab jetzt, dass es die Taste ohne Modifikator braucht (sonst kam „Zustand nicht erreicht“); eine Modifikator-Belegung für den Controller gilt nicht mehr für die Tastatur-Taste
- Funkschlüssel nach einer Abschaltung: auch die Fensterheber werden losgelassen
- **Wegfahren nach dem Abkoppeln**: die Fahrsperre („Stützen unten“/„Luftleitungen ab“) hielt auch nach einem echten Abkoppeln die Feststellbremse fest, solange der Zapfen noch in der Platte stand – man kam vom abgestellten Auflieger nicht weg
- Controller: ein beim Einsteigen noch gehaltener Knopf (z. B. X) löste im Spiel nicht mehr seine Funktion aus (Warnblinker); leere Controller-Plätze werden nur noch alle 2 s abgefragt
- `beyondcab.ini` von Hand: Leerzeichen um „=“ und `true`/`yes`/`on` werden verstanden; bei doppelten Zeilen in der `config.cfg` gilt wie im Spiel die letzte
- Taschenlampe: blieb das echte Licht nach einem Ladebildschirm oder einer Fähre mit eingeschalteter Lampe für die ganze Sitzung aus (nur noch der Bildschirm-Effekt), geht es jetzt weiter
- PDF-Export: chinesische Titel mit bestimmten Zeichen (z. B. 不) standen in den Dokument-Eigenschaften falsch; Führerschein mit Geburtstag 29.02. zeigt kein unmögliches Ablaufdatum mehr; Russisch: Kuppel-Meldungen nicht mehr am Ende abgeschnitten
- **Fahrtenschreiber**: nach der ersten 45-Minuten-Pause reichten danach immer 30 Minuten (die volle Pause galt als „erste 15“); derselbe Lenkzeit-Verstoß einer noch laufenden Schicht wurde bei jeder weiteren Kontrolle erneut bestraft; eine geteilte Tagesruhe mit erstem Teil von 7 bis 9 h (erlaubt, wenn der zweite Teil von 9 h innerhalb von 24 h folgt) wurde sofort als „Ruhezeit zu kurz“ bestraft
- Frachtbrief: ein Spielstand von vor der Übergabe beim Empfänger ließ den Brief „abgegeben“ – danach kam kein Mitarbeiter und keine Übergabe mehr; Vermerke beim Quittieren erscheinen nicht mehr doppelt; der Frachtbrief einer Road-Trip-Sendung bleibt nach Abbruch nicht mehr offen in der Mappe
- Halten-Aktionen: schwenkte man mit gehaltener Taste zum nächsten Prüfpunkt, war er in Sekundenbruchteilen „fertig“, und bei der Licht-Prüfung gingen die Leuchten nicht an („Rückleuchten dunkel“); vom vorigen Schritt herübergeschwenkt, fing das Tanken nicht mehr von selbst an
- Tankkarte: die Zahlung an einer Säule galt nach dem Wegfahren weiter – Tage später an derselben Säule wurde ohne Karte getankt
- Profilwechsel: in ein Profil mit späterer Spielzeit buchte der Fahrtenschreiber den Sprung als Ruhe ins vorige Profil; ein Bus- bzw. Road-Trip-Auftrag des neuen Profils ging verloren bzw. der des alten blieb; ein halber Kuppel-Ablauf wird zurückgesetzt. Werkstattbesuch nach über 24 h Fahrt setzt Sitz und Physik nicht mehr zurück
- Laden eines **neueren** Spielstands mit demselben Truck wird jetzt erkannt (am Sprung des Kilometerstands): Funkschlüssel-Sperre, Pannendienst und Tankstopp gelten danach nicht mehr weiter

---

### New

- **Русский**: Russian in the language selection (Auto on a Russian Windows) – translation by **boss-22-boss** (issue #7), thank you! The language selector now has its own row

### Fixed

- **No key worked** (issue #6, probably also #5): if the game's `config.cfg` contains `uset g_console_state "1"`, BeyondCab thought the console was open and ignored Ctrl + F7, E and the controller button. That saved value now only counts once the console has been closed
- The "developer camera off" hint also appeared when `config.cfg` couldn't be read; now only when the lines really are 0 – and only once you're in the game, for 15 seconds
- Menu at 1440p/4K: clicks right after a mouse move sometimes missed
- Russian/Chinese: paper status (paid, expired …) coloured again, expired certificates red; long texts no longer cut off; the US Bill of Lading stays English; weekdays, country names and sentences with keys can now be translated
- The "Papers" heading under Display showed German in the English menu
- Log: long mod lists complete, ignored keys with the reason, fewer repeated lines
- **User names with Cyrillic or Chinese characters** (or OneDrive Documents): BeyondCab couldn't find the game profile – papers, repair kit and tachograph were never saved, settings went into the plugin folder and the custom models (warning light, chocks …) were missing. The previous settings and papers from the plugin folder are taken over on the first start
- **Speed cameras**: a pending notice was charged in the other profile after switching profiles
- **Tachograph**: after loading an older save, driving time, break and card stayed at the later state – a check could fine you wrongly or miss offences
- Toll and ferry receipts still listed the trailer after uncoupling
- Console: with a saved `g_console_state "1"` the first time you open the console now counts too (typing doesn't trigger anything)
- Quitting during an update download no longer crashes; long photo paths in the settings no longer break the ini
- **Stuck while walking**: if the camera changed (e.g. a save loaded from the Esc menu), the keyboard stayed blocked – walking now ends by itself after 1.5 s
- **Keys stuck "pressed" in the game**: releases now always reach the game – before, the truck kept going if you opened the menu while accelerating, or Ctrl stuck after Ctrl + F7
- After BeyondCab switches itself off (memory error), controller, Esc, traffic and flashlight are no longer left blocked
- Getting out/in no longer gives up after 0.3 s at high frame rates (now 2 s)
- After loading another save: ground and collision start clean on the next exit, passenger seat/bunk reset, no invisible walls
- **Loading a save**: the repair kit is no longer wrongly charged as "topped up at the workshop", the breakdown service no longer bills a repair from the discarded timeline, no false towing invoice appears, and fuel before and after loading no longer ends up on one receipt
- Repair kit: the "trailer already patched" limit is no longer lost when the game restarts
- Sleeping: if the sleep dialog stayed open for more than 3 minutes, keys went to the game while walking afterwards
- Profile switch: the own coach door key is read again, the signed consignment note of the previous profile is no longer waiting
- The window motor sound looped forever if own sounds were switched off meanwhile
- **Speed cameras**: after loading a slightly older save, the notice for a photo that never happened there still came – and was charged
- **Ferry**: the port walk-round stayed valid after loading an older save or switching profiles; a crossing from the other profile could be billed in the new one
- Weigh station: the check overwrote a fine the game had just reported (which also brought back the double rest fine)
- Papers: an older save loaded right after starting the game didn't remove the later receipts; after deleting the first receipt, the second pump side overwrote the previous station's receipt; Russian: "signed" and "police" status coloured again
- **Consignment note after cancelling/delivering and reloading**: loading a save from before the cancellation (or delivery) lost the papers you had already taken – the next check fined you for a missing CMR and delivery went through "with reservation"
- After loading an older save: no half-finished coupling sequence on the freshly loaded trailer (the lever came next), tachograph printout, fuel receipt and toll/ferry tickets from the discarded timeline are gone; the remote key's "locked" state no longer blocks getting in after loading
- Getting in: a delayed get-in (door first, coach doors) no longer pulls you into the cab if you walked away meanwhile or walking had already ended
- Seat change: switching to an outside camera during it left the mouse frozen; Esc while refuelling no longer leaves Enter held
- Repair kit: after loading an older save, the contents from back then apply again (before, a paid top-up or used parts stayed); coach timetable: no arrival times from the discarded timeline
- **Wheel chocks on profile switch**: the new profile's job was still applied to the old one – chocks vanished there or appeared twice at the trailer when switching back; starting the game with a running job no longer placed missing chocks
- **Remote key**: after BeyondCab switched itself off (memory error) or on quitting, keys pressed by the key fob (Shift, horn, windows) stayed down; Alt+Tab while holding it kept the windows moving
- An action key (e.g. E to get out) that is still held after it triggered no longer reaches the game after all
- Equipment: if a model couldn't be placed, its slot stayed taken (could hold up quitting)
- Menu: moving the mouse with the menu open and drawing accessed the same input list without coordination (possible crashes); the fuel card PIN only accepts digits (with "." or "-" the card was refused at every pump); names and address now take the full length in Russian/Chinese too; key capture no longer grabs F7/O from the menu shortcut by accident, controller button capture ends when the page changes
- Removal (setup): if the DLL couldn't be deleted, it still said "removed" and the Apps entry was gone – now it names the file and keeps the entry. In-game update: goes into the game folder you chose instead of another (Steam) copy
- If an in-game update fails, BeyondCab now says so on the next start (before, you silently stayed on the old version)
- **Low frame rates**: below about 14 fps the head bobbed strongly after a landing, below about 11 fps the camera could break completely – now stable
- Bridge without road surface: holding at truck height still counted as "used up" at the next exit on another bridge – you fell through
- Ctrl + F7 no longer blocks mouse and keyboard when the menu can't be shown at all; the seat parcel search no longer uses hundreds of MB
- **Numpad**: keys bound to "Num 0" … "Num 9" didn't work with NumLock on; arrow keys, Insert/Delete, Home/End and Page Up/Down are recognised as the right keys when binding (before: as numpad)
- Coupling: if the game's "attach" is bound to Ctrl/Alt/Shift + key, BeyondCab now says it needs the key without a modifier (otherwise "state not reached"); a controller binding's modifier no longer applies to the keyboard key
- Remote key after a shutdown of BeyondCab: the window switches are released too
- **Driving away after uncoupling**: the drive lock ("landing gear down"/"air lines off") still held the parking brake after a real uncoupling while the kingpin sat in the plate – you couldn't drive away from the dropped trailer
- Controller: a button still held when getting in (e.g. X) no longer triggers its game function (hazard lights); empty controller slots are only polled every 2 s
- `beyondcab.ini` by hand: spaces around "=" and `true`/`yes`/`on` are understood; with duplicate lines in `config.cfg` the last one counts, as in the game
- Flashlight: if the real light dropped out for the whole session after a loading screen or ferry with the lamp on (only the screen effect left), it now keeps working
- PDF export: Chinese titles with certain characters (e.g. 不) were wrong in the document properties; a licence with birthday 29 Feb no longer shows an impossible expiry date; Russian: coupling messages no longer cut off at the end
- **Tachograph**: after the first 45-minute break, 30 minutes were always enough afterwards (the full break counted as the "first 15"); the same driving-time offence of a still running shift was fined again at every further check; a split daily rest with a first part of 7 to 9 h (legal if the 9 h second part follows within 24 h) was fined straight away as "rest too short"
- Consignment note: a save from before the handover at the receiver left the note "handed over" – no worker and no handover afterwards; remarks on signing no longer appear twice; a Road Trip parcel's bill of lading no longer stays open in the folder after cancelling
- Hold actions: swinging over to the next check point while holding the key finished it in a fraction of a second, and the light check didn't switch the lights on ("rear lights dark"); coming over from the previous step no longer starts refuelling by itself
- Fuel card: the payment at a pump stayed valid after driving off – days later the same pump fuelled without the card
- Profile switch: into a profile with a later game time, the tachograph booked the jump as rest in the previous profile; a coach or Road Trip job of the new profile was lost or the old one stayed; a half-finished coupling sequence is reset. A workshop visit after more than 24 h of driving no longer resets the seat and physics
- Loading a **newer** save with the same truck is now detected (by the odometer jump): the remote key lock, breakdown service and fuel stop no longer carry over
- You no longer float endlessly over a real edge (quay, car park deck) – holding bridge height ends after 25 m
- Profile switch or older save: the old profile's papers, placed items and tachograph are no longer trimmed; the same job from an older save loads its consignment note correctly
- After the game's fatigue fine, a check no longer adds "rest overdue" on top
- Equipment: no wrong model on a reused spot, no crash risk when removing while drawing; Alt+Tab in the middle of the remote key no longer leaves Shift/Ctrl stuck
- Menu: opening/closing with Ctrl + F7 could rarely crash; dragging a slider no longer stutters (saved on release); "Reset all settings" keeps name, address, PIN and licence and doesn't restart the introduction; a key is no longer bound by accident when you close the menu or type in the search after "Change"
- Settings: two saves at the same time could corrupt the ini
- Installer: if writing failed for one of the two games, the install was left half-done; now both are tried (with retries) and the successful one is registered
- Stability: vehicle positions, speed camera notice and physics search without concurrent access; quitting the game during a search or while drawing no longer crashes; damaged game archives no longer crash the game
- After a game update: the parking brake is only set if its memory value provably matches the game

## 1.4.3

### Verbessert

- **Menü in hohen Auflösungen**: Das Menü (Strg + F7), die Hinweise und die Markierungen wachsen mit der Auflösung mit – in 1440p und 4K sind sie nicht mehr winzig, die Schrift bleibt scharf. Frachtbrief, Belege und Zapfsäule sehen aus wie bisher
- **Beenden mit anderen Plugins**: Laufen weitere Plugins mit (z. B. CabPlay), stürzt das Spiel beim Beenden nicht mehr ab

---

### Improved

- **Menu at high resolutions**: the menu (Ctrl + F7), the hints and the markers now scale with your resolution – no longer tiny in 1440p and 4K, with sharp text. Waybill, receipts and fuel pump look the same as before
- **Quitting with other plugins**: when other plugins run alongside (e.g. CabPlay), the game no longer crashes on exit

## 1.4.2

### Verbessert

- **Entwicklerkamera aus** (Issue #5): Aussteigen braucht die Entwicklerkamera des Spiels (`uset g_developer "1"` und `uset g_console "1"` in der `config.cfg`). Ist sie aus, sagt BeyondCab das jetzt kurz nach dem Start und zeigt es unter Allgemein › Spielversion – vorher passierte beim Drücken von E einfach nichts
- Das Log nennt die Einstellungen der Entwicklerkamera und den Renderer des Spiels (BeyondCab braucht DirectX 11)
- README: Entwicklerkamera unter den Voraussetzungen, Hinweis zur Fn-Taste für Strg + F7 auf Laptops

---

### Improved

- **Developer camera off** (issue #5): getting out needs the game's developer camera (`uset g_developer "1"` and `uset g_console "1"` in `config.cfg`). If it's off, BeyondCab now tells you shortly after the start and shows it under General › Game version – before, pressing E simply did nothing
- The log lists the developer camera settings and the game's renderer (BeyondCab needs DirectX 11)
- README: developer camera under requirements, note about the Fn key for Ctrl + F7 on laptops

## 1.4.1

### Neu

- **Chinesisch** in der Sprachauswahl: 简体中文 und 繁體中文 (Automatisch je nach Windows-Sprache). Die Übersetzung entsteht gerade in der Community – noch fehlende Texte erscheinen auf Englisch

### Verbessert

- **Ankoppeln zu Fuß** (Issue #4): Wo bisher einfach kein Punkt erschien, sagt BeyondCab jetzt, woran es liegt:
  - Spieloption „Erweitertes Ankoppeln“ aus (Optionen → Gameplay) – ohne sie geht Ankoppeln nur per Anhänger-Taste im Truck
  - „Auf der anderen Seite“, wenn man auf der falschen Seite des Trucks oder Anhängers steht
  - „Zapfen nicht eingerastet“, wenn der Truck knapp vor dem Königszapfen steht oder die Höhe nicht passt
  - „Erst vorziehen und neu unterfahren“ erscheint jetzt auch dann, wenn es vorher still blieb
- Der Kuppel-Punkt verschwindet nicht mehr, wenn der Truck noch minimal rollt
- Ausführlicheres Log für Fehlerberichte: aktive Mods, Kuppel-Einstellungen, Anhänger, Aus- und Einsteigen, jeder Kuppel-Schritt und warum er nicht bedienbar ist

### Behoben

- Papiere: lange Reiter („Bescheide & Rechnungen“) liefen ineinander
- Ankoppeln: Der Ablauf konnte gleich nach „Sattelkupplung prüfen“ abbrechen
- Ankoppeln: „Stützen hochkurbeln“ konnte bei „Erst Leitungen anschließen“ hängen bleiben
- Der Hinweis zum Werkzeugkoffer nennt jetzt auch das Fahrgestell

---

### New

- **Chinese** in the language selection: 简体中文 and 繁體中文 (Auto follows the Windows language). The translation is being made by the community – missing texts show in English

### Improved

- **Coupling on foot** (issue #4): where simply no point appeared, BeyondCab now tells you why:
  - game option "Trailer advanced coupling" is off (Options → Gameplay) – without it coupling only works with the trailer key in the cab
  - "On the other side" when you stand on the wrong side of the truck or trailer
  - "Kingpin not locked" when the truck stopped just short of the kingpin or the height doesn't fit
  - "Pull forward and back under again first" now also shows where it stayed silent before
- The coupling point no longer disappears while the truck is still creeping slightly
- More detailed log for bug reports: active mods, coupling settings, trailer, getting out and in, every coupling step and why it can't be used

### Fixed

- Papers: long tabs ("Notices & invoices") ran into each other
- Coupling: the sequence could end right after "Check fifth wheel"
- Coupling: "Crank up landing gear" could get stuck on "Connect lines first"
- The toolbox note now mentions the chassis too

## 1.4.0

### Neu

- **Pannenkit** (optional): Kleine Schäden notdürftig selbst flicken – Kabine mit Gewebeband und Kabelbindern, Motor mit Kühlmittel und Öl, Fahrgestell mit Kabelbindern, beim Auflieger der Aufbau mit Flicken. Dazu den Werkzeugkoffer aus dem Staukasten holen und an der Stelle abstellen, dann erscheinen die Reparaturpunkte. Repariert wird nur provisorisch (höchstens die Hälfte, bis 20 % Schaden), der Rest bleibt für die Werkstatt. Das Kit gehört zum Truck und wird beim Tanken oder in der Werkstatt nachgefüllt
- **Pannendienst** (optional, über die Schnellwahl): Ein Abschleppwagen mit Rundumleuchten, Warnblinker und Licht fährt vor, ein Mechaniker steigt aus, prüft den Truck, repariert kniend am Vorderrad Motor, Getriebe, Kabine und Fahrgestell zur Hälfte und bringt dir die Rechnung. Ist der Truck nicht mehr fahrbereit, rät er zum Abschleppen. In ETS2 ein Pritschenwagen, in ATS ein Ford F-350 mit Hubarm. Der Platz wird geprüft (Steigung, Mauern, Verkehr), der Verkehr hält an, und der Mechaniker läuft um deinen Zug herum
- **Rechnungen in der Mappe**: Pannendienst und Abschleppen über den Hilfe-Dienst des Spiels (F7) kommen als Rechnung mit Einsatzort, Positionen und Mehrwertsteuer des Landes (optional)
- **Staukasten neu**: übersichtlich in Gruppen, mit Maus-Zeiger (Klick nimmt, Rechtsklick schließt) und Controller-Stick
- **Eigene Geräusche** für Pannendienst und Pannenkit (Anfahrt, Tür, Werkzeugkiste, Schlagschrauber, Ratsche, Gewebeband, Kabelbinder, Abfahrt) mit eigener Lautstärke im Menü
- **Busse**: Fahrtenblatt mit Pünktlichkeit je Halt, Mautbeleg sowie Fähr- und Bahnticket als Blätter in der Mappe

### Verbessert

- Beim Laufen ist auch die Tastatur des Spiels gesperrt, wenn sie über DirectInput gelesen wird – WASD lenkte sonst den Truck
- Island: Orte für Rechnungen und Belege (vorher erschien Glasgow)
- Bus: Tankdeckel und Kartenterminal nicht mehr durch die Wand aus dem Innenraum, dazu weitere Kleinigkeiten (Oberdeck, Aufstehen, Türen)

### Behoben

- Einsteigen ohne Tastaturtaste für die Innenkamera (nur Controller belegt): Die Kamera wechselte nicht (Issue #3)

---

### New

- **Repair kit** (optional): patch up small damage yourself – the cab with duct tape and cable ties, the engine with coolant and oil, the chassis with cable ties, and on the trailer the body with patches. Take the toolbox from the storage box and set it down at the spot, then the repair points appear. Repairs are only temporary (at most half, up to 20 % damage); the rest is left for the workshop. The kit belongs to the truck and is refilled when refuelling or at the workshop
- **Breakdown service** (optional, from the quick menu): a tow truck with beacons, hazard lights and headlights pulls up, a mechanic gets out, checks the truck, kneels at the front wheel to fix half of the engine, gearbox, cab and chassis damage and brings you the invoice. If the truck isn't roadworthy, he recommends towing. A flatbed in ETS2, a Ford F-350 wrecker in ATS. The spot is checked (slopes, walls, traffic), traffic stops, and the mechanic walks around your rig
- **Invoices in the paper folder**: the breakdown service and towing through the game's assistance (F7) arrive as an invoice with place, items and the country's VAT (optional)
- **Storage box redesigned**: grouped and clear, with a mouse pointer (click takes, right-click closes) and controller stick
- **Own sounds** for the breakdown service and repair kit (arrival, door, toolbox, impact wrench, ratchet, duct tape, cable ties, driving off) with their own volume in the menu
- **Coaches**: trip sheet with punctuality per stop, toll receipt and ferry and train tickets as sheets in the paper folder

### Improved

- While walking, the game's keyboard is blocked too when it's read through DirectInput – WASD steered the truck before
- Iceland: places for invoices and receipts (Glasgow showed up before)
- Coach: fuel cap and card terminal no longer reachable through the wall from inside, plus smaller fixes (upper deck, standing up, doors)

### Fixed

- Getting in without a keyboard key for the interior camera (controller only): the camera didn't switch (issue #3)

---

## 1.3.2

### Verbessert (aus 1.3.1)

- Log und Prüfbericht sind jetzt auf Englisch – so lassen sich Meldungen aus aller Welt leichter auswerten. Das Menü bleibt deutsch bzw. englisch wie eingestellt
- Controller-Diagnose im Log: über welchen Weg das Spiel den Controller liest (XInput, DirectInput, HID), wann BeyondCab ihn sperrt (nur beim Laufen und im Menü) und eine Warnung, falls ein gedrückter Trigger oder Knopf im Truck beim Spiel nicht ankommt

### Behoben

- Controller über DirectInput (aus 1.3.1): Legt das Spiel ein Eingabegerät neu an, konnte BeyondCab einen Controller für eine Maus halten. Das wird jetzt alle 2 Sekunden neu geprüft, und Controller-Daten werden von der Maus-Sperre nie mehr verändert (Issue #1)
- Tieflader und Pritschen mit Ladung: Die Prüfung der Anhänger-Beleuchtung (und Plombe/Ladungssicherung) lag mitten auf dem Deck, weil die Messung des Hecks die Ladung traf. Jetzt wird in Deckhöhe nachgemessen
- Taschenlampe mit 3D-Modell: Die Lampe in der Hand leuchtete grell weiß, weil ihr eigenes Licht sie anstrahlte
- Abgeben: „Vor der Abfahrt – Unterlegkeile entfernen“ erschien am Ziel und beim Abkoppeln, obwohl die Keile am Auflieger bleiben

Danke an STyx2909 für das Video!

---

### Improved (from 1.3.1)

- Log and check report are now in English, which makes reports from around the world easier to read. The menu stays German or English as set
- Controller diagnostics in the log: how the game reads your controller (XInput, DirectInput, HID), when BeyondCab blocks it (only while walking and in the menu), and a warning if a pressed trigger or button doesn't reach the game while you're in the cab

### Fixed

- Controller via DirectInput (from 1.3.1): when the game re-created an input device, BeyondCab could take a controller for a mouse. This is now re-checked every 2 seconds, and controller data is never changed by the mouse block (issue #1)
- Lowbeds and flatbeds with cargo: the trailer light check (and seal/load securing) sat in the middle of the deck because the rear measurement hit the cargo. The rear is now measured again at deck height
- Flashlight with 3D model: the lamp in your hand glowed bright white because its own light lit it up
- Delivery: "Before driving off – remove wheel chocks" showed up at the destination and while uncoupling, although the chocks stay at the trailer

Thanks to STyx2909 for the video!

---

## 1.3.1

### Verbessert

- Log und Prüfbericht sind jetzt auf Englisch – so lassen sich Meldungen aus aller Welt leichter auswerten. Das Menü bleibt deutsch bzw. englisch wie eingestellt
- Controller-Diagnose im Log: über welchen Weg das Spiel den Controller liest (XInput, DirectInput, HID), wann BeyondCab ihn sperrt (nur beim Laufen und im Menü) und eine Warnung, falls ein gedrückter Trigger oder Knopf im Truck beim Spiel nicht ankommt

### Behoben

- Controller über DirectInput: Legt das Spiel ein Eingabegerät neu an, konnte BeyondCab einen Controller für eine Maus halten. Das wird jetzt alle 2 Sekunden neu geprüft, und Controller-Daten werden von der Maus-Sperre nie mehr verändert (Issue #1)

---

### Improved

- Log and check report are now in English, which makes reports from around the world easier to read. The menu stays German or English as set
- Controller diagnostics in the log: how the game reads your controller (XInput, DirectInput, HID), when BeyondCab blocks it (only while walking and in the menu), and a warning if a pressed trigger or button doesn't reach the game while you're in the cab

### Fixed

- Controller via DirectInput: when the game re-created an input device, BeyondCab could take a controller for a mouse. This is now re-checked every 2 seconds, and controller data is never changed by the mouse block (issue #1)

---

## 1.3.0

### Neu

- Reisebusse (Coach-DLC für ETS2): MAN Lion's Coach, Scania Touring und Volvo 9700 werden erkannt. Nötig ist der Führerschein Klasse D, mit Anhänger DE
- Ein- und Aussteigen an der vorderen Einstiegstür rechts. Die Türen gehen dabei auf. An der Tür kurz drücken = einsteigen, halten = Türen auf bzw. zu
- Im Bus laufen: vom Fahrersitz aufstehen, durch den Gang bis zur letzten Reihe, über die Stufen der Vorder- oder Mitteltür hinaus und wieder hinein. Stufen und Böden stammen aus den Modellen der Busse
- Volvo-Doppeldecker: Treppe zum Oberdeck. Im niedrigen Unterdeck bleibt die Augenhöhe unter der Decke
- Bus: Staukasten am Gepäckraum zwischen den Achsen, Tankdeckel auf der Seite des Tanks, keine Liege
- Einstellung „Im Bus mit der Innenansicht laufen“ (standardmäßig aus): Innenklang des Busses, das Innenmodell des Spiels ist aber nicht überall vollständig

### Hinweise

- Getestet ist vor allem der Scania Touring. Wenn bei MAN oder Volvo Stufen oder Höhen nicht passen, bitte als Issue melden
- Deine eigene Türtaste des Spiels wird mitgezählt, solange du am Fahrersitz bist. Eine Belegung auf dem Controller sieht BeyondCab nicht

---

### New

- Coaches (Coach DLC for ETS2): MAN Lion's Coach, Scania Touring and Volvo 9700 are recognised. They need a class D licence, DE with a trailer
- Get in and out at the front entrance door on the right. The doors open for you. At the door tap = get in, hold = open or close the doors
- Walk inside the coach: stand up from the driver's seat, walk the aisle to the last row, leave and enter by the steps of the front or middle door. Steps and floors are taken from the coach models
- Volvo double-decker: stairs to the upper deck. On the low lower deck your eye height stays below the ceiling
- Coach: storage box at the luggage hold between the axles, fuel cap on the tank's side, no bunk
- Setting "Walk the bus in interior view" (off by default): the coach's cabin sound, but the game's interior model is not complete everywhere

### Notes

- Mostly tested with the Scania Touring. If steps or heights don't fit on the MAN or Volvo, please open an issue
- Your own door key of the game is counted while you're in the driver's seat. A controller binding is not seen by BeyondCab

---

## 1.2.6

### Behoben

- Leistung: Der Fahrtenschreiber speichert im Hintergrund, das konnte vorher kurz stocken
- Kuppeln: Bei manchen Aufliegern ließ sich die Anhänger-Beleuchtung nicht prüfen. Der Punkt lag hinter dem Heck, dort kam nur „Plombe prüfen“. Die Prüfung sitzt jetzt am Heck und hat Vorrang, solange sie dran ist

---

### Fixed

- Performance: the tachograph now saves in the background, which could cause a brief stutter before
- Coupling: on some trailers the trailer light check could not be reached. Its point sat behind the rear, where only "Check seal" came up. It now sits at the rear and takes priority while it is due

---

## 1.2.5

### Neu

- Fahrtenschreiber: 90 Stunden Lenkzeit in zwei Wochen werden geprüft. Bleibt von den 90 h weniger als 56 h übrig, sinkt die Wochengrenze entsprechend (abschaltbar unter Lenkzeit)
- Fahren ohne Karte bzw. ohne ELD-Anmeldung wird jetzt mitgeschrieben und steht auf Ausdruck und Wochenübersicht
- Fährhafen-Check (ETS2, abschaltbar): Führt die Navi-Route über einen Hafen nach Großbritannien oder von Griechenland und Albanien nach Italien, oder stehst du dort, erinnert BeyondCab daran, den Auflieger auf blinde Passagiere zu prüfen – vier Punkte im Rundgang. Wer es auslässt, riskiert bei der Ankunft eine Strafe
- Frachtbrief: Der Empfänger vermerkt Verspätungen, und Schäden je nach Ausmaß (leichte Schäden, Vorbehalt, Schadensmeldung)
- Nasse Schritte: Bei Regen und nassem Boden mischen sich echte Wasser-Aufnahmen unter die Schritte, je nach Nässe im Spiel mehr oder weniger, ab und zu mit Pfütze (abschaltbar, Lautstärke einstellbar unter Klänge)

### Geändert

- Ruhezeit, Warnung, Anzeige, Ausdruck, Wochenübersicht und Kontrolle rechnen jetzt alle nach dem Fahrtenschreiber. Vorher kam die Ruhezeit aus dem Müdigkeits-Zähler des Spiels und konnte der Wochenübersicht widersprechen
- ETS2: Die 56 h gelten wie im Gesetz je Kalenderwoche (Montag bis Sonntag). Gezählt wird je Schicht statt je Kalendertag, auch über Mitternacht. Geteilte Ruhe (3 + 9 h) zählt als volle Ruhe
- Menü: Seiten neu gegliedert (Bewegung und Blick, Kuppeln und Kontrollen, Auftrag und deine Angaben, Lenkzeit, Lautstärken nach Ort), und es ist mehr auf einmal sichtbar
- Der dritte 10-h-Tag einer Woche und die vierte verkürzte Ruhe zwischen zwei Wochenruhen gelten als Verstoß
- Kontrolle: Es kostet nur noch, wer ohne Karte gefahren ist – nicht schon, wer ohne Karte steht. Zu lange Lenkzeit und zu kurze Ruhe seit der letzten Kontrolle werden geahndet

### Behoben

- Prüfbericht und Log zeigten Adressen als „FEHLT“, die in der laufenden Spielversion durch eine andere ersetzt sind
- Fahrtenschreiber: Auf Fähre und Zug blieb die Fahrerkarte nicht gesteckt, danach drohte ein Bußgeld wegen Fahrens ohne Karte
- Fahrtenschreiber: Nach zu kurzer Ruhe zeigte die Anzeige wieder die volle Restzeit. Lenkzeit und Dienstfenster laufen jetzt weiter, bis eine gültige Ruhe kommt, und die Kontrolle berechnet das nicht doppelt
- Doppel- und Dreifachzüge: Das Heck kommt jetzt aus den Spieldaten statt aus einer Schätzung. ATS-Dreifachzüge mit Dollys werden bis zum letzten Anhänger erkannt, vorher lagen Plombe, Ladungs- und Lichtkontrolle am mittleren
- Tieflader: Das Heck stimmt jetzt auch ohne Messung
- Motorwagen mit Anhänger (nur Mods): Es kuppelt das Spiel, statt nicht vorhandene Stützen zu verlangen
- Fahrtenschreiber: Im Hauptmenü stand beim Spielstart oben die Ruhezeit-Warnung, obwohl noch gar kein Profil geladen war
- Frachtpapiere: An Firmen weit außerhalb der Stadt kam kein Mitarbeiter mit den Papieren
- Doppelzüge: Mitarbeiter und Empfänger standen manchmal im zweiten oder dritten Anhänger
- Gefahrgut: Ethanol, Lösungsmittel und Altbatterien fehlten in der Liste
- Frachtbrief: Maschinen, Tank- und Schüttgut standen als „Euro-Paletten“ da. Jetzt lose, Stück, Container oder Tiere je nach Aufbau
- Palettentausch: Container auf Pritsche tauschten keine Paletten mehr
- Frachtbrief: Das Kennzeichen des Aufliegers fehlte, wenn er erst nach dem Unterschreiben gekuppelt wurde
- Doppelzüge: Plombe und Rückleuchten liegen jetzt am letzten Anhänger
- ATS: Kühlgerät, Temperatur-Ausdruck in °F, Wiegeschein in lb
- Abfahrtskontrolle: Der Balken läuft nach dem Loslassen wieder von vorn, die Rückleuchten gehen beim zweiten Anlauf wieder an
- Fährhafen-Check: Die Prüfpunkte verteilen sich jetzt über den ganzen Auflieger
- Kontrolle: Eine zu lange Schicht kostete doppelt (Ruhezeit überzogen und Lenkzeit überschritten)
- Bescheide und Belege: Auf Deutsch stehen jetzt deutsche Ortsnamen (München statt Munich)
- Bescheide: Sachbearbeitung und Beamte wechseln und passen zum Land, statt immer Frau Becker und zufälliger Namen. Anschrift und Telefon der Behörde passen zur Stadt, im Ausland mit Ortsnamen und Postfach der Landessprache. Eigene Anschrift (Straße, PLZ) lässt sich freiwillig eintragen

---

### New

- Tachograph: 90 hours of driving in two weeks are checked. If fewer than 56 h remain of the 90, the weekly limit drops accordingly (can be turned off under Driving time)
- Driving without a card or ELD login is now recorded and shows on the printout and the weekly summary
- Ferry port check (ETS2, optional): if your route uses a port to Britain, or from Greece and Albania to Italy, or you stand at one, BeyondCab reminds you to check the trailer for stowaways – four points on a walk-around. Skip it and you risk a penalty on arrival
- Consignment note: the receiver notes late deliveries, and damage by extent (minor, with reservation, claim to follow)
- Wet footsteps: in rain and on wet ground real water recordings mix into your steps, more or less depending on how wet the game says it is, with the odd puddle (can be turned off, volume under Sounds)

### Changed

- Rest time, warning, display, printout, weekly summary and inspections now all use the tachograph. Rest time used to come from the game's fatigue counter and could contradict the weekly summary
- ETS2: the 56 h apply per calendar week (Monday to Sunday) as in the law. Driving is counted per shift instead of per calendar day, also across midnight. A split rest (3 + 9 h) counts as a full rest
- Menu: pages reorganised (movement and view, coupling and checks, job and your details, driving time, volumes by place), and more fits on screen
- The third 10-hour day of a week and the fourth reduced rest between two weekly rests count as violations
- Inspections: only driving without a card costs money, not standing without one. Driving too long and resting too little since the last inspection are fined

### Fixed

- The check report and log showed addresses as "FEHLT" that another one replaces in the running game version
- Tachograph: the driver card was pulled on ferries and trains, risking a fine for driving without it afterwards
- Tachograph: after too short a rest the display went back to the full remaining time. Driving time and the duty window now carry on until a valid rest, and inspections don't charge for it twice
- Doubles and triples: the rear end now comes from the game data instead of an estimate. ATS triples with dollies are recognised up to the last trailer; the seal, load and light checks used to sit at the middle one
- Lowboys: the rear end is now right even without a measurement
- Rigid trucks with a drawbar trailer (mods only): the game does the coupling instead of asking for landing gear that isn't there
- Tachograph: the rest time warning showed at the top of the main menu at game start, before any profile was loaded
- Shipping papers: at companies far outside town no worker came with the papers
- Double trailers: workers and receivers sometimes stood inside the second or third trailer
- Hazmat: ethanol, solvents and used batteries were missing from the list
- Consignment note: machinery, tank and bulk goods were listed as “Euro pallets”. Now bulk, pieces, container or head depending on the trailer
- Pallet exchange: containers on flatbeds no longer swap pallets
- Consignment note: the trailer plate was missing if the trailer was coupled after signing
- Double trailers: seal and tail lights are now at the last trailer
- ATS: refrigeration unit and temperature printout in °F, scale ticket in lb
- Walk-around check: the bar restarts after letting go, and the tail lights come on again on the second try
- Ferry port check: the check points now cover the whole trailer
- Inspections: an overlong shift was fined twice (rest overdue and driving time exceeded)
- Fine notices: clerks and officers now vary and fit the country instead of always Frau Becker and random names. The authority's address and phone fit the city, abroad with local place names and PO box wording. You can optionally enter your own address (street, postcode)

## 1.2.4

### Neu

- Erste Schritte: beim ersten Aussteigen, zu Fuß, am Truck, beim Kuppeln, Tanken und bei den Papieren zeigt eine Karte rechts, welche Tasten du brauchst – jede einmal, genau dann, wenn es so weit ist. Abschaltbar und von vorn unter Menü › Allgemein › Hilfe
- Prüfung beim Start: nach einem Spiel-Update sagt BeyondCab einmal, ob alles passt. Der Prüfbericht (BeyondCab\pruefbericht.txt, im Menü unter Spielversion › Öffnen) listet jede geprüfte Spiel-Funktion – hilfreich für eine Fehlermeldung
- Pausen-Tagebuch: in der Papiermappe liegt die Wochenübersicht des Fahrtenschreibers – je Tag ein 24-Stunden-Streifen mit Lenken, Arbeit, Pause und Ruhe, dazu die Summen, die Woche gegen 56 h und was zu lang oder zu kurz war (ATS: 8 Tage, Hours of Service)

### Behoben

- Fahrtenschreiber: Laufen zählte immer als Arbeit (auch die Pause auf der Bank), wurde aber trotzdem als Pause angerechnet. Jetzt ist nur Kuppeln, Tanken und Unterschreiben Arbeit – und Arbeit unterbricht in der EU die 45-Minuten-Pause (USA: zählt für die 30-Minuten-Pause mit)
- Physik ging nach einem Spielstand- oder Profilwechsel bis zum Neustart des Spiels ganz aus (kein Boden, keine Kollision) – jetzt wird sie neu gesucht
- Tasten auf Pfeilen, rechter Strg, Alt Gr usw.: die Aktionstaste ging trotz Hinweis auch ans Spiel, durchgelassene Spieltasten wurden geschluckt
- Englische Tastatur: Hinweise zeigten „Z“ statt „Y“ (Tastennamen jetzt nach der eingestellten Belegung)
- Menü › Tastatur: „Aktionstaste ist im Spiel belegt“ prüfte auf QWERTZ die falsche Taste (Y/Z) und Ziffern/F-Tasten gar nicht
- Controller: das Ausblenden einzelner Knöpfe (z. B. Aussteigen) wirkte nicht, wenn das Spiel die erweiterte XInput-Abfrage nutzt
- Abfahrtskontrolle ohne SCS-Eingabegerät: das Standlicht blieb nach der Lichtprüfung an
- Ohne „Verkehr hält an“ lief man durch fahrende Autos, wenn die Verkehrslisten des Spiels nicht gefunden wurden
- ATS-Kontrolle: Pylonen und Warnleuchten zählten als Warndreiecke – verlangt sind drei Dreiecke
- ATS: Tankbelege standen in Menü › Papiere als „l · €“, Bußgelder auf Frachtpapieren in €
- „Auf Standard“ unter Allgemein setzte Updates und Erste Schritte nicht zurück
- Fahrtenschreiber: beim Beenden des Spiels oder Wechsel des Profils fehlten bis zu 10 Spielminuten
- Profil kurz nicht lesbar: Belege, Aufgestelltes und Fahrtenschreiber wechselten auf ein leeres Profil
- Nach einer Pause ruckelte die Maus beim Laufen (die Eingabesperre wurde jedes Bild neu gesetzt)
- Wochenübersicht: der Blick drehte beim Lesen mit, und sie blieb offen, wenn die Mappe weg war
- Aktionsrad: „Papiere“ fehlte, obwohl Ausdrucke, Bescheide oder Führerschein dabei waren
- „Zahlung abgebrochen“ kam auch nach erfolgreicher Kartenzahlung
- „Spieltasten durchlassen“: die Tasten für Papiere und Gurt gingen zusätzlich ans Spiel
- Englisch: Ergebnisse der Abfahrtskontrolle, Tanken, Pause und Road-Trip-Hinweise standen auf Deutsch
- Seltener Absturz beim Auslesen von Spieldaten am Rand eines Speicherbereichs

---

### New

- First steps: the first time you get out, walk, stand at the truck, couple, refuel or handle papers, a card on the right shows the keys you need – each once, right when you need it. Turn it off or start over under menu › General › Help
- Start-up check: after a game update BeyondCab tells you once whether everything works. The check report (BeyondCab\pruefbericht.txt, menu › Game version › Open) lists every game function it checked – handy for a bug report
- Break diary: the folder now holds the tachograph weekly summary – a 24-hour strip per day with driving, work, breaks and rest, the totals, the week against 56 h and anything too long or too short (ATS: 8 days, Hours of Service)

### Fixed

- Tachograph: walking always counted as work (even a break on a bench) and was still credited as a break. Now only coupling, refuelling and signing are work – and in the EU work interrupts the 45-minute break (USA: it counts towards the 30-minute break)
- After loading another save or profile, physics stayed off until the game restarted (no ground, no collision) – it is now searched again
- Keys on arrows, right Ctrl, AltGr etc.: the action key also reached the game despite a hint, passed-through game keys were swallowed
- English keyboards: hints showed "Z" instead of "Y" (key names now follow the active layout)
- Menu › Keyboard: "Action key is bound in the game" checked the wrong key on QWERTZ (Y/Z) and never checked digits or F keys
- Controller: hiding single buttons (e.g. getting out) did not work when the game uses the extended XInput query
- Walk-around check without the SCS input device: the parking lights stayed on after the light check
- With "Traffic stops" off you walked through moving cars when the game's traffic lists were not found
- ATS inspection: cones and beacon lights counted as warning triangles – three triangles are required
- ATS: receipts showed as "l · €" in menu › Papers, fines on shipping papers in €
- "Default" under General did not reset updates and first steps
- Tachograph: up to 10 game minutes were lost when quitting the game or switching profiles
- Profile briefly unreadable: receipts, placed equipment and the tachograph switched to an empty profile
- After a break the mouse stuttered while walking (the input lock was set again every frame)
- Weekly summary: the view turned while reading, and it stayed open when the folder was gone
- Action wheel: "Papers" was missing although printouts, notices or the licence were on you
- "Payment cancelled" also appeared after a successful card payment
- "Pass game keys": the keys for papers and seat belt also reached the game
- English: walk-around check results, refuelling, break and Road Trip hints were in German
- Rare crash when reading game data at the edge of a memory region

## 1.2.3

### Neu

- Update-Schutz: BeyondCab liest die Fahrzeug-Daten von Truck und Anhänger direkt aus dem Spiel ab – verschieben sie sich bei einem Spiel-Update, passt es ohne neue Version. Was nicht mehr passt, schaltet sich gezielt ab, statt falsch zu laufen
- Menü › Allgemein › Spielversion: welche Teile in deiner Spielversion laufen, eingeschränkt oder aus sind – und einmal ein Hinweis nach einem Spiel-Update, wenn etwas aus ist
- Tankbeleg mit dem Preis, den das Spiel an der Säule zeigt, und der Nummer der Säule, an der du stehst
- Einstellungen aufgeräumt: Wegweiser jetzt unter Anzeige, Checkliste beim Kuppeln unter Anhänger
- Klänge aufeinander abgestimmt: Tankdeckel hörbar, Staukasten leiser, Tür innen wie außen, Schritte auf jedem Untergrund gleich laut
- Jeder Klang einzeln einstellbar (Geräusche): Anschnallen, Funkschlüssel, Staukasten und Ausrüstung, Taschenlampe, Kupplungs-Riegel, Papiere – 0 % schaltet ihn aus

### Behoben

- Tanken in 1.62: Säule wieder erkannt, Tankdeckel und Tanken wieder angeboten, das Fenster des Spiels mit Dieselpreis und Kontostand wird beim Laufen ausgeblendet
- Kartenterminal saß an der Dachstütze oder frei auf dem Platz statt an der Zapfsäule
- Plombe saß bei langen Aufliegern im Aufbau statt an den Türen – das Heck kommt jetzt aus der Messung und, wo die nicht geht, aus der Länge des Aufliegers in den Spieldaten
- Plombe musste nach jedem Neustart erneut geprüft werden
- Vier Warnleuchten und die Arbeitsleuchte: das fünfte Licht blieb dunkel
- Mit etwas anderem in der Hand ließ sich ein Gegenstand nicht aufnehmen, ohne Hinweis warum – jetzt „Hände frei machen“
- ATS: Tank-Hinweise zeigten Liter statt Gallonen
- Führerschein: Datum wie der 31.02. wurde angenommen
- „Auf Standard“ setzte nicht alles der Seite zurück (Anschnallen, Papier-Größen, Gurt-Lautstärke, Fahrername)

---

### New

- Update protection: BeyondCab reads the truck and trailer data straight from the game – if a game update moves it, it keeps working without a new version. Anything that no longer fits is switched off on its own instead of misbehaving
- Menu › General › Game version: which parts work, are limited or are off in your game version – plus a one-time note after a game update if something is off
- Fuel receipt with the price the game shows at the pump and the number of the pump you're at
- Settings tidied up: guide arrows now under Display, coupling checklist under Trailer
- Sounds balanced against each other: fuel cap audible, storage box quieter, door the same inside and outside, footsteps equally loud on every surface
- Every sound has its own volume (Sounds): seatbelt, remote key, storage box and equipment, flashlight, coupling catch, papers – 0 % turns it off

### Fixed

- Refuelling in 1.62: the pump is recognised again, fuel cap and refuelling are offered again, the game's window with diesel price and balance is hidden while walking
- The card terminal sat at the canopy pillar or out on the forecourt instead of at the pump
- The seal sat inside the body of long trailers instead of at the doors – the rear now comes from measuring and, where that fails, from the trailer length in the game data
- The seal had to be checked again after every restart
- Four warning beacons and the work light: the fifth light stayed dark
- With something else in your hands an item couldn't be picked up, with no hint why – now "Free your hands"
- ATS: refuelling hints showed litres instead of gallons
- Licence: dates like 31 February were accepted
- "Default" didn't reset everything on the page (seatbelt, paper sizes, seatbelt chime volume, driver name)

## 1.2.2

**Angepasst an ETS2 und ATS 1.62** – 1.61 wird weiter unterstützt.

### Behoben

- Spielversion 1.62: Ankoppeln und Abkoppeln, Stützen kurbeln, Spiralkabel, Anhänger-Licht, aufgestellte Ausrüstung, Lager-Mitarbeiter, Verkehr und das Ausblenden der Ringe am Anhänger funktionieren wieder – SCS hat Fahrzeug-Daten und die Modell-Funktionen umgebaut
- Bett: wurde nicht angeboten, wenn man nach dem Laden im Truck blieb, ohne vorher auszusteigen
- Controller im Truck: der Aktionsknopf ging nur zum Aussteigen – jetzt auch für Fahrerkarte, Beifahrersitz und Bett (und das Spiel sieht ihn dann nicht, z. B. als Warnblinker)

### Hinweis

- In 1.62 hat SCS die Tankstellen-Anzeige umgebaut: der Tankdeckel richtet sich dort wieder nach der Entfernung zur Säule

---

**Updated for ETS2 and ATS 1.62** – 1.61 is still supported.

### Fixed

- Game version 1.62: coupling and uncoupling, cranking the landing gear, coiled cables, trailer lights, placed equipment, the warehouse worker, traffic and hiding the rings at the trailer work again – SCS changed vehicle data and the model functions
- Bunk: wasn't offered if you stayed in the truck after loading without getting out first
- Controller in the truck: the action button only worked for getting out – now also for the driver card, passenger seat and bunk (and the game no longer sees it, e.g. as the hazard lights)

### Note

- In 1.62 SCS rebuilt the gas station display: the fuel cap there follows the distance to the pump again

## 1.2.1

**Echte Schatten für die Ausrüstung, Suche im Menü und Lenkzeiten über das Spielende hinaus.**

### Neu

- Aufgestellte Ausrüstung wirft echte Sonnenschatten wie die Objekte des Spiels – jedes Stuhlbein, jede Strebe der Arbeitsleuchte, mit Schatten auf sich selbst (ETS2 und ATS)
- Suchfeld im Menü: Begriff eingeben (z. B. „Gurt“), Treffer aus allen Seiten, ein Klick führt direkt zur Zeile
- Lenkzeit: Fahrtenschreiber bzw. ELD werden je Profil gespeichert – die Karte bleibt nach einem Neustart gesteckt. Neu auf dem Ausdruck der Wochenwert (ETS2: 56 h Lenkzeit in 7 Tagen, ATS: 70 h Dienst in 8 Tagen), nach 45 bzw. 34 Stunden Ruhe beginnt er neu
- Führerschein: Erwerbsdatum optional selbst eintragen (ETS2 Pkw und Lkw, ATS „CDL seit“), leer bleibt es automatisch
- Probeton: Nach dem Verstellen einer Lautstärke ist sie einmal zu hören

### Verbessert

- Lautstärken einheitlich: 100 % ist die Standard-Lautstärke
- Geburtsdatum in jeder üblichen Schreibweise (z. B. 07.07.2000 auch in ATS)
- Einstellungen, Papiere, Ausrüstung und Fahrtenschreiber werden so gespeichert, dass ein Absturz beim Speichern nichts mehr kaputt macht
- Verkehr: Hupen, die es im Spiel nicht gibt, werden übersprungen – Autos hupen nicht mehr stumm

### Behoben

- Ein- und Aussteigen mit offener Konsole oder einem anderen Fenster vorne: Die Kamera blieb hängen, man steckte in der freien Kamera fest. Jetzt wartet BeyondCab, versucht es erneut und läuft notfalls zu Fuß weiter
- Getipptes in der Konsole zählte als Laufen und Aktionstaste
- Zacken an Tankbeleg, Tacho-Ausdruck und den anderen Zetteln ragten über das Papier
- ATS: beim ELD-Protokoll stand „Polizei“ statt „DOT“

---

**Real shadows for your equipment, search in the menu and driving times that survive a restart.**

### New

- Placed equipment casts real sun shadows like the game's own objects – every chair leg and every strut of the work light, including shadows on itself (ETS2 and ATS)
- Search box in the menu: type a word (e.g. "belt"), results from all pages, one click takes you straight to the row
- Driving time: tachograph and ELD are saved per profile – the card stays inserted after a restart. The printout now shows the weekly total (ETS2: 56 h driving in 7 days, ATS: 70 h on duty in 8 days), which starts over after 45 or 34 hours of rest
- Driving licence: optionally enter when you got it (ETS2 car and truck, ATS "CDL since"); left empty it stays automatic
- Preview sound: after changing a volume you hear it once

### Improved

- Volumes are consistent: 100 % is the default volume
- Date of birth in any common format (e.g. 07.07.2000 in ATS too)
- Settings, papers, equipment and tachograph are saved so that a crash while saving no longer breaks anything
- Traffic: horns that don't exist in the game are skipped – cars no longer honk silently

### Fixed

- Getting in and out with the console or another window open: the camera got stuck and you were left in the free camera. BeyondCab now waits, tries again and if needed lets you keep walking
- Typing in the console counted as walking and the action key
- The torn edges of fuel receipts, tacho printouts and other slips stuck out past the paper
- ATS: the ELD record said "police" instead of "DOT"

## 1.2.0

**Führerschein, Bußgeldbescheide, Gurt und neue Ausrüstung** – dazu eine neue Papiermappe und Modelle, die aussehen wie die Deko des Spiels.

### Neu

- Führerschein (ETS2) bzw. CDL (ATS) mit eigenen Daten und Foto (Profilbild des Spielprofils oder eigenes Bild): Klassen, ADR-Bescheinigung mit Tankkurs, Code 95; in ATS CDL-Klasse, Endorsements und DOT Medical Card – einstellbar unter Papiere › Führerschein
- Prüfungen: Die Polizei prüft bei jeder Kontrolle Klasse und Nachweise, der Blitzer meldet eine fehlende Fahrerlaubnis per Brief, der Verlader gibt ohne gültige ADR-Bescheinigung bzw. Hazmat-Endorsement keine Gefahrgut-Papiere heraus, an Wiegestationen in ATS prüft der DOT-Beamte CDL und Medical Card
- Prüfkarte oben rechts: beim Annehmen eines Auftrags (bei Gefahrgut immer) und wenn der Verlader prüft – was der Auftrag verlangt, mit Haken, Ausrufezeichen oder Kreuz
- Ablaufdaten: ADR-Bescheinigung, Code 95 und Medical Card laufen ab – Erinnerung eine Woche vorher, Verlängern im Menü
- Bußgeldbescheide nach jeder Kontrolle und einige Stunden nach dem Blitzer: in Deutschland nach OWiG mit Gebühr und Auslagen, im Ausland mit Titel in der Landessprache, in ATS als Traffic Citation – die letzten 20 bleiben gespeichert, im Menü unter Papiere und als PDF
- Anschnallen (abschaltbar): Gurt mit J; ohne Gurt ab 25 km/h Warnleuchte und Gong in Intervallen wie im Auto (Lautstärke einstellbar), die Polizei kassiert 30 € bzw. 50 $
- Papiermappe mit Fächern (Auftrag, Unterwegs, Ausweis und Bescheide): Zahl öffnet ein Fach, dann ein Blatt, P geht zurück
- Papiere auch im stehenden Truck bzw. Auto ansehen (P blättert durch); Größe der Papiere einstellbar, zu Fuß und im Fahrzeug getrennt
- Führerschein-Seite im Menü mit Unterseiten (Übersicht, Daten, Klassen, Nachweise): Vorschau der Karte, per Klick groß; Klassen als Kacheln mit Sinnbild; Land bzw. Bundesstaat aus einer Liste; Nachweise mit Gültigkeit und Verlängern in einer Zeile; in ATS erklärt die CDL-Seite jede Klasse und jedes Endorsement
- Frachtbrief bzw. Bill of Lading: deine Firma aus dem Spielprofil (oder ein eigener Name) als Frachtführer, dazu der Fahrername (abschaltbar) – unterschrieben wird als Fahrer
- Papiere als PDF speichern: Frachtbriefe, Tankbelege und Bescheide (Menü › Papiere)
- Erste-Hilfe-Kasten im Staukasten – in ETS2 bei Kontrollen Pflicht
- Arbeitsleuchte: LED-Strahler mit Akku auf einem Dreibein, leuchtet wirklich, an- und ausschaltbar
- Taschenlampe: SOS-Modus (blinkt im Morsetakt), und du wählst, welche Modi beim Halten durchgeschaltet werden
- Ladungssicherung bei der Abfahrtskontrolle je nach Aufbau: Spanngurte, Ketten, Radgurte, Rungen, Twistlocks, Plane, Domdeckel
- Automatische Updates: BeyondCab sucht beim Start nach einer neuen Version und installiert sie auf Wunsch (Menü › Allgemein › Updates)
- Einführung: neue Schritte, in denen du Führerschein bzw. CDL gleich einstellst und Kontrollen, Bescheide und Gurt an- oder abschaltest

### Verbessert

- Staukasten neu: Kacheln mit Symbol, wie viele im Kasten und wie viele draußen stehen
- Eigene Modelle wie die Deko des Spiels: weiche Schattierung in Ecken und Kanten, kaum noch Plastik-Glanz, ruhigere Texturen
- Road Trip: statt eines Klemmbretts liegt die echte Sendung (Umschlag, Aktenkoffer, Paket) neben Absender bzw. Empfänger
- ATS: Begriffe wie in den USA (Bill of Lading, Scale Ticket, Citation, ELD) auch in den Meldungen
- Menü: Pfeile zu Truck, Auflieger und Mitarbeiter als eigener Abschnitt „Wegweiser“, alle Lautstärken unter Geräusche, Auswahllisten mit Kürzel und Namen

### Behoben

- Tasten (Aktion, Taschenlampe, Funkschlüssel, Schnellwahl, Zahlen, PIN am Terminal) reagierten auch, wenn ein anderes Fenster vorne war; Alt+Tab öffnete das Schnellwahl-Rad
- Nach dem Laden eines Spielstands galt der Truck teils noch als abgeschlossen
- Abkoppeln ohne Feststellbremse: Die Bremse, die BeyondCab gezogen hatte, wurde gelöst, während man noch draußen stand
- Road Trip im Auto: Meldung „nicht am ELD angemeldet“, Lkw-Ausrüstung bei der Kontrolle verlangt, Meldungen auf Englisch teils deutsch
- ATS: Hinweis auf schriftliche Weisungen (ADR), die es dort nicht gibt
- Taschenlampe: Lichtkegel schwenkte nach dem Einschalten aus der alten Richtung heran
- Plombe lag bei manchen Aufliegern im Aufbau statt an den Türen
- An Wiegestationen bzw. Kontrollstellen wurde man bei längerem Stehen alle 2 Spielstunden erneut kontrolliert
- Feuerlöscher: Spalt zwischen Standring und Behälter

---

**Driving licence, fine notices, seatbelt and new equipment** – plus a new paper folder and models that look like the game's own decorations.

### New

- Driving licence (ETS2) or CDL (ATS) with your own data and photo (your game profile picture or your own image): classes, ADR certificate with tank course, code 95; in ATS CDL class, endorsements and DOT medical card – set under Papers › Licence
- Checks: police check your class and certificates at every stop, speed cameras report a missing licence by letter, the shipper hands out no dangerous goods papers without a valid ADR certificate or hazmat endorsement, at ATS weigh stations the DOT officer checks CDL and medical card
- Check card at the top right: when you accept a job (always with dangerous goods) and when the shipper checks – what the job requires, with tick, exclamation mark or cross
- Expiry dates: ADR certificate, code 95 and medical card expire – reminder a week before, renew in the menu
- Notices of fine after every check and a few hours after a speed camera: in Germany under the OWiG with fee and expenses, abroad with the title in the local language, in ATS as a traffic citation – the last 20 are kept, in the menu under Papers and as PDF
- Seatbelt (optional): buckle up with J; without it, above 25 km/h a warning light and a chime in intervals like in a car (volume adjustable), the police charge €30 or $50
- Paper folder with sections (Job, On the road, Licence and fines): a number opens a section, then a sheet, P goes back
- View papers while the truck or car is standing (P pages through); paper size adjustable, separately on foot and in the vehicle
- Licence page in the menu with sub-pages (overview, details, classes, certificates): card preview, click to view it large; classes as tiles with symbols; country or state from a list; certificates with validity and renewal in one row; in ATS the CDL page explains every class and endorsement
- Consignment note or bill of lading: your company from the game profile (or a name of your own) as the carrier, plus the driver's name (optional) – you sign as the driver
- Save papers as PDF: consignment notes, fuel receipts and notices (menu › Papers)
- First aid kit in the storage box – required at checks in ETS2
- Work light: battery LED floodlight on a tripod, really lights up, can be switched on and off
- Flashlight: SOS mode (blinks in Morse rhythm), and you choose which modes holding the key cycles through
- Load securing at the departure check depending on the body: straps, chains, wheel straps, stakes, twistlocks, tarp, dome lids
- Automatic updates: BeyondCab checks for a new version at start and installs it if you want (menu › General › Updates)
- Introduction: new steps to set up your licence or CDL right away and to switch checks, notices and seatbelt on or off

### Improved

- New storage box: tiles with icon, how many are in the box and how many are out
- Own models like the game's decorations: soft shading in corners and edges, hardly any plastic shine, calmer textures
- Road Trip: instead of a clipboard the real parcel (envelope, briefcase, box) lies next to the sender or recipient
- ATS: US terms (bill of lading, scale ticket, citation, ELD) in the messages too
- Menu: pointers to truck, trailer and worker in their own "Pointers" section, all volumes under Sounds, pick lists with code and name

### Fixed

- Keys (action, flashlight, remote key, quick menu, numbers, PIN at the terminal) also reacted while another window was in front; Alt+Tab opened the quick menu
- After loading a save the truck sometimes still counted as locked
- Uncoupling without the parking brake: the brake BeyondCab had applied was released while you were still outside
- Road Trip in a car: "not logged in to the ELD" message, truck equipment demanded at checks, some English messages partly German
- ATS: hint about instructions in writing (ADR), which don't exist there
- Flashlight: the beam swung in from the old direction after switching on
- On some trailers the seal sat inside the body instead of at the doors
- At weigh stations and inspection points you were checked again every 2 game hours if you stayed there
- Fire extinguisher: gap between the base ring and the cylinder


## 1.1.0

**ETS2 Walk heißt jetzt BeyondCab** und läuft auch in American Truck Simulator. Das Setup löst die alte Installation ab, Einstellungen und Papiere werden übernommen.

### Neu

- American Truck Simulator 1.61: alles, was es in ETS2 gibt – Aussteigen, Laufen, Kuppeln, Tanken, Papiere, Ausrüstung
- US-Papiere in ATS: Bill of Lading (mit HAZMAT-Kennzeichnung nach 49 CFR), Tankbeleg in Gallonen und Dollar, ELD statt Fahrerkarte, DOT-Kontrolle mit drei Warndreiecken und Feuerlöscher, Pause nach 8 h (Hours of Service)
- Road Trip (ATS): Sendung beim Absender abholen und den Lieferschein unterschreiben, auf den Beifahrersitz legen, am Ziel dem Empfänger übergeben – der Auftrag wird danach automatisch abgeschlossen. Die Sendung ist erst sichtbar, wenn sie im Auto liegt
- Hydraulische Stützen (z. B. Autotransporter): eigene Schritte und Geräusche statt Kurbeln
- Tore und Schranken öffnen sich, wenn du zu Fuß davor stehst (ETS2)
- Neues Logo und neue Symbole im Menü

### Verbessert

- Eigene Figuren (Mitarbeiter, Absender, Empfänger) und aufgestellte Gegenstände werfen jetzt auch zu Fuß Schatten
- Meldungen ersetzen sich sofort, statt sich anzustellen; im Auto steht „Auto“ statt „Truck“
- Funkschlüssel: Fenster fahren beim Abschließen ganz hoch bzw. runter
- „Kuppeln hängt fest?“: Knopf in den Einstellungen setzt den Ablauf am Anhänger zurück

---

**ETS2 Walk is now called BeyondCab** and also runs in American Truck Simulator. The setup replaces the old installation; settings and papers are kept.

### New

- American Truck Simulator 1.61: everything ETS2 has – getting out, walking, coupling, refuelling, papers, equipment
- US papers in ATS: Bill of Lading (with HAZMAT marking per 49 CFR), fuel receipt in gallons and dollars, ELD instead of a driver card, DOT inspection with three warning triangles and a fire extinguisher, break after 8 h (Hours of Service)
- Road Trip (ATS): pick up the parcel from the sender and sign the delivery note, put it on the passenger seat, hand it over to the recipient at the destination – the job then completes by itself. The parcel only shows up once it is in the car
- Hydraulic landing gear (e.g. car transporters): own steps and sounds instead of cranking
- Gates and barriers open when you stand in front of them on foot (ETS2)
- New logo and new icons in the menu

### Improved

- Own figures (worker, sender, recipient) and placed items now cast shadows while you walk
- Messages replace each other at once instead of queueing; in a car it says “car” instead of “truck”
- Remote key: windows now go fully up or down when locking
- “Coupling stuck?”: a button in the settings resets the trailer steps

## 1.0.3

### Neu

- Feuerlöscher im Staukasten: eigenes 3D-Modell (6-kg-Pulverlöscher mit Etikett, Manometer und Schlauch), Pflicht bei Gefahrgut
- Temperaturprotokoll am Kühlaggregat ausdrucken: Messwerte und Kurve seit dem Abholen, liegt in der Papiermappe
- Tagesausdruck am Fahrtenschreiber (oben in der Dachkonsole): Lenk-, Pausen-, Arbeits- und Ruhezeiten der letzten 24 Stunden
- Polizeikontrollen wie im Spiel: Hält dich die Polizei an (zu schnell, Rotlicht, ohne Licht …), prüft sie Frachtbrief, Fahrerkarte und bei Gefahrgut Keil, Warnzeichen und Feuerlöscher und druckt den Tagesausdruck. Blitzer prüfen nichts. Die zufälligen Straßenkontrollen gibt es nicht mehr

### Verbessert

- Taschenlampe in der Hand: neues, genaueres Modell mit Kühlrippen, Reflektor und gerändeltem Griff

---

### New

- Fire extinguisher in the storage box: own 3D model (6 kg powder extinguisher with label, gauge and hose), required for dangerous goods
- Print the temperature record at the reefer unit: readings and curve since pickup, kept in the paper folder
- Daily printout at the tachograph (overhead console): driving, break, work and rest times of the last 24 hours
- Police checks like in the game: when the police stops you (speeding, red light, no lights …), they check the consignment note, driver card and, with dangerous goods, chock, warning signs and fire extinguisher, and print the daily printout. Speed cameras check nothing. The random roadside checks are gone

### Improved

- Flashlight in your hand: new, more detailed model with cooling fins, reflector and knurled grip

## 1.0.2

### Aufträge und Papiere

- Lager-Mitarbeiter mit Warnweste neben dem Auflieger: gibt dir den CMR-Frachtbrief beim Abholen, nimmt ihn am Ziel entgegen und gibt ihn nach dem Entladen quittiert zurück
- Frachtbrief wie der echte: Durchschreibesatz in den echten Farben, Feld 23 selbst mit der Maus unterschreiben und stempeln, Lupe mit der rechten Maustaste; „Parken überspringen“ zählt wie die Übergabe
- Plombe am Heck prüfen (beim Absender und am Ziel), Nummer steht auf dem Frachtbrief
- Eigener Auflieger: Keile an der Rampe, Beladung abwarten, Verladeschein mit Ladungssicherung unterschreiben, danach wird verplombt
- Palettentausch auf dem Frachtbrief: leere Paletten zurück oder Palettenschein
- Wiegeschein bei Tank, Silo und Schüttgut
- Gefahrgut (ADR): UN-Nummer mit Menge auf dem Frachtbrief, Schriftliche Weisungen als echter 4-Seiten-Vordruck mit den echten Gefahrzetteln (Klick blättert)
- Papiermappe auf P: alle Blätter auf einen Blick, Zahl öffnet
- Straßenkontrollen mit Bußgeld: ohne Frachtbrief, bei Gefahrgut ohne Keil und Warnzeichen an Bord, ohne Fahrerkarte
- Menü → Papiere: die letzten 20 Frachtbriefe und 30 Tankbelege, je Profil gespeichert
- Pfeile zum Auflieger und zum Mitarbeiter (abschaltbar)

### Truck und Unterwegs

- Fahrerkarte und Lenkzeit (optional): Karte im Fahrtenschreiber oben in der Dachkonsole stecken, Lenk- und Ruhezeit oben rechts
- Tanken wie in echt: Tankdeckel, an der Säule mit Tankkarte und PIN zahlen, auf Wunsch Kilometerstand, Zapfsäulen-Anzeige und Tankbeleg; bei zwei Tanks ein Beleg
- Kühlauflieger: Kühlgerät als Punkt der Abfahrtskontrolle, mit Anzeige
- Schnellwahl-Rad (Tab halten): Papiere, Taschenlampe, Lampen-Modus, Truck ab-/aufschließen, Ausrüstung, zurück zum Truck
- Funkschlüssel wie ein echter: kurz drücken schließt ab oder auf, am Truck halten fährt die Fenster, weit weg halten findet den Truck (blinkt, hupt, Pfeil)
- Staukasten mit Warndreieck, Unterlegkeilen und Campingstuhl; Keile rasten an den Rädern ein, bei Aufträgen liegen zwei am Auflieger
- Beifahrersitz auch ohne Feststellbremse, auf Wunsch während der Fahrt

### Menü und Bedienung

- Neues Menü wie die Einstellungen am Handy, mit Anleitungen „So funktioniert's“ und einer Einführung beim ersten Start (Allgemein › Hilfe)
- Neuigkeiten jeder Version im Menü unter Allgemein
- Alle Tasten frei belegbar, doppelt belegte werden markiert; Menü mit Strg+F7
- Controller: Y Papiermappe, Steuerkreuz hoch Schnellwahl, Steuerkreuz öffnet Blätter, B legt weg, A blättert, LT Zoom
- Taschenlampe in der Hand sichtbar, Modi Normal, Breit, Weit und Eigen (Feineinstellung)
- Zoom mit der rechten Maustaste, Stärke einstellbar
- Meldungen erscheinen in der Meldungsbox des Spiels; Spiel-Hinweise an der Zapfsäule und beim Kuppeln werden ausgeblendet
- Einstellungen exportieren und importieren
- Neues Setup im Stil des Menüs, kann das Spiel danach gleich starten

### Behoben

- Liege in der Schlafkabine ging nicht, wenn etwas direkt neben dem Truck stand
- Neu belegte Taschenlampen-Taste ging nach dem Neustart verloren
- Pfeiltasten und rechte Strg gehen jetzt auch als Aktions-, Lampen- und Funkschlüssel-Taste; ungültige Werte in der ini werden korrigiert

---

### Jobs and paperwork

- Warehouse worker in a hi-vis vest next to the trailer: hands you the CMR consignment note at pickup, takes it at the destination and gives it back signed after unloading
- Consignment note like the real one: carbon set in the real colours, sign field 23 yourself with the mouse and stamp it, magnifier on the right mouse button; "Skip parking" counts as handing it over
- Check the seal at the rear (at the sender and at the destination), its number is on the consignment note
- Your own trailer: chocks at the dock, wait for loading, sign the loading slip with load securing, then it gets sealed
- Pallet exchange on the consignment note: empty pallets back or a pallet slip
- Weighing ticket for tank, silo and bulk cargo
- Dangerous goods (ADR): UN number with quantity on the consignment note, instructions in writing as the real 4-page form with the real danger labels (click turns the page)
- Paper folder on P: every sheet at a glance, a number opens it
- Roadside checks with fines: no consignment note, no chock and warning signs on board with dangerous goods, no driver card
- Menu → Papers: the last 20 consignment notes and 30 fuel receipts, saved per profile
- Arrows to the trailer and the worker (can be turned off)

### Truck and on the road

- Driver card and driving time (optional): insert the card into the tachograph in the overhead console, driving and rest time at the top right
- Refuelling like the real thing: fuel cap, pay at the pump with fuel card and PIN, optionally the odometer, pump display and fuel receipt; one receipt for two tanks
- Reefers: refrigeration unit as a walkaround check point, with its display
- Quick menu wheel (hold Tab): papers, flashlight, light mode, lock/unlock the truck, equipment, back to the truck
- Remote key like a real one: tap to lock or unlock, hold at the truck for the windows, hold far away to find the truck (flashes, honks, arrow)
- Storage box with warning triangle, wheel chocks and camping chair; chocks snap to the wheels, with jobs two sit at the trailer
- Passenger seat also without the parking brake, optionally while driving

### Menu and controls

- New menu like the settings on a phone, with "How it works" guides and an introduction on first start (General › Help)
- What's new in each version in the menu under General
- Every key can be rebound, keys used twice are marked; menu on Ctrl+F7
- Controller: Y paper folder, d-pad up quick menu, d-pad opens sheets, B puts away, A turns pages, LT zoom
- Flashlight visible in your hand, modes normal, wide, far and custom (fine tuning)
- Zoom with the right mouse button, adjustable strength
- Messages appear in the game's notification box; game hints at the fuel pump and when coupling are hidden
- Export and import settings
- New setup in the style of the menu, can start the game right after

### Fixed

- The bunk in the sleeper cab could not be used with something right next to the truck
- A rebound flashlight key was lost after restarting
- Arrow keys and right Ctrl now also work as action, flashlight and remote key; invalid values in the ini are corrected

## 1.0.1

**Erste Veröffentlichung**

- Laufen in der Ich-Sicht mit Physik-Boden, Kollision, Schritten je Untergrund und Verkehr, der vor dir hält
- Beifahrersitz und Bett in Schlafkabinen, Schlafen über den Schlaf-Dialog des Spiels
- Auflieger von Hand ab- und ankuppeln mit Checkliste, Schlepptest und optionalen Zusatzschritten
- Abfahrtskontrolle, Tanken an der Zapfsäule, Funkschlüssel mit Fenstern und Follow-me-home
- Warnleuchten und Pylonen aus dem Staukasten, die umkippen, wenn ein Fahrzeug dagegen fährt
- Pause auf Bänken, Taschenlampe, Controller-Unterstützung, Menü auf Deutsch und Englisch
- Setup mit Deinstallation; Einstellungen und Daten in `Dokumente\Euro Truck Simulator 2\ETS2 Walk`

---

**First release**

- First-person walking with physics ground, collision, surface-dependent footsteps and traffic that stops for you
- Passenger seat and bed in sleeper cabs, sleeping through the game's sleep dialog
- Uncouple and couple the trailer by hand with a checklist, tug test and optional extra steps
- Walkaround check, refuelling at the pump, remote key with windows and follow-me-home
- Warning lights and traffic cones from the storage box that tip over when a vehicle hits them
- Breaks on benches, flashlight, controller support, menu in German and English
- Setup with uninstaller; settings and data in `Documents\Euro Truck Simulator 2\ETS2 Walk`
