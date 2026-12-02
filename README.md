<div align="center">
  <img src="assets/branding/banner.png" alt="Devcord — Discord, senin kurallarınla" width="100%">

  <h1>Devcord</h1>

  <p><b>Discord, senin kurallarınla.</b><br>
  Resmi Discord uygulamasına yüklenen, 499 eklenti, tema stüdyosu, kaynak tavanı ve oyun modu ile gelen bir istemci modu.</p>

  <p>
    <a href="https://github.com/kisamedevv/Devcord/releases/latest"><img src="https://img.shields.io/github/v/release/kisamedevv/Devcord?style=flat-square&color=3D74E0&label=s%C3%BCr%C3%BCm" alt="Sürüm"></a>
    <a href="https://github.com/kisamedevv/Devcord/blob/main/LICENSE"><img src="https://img.shields.io/github/license/kisamedevv/Devcord?style=flat-square&color=3D74E0" alt="Lisans"></a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-3D74E0?style=flat-square" alt="Platform">
    <img src="https://img.shields.io/badge/eklenti-499-3D74E0?style=flat-square" alt="499 eklenti">
    <a href="https://discord.gg/7gzKucpGBD"><img src="https://img.shields.io/badge/Discord-kat%C4%B1l-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
  </p>

  <h3><a href="https://github.com/kisamedevv/Devcord/releases/latest/download/DevcordInstaller.exe">⬇ İndir — DevcordInstaller.exe</a></h3>
  <sub>Windows 10/11 · kurulum Discord'u kapatır, enjekte eder ve yeniden açar</sub>
</div>

> **Uyarı:** İstemci modları Discord'un Kullanım Şartları'na aykırıdır. Kullanım riski size aittir; endişeniz varsa yedek bir hesapla deneyin.

---

## Neden Devcord?

Discord modları genelde ya bir eklenti listesidir ya da yalnızca bir tema. Devcord ikisini de yapar, üstüne Discord'un hiç sunmadığı şeyleri ekler:

- **Kaynak tavanı** — RAM ve CPU için kendi tavanınızı koyun. Aşıldığında Devcord daha az çizer, animasyonları durdurur ve önbelleği geri verir; oyun açıkken makine nefes alır.
- **Oyun modu** — bir oyun çalışırken Discord 15 FPS'e düşer, animasyonlar durur, bellek iade edilir. Alt+Tab döngüsü biter.
- **Tema stüdyosu** — renk, font ve köşeleri seçin, Discord'un nasıl değiştiğini canlı görün. Hazır tema kütüphanesi ve hızlı tema değiştirici de var.
- **Kontrol merkezi** — başlık çubuğundaki panda; görünüm, profiller, oyun modu ve bellek kullanımı tek yerde.
- **499 eklenti** — sohbet, ses, gizlilik, görünüm ve geliştirici araçları; hepsi tek panelden, tek tek açılıp kapanır.
- **Yerel ve açık** — kodun tamamı burada. Devcord hiçbir veriyi kendi sunucusuna göndermez; ayarlarınız diskte kalır.

## Özellikler

| | |
|---|---|
| **Eklentiler** | 499 yerleşik eklenti; arayüzden arama, açma/kapama, ayar |
| **Temalar** | Tema stüdyosu, tema kütüphanesi, hızlı tema değiştirici, özel CSS |
| **Performans** | RAM/CPU tavanı, bellek geri kazanımı, oyun modu, tanılama paneli |
| **Görünüm** | Profil temaları, banner'lar, kanal duvar kağıtları, renkli metin |
| **Gizlilik** | Görünmez karakter temizleyici, bağlantı temizleyici, istek kontrolü |
| **Diller** | Türkçe, İngilizce, Rusça, İspanyolca, Fransızca |
| **Platform** | Windows 10/11 (masaüstü); tarayıcı eklentisi ve Linux/macOS betikleri depoda |

## Kurulum

### 1. Hazır kurulum (önerilen)

