# Google Login

Voraussetzung: man ist bei Google eingeloggt

Google API Console: https://console.developers.google.com

Oben links auf die Apps klicken. Plus Button. App-Name eingeben und bestätigen.

Oben links auf die Apps klicken. Die neue App in der Liste anklicken. Anmeldedaten erstellen > OAuth Client ID

Zustimmungsbildschirm konfigurieren. Produktname eingeben. Speichern.

Webanwendung auswählen. Name eingeben.

Autorisierte Weiterleitungs URL: http://localhost:{port}/google/callback

Autorisierte Weiterleitungs URL: http://{host}:{port}/google/callback

Erstellen.

Key und Secret werden nun angezeigt. Kopieren und in die AppConfig.properties eintragen.

Dashboard. APIS und Dienste aktivieren. "Google+ API" suchen, auswählen und aktivieren.

Dann am besten noch 1-2 Minuten warten.