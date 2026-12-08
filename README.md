# Klarkasse – Updates

Dieses Repository enthält nur die Update-Dateien für die Windows-App **Klarkasse**, keinen Quellcode.

Jede Version liegt als Release vor, mit drei Dateien:

- `Klarkasse_<version>_x64-setup.exe` – Installer für Windows (x64)
- `Klarkasse_<version>_x64-setup.exe.sig` – Signatur des Installers
- `latest.json` – Angaben zur neuesten Version für die automatische Update-Suche der App

## So funktioniert das Update

Die App fragt beim Start (abschaltbar) oder auf Knopfdruck die `latest.json` der neuesten Version ab.
Dabei wird nur eine übliche Web-Anfrage gesendet, keine Finanzdaten.
Jeder Installer ist signiert. Passt die Signatur nicht, installiert die App nichts.

## Von Hand installieren

Den Installer der gewünschten Version unter „Releases“ herunterladen und ausführen.
Versionen vor 0.3.2 suchen noch nicht hier nach Updates: 0.3.2 dafür einmal von Hand installieren.
