# Projekt: anabelfankemodel.com – Portfolio-Website

Diese Datei fasst alles zusammen, was im Chat besprochen wurde, damit Claude Code den vollen Stand kennt.
Antworten an Anabel bitte immer **auf Deutsch**.

## Ziel
- Einfache Portfolio-Seite mit Bildern, für **Direktbuchungen** (Produktionen, Art Buyer, Kunden).
- Wird in Anabels Weihnachtsmail an Produktionen und Art Buyer verlinkt (die Mail an Agenturen läuft separat).
- **Keine Agenturliste** auf der Seite, nur der Hinweis „Agenturvertretung auf Anfrage“.
- Vorbild für die Funktionen: hueseyinsezgin.kinsta.cloud (Kundenliste, Anfrageformular, Sedcard-Builder mit PDF, Ablauf, FAQ, Showreel, Footer-Links).

## Technik
- Statische Seite: `index.html` (CSS und JS inline) lädt alle Inhalte aus `content/site.json`.
- Hosting geplant auf **Netlify**:
  - Netlify Forms: Das Formular `anfrage` schickt Anfragen per E-Mail an Anabel.
  - Admin-Login über GitHub (Decap-Backend `github`, OAuth-Provider in Netlify). Netlify Identity wird nicht mehr genutzt.
  - Netlify Image CDN (`/.netlify/images?...`) wird nur auf netlify.app oder anabelfankemodel.com genutzt.
- **Visueller Editor** unter `/admin/visuell.html`: Seite wie im Original, Bilder per Drag & Drop zwischen Bereichen verschieben, hochladen (automatisch verkleinert), veröffentlichen per GitHub-API mit dem Login aus dem Admin. Für Texte, Videos, Job-Titel und Themen bleibt `/admin`.
- **Admin-Bereich** unter `/admin` (rechts eine eigene Übersicht aller Bereiche mit nummerierten Bildern, siehe `admin/index.html`) (Decap CMS, `admin/config.yml`): Anabel kann dort selbst Bilder hochladen und sortieren und Kunden, Jobs, Eckdaten und den Showreel-Link pflegen. Gespeichert wird direkt als Commit in dieses Repo.
- Bilder liegen in `img/` und sind auf etwa 1000×1500 px verkleinert (Querformat 1400 px breit), JPEG-Qualität 80.
- Außerhalb von Netlify fällt das Formular auf mailto:hello@anabelfanke.com zurück.

## Domains
- **anabelfankemodel.com** ist die Model-Website (dieses Repo).
- **anabelfanke.com** ist Anabels Yoga- und Pilates-Website. Der Footer-Link „Coaching · Yoga & Pilates“ führt dorthin (1:1 Coachings, auch mit Yoga und Pilates).
- E-Mail bleibt hello@anabelfanke.com.

## Eckdaten (Stand Chat)
- Größe 172 cm · Konfektion 36 · Schuhe 39
- Haare Braun · Augen Grün-blau
- Spielalter 25–40
- Sprachen: Deutsch, Englisch, Spanisch (gut)
- Dialekt: Schwäbisch
- Führerschein: Klasse B
- Wohnmöglichkeiten: Köln, Berlin, Stuttgart, München, Augsburg
- Special Skills: Yoga, Fußball, Pilates
- Base: Deutschland & Portugal, weltweit buchbar (Schweiz und Kolumbien bewusst weggelassen, war zu viel)
- Instagram: @anabelfanke

## Kunden – Regeln
- In die große Kundenliste kommen alle Kunden, für die sie je gearbeitet hat, in unterschiedlichen Größen.
- **Porsche und Mercedes-Benz** dürfen beide in der großen Kundenliste stehen (Mercedes mit Bildern vom Winter-Shooting). In der **Job-Tabelle 2026** steht nur einer von beiden (aktuell **Porsche**).
- **Bosch und Kärcher** dürfen beide in der großen Kundenliste stehen (beide nicht von 2026, Anabel sieht in den Jobs jeweils anders aus). Bosch hat den Werbefilm Zamo Laser-Entfernungsmesser (YouTube eoEcesqLA-k) und den Akku-Tacker-Spot TWEO (YouTube HABd5PqjMiI). Kärcher hat einen Werbespot (YouTube dRa7pgjaNJc). Bosch und Kärcher sollen in der Kundenliste und bei den Filmen **nicht nebeneinander** stehen (Bosch steht deshalb weiter hinten nach SSB Stuttgart).
- Die Job-Tabelle „Aktuelle Jobs 2026“ ist **ausgeblendet** (Anabels Wunsch, `jobs` in site.json ist leer). Sobald dort im Admin wieder Jobs eingetragen werden, erscheint sie automatisch.
- Geberit kam über Vida Models.

