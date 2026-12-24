# 💻 Bilişim Teknolojilerine Giriş (BLT105) — Çalışma Modülü

> 🎓 Kapadokya Üniversitesi · 2026–2027 Güz  
> 🧩 Bilişim Teknolojilerine Giriş dersi için haftalara ayrılmış interaktif quiz ve flash kart uygulaması.  
> 🌐 Ders, **Cisco Networking Academy IT Essentials** müfredatına dayanmaktadır.

Bu modül, 4.–14. haftalarda işlenen konuları **580 soru** (465 çoktan seçmeli + 115 boşluk doldurma) ve **115 flash kart** ile pekiştirmek için hazırlanmıştır. Her sorudan sonra kısa bir açıklama gösterilir; öğrenci yalnızca doğru cevabı değil, **neden doğru olduğunu** da öğrenir. 💡

## 🔗 Canlı Erişim

**[🚀 Quiz'i başlat](https://haticetheengineer.github.io/BLT105_QuizApp/)**  
**[🃏 Flash kartları aç](https://haticetheengineer.github.io/BLT105_QuizApp/#kartlar)**

## 📅 Haftalar

| Hafta | Konu | Soru |
|---|---|---|
| 🛠️ 4 | Koruyucu Bakım ve Sorun Giderme | 50 |
| 🌐 5 | Ağ Türleri, Protokoller ve Ağ Cihazları | 50 |
| 🔢 6 | Ağ Yapılandırması: IP, DNS, DHCP, NAT | 50 |
| 💻 7 | Dizüstü Bilgisayarlar ve Mobil Cihazlar | 50 |
| 🖨️ 8 | Yazıcılar | 60 |
| ☁️ 9 | Sanallaştırma ve Bulut Bilişim | 60 |
| 🪟 10 | Windows Kurulumu ve Disk Yönetimi | 60 |
| 🗂️ 11 | Windows: Dosya Yönetimi ve Sistem Araçları | 50 |
| 📱 12 | Mobil, Linux ve macOS İşletim Sistemleri | 50 |
| 🔐 13 | Güvenlik ve Ağ Güvenliği | 50 |
| 🤝 14 | Müşteri İletişimi, Dokümantasyon, Adli Bilişim ve Betikler | 50 |

## ✨ Özellikler

- 📅 **Hafta seçimi:** Bir haftaya dokunarak yalnızca o haftayı çöz; istersen birden fazla hafta ekle ya da **Tüm haftalar** ile hepsini birlikte çalış.
- 🔀 **Karışık sıra:** İşaretlersen sorular karışık, işaretlemezsen sırayla gelir.
- ✅ **Anlık geri bildirim:** Doğru şık yeşil, yanlış seçilen şık kırmızı olur; doğru cevap ve kısa açıklama gösterilir.
- ✍️ **Boşluk doldurma:** Cevabı yazıp kontrol et; farklı yazımlar ve küçük yazım hataları kabul edilir. Gerekirse **"Cevabım aslında doğruydu"** ile düzeltebilirsin.
- 🎛️ **Soru türü filtresi:** Yalnızca çoktan seçmeli ya da yalnızca boşluk doldurma çalışabilirsin.
- 📊 **Hafta bazlı sonuç:** Sonuç ekranında hangi haftada ne kadar başarılı olduğun görünür.
- 🔁 **Yanlışları tekrar çöz:** Yalnızca yanlış yaptığın sorularla yeni tur başlat.
- 💾 **Kaldığın yerden devam:** İlerlemen aynı tarayıcıda saklanır.
- ⌨️ **Klavye desteği:** A–D (veya 1–4) şık seçer, → / Enter sonraki, ← önceki soru.
- 📱 **Mobil uyumlu:** Telefon, tablet ve bilgisayarda çalışır.

## 🃏 Flash Kartlar

- 🔄 Karta dokun, arka yüzde cevabı ve kabul edilen diğer yazımları gör.
- ✅ **Biliyorum / ↻ Tekrar et** ile işaretle, sayaçla takip et.
- 🎯 **Yalnızca "Tekrar et" dediklerim** ile emin olmadığın kartlara odaklan.
- 📅 Hafta filtresi ve 🔀 karışık sıra seçenekleri.
- ⌨️ Klavye: Boşluk çevirir, ← → geçiş, B biliyorum, T tekrar et.

## 🎯 Kullanım

1. 🔗 Yukarıdaki bağlantıya tıkla.
2. 📅 Bir hafta seç ya da **Tüm haftalar**'ı kullan.
3. 🔀 İstersen **Soruları karışık sırayla getir** kutusunu işaretle.
4. ▶️ **Çalışmaya Başla**'ya bas, soruları çöz, açıklamaları oku.
5. 📊 Sonuç ekranında zayıf haftalarını gör ve yanlışlarını tekrar çöz.

## 💡 Öğrencilere Not

- 🤔 Gelişigüzel işaretlemek yerine **düşünerek cevap ver**.
- 📖 Yanlış yaptığında açıklamayı dikkatle oku.
- 🃏 Sınavdan önce flash kartlarla kavramları hızlıca tekrar et.
- 🔁 Modülü birden fazla kez çözmek kavramları kalıcı hâle getirir.

## 🛠 Teknik Bilgi

- 📄 `index.html` — arayüz, quiz ve flash kartlar (vanilla JavaScript)
- 🗃️ `questions.json` — 580 soru, cevaplar ve açıklamalar
- 🖼️ `thumb.png` — bağlantı paylaşıldığında görünen önizleme görseli
- 🔐 İlerleme yalnızca kullanıcının kendi tarayıcısında (localStorage) tutulur; hiçbir veri gönderilmez.
- 🌐 Sorular `questions.json` dosyasından yüklendiği için sayfa bir web sunucusu üzerinden (ör. GitHub Pages) açılmalıdır.

## 📝 Lisans

Bu materyal, Kapadokya Üniversitesi Bilişim Teknolojilerine Giriş (BLT105) dersi kapsamında eğitim amaçlı hazırlanmıştır. Ders içi kullanım için serbesttir.

## 👩‍🏫 Hazırlayan

**Hatice Tekiş**  
Öğr. Gör., Kapadokya Üniversitesi

---

*📬 Sorularınız veya geri bildirimleriniz için ders sorumlusuyla iletişime geçebilirsiniz.*
