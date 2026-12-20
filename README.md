# TCDD Teknik Dijital Süreç Yönetim Sistemi

TCDD Teknik'teki stajımda geliştirdiğim kurumsal web sistemi. Arıza, refakat ve imalat raporlarını tek merkezde toplar, resmi belgeyi formdan otomatik üretir.

**Rolüm:** Süreç analizi, sistem tasarımı ve yazılım geliştirme<br>**Durum:** Staj projesi, 2025

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/tcdd-tel.png">
  <img src="gorsel/tcdd.png" width="100%" alt="TCDD Teknik sistemi: sahada doldurulan arıza raporu formu ve formdan otomatik oluşan resmi belge. Örnek verilerle hazırlanmıştır.">
</picture></p>

<sub>Görseller örnek verilerle hazırlanmıştır.</sub>

## Süreç Nasıl Değişti

| Önceki süreç | Geliştirilen sistem |
| :-- | :-- |
| Formlar yalnızca ofisteki şirket bilgisayarlarında dolduruluyordu. | Personel kendi hesabıyla telefondan veya bilgisayardan doldurur. |
| Fotoğraflar Excel formuna elle ekleniyordu. | Fotoğraflar formdan yüklenir, resmi belgeye otomatik yerleşir. |
| Formlar mesajlaşma uygulaması üzerinden paylaşılıyordu. | Kayıtlar ve belgeler tek merkezde tutulur, yetkiye göre erişilir. |
| Geçmiş formlar yazışmalarda aranıyordu. | Yönetici tarih, sistem, firma veya personele göre arar ve filtreler. |

## Nasıl Geliştirdim

- **Süreç analizi:** Sahadaki mühendis ve teknik personelle görüşerek raporlama sürecindeki darboğazları belirledim.
- **Belge üretimi:** Form verisi ve fotoğraflar kurumun Word şablonuna otomatik yerleşir. Fotoğrafların yönü ve boyutu belgeye göre düzeltilir.
- **Erişim kontrolü:** Personel yalnızca kendi kaydını görüntüler, yönetici bütün kayıtlara erişir.
- **Arama:** Yönetici kayıtları tarih, sistem, firma ve personele göre filtreler.

## Sonuç

Sistemi kurum yönetimine sundum ve olumlu değerlendirildi. Kurumsal onay süreci tamamlanmadığı için canlı kullanıma alınmadı.

## Teknolojiler

`Python` `Django` `SQLite` `docxtpl` `Pillow`

<sub>Bu depo tanıtım amaçlıdır, kaynak kodu gizlidir.</sub>