Aktuelle Kundenliste: Porsche, Kloster Kitchen, Lidl, Mercedes-Benz, Schöffel, The Female Company, Barilla, Kübler, VAYA Resorts, Kärcher, Josef Seibel, Waschbär, UBS, BLACKROLL, PP Berlin, Geberit, Speidel, Ochsner Sport, Schüller Küchen, MINI, Pfister, moor&mehr Bio-Kurhotel, Schindler, Hoffmann Eyewear, SSB Stuttgart, Bosch, Bacana Play (Portugal), RadKULTUR, Baselland Transport.

Frühere Jobs 2026 (vor dem Ausblenden): Porsche (PAG Classic Certified), Kübler Workwear (Kampagne VIZION), Baselland Transport (Imagebilder), moor&mehr Bio-Kurhotel, Ochsner Sport, Pfister Möbel (Film), PP Berlin (Video und Foto für Taschen), SSB Stuttgarter Straßenbahnen (Kampagne).

Kampagnenbild: UBS × Locarno Film Festival.

## Kunden anklickbar
- Jeder Kunde kann im Admin optional einen Job-Titel, Bilder und Videos (YouTube- oder Vimeo-Links) bekommen. Dann wird er auf der Seite anklickbar und öffnet ein Fenster mit dem Material.
- In der Job-Tabelle 2026 wird ein Eintrag anklickbar, wenn das erste Wort zum Kunden passt (z. B. „Kübler Workwear“ → „Kübler“).
- Videos nicht als Datei hochladen (zu groß für das Repo), sondern auf YouTube oder Vimeo (gern „nicht gelistet“) und den Link eintragen. Vimeo-Links mit Privat-Hash (`?h=…` oder `vimeo.com/ID/HASH`) und kompletter `<iframe>`-Einbettungscode funktionieren auch.
- Vimeo-Einbettungen zeigten im Dezember 2026 bei Anabel überall „Es tut uns leid, wir haben ein kleines Problem“ (auch direkt im Player, trotz Öffentlich/Einbettbar). Deshalb liegen die Spots jetzt auf YouTube (nicht gelistet).
- Schöffel hat ein YouTube-Short (qeDdIQteaMU).
- VAYA Resorts hat den TV-Spot (YouTube AJLoZpH2mMc) und steht mit `film_top: true` (Admin: „Film ganz oben im Bereich Film zeigen“) als erster Film vor dem Aufklappen.
- Josef Seibel hat einen Werbespot (Vimeo 1254609981, noch nicht auf YouTube, YouTube-Link fehlt noch).

## Über mich
- Bereich „Über mich“ direkt nach dem Portfolio (Menüpunkt „Über mich“), großer Einstiegssatz in `about_lead` („Dein Gesicht für deine Marke.“), Text in `about` in site.json, im Admin als Textfeld bearbeitbar (Absätze mit Leerzeile trennen, leer = ausgeblendet). Darunter Link „Yoga, Pilates & Retreats: anabelfanke.com“.
- Inhalt nach Anabels Stichpunkten: warum sie gern vor der Kamera steht (neue Rollen, inspirierende Menschen, Kreativität, Vision des Kunden umsetzen und Gesicht des Prozesses sein); Professionalität, Natürlichkeit, Wandelbarkeit, Kunden buchen sie immer wieder; ausgebildete Physiotherapeutin; unterrichtet Yoga & Pilates; Retreats; kocht gern, Sport; reist gern; liebt die Natur, viel Zeit draußen (Satz zu Kindern und Tieren bewusst weggelassen, sie macht alles gern).

## Mit meiner Schwester Julia
- Bereich „Buch mich auch mit meiner Schwester Julia“ (Menü „Mit Julia“, `#schwester`) direkt **unter der Sedcard** (Anabels Wunsch), vor Werbefilm: gemeinsame Bilder in `sisters` in site.json: Anabel will **nur 6 Bilder** (aktuell julia-01, 02, 03, 04, 08, 07; insgesamt liegen julia-01…12 in `img/` zum Tauschen im visuellen Editor), Text: als Schwestern-Duo buchbar. Leer = ausgeblendet. Im visuellen Editor und im Admin pflegbar.
- Sedcard-Thema „Mit Julia“ (`schwestern`): die Julia-Bilder stehen in der Sedcard nur mit diesem Thema; Bilder, die nur dieses Thema haben, kommen nicht in den „Mix“. Themen-Chips ohne Bilder werden ausgeblendet.
- Sedcard-Themen kann Anabel im visuellen Editor direkt unter jedem Sedcard-Bild antippen (oder im Admin unter Sedcard-Bilder → Themen).

