# Digital-Kesim Capture & Cut

**English** · [Deutsch](#deutsch) · [Türkçe](#türkçe)

Capture analog and DV video over FireWire, sort it into scenes, cut it and export it – on Windows, macOS and Linux. Made for the Canopus ADVC converters (ADVC-300, ADVC-55 and similar) and DV/HDV camcorders, without the old Windows-only "ADVC Utility". The ADVC-100 and ADVC-110 should work for capturing just the same, but have not been tested for lack of devices (like the ADVC-55, they have no settings to change by software).

> **Test version.** Version 0.x is meant for testers. Please report anything that does not work (see below).

## Download

The packages are under [Releases](../../releases):

| System | Package | Requires |
|---|---|---|
| Windows | `Capture-Cut-Setup-….exe` (setup) or `…-windows.zip` | Windows 10 or 11, 64-bit |
| macOS | `…-macos-universal.dmg` | macOS 10.15 or later, Apple chip or Intel |
| Linux | `…-linux…` | a current 64-bit distribution |

To capture you need a FireWire port (on newer Macs: Apple adapter Thunderbolt → FireWire). On a Mac, capturing works only up to macOS 15 (Sequoia): Apple removed FireWire from macOS 26 on. Cutting and exporting files works without FireWire, also on newer systems.

## First start

The program is not (yet) signed by Apple or Microsoft. Your system therefore asks once whether you trust it:

- **macOS:** open the DMG, drag the app onto *Applications*, double-click it there. If macOS refuses: *System Settings → Privacy & Security*, at the bottom "*… was blocked*" → **Open Anyway**, confirm. On the first access to a FireWire device macOS asks for the **camera** permission (DV devices count as cameras) – allow it.
- **Windows:** run the setup (no administrator rights needed), or unpack the ZIP and start the program. If *"Windows protected your PC"* appears: **More info → Run anyway**.
- **Linux:** unpack and start the program; for files other than DV, install FFmpeg with your package manager.

## Report a problem

1. In the program: **Settings → Create fault report …** – describe what happened and click *Write report*. A text file is written and opens; read it, nothing is sent by itself. *Show folder* opens the folder it is in.
2. **By e-mail (private):** send the file to **support@digital-kesim.com** with a few words on what happened. Only we see it.
3. **Or here, publicly:** [**Issues → New issue → Fault report**](../../issues/new/choose), describe the problem and attach the file. Everything in an issue can be read by anyone – leave out names, places and pictures of people.

Wishes and questions are welcome by e-mail or as issues.

## How this software is made

Idea, concept, testing and acceptance: Özkan Kesim. Programmed with the support of AI (Claude by Anthropic).

## Licence

Freeware: free for private use. Companies, self-employed persons (for their work) and public authorities need a licence of their own – enquiries via [www.digital-kesim.com](https://www.digital-kesim.com). Licence text and the licences of the built-in components: `LIZENZ.txt` and `LIZENZEN-DRITTER.txt` in every package.

Not a product of Grass Valley or Canopus and not connected with them. ADVC is a trademark of Grass Valley; it is named only to describe the supported devices.

---

## Deutsch

Analoges und DV-Video über FireWire einspielen, in Szenen teilen, schneiden und ausgeben – unter Windows, macOS und Linux. Gemacht für die Canopus-ADVC-Wandler (ADVC-300, ADVC-55 und ähnliche) und DV/HDV-Camcorder, ohne die alte „ADVC Utility“, die es nur für Windows gab. ADVC-100 und ADVC-110 sollten zum Einspielen ebenso funktionieren, sind mangels Geräten aber nicht getestet (wie der ADVC-55 haben sie keine per Software einstellbaren Werte).

> **Testversion.** Die Versionen 0.x sind für Testpersonen gedacht. Bitte melde alles, was nicht klappt (siehe unten).

### Herunterladen

Die Pakete liegen unter [Releases](../../releases):

| System | Paket | Voraussetzung |
|---|---|---|
| Windows | `Capture-Cut-Setup-….exe` (Installation) oder `…-windows.zip` | Windows 10 oder 11, 64 Bit |
| macOS | `…-macos-universal.dmg` | ab macOS 10.15, Apple-Chip oder Intel |
| Linux | `…-linux…` | aktuelle 64-Bit-Distribution |

Zum Einspielen braucht der Rechner einen FireWire-Anschluss (bei neueren Macs: Apple-Adapter Thunderbolt → FireWire). Am Mac geht das Einspielen nur bis macOS 15 (Sequoia): Ab macOS 26 hat Apple FireWire entfernt. Dateien schneiden und ausgeben geht auch ohne FireWire, auch auf neueren Systemen.

### Erster Start

Das Programm ist (noch) nicht von Apple oder Microsoft signiert. Das System fragt deshalb einmal, ob du ihm vertraust:

- **macOS:** DMG öffnen, die App auf *Applications* (Programme) ziehen, dort doppelklicken. Lehnt macOS ab: *Systemeinstellungen → Datenschutz & Sicherheit*, unten „*… wurde blockiert*“ → **Dennoch öffnen**, bestätigen. Beim ersten Zugriff auf ein FireWire-Gerät fragt macOS nach der Freigabe für die **Kamera** (DV-Geräte zählen als Kamera) – erlauben.
- **Windows:** Installationsprogramm starten (ohne Administratorrechte) oder ZIP entpacken und Programm starten. Erscheint „*Der Computer wurde durch Windows geschützt*“: **Weitere Informationen → Trotzdem ausführen**.
- **Linux:** entpacken und starten; für andere Dateien als DV FFmpeg über die Paketverwaltung installieren.

### Fehler melden

1. Im Programm: **Einstellungen → Fehlerbericht erstellen …** – beschreiben, was passiert ist, und *Bericht schreiben* klicken. Eine Textdatei wird geschrieben und öffnet sich; lies sie, es wird nichts von selbst verschickt. *Ordner zeigen* öffnet den Ordner, in dem sie liegt.
2. **Per E-Mail (privat):** die Datei mit ein paar Worten an **support@digital-kesim.com** schicken. Nur wir sehen sie.
3. **Oder hier, öffentlich:** [**Issues → New issue → Fault report**](../../issues/new/choose), das Problem beschreiben und die Datei anhängen. Alles in einem Issue kann jeder lesen – Namen, Orte und Bilder von Personen weglassen.

Wünsche und Fragen gern per E-Mail oder als Issue.

### So entsteht diese Software

Idee, Konzept, Tests und Abnahme: Özkan Kesim. Programmiert mit Unterstützung von KI (Claude von Anthropic).

### Lizenz

Freeware: privat kostenlos. Firmen, Selbständige (für ihre Arbeit) und Behörden brauchen eine eigene Lizenz – Anfragen über [www.digital-kesim.com](https://www.digital-kesim.com). Lizenztext und die Lizenzen der eingebauten Bausteine: `LIZENZ.txt` und `LIZENZEN-DRITTER.txt` in jedem Paket.

Kein Produkt von Grass Valley oder Canopus und nicht mit ihnen verbunden. ADVC ist eine Marke von Grass Valley; sie wird nur genannt, um die unterstützten Geräte zu bezeichnen.

---

## Türkçe

FireWire üzerinden analog ve DV video aktarın, sahnelere ayırın, kesin ve dışa aktarın – Windows, macOS ve Linux'ta. Canopus ADVC dönüştürücüleri (ADVC-300, ADVC-55 ve benzerleri) ile DV/HDV kameralar için yapıldı; yalnızca Windows'ta çalışan eski „ADVC Utility“ye gerek kalmadan. ADVC-100 ve ADVC-110 ile aktarım da aynı şekilde çalışmalıdır, ancak cihaz olmadığı için test edilmedi (ADVC-55 gibi bunların da yazılımla değiştirilebilen ayarları yoktur).

> **Test sürümü.** 0.x sürümleri test edenler içindir. Çalışmayan her şeyi lütfen bildirin (aşağıya bakın).

### İndirme

Paketler [Releases](../../releases) altındadır:

| Sistem | Paket | Gereksinim |
|---|---|---|
| Windows | `Capture-Cut-Setup-….exe` (kurulum) veya `…-windows.zip` | Windows 10 veya 11, 64 bit |
| macOS | `…-macos-universal.dmg` | macOS 10.15 veya üstü, Apple çipi veya Intel |
| Linux | `…-linux…` | güncel bir 64 bit dağıtım |

Aktarım için bilgisayarda bir FireWire bağlantı noktası gerekir (yeni Mac'lerde: Apple Thunderbolt → FireWire adaptörü). Mac'te aktarım yalnızca macOS 15'e (Sequoia) kadar çalışır: Apple, macOS 26'dan itibaren FireWire desteğini kaldırdı. Dosyaları kesmek ve dışa aktarmak FireWire olmadan da, daha yeni sistemlerde de çalışır.

### İlk başlatma

Program (henüz) Apple veya Microsoft tarafından imzalanmadı. Bu yüzden sisteminiz bir kez programa güvenip güvenmediğinizi sorar:

- **macOS:** DMG'yi açın, uygulamayı *Applications* (Uygulamalar) klasörüne sürükleyin ve orada çift tıklayın. macOS reddederse: *Sistem Ayarları → Gizlilik ve Güvenlik*, en altta „*… engellendi*“ → **Yine de Aç**, onaylayın. Bir FireWire cihazına ilk erişimde macOS **kamera** izni ister (DV cihazları kamera sayılır) – izin verin.
- **Windows:** kurulum programını çalıştırın (yönetici hakları gerekmez) veya ZIP'i açıp programı başlatın. „*Windows bilgisayarınızı korudu*“ uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır**.
- **Linux:** paketi açın ve programı başlatın; DV dışındaki dosyalar için FFmpeg'i paket yöneticinizle kurun.

### Sorun bildirme

1. Programda: **Ayarlar → Hata raporu oluştur …** – ne olduğunu anlatın ve *Raporu yaz*'a tıklayın. Bir metin dosyası yazılır ve açılır; okuyun, hiçbir şey kendiliğinden gönderilmez. *Klasörü göster* dosyanın bulunduğu klasörü açar.
2. **E-posta ile (gizli):** dosyayı ne olduğunu anlatan birkaç kelimeyle **support@digital-kesim.com** adresine gönderin. Yalnızca biz görürüz.
3. **Ya da burada, herkese açık:** [**Issues → New issue → Fault report**](../../issues/new/choose), sorunu anlatın ve dosyayı ekleyin. Bir issue'daki her şeyi herkes okuyabilir – isimleri, yerleri ve kişilerin resimlerini koymayın.

İstek ve sorularınızı e-posta ile veya issue olarak memnuniyetle bekliyoruz.

### Bu yazılım nasıl yapılıyor

Fikir, kavram, testler ve kabul: Özkan Kesim. Yapay zekâ desteğiyle programlandı (Anthropic'in Claude'u).

### Lisans

Ücretsiz yazılım (freeware): kişisel kullanım için ücretsizdir. Şirketler, serbest çalışanlar (işleri için) ve kamu kurumları ayrı bir lisansa ihtiyaç duyar – talepler için [www.digital-kesim.com](https://www.digital-kesim.com). Lisans metni ve programdaki bileşenlerin lisansları: her pakette `LIZENZ.txt` ve `LIZENZEN-DRITTER.txt`.

Grass Valley veya Canopus'un bir ürünü değildir ve onlarla bir bağlantısı yoktur. ADVC, Grass Valley'in bir markasıdır; yalnızca desteklenen cihazları tanımlamak için anılmıştır.
