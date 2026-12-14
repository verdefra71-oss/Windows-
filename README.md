# Gestione Preventivi BTS — Android

App Flutter esclusivamente per Android per la gestione di clienti, prodotti/servizi, preventivi, fatture, IVA, acconti, schede tecniche, relazioni tecniche e backup locali.

La data della fattura è modificabile sia durante la creazione sia durante la modifica: toccando il campo **Data fattura** si apre il calendario. La data scelta viene salvata nel database e riportata nel PDF.

## Creare l'APK con GitHub Actions

1. Carica il contenuto di questo progetto nel repository GitHub.
2. Apri la scheda **Actions**.
3. Seleziona **Build Gestione Preventivi - Android APK**.
4. Premi **Run workflow**.
5. Al termine apri l'artifact **Gestione-Preventivi-APK** e scarica `app-release.apk`.

Il workflow genera automaticamente i file della piattaforma Android, configura il permesso per le notifiche, crea l'icona, esegue `flutter analyze` e compila l'APK release.

## Note

- Non sono incluse build per Windows o iOS.
- Il database è locale sul dispositivo Android.
- Conserva periodicamente un backup esportato dall'app.
- Non rendere pubblico il repository se contiene firma, dati aziendali o backup.
