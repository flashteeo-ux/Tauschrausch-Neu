# Release mit serverseitiger Anmeldung

Starte die Web-App über `npm start` mit Node.js 24 und konfiguriere die Variablen aus .env.example. Für Railway, Tests und Backup siehe [RELEASE.md](RELEASE.md). Die Startseite zeigt den Spot und die Werbematerialien. Unter /markt.html öffnet sich der Marktplatz.

Dieses Repository verwendet das neue Supabase-Projekt in Zürich (rkyptawpyqdamefpasjk). In Railway die Variablen aus .env.example setzen. In Supabase Auth die öffentliche Startadresse als Site URL sowie /markt.html derselben Domain als erlaubtes Weiterleitungsziel konfigurieren.

Die Fotos, Texte und Inserate im ausdrücklich aufgerufenen Demo-Modus sind Beispiele. Das neue Supabase-Projekt startet mit einer leeren Datenbank.
