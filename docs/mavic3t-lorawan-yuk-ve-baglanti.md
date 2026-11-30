# DJI Mavic 3T üzerine RPi + Dragino PG1302 LoRaWAN gateway: taşıma analizi ve bağlantı şeması

Tarih: 2026-12-01 · Proje: Drone LORAgateway

---

## 0. Sonuç (özet karar)

**Şartlı EVET.** Mavic 3T bu yükü yalnızca **ultra hafif bir yapılandırmayla (toplam ≤ ~100 g hedef, 130 g kesin üst sınır)** ve **standart 5000 mAh batarya** ile taşıyabilir.

- Hazır **PG1302-PI kiti tek başına 150 g** (Dragino). Bu, drone'un toplam yük payı olan **130 g'ı aşar**. Pi 4 ve hazır çubuk antenlerle kurulan "standart" düzen **taşınamaz**.
- **EU C1 batarya** takılıysa yük payı yalnızca **29 g**'dır. Bu durumda proje **uygulanamaz**.
- Uygulanabilir düzen: **Raspberry Pi Zero 2 W + çıplak PG1302 kartı + tel (λ/4) LoRa anten + küçük 1S LiPo + hafif baskılı montaj**. Uçuş süresinde yaklaşık **%15–25 kayıp** beklenmelidir (aşağıda hesap).

---

## 1. Drone'un taşıma kapasitesi (resmî veriler)

Kaynak: DJI Mavic 3 Enterprise teknik özellikleri [1].

| Özellik | Değer |
|---|---|
| Mavic 3T ağırlığı (pervaneli, aksesuarsız) | **920 g** |
| Azami kalkış ağırlığı (MTOW) | **1050 g** |
| **Yük payı (standart batarya)** | **1050 − 920 = 130 g** |
| EU C1 batarya ile: boş ağırlık / MTOW | 870 g / 899 g, yani **29 g** pay |
| Azami uçuş / asılı kalma süresi (yüksüz) | 45 dk / 38 dk |
| Rüzgâr dayanımı | 12 m/s |
| Drone GNSS | GPS + Galileo + BeiDou (+GLONASS, RTK ile) |
| Video bağlantısı | 2,4 GHz ve 5,8 GHz |

**Karşılaştırma için DJI'nin kendi aksesuarları:** Hoparlör ≈ 85 g, RTK modülü 24 g [1]. DJI'nin resmî olarak desteklediği en ağır üst aksesuar ~85 g'dır. Bu nedenle **~85–100 g makul, 130 g ise sınırın kendisidir**. Sınırda uçmak motor ısınmasına, rüzgârda kararsızlığa ve batarya uyarısının erken gelmesine yol açar.

**Uçuş süresine etkisi (yaklaşık hesap):** Momentum teorisine göre asılı kalma gücü kütlenin ~1,5. kuvvetiyle artar (P ∝ m^1,5) [5].
- +100 g: (1020/920)^1,5 ≈ 1,17, yani asılı kalma süresi 38 dk'dan **≈ 32 dk**'ya iner.
- +130 g: (1050/920)^1,5 ≈ 1,22, yani **≈ 31 dk**.
- Gövde dışındaki yükün sürüklemesi ileri uçuşta ek kayıp getirir. **Pratik plan: görev başına 20–25 dk** ve %30 batarya ile iniş.

> Not: Bu kestirim bir ilk yaklaşımdır. Akademik raporda, gerçek yükle (veya eşdeğer ağırlıkla) yapılan asılı kalma testinden elde edilen ölçüm kullanılmalıdır.

---

## 2. Bileşen ağırlık bütçesi

"Ölçülen/kaynaklı" değerler kaynaklıdır. "Tahmin" değerleri tipik ürünlere dayanır ve **mutfak terazisiyle (0,1 g hassasiyet) tartılmalıdır.**

| Bileşen | Standart düzen | Ultra hafif düzen | Dayanak |
|---|---|---|---|
| Bilgisayar | RPi 4: ~46 g | **RPi Zero 2 W: ~11 g** | Raspberry Pi ürün bilgisi; tartılmalı |
| LoRa konsantratör | PG1302-PI kiti: **150 g** | **Çıplak PG1302 mini-PCIe kartı: ~15–25 g (tahmin)** | [2] |
| RPi dönüştürücü kartı | kitin içinde | ~10–15 g (tahmin) veya doğrudan kablolama | [2] |
| LoRa anten | SMA çubuk anten: 20–40 g | **IPEX pigtail + λ/4 tel (~8,2 cm): ~3–5 g** | tahmin |
| GPS anten (PG1302) | Aktif yama anten: 15–20 g | Küçük seramik yama: ~5–8 g **veya hiç kullanmamak** | tahmin |
| Güç | Powerbank: 100+ g | **1S LiPo 600–800 mAh: ~15–20 g + 5 V yükseltici ~3 g** | tahmin |
| Montaj | — | PETG baskı kelepçe + cırt: ~10–15 g | tahmin |
| **Toplam** | **≈ 250–300 g → TAŞINAMAZ** | **≈ 70–105 g → TAŞINABİLİR** | |

