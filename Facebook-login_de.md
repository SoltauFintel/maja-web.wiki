# Facebook Login

Voraussetzung: man ist bei Facebook eingeloggt

https://developers.facebook.com/

oben rechts "Meine Apps" > Neue App hinzufügen

Anzeigename: tankstellen

App-ID erstellen Button klicken

Dashboard

Dort steht nun die App-ID und der App-Geheimcode. Diese müssen als facebook.key und facebook.secret in die AppConfig.properties eingetragen werden.

Facebook Login

Gültige OAuth Redirect URIs: z.B. http://localhost:8080/ eintragen. Später wenn die Webapp im Internet ist, muss man auch die Webapp URL eintragen.

'Strict-Modus für Redirect URIs verwenden' ist deaktiviert

unten rechts nicht vergessen: Änderungen speichern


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

Dashboard. APIS und Dienste aktivieren. "Identity Toolkit API" suchen, auswählen und aktivieren.

Dashboard. APIS und Dienste aktivieren. "Google+ API" suchen, auswählen und aktivieren.

Dann am besten noch 1-2 Minuten warten.