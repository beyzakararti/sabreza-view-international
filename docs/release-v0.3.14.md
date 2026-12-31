# Sabreza View International v0.3.14

2 December 2026 · Windows pre-release update

**[Download Android APK · Android APK’sını indir · Android-APK herunterladen](https://github.com/beyzakararti/sabreza-view-international/releases/download/v0.3.14/Sabreza-View-Android-v0.3.13-arm64.apk)**

Sabreza View International · **v0.3.13** · Android 7.0+ · ARM64 · 12.5 MiB · [SHA-256](https://github.com/beyzakararti/sabreza-view-international/releases/download/v0.3.14/Sabreza-View-Android-v0.3.13-arm64.apk.sha256)

This is the signed stable Android client from v0.3.13. The Windows pre-release and Wake helper have separate checksums in `SHA256SUMS.txt`. See `BUILD-INFO.json` for the Windows build from `b3b1288c436dbfdf124dab0510977722f1ce1c19`.

[English](#english) · [Deutsch](#deutsch) · [Türkçe](#turkce) · [Power setup](remote-power.md)

<a id="english"></a>
## English

The International source now includes the personal edition's remote power controls, saved Ethernet network profile, standalone authenticated Wake-on-LAN helper, Codex RPC recovery, timeout cleanup and notification-hook chaining fixes. Existing screen/input, terminals, files, sessions, metrics, notifications and security features remain available within their platform and access-mode limits. International retains its separate application identity, device-finding additions and explicit managed-access consent.

The ⏻ menu controls the connected Windows host. Shutdown/restart require authentication, an unlocked session, enabled remote control, confirmation and a cancellable 30-second delay. Authorization is checked again before the command executes. No forced closure of unsaved applications. Fleet screen control does not include a new per-machine power API.

Remote power-on needs separate hardware/network preparation: wired Ethernet, standby power, BIOS/NIC wake support and an always-on helper or suitable router. A full shutdown cannot be woken on every device. See the [complete setup](remote-power.md#english).

The supplied Sabreza View logo replaces the application icons and web branding. Device finding retains measurement time and accuracy; the browser/PWA offline page combines the last permitted location with the saved helper link and Ethernet details. Sharing is optional and is not live location tracking while the device is offline.

### Packages and verification

- New package: Windows x64 pre-release and standalone Wake helper ZIP. Desktop download mode remains **operator-managed**, with separate first-run consent, Decline and Disconnect. General installer terms do not enroll a device.
- macOS, Linux and Android stable packages remain **v0.3.13**. Their existing binaries are not relabeled as this update. The new native icon reaches each platform with a newly built package; Windows-hosted web UI can update independently of the phone APK.
- Windows installer includes the general installation-terms page. The build is unsigned; the logo is not a code-signing certificate and does not remove Windows security prompts.
- Automated validation: **124 Node tests passed**; actual browser UI exercised in English, German and Turkish with simulated power responses, including confirmation rejection, submission, cancellation and combined offline content. No browser exceptions. Translation-key checks passed.
- Automated tests do not prove physical Wake-on-LAN, cross-country latency, native installer upgrade/uninstall, real operator enrollment or every hardware configuration. A clean-machine installation and real two-device wake/reconnect check remain pending. This is a pre-release, not a fully hardware-validated stable release.

The three new power screenshots use actual application HTML/CSS/JavaScript with example network data and mocked connection status. They are interface checks, not footage of an actual remote power test.

<a id="deutsch"></a>
## Deutsch

International enthält jetzt die Energieoptionen, gespeicherte Ethernet-Profile, einen getrennten authentifizierten Wake-on-LAN-Helfer sowie Codex-RPC-, Zeitüberschreitungs- und Benachrichtigungs-Hook-Korrekturen der persönlichen Edition. Vorhandene Bildschirm-, Eingabe-, Terminal-, Datei-, Sitzungs-, Messwert- und Benachrichtigungsfunktionen bleiben im jeweiligen Plattform-/Berechtigungsrahmen bestehen. Eigene App-Identität, Gerätesuche und gesonderte Zustimmung bleiben erhalten.

Herunterfahren/Neustart gelten für den verbundenen Windows-Host: authentifizierte, entsperrte Sitzung, aktivierte Fernsteuerung, ausdrückliche Bestätigung und 30 Sekunden zum Abbrechen. Vor Ausführung wird die Berechtigung erneut geprüft. Ungespeicherte Anwendungen werden nicht zwangsweise geschlossen. Kein neuer Energiebefehl pro Flottengerät. Zum Einschalten sind Ethernet, Stromversorgung, passende Firmware/Netzwerkkarte und ein dauerhaft erreichbarer Helfer/Router erforderlich; [Anleitung](remote-power.md#deutsch).

Neues Sabreza-View-Logo und kombinierte Browser-Offlineseite für letzten freigegebenen Standort, Helfer-Link und Netzwerkprofil. Neue Pakete: Windows-x64-Vorabversion und Helfer-ZIP. macOS, Linux und Android bleiben bei v0.3.13. Die Windows-Installation enthält allgemeine Bedingungen; Fernzugriff benötigt weiterhin separate Zustimmung mit Ablehnung und Trennung. Das Logo ersetzt keine Codesignatur; Windows kann weiterhin warnen.

124 automatisierte Node-Tests und Browserprüfungen in drei Sprachen bestanden. Die Power-Antworten und Screenshot-Daten sind simuliert. Echte Hardware-Wake-Tests, Neuinstallation/Upgrade/Deinstallation und vollständige Zwei-Geräte-Prüfung stehen aus; deshalb Vorabversion.

<a id="turkce"></a>
## Türkçe

Kişisel sürümdeki güç kontrolleri, kayıtlı Ethernet profili, ayrı kimlik doğrulamalı Wake-on-LAN yardımcısı ve Codex RPC/zaman aşımı/bildirim kancası düzeltmeleri International'a aktarıldı. Ekran, giriş, terminal, dosya, oturum, sistem ölçümü, bildirim ve güvenlik özellikleri kendi platform/yetki sınırlarıyla korunur. International'ın ayrı uygulama kimliği, cihaz bulma özellikleri ve açık yönetilen erişim onayı devam eder.

Kapatma/yeniden başlatma bağlı Windows ana bilgisayarına uygulanır: kimliği doğrulanmış ve kilidi açık oturum, etkin uzaktan kontrol, açık onay ve 30 saniye iptal süresi gerekir. Komuttan önce yetki tekrar denetlenir. Kaydedilmemiş uygulamalar zorla kapanmaz. Filo cihazı başına yeni güç komutu eklenmemiştir. Açma için Ethernet, elektrik, uyumlu firmware/ağ kartı ve sürekli erişilebilir yardımcı/router gerekir; [kurulum](remote-power.md#turkce).

Yeni Sabreza View logosu; son izinli konum, yardımcı bağlantısı ve ağ profilini birleştiren tarayıcı çevrimdışı ekranı eklendi. Yeni paketler Windows x64 ön sürümü ve yardımcı ZIP'tir. macOS, Linux ve Android v0.3.13 olarak kalır. Windows kurucusunda genel koşullar vardır; uzaktan erişim için ayrı onay, reddetme ve bağlantıyı kesme korunur. Logo kod imzası değildir; Windows uyarısı çıkabilir.

124 otomatik Node testi ve üç dilde tarayıcı kontrolleri geçti. Güç yanıtları ve ekran görüntüsü verileri simülasyondur. Gerçek donanım açma, temiz kurulum/yükseltme/kaldırma ve tam iki cihaz testi henüz yapılmadı; bu nedenle ön sürümdür.