**Güç bütçesi (ultra hafif):** Pi Zero 2 W ~0,6–1,5 W, PG1302 < 300 mA @ 3,3 V (~1 W) [2]. Toplam ~2–2,5 W. 600 mAh × 3,7 V ≈ 2,2 Wh. %85 dönüştürücü verimiyle **≈ 45 dk**, yani bir drone bataryasından uzun süre dayanır.

---

## 3. Önemli tasarım kararları

1. **Ayrı batarya kullanın, drone'dan güç almayın.** Mavic 3E/3T'nin üst aksesuar portunun (PSDK/E-Port Lite) güç çıkışı DJI geliştirici sayfasından doğrulanamadı. Ayrıca DJI geliştirici kiti (lisans + adaptör) ek maliyet ve ağırlık getirir. Ayrı batarya, gateway arızasının drone'u etkilemesini de engeller (emniyet).
2. **İnternet bağlantısı sorunu (kritik).** Gateway normalde paketleri internet üzerinden bir ağ sunucusuna (TTN/ChirpStack) iletir. Havada internet yoktur ve 4G modem ağırlık bütçesini aşar. Önerilen çözüm, **"veri katırı" (data mule) modu**:
   - Sensörler **ABP** ile etkinleştirilir ve **onaysız (unconfirmed) uplink** gönderir (join ve ACK gerekmez).
   - Pi üzerindeki packet forwarder, paketleri **yerel bir UDP dinleyicisine** gönderir. Dinleyici ham paketleri, RSSI/SNR ve GPS konumuyla birlikte dosyaya yazar.
   - İnişten sonra paketler ağ sunucusuna aktarılır veya anahtarlarla çözülür.
   - Alternatif olarak Pi üzerinde ChirpStack çalıştırılabilir, ancak Zero 2 W'nin 512 MB RAM'i bunun için sınırdadır.
3. **Frekans:** Türkiye **EU863-870** bandını kullanır [4]. **PG1302-868** sürümü alınmalı ve `EU-global_conf.json` kullanılmalıdır [2]. Uplink alıcı modda gateway yayın yapmaz. Downlink kullanılırsa BTK kısa menzilli cihaz (SRD) görev döngüsü (%1) sınırlarına uyulmalıdır.
4. **Gateway GPS'i isteğe bağlıdır.** Paket konumu için Pi, drone uçuş kaydıyla (zaman damgası eşleştirmesi) birleştirilebilir. GPS anteni kaldırılırsa hem ağırlık azalır hem de drone GNSS'i ile karışma riski düşer.

---

## 4. Bağlantı şeması

### 4.1 Blok şema

```
            ┌───────────── 1S LiPo 3,7 V (600–800 mAh) ─────────────┐
            │                                                        │
            └──► [Anahtar] ──► [5 V yükseltici, ≥2 A] ──► 5V / GND ──┘
                                        │
                                        ▼
   ┌─────────────────── Raspberry Pi Zero 2 W ───────────────────┐
   │  Pin 2/4 : 5V  ◄── besleme                                   │
   │  Pin 6   : GND                                               │
   │  SPI0 (pin 19,21,23,24) ◄──► PG1302 SX1302 (LoRa verisi)     │
   │  RESET GPIO (Dragino şemasına göre) ──► PG1302 RESET         │
   │  UART (pin 8 TX / pin 10 RX) ◄── PG1302 GPS NMEA             │
   │  microSD: işletim sistemi + paket kaydı                      │
   └──────────────────────────────────────────────────────────────┘
                     │ (RPi dönüştürücü kartı veya kablo)
                     ▼
   ┌──────────── Dragino PG1302 (mini-PCIe, 868) ────────────┐
   │  IPEX (LoRa) ──► pigtail ──► λ/4 tel anten (~8,2 cm, aşağı) │
   │  GPS anten girişi ──► seramik yama (yukarı) [isteğe bağlı]   │
   └──────────────────────────────────────────────────────────┘
```

### 4.2 Pin tablosu (RPi 40 pin başlık)

