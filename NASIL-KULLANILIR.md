# Hokusai Archive: Nasıl Kullanılır?

Bu klasör sitenin tamamı. GitHub'a yüklediğinde GitHub Pages siteyi kendisi kuruyor. Senin işin sadece metin dosyalarını düzenlemek.

## Klasörler

| Klasör / dosya | Ne işe yarar |
|---|---|
| `_yamalar/` | Her Türkçe yama bir `.md` dosyası |
| `_incelemeler/` | Her inceleme bir `.md` dosyası |
| `_yazilar/` | Her yazı bir `.md` dosyası |
| `_sablonlar/` | Yeni içerik için hazır şablonlar (sitede görünmez) |
| `_data/simdi.yml` | Ana sayfadaki "Şu an oynuyorum / yazıyorum" kutuları |
| `_config.yml` | Site adı ve iletişim bilgilerin |
| `hakkimda.md` | Hakkımda sayfası |
| `index.html` | Ana sayfa (giriş yazısını buradan değiştir) |
| `assets/img/` | Kapak görselleri |

## Yeni bir şey eklemek

1. `_sablonlar/` içinden uygun şablonu aç ve içeriğini kopyala.
2. GitHub'da ilgili klasöre gir (örneğin `_incelemeler`), **Add file → Create new file** de.
3. Dosya adını yaz: küçük harf, Türkçe karakter yok, boşluk yerine tire. Örnek: `silent-hill-2.md`
4. Şablonu yapıştır, doldur, **Commit changes** de.
5. 1-2 dakika sonra site güncellenir.

## Dikkat edilecekler

- `---` çizgileri arasındaki kısım ayarlar. İki nokta üst üsteden (`:`) sonra bir boşluk bırak ve metinleri tırnak içinde yaz.
- Tarih biçimi: `2026-12-20` (yıl-ay-gün).
- Görsel eklemek için resmi `assets/img/` klasörüne yükle, sonra dosyada `kapak: "/assets/img/resim-adi.jpg"` yaz.
- Yama zip dosyalarını siteye değil, GitHub'ın **Releases** bölümüne ya da Drive/Mega'ya yükle. Linkini `indirme_linki:` satırına yaz.
- Bir şey bozulursa GitHub'daki **Actions** sekmesinde kırmızı bir çarpı görürsün. Hatanın ekran görüntüsünü Claude'a at.
