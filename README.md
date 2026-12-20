# TCDD Teknik Dijital Süreç Yönetim Sistemi

TCDD Teknik için geliştirdiğim kurumsal web sistemi. Arıza, refakat ve imalat raporlarını tek merkezde toplar; resmi belgeyi formdan otomatik üretir.

**Rol:** Süreç analizi, sistem tasarımı ve full-stack geliştirme<br>**Durum:** Kurum yönetimine sunuldu ve olumlu değerlendirildi, 2025

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/tcdd-tel.png">
  <img src="gorsel/tcdd.png" width="100%" alt="TCDD Teknik sistemi: sahada doldurulan arıza raporu formu ve formdan otomatik oluşan resmi belge. Örnek verilerle hazırlanmıştır.">
</picture></p>

<sub>Görseller örnek verilerle hazırlanmıştır.</sub>

## Teknik Zorluk

Saha ekipleri raporları Excel ile hazırlıyor ve mesajlaşma uygulamaları üzerinden paylaşıyordu. Kayıtlar dağınık kalıyor, geçmiş raporlara erişim ve kurumsal takip zorlaşıyordu.

## Mimari ve Çözümler

### Süreç Analizi

Sahadaki mühendis ve teknik personelle görüşerek raporlama akışını ve darboğazları belirledim. Veri modelini arıza, refakat ve imalat süreçlerine göre kurguladım.

### Belge Otomasyonu

Form verisi ve saha fotoğrafları kurumun resmi Word şablonuna otomatik işlenir. Fotoğraflar çalışma öncesi ve sonrası olarak ayrılır, yönü ve boyutu belgeye göre düzenlenir.

### Kayıt Bütünlüğü

Her rapor türü kendi numara dizisini kullanır. Form numarası sunucuda, tek veritabanı işlemi içinde atanır; çakışan numara oluşmaz.

### Rol Bazlı Erişim ve Arşiv

Personel yalnızca kendi raporlarını, yönetici bütün arşivi görür. Yönetim ekranı kayıtları tarih, sistem, firma ve personele göre sorgular.

## Teknoloji Yığını

`Python` `Django` `SQLite` `docxtpl` `Pillow`

<sub>Bu depo projenin tanıtım sayfasıdır; kaynak kodu gizlidir.</sub>
