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

## Troubleshooting

# Google Login

Voraussetzung: man ist bei Google eingeloggt

Google API Console: https://console.developers.google.com

Die weitere Bedienung ist etwas schwieriger als bei Facebook, aber so ähnlich.