## Editorials & Werbefilm
- **Editorials:** eigener Bereich und Menüpunkt, mehrere Strecken mit Titel, Credits und Bildern (`editorials` in site.json). Anlegen und sortieren im visuellen Editor oder im Admin. Leer = ausgeblendet.
- **Werbefilm** (Menü „Film“, Bereich `#showreel`) steht weiter unten, nach der Sedcard (Anabels Wunsch, übersichtlicher). Oben optional das Showreel, darunter die ersten 2 Filme, der Rest hinter dem Knopf „Alle N Filme ansehen“ (lädt erst beim Aufklappen). Automatisch drin sind alle Videos, die bei Kunden hinterlegt sind (Titel = Kunde + Job), dazu `films` (Titel, Info, Link) aus dem Admin. Ohne Showreel und Filme ausgeblendet.
- Anabel macht auch Werbefilm und will dort mehr Videos zeigen; sie kümmert sich selbst um die Videos (Vimeo/YouTube).

## Bilder
- Titelbilder: 1 bis 4, Anabel entscheidet selbst. Aktuell **1 Titelbild**: dann stehen Name, Begrüßung (Handschrift) und „Model & Schauspielerin“ links, das Bild rechts (Handy: untereinander). Bei 2–4 Bildern Aufteilung im Admin wählbar: automatisch, alle gleich groß oder erstes groß.
- Begrüßung im Kopfbereich ist Anabels **Handschrift** (aus ihren Fotos nachgefahren als Vektorgrafik, dunkel eingefärbt): `img/hallo-de.svg` „Hallo, ich bin Anabel :) Schön, dass Du hier bist!“. In der englischen Version wird die Begrüßung ausgeblendet (Anabels Wunsch, die englische Handschrift gefiel ihr nicht).
- Portfolio-Raster füllt Lücken automatisch (`grid-auto-flow: dense`), damit z. B. am Handy neben einem breiten Bild kein Loch bleibt. Am besten geht die Bildanzahl in 2er- und 3er-Reihen auf (z. B. 12 oder 18 Hochformate).
- Seite ist immer hell/weiß (kein Dunkelmodus mehr, auch wenn das Handy im Dunkelmodus ist). Nur der Kontaktbereich unten ist bewusst dunkel.
- Es sollen nur die besten Bilder verwendet werden, mit Abwechslung (Studio, Beach, Sport, Commercial, Beauty).
- Weitere Bilder und Polas kommen noch.

## Offene Punkte
1. Netlify: Seite ist importiert (anabelfankemodel.netlify.app, noch privat). Erledigt: GitHub-OAuth-App, Admin-Login, Formular-Erkennung eingeschaltet. Offen: Mail-Benachrichtigung für das Formular `anfrage` an hello@anabelfanke.com, Seite öffentlich schalten („Make public“). Netlify-Team ist auf einen bezahlten Plan hochgestuft (das Gratis-Guthaben war durch viele einzelne Veröffentlichungen aufgebraucht). Jeder Commit auf main ist eine Veröffentlichung und kostet Guthaben, deshalb Änderungen gebündelt in wenigen Commits veröffentlichen.
2. Domain anabelfankemodel.com kaufen und mit Netlify verbinden, danach in admin/config.yml site_url und display_url von anabelfankemodel.netlify.app auf anabelfankemodel.com umstellen.
3. ~~Impressum~~ erledigt: Anschrift und USt-IdNr. DE451103891 eingetragen.
4. ~~Datenschutzerklärung~~ erledigt: Text aus Anabels eigenem eRecht24-Generator (aufklappbar unter Impressum). Ergänzt um Anfrageformular (Netlify Forms), Anfrage per E-Mail, SSL und lokale Schriften. Entfernt: Instagram-Plugin (nur Link), Analyse-Hinweis, Telefon-Platzhalter. Vimeo wird mit `dnt=1` eingebunden, YouTube über youtube-nocookie. Schriften liegen in `fonts/`. Bei neuen Diensten (z. B. Analytics, Instagram-Einbettung) Datenschutzerklärung anpassen.
5. ~~Footer-Links~~ erledigt: Filmmakers und IMDb entfernt (Anabel ist dort nicht), Coaching verlinkt auf anabelfanke.com.
6. Showreel-Link (Anabel schneidet es selbst). Solange das Feld leer ist, sind der Bereich und der Menüpunkt ausgeblendet; sie kann den Link später im Admin eintragen.
7. Weitere Fotos und Polas, ggf. mit Fotografen-Credits (z. B. Dennis Rethers).
8. ~~Sprachumschalter DE/EN~~ eingebaut: Knopf „DE | EN“ oben rechts. Sprache per `?lang=en`, gespeichert im Browser, sonst nach Browsersprache (nicht Deutsch → Englisch). Statische Texte und Daten-Texte (Eckdaten, Job-Titel) werden über `content/en.json` übersetzt (Schlüssel = deutscher Text genau wie auf der Seite). Über mich auf Englisch: `about_lead_en` und `about_en` in site.json (Admin). Neue deutsche Texte immer auch in en.json eintragen. Impressum und Datenschutz bleiben deutsch.
9. Keine erfundenen Aussagen auf der Seite (z. B. keine Antwortzeit-Versprechen).
