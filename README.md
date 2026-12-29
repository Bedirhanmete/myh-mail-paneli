# MYH Mail Otomasyon Paneli

Fırat Üniversitesi Milli Yetkinlik Hamlesi topluluğu için geliştirdiğim mail otomasyonu ve onu yönettiğim, yerelde çalışan arayüz.

Core team başvurularının sonuçlarını tek tek mail yazarak duyurmak yerine bu işi otomatikleştirdim. Kararı arayüzden veriyorum, otomasyon her kişinin mailini adıyla ve komitesiyle hazırlayıp kendi adresine gönderiyor. Etkinlik maillerini de aynı yerden yolluyorum.

**Tasarlayan ve geliştiren:** [Bedirhanmete](https://github.com/Bedirhanmete)

> Bu depoyu projeyi tanıtmak için açtım, kaynak kodunu paylaşmıyorum. Görüntülerdeki kişiler ve adresler uydurmadır.

![Kişiler ekranı: başvurular, kararlar ve kişiye gidecek mail](gorseller/kisiler.jpg)

## Nasıl çalışıyor

1. Form yanıtlarını tablodan arayüze aktarıyorum.
2. Herkese kabul ya da red veriyor, kabul edilenlerin komitesini seçiyorum.
3. Otomasyon her kişinin mailini hazırlıyor, kabul edilenlere adı ve komitesi yazılı bir kart üretiyor.
4. Önce kendime örnek mail gönderip kontrol ediyorum.
5. Onayladığımda mailler sırayla, herkesin kendi adresine gidiyor.

## Otomasyonda neler var

- **Kişiye özel mail:** İsim, komite ve etkinlik bilgileri metindeki yerlerine kendiliğinden yazılıyor.
- **Kişiye özel kart:** Kart hem mailin içinde görünüyor hem PDF olarak ekleniyor.
- **Tekrar koruması:** Maili gitmiş birine aynı mail ikinci kez gitmiyor.
- **Hata takibi:** Gönderilemeyen mailleri gösteriyor. Bağlantı koparsa gidip gitmediği belli olmayan kişiyi ayrıca işaretliyor.

## Arayüzde neler var

Arayüzü tarayıcıda açılacak ama yalnızca kendi bilgisayarımda çalışacak şekilde yaptım. Başvurular bilgisayarımda duruyor, mail şifresini şifreleyerek saklıyorum.

**Mail şablonları:** Kabul, red, davet, hatırlatma ve teşekkür maillerini buradan yönetiyorum.

![Core team ve etkinlik şablonlarının listesi](gorseller/sablonlar.jpg)

**Canlı önizleme:** Metni yazarken mailin son halini yanında görüyorum.

![Etkinlik bilgileri, mail metni ve canlı önizleme](gorseller/etkinlik-maili.jpg)

**Alıcılar ve gönderim:** Her etkinlik mailinin kendi listesi var, kime gittiğini tek tek görebiliyorum.

![Alıcı listesi ve her kişinin gönderim durumu](gorseller/alicilar.jpg)

## Kullandığım teknolojiler

Otomasyon için Node.js, arayüz için HTML, CSS ve JavaScript kullandım. Mailler SMTP ile gidiyor.

## Haklar

© 2026 Bedirhanmete. Tüm hakları saklıdır. Bu depodaki yazı ve görseller izinsiz kullanılamaz, kopyalanamaz ya da dağıtılamaz. Kurum ve topluluk logoları sahiplerine aittir.
