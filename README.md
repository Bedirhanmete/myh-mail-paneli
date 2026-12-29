# MYH Mail Otomasyon Paneli

Fırat Üniversitesi Milli Yetkinlik Hamlesi topluluğu için hazırlanmış mail paneli. Core team başvurularının sonuçlarını ve etkinlik maillerini tek yerden yönetir.

**Tasarlayan ve geliştiren:** [Bedirhanmete](https://github.com/Bedirhanmete)

> Bu depo yalnızca tanıtım içindir. Kaynak kod paylaşılmaz. Görüntülerdeki kişiler ve adresler uydurmadır.

![Kişiler ekranı: başvurular, kararlar ve kişiye gidecek mail](gorseller/kisiler.jpg)

## Neler yapıyor

- **Başvurular:** Form yanıtlarını tablodan alır. Kabul, red ve komite seçimi tek ekrandan, istenirse toplu yapılır.
- **Kişiye özel kart:** Kabul edilen herkesin adı ve komitesi kart tasarımına yazılır, kart mailin içinde ve PDF olarak gider.
- **Mail şablonları:** Kabul, red, etkinlik daveti, hatırlatma ve teşekkür mailleri düzenlenir. Mailin son hali yazarken görünür.
- **Alıcı listeleri:** Her etkinlik mailinin kendi listesi vardır. Aynı şablon aynı adrese ikinci kez gitmez.
- **Güvenli gönderim:** Önce örnek mail gelir, onaydan sonra herkese tek tek gönderilir. Bağlantı koparsa kimin durumunun belirsiz kaldığı gösterilir.
- **Yerel çalışma:** Panel yalnızca kurulu olduğu bilgisayardan açılır. Başvurular o bilgisayarda durur, mail şifresi şifrelenerek saklanır.

## Ekranlar

**Mail şablonları**

![Core team ve etkinlik şablonlarının listesi](gorseller/sablonlar.jpg)

**Etkinlik maili ve önizlemesi**

![Etkinlik bilgileri, mail metni ve canlı önizleme](gorseller/etkinlik-maili.jpg)

**Alıcılar ve gönderim**

![Alıcı listesi ve her kişinin gönderim durumu](gorseller/alicilar.jpg)

## Kullanılan teknolojiler

Node.js, HTML, CSS ve JavaScript. Mailler SMTP ile gönderilir, kartlar sunucu tarafında çizilir.

## Haklar

© 2026 Bedirhanmete. Tüm hakları saklıdır. Bu depodaki yazı ve görseller izinsiz kullanılamaz, kopyalanamaz ya da dağıtılamaz. Kurum ve topluluk logoları sahiplerine aittir.
