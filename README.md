# apps — destek ve gizlilik sayfaları

Üç iOS uygulamasının App Store'a verilen **Support URL** ve **Privacy Policy
URL** adresleri buradan yayınlanıyor. Depo bu yüzden **public**: GitHub Pages
private depoyu ücretsiz planda yayınlamıyor, uygulama depoları ise private
kalıyor.

| Uygulama | Destek | Gizlilik |
|---|---|---|
| Benim Cüzdanım | `/benim-cuzdanim/` | `/benim-cuzdanim/privacy/` |
| Benim Aracım | `/benim-aracim/` | `/benim-aracim/privacy/` |
| Sparkpath / Akım Yolu | `/sparkpath/` | `/sparkpath/privacy/` |

Kök adres: <https://seff34.github.io/apps/>

## Kurallar

- **Burada yalnız yayımlanan HTML durur.** Kaynak kod, ekran görüntüleri,
  App Store metinleri ve inceleme notları uygulamanın kendi private deposunda
  kalır — buraya kopyalanmaz.
- Bu sayfalar **tek kopya**. Uygulama depolarındaki eski `docs/*.html`
  kopyaları kaldırıldı; bir metin değişecekse burada değişir.
- Gizlilik metni uygulamanın içindeki metinle (`PrivacyPolicyView`,
  yardım ekranı) **aynı şeyi söylemek zorunda**. Biri değişirse diğeri de
  aynı gün değişir.
- Yayın: `main` dalına push, GitHub Pages kökten (`/`) servis ediyor.
  Derleme adımı yok, düz HTML.