| İşlev | RPi fiziksel pin | BCM GPIO | Not |
|---|---|---|---|
| 5 V besleme | 2 (ve 4) | — | Yükselticiden |
| GND | 6 (ve 9, 14, 20, 25) | — | Ortak toprak |
| SPI MOSI | 19 | GPIO10 | SX1302 |
| SPI MISO | 21 | GPIO9 | SX1302 |
| SPI SCLK | 23 | GPIO11 | SX1302 |
| SPI CS (CE0) | 24 | GPIO8 | SX1302 |
| SX1302 RESET | **Dragino şemasından doğrulayın** | — | `reset_lgw.sh` içindeki pin |
| GPS TX → RPi RX | 10 | GPIO15 | `/dev/ttyS0` veya `/dev/ttyAMA0` [2] |
| RPi TX → GPS RX | 8 | GPIO14 | İsteğe bağlı |

> **Dikkat:** SPI ve UART pinleri Raspberry Pi'nin standart atamalarıdır. Dragino'nun kendi pin tablosu kullanım kılavuzunda (bölüm 1.4) yalnızca görsel olarak verilmiştir ve metin olarak okunamadı [2]. **RESET pini başta olmak üzere tüm atamaları o görselden ve `reset_lgw.sh` dosyasından teyit edin.** Dönüştürücü kartı kullanırsanız bu kablolamayı kart kendisi yapar.

### 4.3 Yazılım (kısa)
1. Raspberry Pi OS Lite (64-bit) kurun. `raspi-config` ile **SPI**'yi açın. **Serial**'de giriş kabuğunu kapatıp donanım UART'ını açın.
2. Dragino'nun `sx1302_hal` paketini/derlemesini kurun ve EU868 yapılandırmasını seçin [2].
3. `global_conf.json` içinde `server_address` değerini `127.0.0.1` yapın ve yerel UDP kaydedicisini (ör. Python, port 1700) çalıştırın.
4. Önce yerde sensörden paket alındığını doğrulayın, sonra uçuşa geçin.

---

## 5. Montaj ve RF yerleşimi

