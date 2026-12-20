# TCDD Teknik Dijital Süreç Yönetim Sistemi

TCDD Teknik'teki stajımda geliştirdiğim kurumsal web sistemi. Arıza, refakat ve imalat raporlarını tek merkezde toplar, resmi belgeyi formdan otomatik üretir.

**Rolüm:** Süreç analizi, sistem tasarımı ve yazılım geliştirme<br>**Durum:** Staj projesi, 2025

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/tcdd-tel.png">
  <img src="gorsel/tcdd.png" width="100%" alt="TCDD Teknik sistemi: sahada doldurulan arıza raporu formu ve formdan otomatik oluşan resmi belge. Örnek verilerle hazırlanmıştır.">
</picture></p>

<sub>Görseller örnek verilerle hazırlanmıştır.</sub>

## Problem

Saha ekipleri raporları ofisteki bilgisayarlarda Excel ile hazırlıyor ve mesajlaşma uygulaması üzerinden paylaşıyordu. Kayıtlar dağınık kalıyor, geçmiş raporlara erişim ve kurumsal takip zorlaşıyordu.

## Nasıl Çözdüm

### Süreç analizi

Sahadaki mühendis ve teknik personelle görüşerek raporlama akışını ve darboğazlarını belirledim. Veri modelini arıza, refakat ve imalat süreçlerine göre kurdum.

### Belge otomasyonu

Form verisi ve saha fotoğrafları kurumun resmi Word şablonuna otomatik işlenir. Fotoğraflar çalışma öncesi ve sonrası olarak ayrılır, yönü ve boyutu belgeye göre düzenlenir.

### Kayıt bütünlüğü

Her rapor türü kendi numara dizisini kullanır. Form numarası sunucuda, tek veritabanı işlemi içinde atanır.

### Erişim ve arşiv

Erişim role göre ayrılır: personel kendi raporlarını, yönetici bütün arşivi görür. Yönetim ekranı, kayıtları tarih, sistem, firma ve personele göre sorgular.

## Sonuç

Sistemi kurum yönetimine sundum ve olumlu değerlendirildi. Kurumsal onay süreci tamamlanmadığı için canlı kullanıma alınmadı.

## Teknolojiler

`Python` `Django` `SQLite` `docxtpl` `Pillow`

<sub>Bu depo tanıtım amaçlıdır, kaynak kodu gizlidir.</sub>
