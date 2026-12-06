# Remote power / PC-Energie / Uzaktan güç

[English](#english) · [Deutsch](#deutsch) · [Türkçe](#turkce) · [Release notes](release-v0.3.14.md)

<a id="english"></a>
## English

**Shut down/restart:** open the ⏻ menu while connected to the Windows host, unlock the session and enable remote control. Save your work, choose an action and confirm it. You have 30 seconds to cancel. Losing authorization or disabling control before the timer expires cancels the command. Windows is asked to close normally; the app does not force-close unsaved applications. Restart does not guarantee that the app is available again before Windows sign-in.

**Turn on:** this is Wake-on-LAN, not a software replacement for the physical power button on every computer. The documented setup uses a **wired Ethernet** connection, mains/standby power, a compatible network adapter and BIOS/UEFI wake settings. Support differs between sleep, hibernation, Fast Startup and complete shutdown. Check the computer manufacturer's instructions. Ethernet by itself is insufficient; an ordinary Wi-Fi-only connection is not supported by this setup. See [Microsoft's power-state limitations](https://learn.microsoft.com/en-us/troubleshoot/windows-client/deployment/wake-on-lan-feature) and [Intel's adapter setup guidance](https://www.intel.com/content/www/us/en/support/articles/000059062/ethernet-products.html).

<a id="phone-en"></a>
### Quick start: power on from your phone

If you set it up this way, you can switch on a fully shut-down PC with Wake-on-LAN from your phone while it is on the same home Wi-Fi. No helper device is needed for this home-network case.

1. **Cable and power:** connect the PC's built-in Ethernet port to a router LAN port and keep the PC on mains power. Laptops usually do not wake on battery.
2. **BIOS/UEFI:** enable *Wake on LAN* / *Power On by PCI-E* if the firmware offers it. Without it, wake may only work from sleep.
3. **Windows:** Device Manager → Ethernet adapter → *Power Management*: allow this device to wake the computer. *Advanced*: enable *Wake on Magic Packet* and, where offered, *Shutdown Wake-On-LAN*. Turn off **Fast Startup** (Control Panel → Power Options → *Choose what the power buttons do*).
4. **Network details:** open **⏻ → Remote power-on setup**, select the physical Ethernet adapter and save its details on the phone (MAC, IPv4, broadcast address, UDP port 9). Reserve that IP address for the PC on the router.
5. **Phone app:** on iPhone install **Mocha WOL** (free, App Store); on Android, *Wake On Lan* by Mike Webb. Add a device with the Ethernet MAC (for example `AA:BB:CC:DD:EE:FF`), the broadcast address (for example `192.168.1.255`) and port `9`. On iPhone, allow the **Local Network** permission when asked, otherwise iOS blocks the packet.
6. **Test** with the phone on home Wi-Fi and someone next to the PC: first from sleep, then after a full shutdown.

The broadcast address only works inside the home network. From mobile data, use a VPN on the router or the helper described next. After boot, the app reconnects only if its automatic startup is enabled.

### With an always-on helper (also away from home)

1. While the PC is online, open **⏻ → Remote power-on setup**, select the physical Ethernet adapter and save its network details on the phone. Check the MAC, IPv4, subnet mask and calculated broadcast address. Saving them does not enable BIOS wake.
2. Set up an **always-on helper in the PC's LAN**, such as a NAS, Raspberry Pi or another computer. A separately configured router with authenticated Wake-on-LAN can be an alternative. The helper must still be reachable after the target PC turns off.
3. Use the [standalone helper package](https://github.com/beyzakararti/sabreza-view-international/releases/download/v0.3.14/Sabreza-View-Wake-Helper.zip) and the [helper instructions below](#helper). It needs Node.js 22+ and no npm dependencies. Give it a stable HTTPS address through a proxy or tunnel on the helper. Save that address in the phone's power menu; enter the helper's separate key only on its own page.
4. Test with someone beside the PC. First verify the helper while the PC is on, then test waking from sleep, and only then from the required shutdown state. Test from mobile data separately. A “packet sent” response proves transmission, not that the PC booted. Verify app startup and reconnection after boot.

A tunnel or Tailscale running only on the sleeping/off PC cannot relay a wake request. A normal browser cannot send raw UDP; without the web helper, use a separate native Wake-on-LAN client and an appropriate router/VPN setup. The router's ordinary administration URL is not the helper URL. No router port, BIOS setting or service is enabled automatically.

For browser/PWA offline use, visit the updated page online first, save the helper URL and bookmark it directly. The public fallback caches static files only and shows the browser's saved network profile and last permitted PC location. Storage clearing, a changed host address or lack of service-worker support can remove this fallback. The Android native connection screen is a separate feature; do not assume an older APK has the new offline wake screen.

<a id="deutsch"></a>
## Deutsch

**Herunterfahren/Neustart:** Im ⏻-Menü des verbundenen Windows-Hosts die Sitzung entsperren und Fernsteuerung aktivieren. Arbeit speichern, Aktion wählen und bestätigen. Zum Abbrechen bleiben 30 Sekunden. Wird die Berechtigung vor Ablauf widerrufen oder die Steuerung abgeschaltet, entfällt der Befehl. Ungespeicherte Anwendungen werden nicht zwangsweise geschlossen. Nach einem Neustart kann eine Windows-Anmeldung nötig sein, bevor die App erreichbar ist.

**Einschalten:** Wake-on-LAN benötigt bei dieser Einrichtung **kabelgebundenes Ethernet**, Stromversorgung im Standby sowie passende BIOS/UEFI- und Netzwerkkartenfunktionen. Ruhezustand, Energiesparen, Schnellstart und vollständiges Herunterfahren können sich unterschiedlich verhalten. Ethernet allein garantiert das Aufwecken nicht; gewöhnliches WLAN allein ersetzt diese Einrichtung nicht. Beachten Sie die [Microsoft-Hinweise zu Energiezuständen](https://learn.microsoft.com/en-us/troubleshoot/windows-client/deployment/wake-on-lan-feature) und [Intel-Anleitung](https://www.intel.com/content/www/us/en/support/articles/000059062/ethernet-products.html).

<a id="phone-de"></a>
### Schnellstart: Einschalten mit dem Telefon

So eingerichtet können Sie einen vollständig heruntergefahrenen PC per Wake-on-LAN vom Telefon aus einschalten, solange das Telefon im selben Heim-WLAN ist. Für diesen Fall im Heimnetz ist kein Helfergerät nötig.

1. **Kabel und Strom:** Den eingebauten Ethernet-Anschluss des PCs mit einem LAN-Port des Routers verbinden und den PC am Stromnetz lassen. Laptops wachen im Akkubetrieb meist nicht auf.
2. **BIOS/UEFI:** *Wake on LAN* / *Power On by PCI-E* aktivieren, falls vorhanden. Ohne diese Option funktioniert oft nur das Aufwecken aus dem Energiesparmodus.
3. **Windows:** Geräte-Manager → Ethernet-Adapter → *Energieverwaltung*: Gerät darf den Computer reaktivieren. *Erweitert*: *Wake on Magic Packet* und, falls vorhanden, *Shutdown Wake-On-LAN* aktivieren. **Schnellstart** deaktivieren (Systemsteuerung → Energieoptionen → *Auswählen, was beim Drücken des Netzschalters geschehen soll*).
4. **Netzwerkdaten:** Im **⏻-Menü** den physischen Ethernet-Adapter wählen und die Daten auf dem Telefon speichern (MAC, IPv4, Broadcast-Adresse, UDP-Port 9). Diese IP-Adresse im Router für den PC reservieren.
5. **Telefon-App:** Auf dem iPhone **Mocha WOL** (kostenlos, App Store), auf Android *Wake On Lan* von Mike Webb installieren. Gerät mit Ethernet-MAC (z. B. `AA:BB:CC:DD:EE:FF`), Broadcast-Adresse (z. B. `192.168.1.255`) und Port `9` anlegen. Auf dem iPhone die Berechtigung **Lokales Netzwerk** erlauben, sonst blockiert iOS das Paket.
6. **Testen** im Heim-WLAN mit einer Person am PC: zuerst aus dem Energiesparmodus, dann nach vollständigem Herunterfahren.

Die Broadcast-Adresse funktioniert nur im Heimnetz. Über Mobilfunk sind ein VPN auf dem Router oder der nachfolgend beschriebene Helfer nötig. Nach dem Start verbindet sich die App nur bei aktiviertem Autostart erneut.

### Mit dauerhaft eingeschaltetem Helfer (auch unterwegs)

1. Bei eingeschaltetem PC im ⏻-Menü den physischen Ethernet-Adapter auswählen und MAC, IPv4, Netzmaske und Broadcast-Adresse auf dem Telefon speichern. Dies aktiviert keine BIOS-Einstellung.
2. Einen **dauerhaft eingeschalteten Helfer im selben LAN** einrichten, etwa NAS, Raspberry Pi oder zweiten PC. Ein separat eingerichteter Router mit authentifiziertem Wake-on-LAN ist ebenfalls möglich. Der Helfer muss bei ausgeschaltetem Ziel-PC erreichbar bleiben.
3. Das [Helferpaket](https://github.com/beyzakararti/sabreza-view-international/releases/download/v0.3.14/Sabreza-View-Wake-Helper.zip) benötigt Node.js 22+ ohne npm-Abhängigkeiten; [technische Einrichtung](#helper). Proxy/Tunnel laufen auf dem Helfer. Seine stabile HTTPS-Adresse im Telefon speichern und den gesonderten Schlüssel nur auf der Helferseite eingeben.
4. Mit einer Person am PC testen: zunächst Erreichbarkeit, danach Aufwecken aus dem Energiesparmodus und schließlich aus dem gewünschten Abschaltzustand. Mobilfunk separat prüfen. „Paket gesendet“ bestätigt nur die Übertragung; Windows-Start, App-Start und erneute Verbindung müssen kontrolliert werden.

Ein Tunnel allein auf dem ausgeschalteten PC hilft nicht. Browser senden kein direktes UDP. Ohne Web-Helfer sind eine separate native WoL-App und ein passender Router/VPN-Zugang erforderlich. Die normale Router-Verwaltungsadresse ist keine Helferadresse. Das Programm ändert weder Routerfreigaben noch BIOS-Einstellungen automatisch.

Die Browser-/PWA-Offlineseite erfordert einen vorherigen Online-Besuch und erhaltenen Speicher. Sie zeigt den gespeicherten Helfer-Link, Netzwerkdaten und letzten freigegebenen PC-Standort; keine Live-Ortung. Helfer zusätzlich direkt als Lesezeichen speichern. Die native Android-Verbindungsseite ist davon getrennt; ältere APKs erhalten dadurch nicht automatisch die neue Offline-Ansicht.

<a id="turkce"></a>
## Türkçe

**Kapatma/yeniden başlatma:** Bağlı Windows ana bilgisayarının ⏻ menüsünü açın; oturum kilidini kaldırıp uzaktan kontrolü etkinleştirin. Çalışmanızı kaydedin, işlemi seçip onaylayın. İptal için 30 saniyeniz vardır. Süre dolmadan yetki kaldırılır veya kontrol kapatılırsa komut iptal edilir. Kaydedilmemiş uygulamalar zorla kapatılmaz. Yeniden başlatınca uygulamanın açılması için Windows oturumu gerekebilir.

**Açma:** Her bilgisayarda fiziksel güç düğmesinin yerini alan bir özellik değildir. Buradaki Wake-on-LAN kurulumu **kablolu Ethernet**, beklemede elektrik beslemesi, uyumlu ağ kartı ve BIOS/UEFI açma ayarları gerektirir. Uyku, hazırda bekletme, Hızlı Başlatma ve tam kapanma desteği farklı olabilir. Ethernet tek başına yeterli değildir; sıradan yalnızca Wi-Fi bağlantısı bu kurulumu karşılamaz. [Microsoft güç durumu açıklaması](https://learn.microsoft.com/en-us/troubleshoot/windows-client/deployment/wake-on-lan-feature) ve [Intel ağ kartı yönergesi](https://www.intel.com/content/www/us/en/support/articles/000059062/ethernet-products.html).

<a id="phone-tr"></a>
### Hızlı kurulum: telefondan açma

Böyle kurarsanız, telefonunuz aynı ev Wi-Fi ağındayken tamamen kapalı PC'yi Wake-on-LAN ile açabilirsiniz. Ev ağında bunun için ayrı bir yardımcı cihaz gerekmez.

1. **Kablo ve elektrik:** PC'nin kendi Ethernet girişini router'ın LAN portuna bağlayın ve PC'yi prizde bırakın. Laptoplar pildeyken genelde açılmaz.
2. **BIOS/UEFI:** varsa *Wake on LAN* / *Power On by PCI-E* seçeneğini açın. Bu seçenek yoksa yalnızca uykudan uyanma çalışabilir.
3. **Windows:** Aygıt Yöneticisi → Ethernet kartı → *Güç Yönetimi*: bu aygıtın bilgisayarı uyandırmasına izin verin. *Gelişmiş*: *Wake on Magic Packet* (Sihirli Paket Eşleştirme Uyanması) ve varsa *Shutdown Wake-On-LAN* ayarını açın. **Hızlı Başlatma**'yı kapatın (Denetim Masası → Güç Seçenekleri → *Güç düğmelerinin yapacaklarını seçin*).
4. **Ağ bilgileri:** **⏻ → Uzaktan açma kurulumu** bölümünden fiziksel Ethernet kartını seçip bilgileri telefona kaydedin (MAC, IPv4, yayın adresi, UDP 9 portu). Router'da bu IP adresini PC'ye ayırın.
5. **Telefon uygulaması:** iPhone'da **Mocha WOL** (ücretsiz, App Store), Android'de Mike Webb'in *Wake On Lan* uygulamasını kurun. Ethernet MAC adresi (örneğin `AA:BB:CC:DD:EE:FF`), yayın adresi (örneğin `192.168.1.255`) ve `9` portuyla cihaz ekleyin. iPhone **Yerel Ağ** izni isterse izin verin; yoksa iOS paketi engeller.
6. **Deneyin:** telefon ev Wi-Fi'ındayken ve PC'nin yanında biri varken önce uykudan, sonra tam kapanmadan açmayı test edin.

Yayın adresi yalnızca ev ağının içinde çalışır. Mobil veriden açmak için router'da VPN ya da sonraki adımlarda anlatılan yardımcı gerekir. PC açıldıktan sonra uygulama, otomatik başlatma açıksa yeniden bağlanır.

### Sürekli açık yardımcıyla (ev dışından da)

1. PC açıkken **⏻ → Uzaktan açma kurulumu** bölümünden fiziksel Ethernet kartını seçin. MAC, IPv4, alt ağ maskesi ve yayın adresini kontrol edip telefona kaydedin. Kaydetmek BIOS'ta açma desteğini etkinleştirmez.
2. PC ile **aynı yerel ağda sürekli açık bir yardımcı** kurun: NAS, Raspberry Pi veya ikinci bilgisayar olabilir. Ayrı yapılandırılmış, kimlik doğrulamalı Wake-on-LAN özelliği olan router da kullanılabilir. Hedef PC kapalıyken yardımcı erişilebilir kalmalıdır.
3. [Yardımcı paketini](https://github.com/beyzakararti/sabreza-view-international/releases/download/v0.3.14/Sabreza-View-Wake-Helper.zip) kullanın; Node.js 22+ gerektirir, npm bağımlılığı yoktur. [Teknik kurulum aşağıdadır](#helper). HTTPS proxy/tüneli yardımcı cihazda çalıştırın. Sabit HTTPS adresini telefondaki güç menüsüne kaydedin; ayrı yardımcı anahtarını yalnızca yardımcının sayfasında girin.
4. PC'nin yanında biri varken deneyin. Önce PC açıkken yardımcıya erişimi, ardından uykudan ve en son ihtiyacınız olan kapanma durumundan açılmayı test edin. Mobil internetten ayrıca deneyin. “Paket gönderildi” PC'nin açıldığını kanıtlamaz; Windows'un açıldığını, uygulamanın başladığını ve bağlantının döndüğünü kontrol edin.

Yalnızca kapatılan PC'de çalışan tünel/Tailscale açma komutunu taşıyamaz. Tarayıcı ham UDP gönderemez. Web yardımcısı yoksa ayrı bir yerel WoL uygulaması ve uygun router/VPN erişimi gerekir. Router'ın normal yönetim sayfası yardımcı adresi değildir. Program BIOS, router portu veya hizmet ayarını kendiliğinden açmaz.

Tarayıcı/PWA çevrimdışı ekranı için önce çevrimiçiyken yeni sayfayı ziyaret edin ve adresi kaydedin. Yardımcıyı ayrıca yer imlerine ekleyin. Yedek sayfa kayıtlı ağ bilgilerini ve son izinli PC konumunu gösterir; canlı takip değildir. Tarayıcı verileri silinirse veya adres değişirse yeniden kurulum gerekebilir. Android'in yerel bağlantı ekranı ayrıdır; eski APK'nın yeni çevrimdışı açma ekranını içerdiğini varsaymayın.

<a id="helper"></a>
## Helper setup / Helfer einrichten / Yardımcı kurulumu

Extract the helper ZIP on the **always-on device**, install Node.js 22+, and run these commands from its extracted folder. Replace the sample MAC/broadcast/origin with your own values. Do not copy private PC configuration or device data. No `npm install` is needed.

```powershell
# Generate once and save privately in your password manager.
$env:SABREZA_WAKE_TOKEN = node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
$env:SABREZA_WAKE_MAC = '02:11:22:33:44:55'
$env:SABREZA_WAKE_BROADCAST = '192.168.10.255'
$env:SABREZA_WAKE_ORIGIN = 'https://wake.example.com'
node bin/power-relay.js
```

On Linux/macOS, set the same environment variables using the shell or service manager. Keep the token out of Git, logs and URLs. The service listens only on `127.0.0.1:7374`; `SABREZA_WAKE_PORT` can change the port. Configure the HTTPS proxy on the helper to preserve the external Host header and forward to that listener. Without `SABREZA_WAKE_ORIGIN`, local inspection is available at `http://127.0.0.1:7374` on the helper itself.

The helper accepts only its configured MAC/broadcast, a separate random bearer key, matching browser Origin/Host and at most one authenticated wake request per ten seconds. It sends a UDP magic packet to port 9. It has no terminal, file or screen access. The browser does not persist the helper key. Save the key securely when configuring the service; the generation command above does not print it. Arrange service startup on the helper and verify it after a reboot.
