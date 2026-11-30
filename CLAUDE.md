# CLAUDE.md

Bu dosya, bu repoda çalışan Claude için proje bilgisini ve değişiklik kaydını tutar.

## Proje özeti

- **Proje:** Drone LoRa Gateway (Drone LORAgateway).
- **Hedef:** DJI Mavic 3T drone üzerine Raspberry Pi + Dragino PG1302 (SX1302, GPS'li) LoRaWAN gateway takarak kampüs alanındaki (ağaçlı ve binalı bölgeler) sensörlerden veri toplamak.
- **Akademik proje:** Araştırmalar güvenilir kaynaklara dayandırılır, adımlar numaralı ve net anlatılır.
- **Belgeler:** `docs/mavic3t-lorawan-yuk-ve-baglanti.md` (taşıma analizi, bağlantı şeması, mevzuat).
- **Repo durumu (2026-12-01):** Repoda şu an yalnızca `dosya` adlı bir C dosyası var. Bu dosya, Collatz problemini `fork()` ile çözen örnek bir programdır ve drone LoRa gateway işiyle doğrudan ilgili değildir. Ayrıca derlenmez (`int x` satırında noktalı virgül eksik, `<stdbool.h>` eklenmeden `true` kullanılıyor).
- **Dil:** Kullanıcı Türkçe yazıyor; açıklamalar ve kayıtlar Türkçe tutulur.

## Kayıt kuralı

Bu projede yapılan **tüm önemli değişiklikler, kararlar ve sonuçlar**, tarihleriyle birlikte aşağıdaki "Değişiklik günlüğü" bölümüne eklenmelidir.

- Her yeni kayıt, tarih (YYYY-AA-GG) ile başlayan bir madde olarak eklenir.
- Kayıtlar eskiden yeniye sıralanır; yeni kayıt en alta eklenir.
- Aynı kayıt proje hafızasında da tutulur; bu dosya ile hafıza güncel ve uyumlu kalmalıdır.
- Önemli değişiklik örnekleri: yeni özellik, mimari/donanım kararı, protokol veya kütüphane seçimi, dosya yapısı değişikliği, hata düzeltmesi, test sonucu.

## Değişiklik günlüğü

- **2026-12-01:** Repo projeye bağlandı. CLAUDE.md oluşturuldu ve kayıt kuralı belirlendi: bundan sonraki her önemli değişiklik tarihiyle bu bölüme eklenecek.
- **2026-12-01:** Taşıma analizi yapıldı (`docs/mavic3t-lorawan-yuk-ve-baglanti.md`). Mavic 3T: 920 g, azami kalkış 1050 g, yani 130 g yük payı (EU C1 bataryada 29 g). Karar: **şartlı evet**, yalnızca ≤100 g hedefli ultra hafif düzen (RPi Zero 2 W + çıplak PG1302-868 + λ/4 tel anten + ayrı 1S LiPo + PETG montaj). Hazır PG1302-PI kiti (150 g) ve Pi 4 düzeni taşınamaz. Havada internet olmadığı için "veri katırı" yöntemi (ABP + yerel UDP kayıt) seçildi. Açık noktalar: drone bataryası türü, Dragino RESET pini, çıplak PG1302 ağırlığı.
