# n8n, ScrapeAtlas ve Yapay Zekâ Destekli Viral İçerik Analizi ve Öneri Sistemi

Bu depo; yerel **n8n** (`http://localhost:5678`) iş akışı otomasyonu ve **ScrapeAtlas** entegrasyonu kullanarak **YouTube Shorts**, **Instagram Reels** ve **TikTok** verilerini toplayan, `Split Out` / `Edit Fields` / `Merge` adımlarıyla tek şemada birleştiren ve büyük dil modeli (`qwen3-v1-30b` / Evren API) üzerinden viral kalıplar, hook önerileri ve video fikirleri üreten çalışmayı içerir.

---

## Uçtan Uca İş Akışı Mimarisi

1. **Form Tetikleyici (`On form submission`):** Kullanıcıdan konu/arama girdisi (örneğin `girişimcilik`) alarak akışı başlatır (`konu`, `Gönderildiği Tarih`, `formMode`).
2. **Çoklu Platform Veri Toplama (`ScrapeAtlas`):**
   - **YouTube Shorts:** `List a channel's Shorts` (`https://www.youtube.com/@Google/shorts`) ile `id`, `url`, `title`, `viewCountInt`, `viewCountText` ve açıklama alanlarını alır.
   - **Instagram Reels:** `List Instagram user reels` (kullanıcı kimliği: `25025320`) ile `pk`, `id`, `code`, `oynatma_sayısı`, `Beğeni_sayısı` ve `yorum_sayısı` verilerini çeker.
   - **TikTok:** `Get TikTok top search results` ile `{{ $json.konu }}` ifadesi üzerinden arama sonuçlarını ve video meta verilerini (`süre`, `yükseklik`, `Genişlik`, `oran` vb.) toplar.
3. **Ayrıştırma, Hizalama ve Birleştirme:** `Split Out` / `Split Out1` / `Split Out2` (48 + 12 + 12 öğe) ve `Edit Fields` / `Edit Fields1` / `Edit Fields2` adımlarıyla alanları ortak şemaya hizalar; `Merge` (`Mode: Append`, `Number of Inputs: 3`) ile **72 öğeyi** tek kümeye alır.
4. **Döngüsel LLM Analizi ve Çıktı:** `Aggregate` -> `Split Out3` -> `Loop Over Items` -> `HTTP Request` (`qwen3-v1-30b`) üzerinden video özetleri, hook kalıpları ve 10 içerik fikri üretir; `Edit Fields3` ile `choices` ve `content` alanlarını düzenler.

---

## Öne Çıkan Bulgular ve Çözülen Teknik Sorunlar

- **İçerik Performans Gözlemleri:** Eğlence/oyun (`Happy Hunger Games` - 54.794 izlenme), merak/görsel anlatım (`Stargazing Edition` - 31.464, `In our element` - 18.268) ve simülasyon (`Build a satisfying pie crust simulation with Search` - 12.383) temalarının yüksek etkileşim ürettiği gözlemlendi.
- **Dosya Yazma Yetki Hatası:** `Read/Write Files from Disk` düğümünde görülen `Access to the file is not allowed` kısıtı yerine akış sonunda yapılandırılmış çıktı üretimine geçildi.
- **JSON Gövde ve Tırnak Kaçışı:** `The value in the JSON Body field is not valid JSON` hatası, Expression modunda `JSON.stringify({...})` tek ifade yapısıyla giderildi.
- **Bağlam Kontrolü:** Sistem isteminde yalnızca sağlanan video verilerine dayanma ve sade Türkçe yanıt kuralı tanımlanarak alakasız genellemeler sınırlandı.

---

## Kaynaklar ve Bağlantılar

- **Workflow Kaynağı (Gumroad):** https://aliilhann.gumroad.com/l/viral...
- **Veri Aracı (ScrapeAtlas):** https://scrapeatlas.com?via=C91xvL
- **Sunucu / Barındırma Referansı (RepoCloud):** https://repocloud.io/?ref=vnd5m9u

---

## Depo İçeriği

- `README.md` — Mimari özeti, bulgular, kaynak bağlantıları ve depo haritası.
- `docs/is-akisi-ve-analiz-notlari.md` — Düğüm adımları, veri dönüşümleri ve teknik hata çözümleri.
- `docs/content-ideas-and-hooks.md` — İzlenme tablosu, hook kalıpları ve 10 içerik fikri.
- `evidence/sample-outputs.json` — Platform bazlı örnek JSON alanları ve akış metrikleri.
- `references/kaynaklar.md` — Çalışmada kullanılan tüm araç, platform ve kaynak bağlantıları.
