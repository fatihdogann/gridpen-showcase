# Gridpen

[English](README.md) · **Türkçe**

**Düşün, hesapla ve görselleştir; tek çalışma alanında.**

Gridpen; tabloları, hesaplamaları, grafikleri, notları ve sunumları sonsuz bir tuvalde birleştirir.
Sayfalar, çizimler ve veri birbirine bağlanabilir; bir tablo değişince ona bağlı
grafik de aynı çalışma alanında güncellenir.

| Bağlantı | Kullanım |
| --- | --- |
| [Canlı uygulama](https://gridpen.mehmetfatihdogan.com.tr/app) | Hesapla çalışma alanına erişim |
| [Etkileşimli demo](https://gridpen.mehmetfatihdogan.com.tr/demo?node=finance) | Örnek finans panosunu tarayıcıda deneme |
| [Tanıtım sitesi](https://gridpen.mehmetfatihdogan.com.tr/) | Özellikler ve ürün anlatımı |
| [Kullanım rehberleri](https://gridpen.mehmetfatihdogan.com.tr/#guides) | Ekran görüntülü adım adım rehberler, AI ajanıyla çalışma dahil |
| [Performans vakası](docs/tablo-duzenleme-vakasi.md) | 100.000 hücreli tabloda tek düzenleme, tarayıcı ölçümleri ve ekran kaydı |

![Gridpen: masaüstü ve iPhone'da tablolar, hesap kartları, bağlı grafikler ve akış diyagramı içeren finans panosu](assets/card-tr.webp)

## Teknik öne çıkanlar

- **Kendi formül motoru:** `FILTER`, `SORT` ve `UNIQUE` dahil Excel sözdizimli formüller; hücre değişince bağlı grafikler yeniden hesaplanır.
- **CRDT ile önce cihazda:** panolar cihazda Yjs belgesi olarak tutulur ve internetsiz çalışır; bulut eşitleme çalışma alanı bazında isteğe bağlıdır.
- **Ölçekte ölçüldü:** 100.000 hücreli tabloda tek düzenleme tarayıcıda ölçüldü ve [vaka notunda](docs/tablo-duzenleme-vakasi.md) belgelendi.
- **Sınırlı AI erişimi:** ajanlar MCP üzerinden, hesap oturumundan ayrı kimlik bilgileri ve pano bazlı yetkilerle bağlanır.
- **Rol bazlı paylaşım:** davetler varsayılan olarak yalnız görüntüleme yetkisi verir; katılım doğrulanmış hesap ister.

## Özellikler

- **Sonsuz tuval:** şekiller, kalem, bağlantılar, notlar, çerçeveler ve hizalama araçları.
- **Tablolar ve hesaplama:** hücre düzenleme, `FILTER`, `SORT` ve `UNIQUE` dahil Excel sözdizimli formüller, sıralama/filtreleme ve veri içe/dışa aktarma.
- **Veriye bağlı grafikler:** tabloları grafiklerle aynı panoda yorumlama.
- **Zengin metin sayfaları:** hazır sayfa düzenleri, tablo ve bilgi kutuları, görev listeleri, kod ve Markdown, matematik ve dosyalar.
- **Sunumlar:** panodan slaytlar, konuşmacı notu ve sunum modu; PDF veya PowerPoint dosyasından başlatma.
- **Görevler:** son tarih ve sorumlulu kanban ile kontrol listeleri, takvim görünümü.
- **İçe/dışa aktarma:** PowerPoint, Excalidraw çizimi ve PDF içe; pano, sayfa ve slayt dışa aktarımı.
- **Ortak çalışma:** aynı anda birden çok kişiyi davet etme, canlı imleç ve tepkiler.
- **Çalışma alanları:** pano ve sayfa düzeni, pano içeriğinde arama, çöp kutusu ve yedekleme.
- **Çevrimdışı çalışma ve eşitleme:** cihazda kayıt, isteğe bağlı bulut eşitlemesi; Türkçe/İngilizce ve açık/koyu tema.
- **AI ajanı bağlantısı:** MCP destekleyen bir ajan, kapsamlandırılmış izinlerle tablo hazırlar ve panoyu düzenler; uygulamada ajan penceresi ve kullanım rehberleri vardır.

![Gridpen sunumları: slayt listesi, tablo ve grafik içeren slayt, konuşmacı notu](assets/deck-tr.webp)
![Gridpen görevleri: son tarihli ve sorumlulu kontrol listesi ile kanban](assets/tasks-tr.webp)
![Gridpen AI ajanı penceresi: bağlantı durumu ve izin verilen panolar](assets/agent-tr.webp)

## Teknoloji

| Katman | Teknoloji ve görevi |
| --- | --- |
| Arayüz | React, TypeScript, Vite; tuval ve düzenleme araçları |
| Belge modeli | Yjs; CRDT tabanlı belge durumu |
| Yerel kayıt | IndexedDB, y-indexeddb; cihazda kalıcı belge kayıtları |
| Hesap ve API | Node.js, Hono, SQLite; oturum, erişim ve eşitleme |
| Hesaplama ve görselleştirme | Kendi Excel sözdizimli formül motoru, Formula.js, ECharts |
| Metin / kod / PDF | Tiptap, CodeMirror, PDF.js, KaTeX |
| Kontroller | Vitest, Playwright ve TypeScript |

## Mimari

```mermaid
flowchart LR
    UI[React - tuval, tablo ve sayfalar] --> Doc[Yjs belge modeli]
    Doc <--> Local[(IndexedDB)]
    Doc <-->|İsteğe bağlı eşitleme| API[Hono API]
    API --> DB[(SQLite - hesap ve belge kayıtları)]
    API --> Assets[Dosya / varlık deposu]
    Agent[Yetkilendirilmiş AI ajanı - MCP] --> API
```

Yjs belge modeli yerel çalışma ile sunucu eşitlemesi arasında ortak veri biçimidir.
Tablo hesaplama, grafik ve metin düzenleme katmanları bu model üzerinde çalışır.
Agent erişimi, hesap oturumundan ayrı ve yetki kapsamıyla sınırlandırılır.

## Geliştirici

**Mehmet Fatih Doğan** — ürün tasarımı, tuval ve belge modeli, hesaplama/grafik
entegrasyonları, API, veri eşitleme, testler ve dağıtım.

[Portfolyo ve iletişim](https://mehmetfatihdogan.com.tr/) · [GitHub](https://github.com/fatihdogann)

Bu depo ürün tanıtımı ve mimari özetini içerir. Görseller örnek pano verileridir;
gizlilik ve kullanım koşulları canlı sitededir.