1. **Konum:** Elektronik kutusu, gövdenin **üst-arka** bölümüne, ağırlık merkezine mümkün olduğunca yakın ve alçak profilli yerleştirilmelidir (DJI'nin RTK/hoparlör aksesuarlarının yeri). Ön kısımdaki kamera/gimbal ile yan ve alt engel algılama sensörleri **kapatılmamalıdır**.
2. **Drone GNSS'i:** Mavic 3'ün GNSS anteni gövdenin üst kısmındadır. Kutuyu GNSS'in tam üstüne koymayın. Kutu metal içermemeli ve iletken folyo/karbon kaplama kullanılmamalıdır. Montajdan sonra uydu sayısı ve konum doğruluğu DJI Pilot 2'de yük olmadan ve yükle karşılaştırılmalıdır.
3. **Pusula:** Mıknatıslı tutucu, çelik vida ve yüksek akım taşıyan kablo döngüleri kullanmayın. Plastik (PETG/naylon) vida ve cırt kullanın. Montajdan sonra **pusula kalibrasyonu** yapın.
4. **LoRa anteni:** Tel anteni **dikey, aşağı doğru** ve pervane düzleminin altında tutun. Böylece hem sensörlere doğru görüş açısı iyileşir hem de pervaneye dolanma riski ortadan kalkar. Alt görüş sensörlerinin görüş alanına girmediğini DJI Pilot 2'de engel uyarısı olup olmadığına bakarak kontrol edin.
5. **RF girişimi:** 868 MHz, drone'un 2,4/5,8 GHz video bağlantısı ve 1,5 GHz GNSS bandından ayrıdır. Asıl girişim kaynağı **Pi'nin ve 5 V yükselticinin ürettiği gürültüdür**. Yükselticiyi GNSS'ten uzağa koyun, kabloları kısa tutun ve Pi'nin Wi-Fi/Bluetooth'unu uçuşta kapatın (`dtoverlay=disable-wifi`, `disable-bt`). Kapatmak 2,4 GHz kumanda bağlantısıyla çakışmayı da önler.
6. **Sabitleme:** İki bağımsız bağlantı kullanın (kelepçe + emniyet ipi). Pil kutu içinde sabitlenmeli, kablo ucu yalıtılmalıdır.

---

## 6. Kampüs ortamı için (ağaçlar ve binalar)

- Havadaki gateway, yerdeki gateway'e göre görüş hattını (LoS) büyük ölçüde artırır. Bu, bina gölgesi ve ağaç sönümlemesini aşmanın temel avantajıdır.
- Önerilen uçuş: **40–80 m AGL**'de sensörler üzerinde **asılı kalma noktaları** (her birinde 1–2 sensör gönderim aralığı kadar bekleme).
- Sensörlerde **SF9–SF12** kullanılması yoğun yapraklı bölgelerde alım olasılığını artırır, ancak yayın süresi (airtime) uzar.
- Akademik karşılaştırma için aynı sensörlerden **yer gateway'i (bina çatısı) ile hava gateway'inin** RSSI/SNR ve paket teslim oranlarını ölçmek güçlü bir deney tasarımıdır.

---

## 7. Mevzuat (Türkiye, SHGM)

1. Mavic 3T (MTOW 1050 g), eski sınıflandırmada **İHA0 (500 g–4 kg)** sınıfına girer. Bu sınıf için tescil yoktur, ancak **İHA Kayıt Sistemi'ne kayıt** zorunludur ve kayıt etiketi drone üzerinde bulunmalıdır [3, md. 5, 11, 12].
2. **30 Temmuz 2026'da yeni SHT-İHA yürürlüğe girmiştir.** Pilot lisansları P0/P1/P2 olarak üçe ayrılmış, kayıt ve izinler **İHATTYS** sistemine taşınmaktadır. Geçiş süresi **31 Temmuz 2027**'ye kadardır [3b]. Akademik (ticari olmayan) VLOS uçuşu için hangi lisans seviyesinin gerektiği **SHGM'den ve üniversitenin İHA birimi/hukuk biriminden teyit edilmelidir.**
3. **Değişiklik:** İHA0/İHA1'de bakım ve modifikasyonlar üretici standartlarına uygun olmalı ve 3 yıl kayıt tutulmalıdır [3, md. 9(2)(b)-(c)]. Üçüncü taraf yük takmak bu kapsamda gri bir alandır. **Yazılı olarak belgelenmeli** (ağırlık, montaj, test kayıtları).
4. **Radyo frekansı:** BTK kurallarına uyum beyanı gerekir [3, md. 8(2)(c)].
5. **Uçuş bölgesi:** 400 ft (≈120 m) AGL altı yeşil bölgeler basit onayla uçulabilir. Kırmızı/izne tabi bölgeler için koordinasyon ve risk analizi gerekir [3, md. 4, 13]. Kampüsün havalimanı yakınında olup olmadığını kontrol edin.
6. **Termal kamera ve mahremiyet:** Kampüste insanlar üzerinde uçuş ve görüntüleme için KVKK ve üniversite onayı alınmalıdır.

---

## 8. Uygulama adımları (sırayla)

1. Drone'da **hangi bataryanın** olduğunu kontrol edin (standart 5000 mAh / EU C1). C1 ise proje bu drone ile yapılamaz.
2. Parçaları temin edin: Pi Zero 2 W, **PG1302-868 (çıplak kart)**, IPEX→tel anten, 1S LiPo + 5 V yükseltici, PETG montaj.
3. **Tüm parçaları tartın** ve tablodaki tahminleri ölçümlerle değiştirin. Hedef ≤ 100 g.
4. Yerde yazılımı kurun ve sensörden paket alımını doğrulayın.
5. Eşdeğer ağırlıkla (ör. 100 g kum torbası) **asılı kalma testi** yapın: süreyi, motor sıcaklığını ve batarya düşüşünü kaydedin.
6. Gerçek yükle GNSS/pusula kontrolü, kalibrasyon ve 2–3 m'de kısa test uçuşu yapın.
7. Kampüs görev uçuşlarını yapın ve verileri RSSI/SNR/konum ile kaydedin.

---

## Kaynaklar

[1] DJI Enterprise, *Mavic 3 Enterprise Series – Specs*. https://enterprise.dji.com/mavic-3-enterprise/specs
[2] Dragino, *PG1302 LoRaWAN Concentrator User Manual*. https://docs.dragino.com/docs/LoRaWAN-Gateway/lora-concentrators/pg1302/ ; ürün sayfası: https://dragino.com/products/lora/item/223-pg1302.html
[3] SHGM, *SHT-İHA İnsansız Hava Aracı Sistemleri Talimatı, Rev-05*. https://web.shgm.gov.tr/documents/sivilhavacilik/files/mevzuat/SHT-IHA_Rev-05.pdf
[3b] "İHA pilotları için yeni lisans dönemi", Alo Maliye, 30.07.2026. https://www.alomaliye.com/2026/07/30/iha-pilotlari-icin-yeni-lisans-donemi/ (ikincil kaynak; SHGM resmî metni ile teyit edilmeli)
[4] LoRa Alliance, *RP002 LoRaWAN Regional Parameters* (Türkiye: EU863-870).
[5] Leishman, J. G., *Principles of Helicopter Aerodynamics*, Cambridge Univ. Press (momentum teorisi, P ∝ T^1,5).

**Doğrulanamayanlar:** DJI PSDK/E-Port Lite güç çıkışı (geliştirici sayfası okunamadı), çıplak PG1302 ağırlığı ve Dragino RESET pini (yalnızca görselde verilmiş).
