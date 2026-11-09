# Gridpen: 100.000 hücreli tabloda tek düzenlemeyi hızlandırmak

[English](table-edit-case.md) · **Türkçe** · [Gridpen vitrini](../README.tr.md)

Gridpen’de tablolar, formüller ve grafikler aynı tuvalde çalışıyor. 100.000 dolu hücre ve 1.000 formül içeren yerel bir test panosunda tek hücre düzenlemesi Chromium’da yaklaşık 898 ms sürüyordu. Düzenleme kaydedildikten sonra yeni sonuç ekrana gelene kadar tarayıcının ne yaptığını incelemek istedim.

## Ne değiştirdim?

Düzenlemeyi tuval ve seçim arayüzü boyunca izledim. Görünüm değişmediğinde bile aynı belge nesneleri yeniden okunup dönüştürülebiliyordu. Görünümün daha önce doğruladığı nesne verisini yeniden kullanmasını sağladım. Nesne, zengin içeriği veya bağlantı uçlarından biri değiştiğinde bu veri yenileniyor. Saklanan kopya ilgili görünüme ait olduğu için yalnız o görünümün gösterdiği veriyi kapsıyor.

## Ne ölçtüm?

13 Ekim 2026’daki yerel karşılaştırmada aynı sentetik tabloyu kullandım. Ölçüme başlamadan önce tuvalde ilk nesnenin görünmesini bekledim. Her tarayıcıda değişiklikten önce ve sonra üçer düzenleme çalıştırdım. Tablodaki değerler, düzenlemenin kaydından yeni hücre sonucunun doğrulanmasına kadar geçen sürenin medyanı.

| Tarayıcı | Önce | Sonra |
| --- | ---: | ---: |
| Chromium | 897,9 ms | 565,8 ms |
| WebKit | 490,2 ms | 334,3 ms |
| Firefox | 628,4 ms | 407,9 ms |

Chromium medyanı yaklaşık %37 düştü. İlk iyileştirmeden sonra bu senaryoda tarayıcıda yaklaşık 534 ms süren bir görev hâlâ vardı. Sayılar yukarıdaki yerel test yüküne ait.

## Sonucun doğruluğunu nasıl kontrol ettim?

İlk satırda A1 değeri 1, B1 sonucu 2. B1’de `=A1*2` formülü var. A1’e 42 yazıldığında B1, 84 oluyor. Tarayıcı testi panoyu yeniden açıyor ve dışa aktarılan yedeği de okuyarak girilen değeri, hesap sonucunu ve tablodaki 100.000 hücreyi doğruluyor.

![Gridpen test tablosunda A1 değeri 1’den 42’ye, B1 sonucu 2’den 84’e değişiyor.](../assets/table-edit-case.gif)

Kayıt, aynı sentetik senaryonun daha sonra Chromium’da yapılan ayrı bir koşumundan. Düzenleme akışını gösteriyor. Tablodaki süreler Ekim’deki önce ve sonra ölçümlerinden geliyor.
