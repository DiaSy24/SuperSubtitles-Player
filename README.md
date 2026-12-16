# SuperSubtitles Player

Kurulum ve hiçbir harici bağımlılık gerektirmeden tek bir HTML dosyası olarak tarayıcıda çalışan, yerel video ve `.srt` altyazı dosyaları için geliştirilmiş **sinematik ve etkileşimli HTML5 video oynatıcısı**.

## Özellikler

- **Tek Dosya, Sıfır Kurulum:** Yalnızca `index.html` dosyasını herhangi bir modern tarayıcıda açarak hemen kullanabilirsiniz.
- **Sürükle-Bırak Desteği:** Yerel video (`.mp4`, `.webm`, `.mkv`) ve `.srt` altyazı dosyalarını doğrudan oynatıcı üzerine bırakabilir veya alt menüden seçebilirsiniz.
- **Etkileşimli Altyazı & Anlık Çeviri:**
  - Altyazıdaki herhangi bir kelimenin **üzerine gelindiğinde** önbellekli anlık Türkçe çeviri balonu (tooltip) açılır.
  - Bir kelimeye **tıklandığında** tüm cümlenin Türkçe çevirisi üst bildirim panelinde (toast) görüntülenir.
- **Sinematik Arayüz & Kontroller:**
  - Akıllı kenar algılaması ile video oynarken veya tam ekranda kontrol panelini ve fare imlecini otomatik gizler.
  - Canlı altyazı gecikme ayarı (`±100ms`), yazı boyutu (`vw`) ve dikey konum kaydırıcıları.
  - Klavye kısayolları: `Space` (Oynat / Duraklat), `F` (Tam Ekran), `M` (Sesi Kapat / Aç), `←` / `→` (5 sn geri / ileri).

## Kullanım

1. Depoyu indirin veya klonlayın:
   ```bash
   git clone https://github.com/DiaSy24/SuperSubtitles-Player.git
   ```
2. `index.html` dosyasını Chrome, Edge, Firefox veya Safari ile açın.
3. Video dosyanızı ve `.srt` altyazınızı pencereye sürükleyip bırakın.

## Gizlilik ve Kullanım Notu

- Video ve altyazı dosyalarınız hiçbir sunucuya yüklenmez; tamamen tarayıcınız içinde (`URL.createObjectURL` ve `FileReader`) işlenir.
- Kişisel dil öğrenimi amaçlıdır; anlık kelime/cümle çevirileri tarayıcıdan halka açık `translate.googleapis.com` uç noktası üzerinden yapılır.

## Lisans

Bu proje [MIT Lisansı](./LICENSE) ile lisanslanmıştır.
