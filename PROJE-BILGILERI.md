# SOS Yapım — 3D Müzik Atölyesi & Katalog Projesi (`sosyapim.com.tr`)

Bu klasör **SOS Yapım (`sosyapim.com.tr` / YouTube `@SosYapım`)** için hazırlanan tüm web sitesi verilerini, logoyu, gerçek YouTube klip ID'lerini, izlenme sayılarını ve çalışan 3D stüdyo prototipini içerir.

## Klasör İçeriği
- **`index.html`** — Three.js ile hazırlanmış 3D Müzik Atölyesi (SSL miks konsolu, kare akustik panelli koyu beton duvarlar, tavandan sarkan neon SOS logosu, yerde SOS amblemli yuvarlak halı, solda/sağda 56 kliplik `KATALOĞUMUZ` rafları, sol duvarda YouTube izlenme sırasına göre 15 kliplik `★ POPÜLER KLİPLER` vitrini, `▶ Klibi İzle` video oynatıcı ve `♪ Sadece Dinle` / `♪ Ortam Sesi` arka plan müzik çalar).
- **`logo.jpg`** — Resmi SOS Yapım kırmızı logosu.
- **`concrete_wall.jpg`** — Koyu brüt beton stüdyo duvar dokusu.
- **`studio-room.jpg`** — Açılış ekranında kullanılan özgün, foto-gerçekçi müzik stüdyosu görseli.
- **`mixer-surface.jpg`** — 3D mikser masasının üst yüzeyi için özel hazırlanmış gerçekçi konsol dokusu.
- **`videos.json`** — `sosyapim.com.tr` sitesinden çekilen **56 video klibin** tam listesi (`id`, `title`, `artist`).
- **`views.json`** — YouTube `@SosYapım` kanalından çekilen **56 video klibin gerçek izlenme sayılarına göre büyükten küçüğe sıralı** tam listesi.
- Mobil görünümde sahne kadrajı ve gezinme kontrolleri telefon ekranlarına göre uyarlanmıştır.

## Marka & Site Bilgileri
- **Marka:** SOS Yapım
- **Slogan:** Müziğin Her Hali Burada / Bağımsız müziğin yeni sesi
- **Web:** https://www.sosyapim.com.tr
- **YouTube:** https://www.youtube.com/@SosYapım
- **E-posta:** sosyapim@gmail.com
- **Hizmetler:**
  1. **Stüdyo Prodüksiyon:** Profesyonel kayıt, mix & mastering, üst düzey aranjman ve sound design.
  2. **4K Klip Yönetimi:** Senaryodan kurguya kadar sinematik video klip çekimleri ve yönetmenlik.
  3. **Telif Hakları Yönetimi:** YouTube Content ID, edisyon sözleşmeleri ve dijital hak koruması.
  4. **PR & Medya İletişimi:** Listelerde öne çıkma, radyo & TV tanıtımları ve sosyal medya stratejileri.

## En Popüler 15 Klip (Gerçek YouTube İzlenme Sırasıyla)
1. **Aysel Elizade** — *Yandırdın Kalbimi (Official Music Video)* (`aNQEyr_FYCA`) — **58,2 Mn**
2. **Melis Aydın** — *Tutuklu Kaldım (Zalim İstanbul Dizi Cover)* (`tlO5-BChPI0`) — **6,3 Mn**
3. **HVMZA** — *Na Bosana* (`zpXiePCUjPw`) — **373 B**
4. **Medi Rojen** — *Bekledim Dönmeni (Official Music Video)* (`d50NQO1SfnY`) — **290 B**
5. **Duygu Kutlu** — *Sonu Gelmez* (`EWPno_I_pG8`) — **170 B**
6. **Layla Puliçe** — *Ne Ötersin Dertli Dertli* (`Eb33VjyeqnM`) — **76 B**
7. **Nihat Melik & Aila Rai** — *Ferhat İle Şirin (Türkçe Versiyon)* (`e5uwV4pFItw`) — **73 B**
8. **Burçin** — *Beni Hor Görme Gardaşım* (`wUaPceuQXt0`) — **73 B**
9. **Pınar Hazel** — *Yaktın Kalbimi (Official Lyrics Video)* (`869aotihNCk`) — **66 B**
10. **HVMZA** — *Rosa* (`VNJXwCe-fgY`) — **64 B**
11. **Murat Çelitçi** — *Beni Sen Öldürdün* (`bDziPbs9Nm0`) — **61 B**
12. **Elif Vurgun** — *Güm Güm (Official Video)* (`byFSlH109WQ`) — **56 B**
13. **Melis Aydın** — *Ne Ağlarsın Benim Zülfü Siyahım (Zalim İstanbul)* (`w3nfPip8MvY`) — **49 B**
14. **Muhsin Kuloğlu** — *Kor Ateşler* (`CQfKKwcperw`) — **48 B**
15. **Taygun Güleş** — *High On Stars (ft. Berfin Hasar)* (`o_Sm4bkZGwc`) — **47 B**

## Yerel Çalıştırma
`index.html` ES Module (`importmap`) kullandığı için klasör içinde basit bir yerel sunucu ile açın:
```powershell
npx serve . -l 8080
```
Ardından tarayıcıda `http://localhost:8080` adresine gidin.