[**DevcordInstaller.exe**](https://github.com/kisamedevv/Devcord/releases/latest/download/DevcordInstaller.exe) dosyasını indirip çalıştırın. Kurulum Discord'u kapatır, Devcord'u seçtiğiniz kuruluma (Stable / PTB / Canary) enjekte eder ve yeniden açar. Ayarlarınız varsa korunur.

### 2. PowerShell ile

PowerShell'i **yönetici olarak** açın:

```powershell
irm https://raw.githubusercontent.com/kisamedevv/Devcord/main/install.ps1 | iex
```

### 3. Kaynaktan

```sh
git clone https://github.com/kisamedevv/Devcord.git
cd Devcord
pnpm install
pnpm build --standalone
node scripts/install-desktop.mjs --install --all
```

Discord'u yeniden başlatın. `pnpm watch` düzenlerken yeniden derler.

## Nasıl çalışır?

Devcord, Vencord'un bir fork'u. Discord'un `app.asar` dosyasına küçük bir yükleyici enjekte eder; Discord açılırken Devcord'un `patcher.js`, `preload.js` ve `renderer.js` dosyalarını yükler. Eklentiler TypeScript ile yazılır ve yalnızca açık olanlar yüklenir. Hiçbir dosya Discord klasörünün dışına yazılmaz; kaldırma orijinal `app.asar`'ı geri koyar.

## Kaldırma

```sh
node scripts/install-desktop.mjs --uninstall --all
```

Orijinal `app.asar` geri yüklenir. Devcord ayarlarınız diskte kalır.

## SSS

**Discord hesabım risk altında mı?**
İstemci modları Discord'un Kullanım Şartları'na aykırıdır; hesap cezası riski size aittir. Devcord bunu değiştirmez.

**Verilerim bir yere gidiyor mu?**
Devcord kendi sunucusuna hiçbir şey göndermez, telemetri yoktur. Ayarlarınız bilgisayarınızda kalır. Açtığınız bazı eklentiler (örneğin yapay zekâ araçları) kendi üçüncü taraf servislerine istek atabilir.

**Windows "bilinmeyen yayıncı" uyarısı veriyor.**
Yükleyici kod imzalı değil. "Daha fazla bilgi → Yine de çalıştır" ile devam edebilirsiniz; kaynağı bu depoda.

**Discord güncellendi, Devcord kayboldu.**
Discord güncellemesi `app.asar`'ı yeniler. Yükleyiciyi yeniden çalıştırın; eklenti ve tema ayarlarınız silinmez.

**Hangi Discord sürümleri?**
Stable, PTB ve Canary. Birden fazlasına aynı anda kurabilirsiniz.

## Geliştirme

```sh
pnpm build --dev      # hızlı geliştirme derlemesi
pnpm test             # tsc + lint + testler
pnpm watch            # izleme modu
pnpm build --standalone
```

Katkı kuralları için [CONTRIBUTING.md](CONTRIBUTING.md), güvenlik bildirimleri için [SECURITY.md](SECURITY.md).

## Topluluk

Sorular, eklenti önerileri ve hata bildirimleri: **[discord.gg/7gzKucpGBD](https://discord.gg/7gzKucpGBD)**

## Lisans

GPL-3.0-or-later. © 2026 Devcord contributors. Discord, Discord Inc.'in tescilli markasıdır; Devcord bağımsız bir projedir ve Discord ile bağlantılı değildir.

---

<a id="english"></a>

# English

<div align="center">
  <img src="assets/branding/banner.png" alt="Devcord — Discord on your terms" width="100%">

  <p><b>Discord, on your terms.</b><br>
  A client mod for the official Discord app: 499 plugins, a theme studio, a resource ceiling and game mode.</p>

  <h3><a href="https://github.com/kisamedevv/Devcord/releases/latest/download/DevcordInstaller.exe">⬇ Download — DevcordInstaller.exe</a></h3>
  <sub>Windows 10/11 · the installer closes Discord, injects Devcord and reopens it</sub>
</div>

> **Warning:** Client mods violate Discord's Terms of Service. Use at your own risk; try it on an alt account if you are unsure.

## Why Devcord?

Most Discord mods are either a plugin list or a theme. Devcord does both, plus what Discord never shipped:

- **Resource ceiling** — set your own RAM and CPU limit. Past it, Devcord redraws less, pauses animations and hands cached memory back, so games get the machine back.
- **Game mode** — while a game runs, Discord drops to 15 FPS, stops animating and frees memory.
- **Theme studio** — pick colours, fonts and corners and watch Discord change as you go, with a theme library and a quick switcher.
- **Control centre** — the panda in the title bar opens your looks, profiles, game mode and memory use in one place.
- **499 plugins** — chat, voice, privacy, appearance and developer tools, all toggled from one panel.
- **Local and open** — all the code is here. Devcord sends nothing to a server of its own; your settings stay on disk.

## Install

1. **[Download the installer](https://github.com/kisamedevv/Devcord/releases/latest/download/DevcordInstaller.exe)**, run it, and pick Stable, PTB or Canary. Your settings are kept.
2. Or, in an administrator PowerShell:
   ```powershell
   irm https://raw.githubusercontent.com/kisamedevv/Devcord/main/install.ps1 | iex
   ```
3. Or build it yourself:
   ```sh
   git clone https://github.com/kisamedevv/Devcord.git
   cd Devcord
   pnpm install
   pnpm build --standalone
   node scripts/install-desktop.mjs --install --all
   ```

Restart Discord afterwards. `pnpm watch` rebuilds while you edit; `node scripts/install-desktop.mjs --uninstall --all` restores the original `app.asar`.

## FAQ

**Is my account at risk?** Client mods break Discord's Terms of Service; the risk is yours. Devcord does not change that.

**Where does my data go?** Nowhere. There is no telemetry and no Devcord server. Some plugins you enable (AI tools, for instance) call their own third-party services.

**Windows says the publisher is unknown.** The installer is not code-signed. Choose "More info → Run anyway"; the source is this repository.

**Discord updated and Devcord is gone.** A Discord update replaces `app.asar`. Run the installer again; your plugins and settings stay.

## Development

```sh
pnpm build --dev      # fast dev build
pnpm test             # tsc + lint + tests
pnpm watch            # watch mode
```

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## Community

Questions, plugin ideas and bug reports: **[discord.gg/7gzKucpGBD](https://discord.gg/7gzKucpGBD)**

## License

GPL-3.0-or-later. © 2026 Devcord contributors. Discord is a trademark of Discord, Inc.; Devcord is an independent project, not affiliated with Discord.
