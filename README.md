# YZM101 - Ödev: Algoritma ve Dokümantasyon
* Öğrenci Adı Soyadı:** MEHMET ESAT KAYA
* Öğrenci Numarası:** 260411901
* Seçilen Senaryo:** Senaryo B
* ## 1. Problem Tanımı ve Süreç
-Sistem süreci:  Sistem bir öğrencinin Vize ve Final notlarını vizenin %40 ını finalinde %60 ını alarak topluyor ardından elde edilen notu ve o notun Harf Notu karşılığını söylüyor

- Girdi: sisteme Vize bölümüne Vize notunuzu Final bölümüne Final notunuzu giriyorsunuz

- Çıktı: vizenin %40 ını finalin %60 ı ile topluyor elde edilen notu ve bu notun Harf notu karşılığını ekrana yazıyor
## 2. Sözde Kod (Pseudocode)
Aşağıdaki kod bloğu içine algoritmanızın adımlarını yazın:
```text
Başla
    Vize ve Final notunu gir
    ortalama = (Vize x 0,4) + (Final x 0,6)
        Eğer ortalama < 40 ise Harf = FF (Kaldı)
        Değilse Eğer Ortalama ≥ 90 ise Harf = AA
        Değilse Eğer Ortalama ≥ 85 ise Harf = BA, Değilse Eğer Ortalama ≥ 75 ise Harf = BB
        Değilse Eğer Ortalama ≥ 65 ise Harf = CB, Değilse Eğer Ortalama ≥ 55 ise Harf = CC
        Değilse Eğer Ortalama ≥ 45 ise Harf = DC, Hiçbiri Değilse Harf = DD
    Ortalamayı ve Harf Notunu yaz
Bitir
````

## 3. Akış Şeması (Flowchart)
![Akış Şeması](assets/flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar
* Akış Şeması Aracı: draw.io
* Kısa Değerlendirme: Sözde kod kısmında satırları sığdırma konusunda biraz zorlandım 6-10 satır arasında olmasını istediğiniz için.

## 5. Depo Bağlantısı
https://github.com/Esatkaya17/yzm101-odev
