# Proje Planlama ve Teknik Detaylar

## 1. Teknik Altyapı
- **Dil:** C# (veya seçilecek motorun desteklediği dil)
- **Mimari:** Olay tabanlı (Event-driven) risk yönetimi sistemi.

## 2. Harita Detayları

### Harita 1: Soma (Maden)
- **Odak:** Havalandırma sistemleri, tahkimat kontrolü, kişisel koruyucu donanım (KKD).
- **Rastgele Olaylar:** Gaz sızıntısı (Metan), trafo yangını riski, hatalı vardiya değişimi.

### Harita 2: Kozlu (Maden)
- **Odak:** Grizu patlaması riski yönetimi, eski teknoloji ekipmanların denetimi.
- **Rastgele Olaylar:** Ani su baskını, haberleşme kesilmesi, uygunsuz ekipman kullanımı.

### Harita 3: Hendek (Fabrika)
- **Odak:** Depolama koşulları, kimyasal riskler, yangın önleme sistemleri.
- **Rastgele Olaylar:** Statik elektrik riski, hatalı depolama, acil çıkış engelleri.

## 3. Olay Sistemi (Event System) Algoritması
Her oyun başlangıcında veya belirli zaman aralıklarında bir "Zar Atma" (RNG) mekanizması çalışacak:
- `%10` İhtimal: Kritik Arıza / Kaza Başlangıcı
- `%30` İhtimal: Küçük İhlal (Uyarı gerektirir)
- `%60` İhtimal: Normal Operasyon (Rutin kontrol)

## 4. Kullanılacak İSG Ekipmanları
- Gaz Ölçüm Cihazı (Dedektör)
- Isı ve Nem Ölçer
- Işık Şiddeti Ölçer (Lüksmetre)
- Gürültü Ölçer (Desibelmetre)
