# Ufuk Mimarlık

Ufuk Mimarlık için hazırlanan, mimari projeleri ve iç mekân tasarımlarını tanıtan etkileşimli web sitesi demosu.

[Canlı demoyu aç](https://aleynaertinnn.github.io/ufuk-demo/)

## Demoda neler var?

- **3B atölye** — Ana sayfada kaydırmaya tepki veren bir atölye sahnesi ve mimari maket.
- **Proje portfolyosu** — Akdeniz Yaşamı, Avlulu Yaşam, Düşey Yaşam ve Ortak Mekân için ayrı proje sayfaları.
- **Mekânını Keşfet** — Atmosfer, malzeme ve renk seçimleriyle kişisel bir mimari ilham panosu oluşturma deneyimi.
- **İletişim ve yasal bilgilendirmeler** — İletişim sayfası ile gizlilik, çerezler, KVKK ve kullanım koşulları sayfaları.

## Yerelde önizleme

Bu depo, Next.js ile üretilmiş statik site çıktısını içerir ve GitHub Pages üzerinde yayınlanır. Çıktıdaki varlık yolları `/ufuk-demo/` önekiyle başladığı için yerelde de siteyi aynı adres yolu altında sunun.

Depoyu aşağıdaki komutlarla klonlayıp Python 3 ile önizleyebilirsiniz. Depo zaten bilgisayarınızdaysa ikinci komutu, `ufuk-demo` klasörünü içeren üst dizinde çalıştırın.

```sh
git clone https://github.com/Aleynaertinnn/ufuk-demo.git
python3 -m http.server 8000 --bind 127.0.0.1
```

Tarayıcıda [yerel demoyu açın](http://127.0.0.1:8000/ufuk-demo/).

## Depo yapısı

| Yol | İçerik |
| --- | --- |
| `index.html` | Ana sayfanın statik HTML çıktısı |
| `projeler/` | Proje listesi ve proje detayları |
| `mekanini-kesfet/` | İlham panosu deneyimi |
| `iletisim/` ve `yasal/` | İletişim ve yasal bilgilendirme sayfaları |
| `images/` | Site ve proje görselleri |
| `models/` | Atölyenin GLB formatındaki 3B varlıkları |
| `_next/` | Next.js tarafından üretilen JavaScript, CSS ve diğer statik varlıklar |

3B varlıkların ayrıntıları için [model dokümantasyonuna](models/README.md) bakabilirsiniz. Bu depoda uygulamanın kaynak kodu ve model üretim betikleri bulunmadığından, önizleme hazır site çıktısını kullanır.
