# 👗 Virtual Try-On — Sanal Kıyafet Deneme

Kullanıcının fotoğraf ve videosundan **3D avatar** oluşturup kıyafetleri sanal olarak denemesini sağlayan mobil uygulama.

> 🔒 Kaynak kodu gizlidir. Bu sayfa projeyi tanıtmak içindir.

## Ne yapıyor?
- 📱 Kullanıcı mobil uygulamadan fotoğraf veya kısa bir video çeker
- 🎞️ Video karelere ayrılır, kişi arka plandan maskelenir
- 🧍 Görüntüden 3D insan modeli (avatar) oluşturulur
- 👕 Kıyafetler avatar üzerinde gösterilir, kullanıcı önizleme ekranında inceler

## Mimari
```
Flutter mobil uygulama  ──HTTPS──▶  Python API  ──▶  Kare çıkarma + maskeleme  ──▶  3D avatar (PIFuHD)
        ▲                                                                              │
        └──────────────────────────── avatar önizleme ◀────────────────────────────────┘
```

## Teknolojiler
| Katman | Teknoloji |
|---|---|
| Mobil | Flutter, Dart |
| Sunucu | Python API, video yükleme sunucusu |
| Görüntü işleme | Kare çıkarma, maskeleme |
| 3D | PIFuHD (açık kaynak 3D insan modeli) entegrasyonu |
| Güvenlik | HTTPS ile güvenli veri aktarımı, kişisel veri gizliliği |

## Ekranlar
- Avatar oluşturma ekranı
- Avatar önizleme ekranı
- 3D avatar ekranı

📅 2025
