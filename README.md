# n8n, ScrapeAtlas ve Yapay Zekâ Destekli Viral İçerik Analizi ve Öneri Sistemi

Bu depo; yerel **n8n** (`http://localhost:5678`) iş akışı otomasyonu ve **ScrapeAtlas** entegrasyonu kullanarak **YouTube Shorts**, **Instagram Reels** ve **TikTok** verilerini toplayan, `Split Out` / `Edit Fields` / `Merge` adımlarıyla tek şemada birleştiren ve büyük dil modeli (`qwen3-v1-30b` / Evren API) üzerinden viral kalıplar, hook önerileri ve video fikirleri üreten çalışmayı içerir.

---

## İş Akışı Mimarisi

1. **Form Tetikleyici (`On form submission`):** Kullanıcıdan konu/arama girdisi (örneğin `girişimcilik`) alır.
2. **Çoklu Platform Veri Toplama (`ScrapeAtlas`):**
   - **YouTube Shorts:** `List a channel's Shorts` (`https://www.youtube.com/@Google/shorts`) ile başlık, URL ve izlenme metriklerini çeker.
   - **Instagram Reels:** `List Instagram user reels` (kullanıcı kimliği: `25025320`) ile `oynatma_sayısı`, `Beğeni_sayısı` ve `yorum_sayısı` gibi verileri alır.
   - **TikTok:** `Get TikTok top search results` ile `{{ $json.konu }}` ifadesi üzerinden arama sonuçlarını ve video meta verilerini toplar.
3. **Ayrıştırma, Hizalama ve Birleştirme:** `Split Out` (48 + 12 + 12 öğe) ve `Edit Fields` adımlarıyla alanları standartlaştırır; `Merge` (`Append`, 3 giriş) ile toplam **72 öğeyi** tek kümeye alır.
4. **Döngüsel LLM Analizi ve Çıktı:** `Aggregate`, `Split Out3`, `Loop Over Items` ve `HTTP Request` (`qwen3-v1-30b`) üzerinden video performans özeti, hook kalıpları ve 10 içerik fikri üretir; `Edit Fields3` ile çıktıyı düzenler.

---

## Öne Çıkan Bulgular ve Teknik Çözümler

- **İzlenme ve Etkileşim Gözlemleri:** İncelenen örnek YouTube videolarında eğlence/oyun (`Happy Hunger Games` - 54.794 izlenme), merak/3D-görsel anlatım (`Stargazing Edition` - 31.464, `In our element` - 18.268) ve simülasyon (`Build a satisfying pie crust simulation with Search` - 12.383) temalarının öne çıktığı gözlemlendi.
- **Hook Kalıpları:** Doğrudan eylem çağrısı, yapabilirlik/davet vurgusu, görsel/yapay zekâ vurgusu ve merak/duygu odaklı kalıplar öne çıktı.
- **Çözülen Sorunlar:** Disk yazma izin kısıtı (`Access to the file is not allowed`) yerine yapılandırılmış akış çıktısına geçildi; HTTP gövdesindeki JSON/tırnak kaçış hataları `JSON.stringify(...)` ifadesiyle giderildi; modelin veri seti dışına taşmaması için sistem istemi sınırlandırıldı.

---

## Kaynaklar ve Bağlantılar

- **Workflow Kaynağı (Gumroad):** https://aliilhann.gumroad.com/l/viral...
- **Veri Aracı (ScrapeAtlas):** https://scrapeatlas.com?via=C91xvL
- **Sunucu / Barındırma Referansı (RepoCloud):** https://repocloud.io/?ref=vnd5m9u

---

## Depo İçeriği

- `README.md` — Mimari özeti, bulgular, kaynak bağlantıları ve depo haritası.
- `docs/is-akisi-ve-analiz-notlari.md` — Düğüm adımları, karşılaşılan sorunlar, hook kalıpları ve önerilen 10 içerik fikri.
- `references/kaynaklar.md` — Çalışmada kullanılan tüm araç, platform ve kaynak bağlantıları.
