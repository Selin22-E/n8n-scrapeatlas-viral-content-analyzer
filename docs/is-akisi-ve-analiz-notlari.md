# n8n ve ScrapeAtlas ile Viral İçerik Analizi: Teknik Notlar ve Bulgular

## 1. İş Akışı Düğümleri ve Veri Akışı
- **Tetikleyici (`On form submission`):** `konu` alanı (`girişimcilik` testi), `Gönderildiği Tarih` ve `formMode` üretir.
- **ScrapeAtlas Düğümleri:**
  - YouTube Shorts (`List a channel's Shorts`)
  - Instagram Reels (`List Instagram user reels`)
  - TikTok (`Get TikTok top search results` -> `{{ $json.konu }}`)
- **Dönüşüm ve Birleştirme:** `Split Out` / `Split Out1` / `Split Out2` (48, 12, 12 öğe) -> `Edit Fields` / `Edit Fields1` / `Edit Fields2` -> `Merge` (`Mode: Append`, `Number of Inputs: 3`, 72 öğe).
- **LLM Analizi ve Çıktı:** `Aggregate` -> `Split Out3` -> `Loop Over Items` -> `HTTP Request` (`qwen3-v1-30b`) -> `Edit Fields3` (`choices` ve `content`).

## 2. Karşılaşılan Teknik Sorunlar ve Çözümleri
1. **Dosya Yazma Yetki Hatası:** `Read/Write Files from Disk` düğümünde `Access to the file is not allowed` hatası alınmış; akış sonunda yapılandırılmış çıktı üretimi kullanılmıştır.
2. **JSON İfade ve Tırnak Kaçış Hatası:** `The value in the JSON Body field is not valid JSON` hatası, gövdenin Expression modunda `JSON.stringify({...})` tek ifade yapısıyla kurulmasıyla çözülmüştür.
3. **Bağlam Dışı Yanıtların Önlenmesi:** Sistem isteminde yalnızca sağlanan video verilerine dayanma ve sade Türkçe yanıt kuralı verilmiştir.

## 3. Örnek Performans Özeti, Hook Kalıpları ve İçerik Fikirleri
- **Örnek YouTube İzlenmeleri:** *Happy Hunger Games* (54.794), *Google Search Task: Stargazing Edition* (31.464), *In our element* (18.268), *Build a satisfying pie crust simulation with Search* (12.383), *Good food. Great friends* (463).
- **Öne Çıkan Hook Kalıpları:** Doğrudan eylem çağrısı, yapabilirlik/davet vurgusu, görsel/yapay zekâ vurgusu, merak ve duygu odaklı ifadeler.
- **Üretilen İçerik Fikirleri (10 Adet):** Kısa form video platformları (YouTube Shorts, Instagram Reels, TikTok) için etkileşim ve simülasyon/keşif kurgularına dayalı 10 başlık ve içerik kurgusu oluşturulmuştur.
