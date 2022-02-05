# Setup and Contribution Information

Du hast einen Rechtschreibfehler gefunden oder möchtest mit einem weiteren Artikel zum YubiKey-Wiki beitragen? Dann bist du hier genau richtig!

## Kleine Fehler gefunden

Wenn du einen kleinen Fehler wie etwa einen Rechtschreibfehler gefunden hast, kannst du ganz einfach direkt auf GitHub einen Merge-Request vorschlagen.

Beispielsweise befindet sich auf der Hauptseite ein Fehler:

![Fehler][https://raw.githubusercontent.com/MisterUber/YubiKeyWiki/master/img/fehler.png]

Links oben ist zu sehen, dass es sich beim aktuellen File um _/docs/README.md_ handelt. Um nun eine Änderung vorzuschlagen, kannst Du links unten auf der Seite über einen Klick auf _master_ und _Homepage_ zum Sourcecode gelangen:

![Source][https://raw.githubusercontent.com/MisterUber/YubiKeyWiki/master/img/source.png]

Im Repository angekommen klickst Du Dich zum jeweiligen File durch und klonst das Projekt über einen Klick auf den kleinen Stift:

![Fork][https://raw.githubusercontent.com/MisterUber/YubiKeyWiki/master/img/fork.png]

Jetzt kannst du im Editor ganz einfach den Fehler ausbessern und die Änderung vorschlagen. Schreibe dazu noch einen kurzen Text, welcher Deine Änderung am besten beschreibt und schlage die Änderung vor:

![Änderungsvorschlag][https://raw.githubusercontent.com/MisterUber/YubiKeyWiki/master/img/aenderungsvorschlag.png]

Damit uns die Änderungen erreichen, musst du noch einen Pull-Request erstellen:

![Pull-Request][https://raw.githubusercontent.com/MisterUber/YubiKeyWiki/master/img/pull_request.png]

Das wars! Danke für deinen Beitrag zur Verbesserung unseres Wikis!

## Setup Arbeitsumgebung

Wenn Du ganze Seiten überarbeiten möchtest, dann empfehle ich das Aufsetzen der Arbeitumgebung. So kannst Du lokal Änderungen vornehmen und diese auch gleich ansehen.

Installation von RubyGems:  https://jekyllrb.com/docs/installation/#requirements

GitHub Repository auf lokales System klonen:
```
git clone https://github.com/MisterUber/YubiKeyWiki.git
```

Jetzt kannst Du lokal mit dem Projekt arbeiten. Um Änderungen sehen zu können musst Du nur im YubiKeyWiki-Ordner folgenden Befehl aufrufen:
```
bundle exec jekyll serve
```
Und schon kannst Du in dienem Browser unter http://localhost:4000/YubiKeyWiki deine Änderungen sehen.

Wenn du alles nach deinen Vorstellungen verändert hast kannst du einen Merge-Request machen.

Das wars! Danke für deinen Beitrag zur Verbesserung unseres Wikis!
