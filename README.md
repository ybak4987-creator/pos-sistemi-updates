# MEYUBA POS — Güncelleme Dosyaları

Bu depo yalnızca **MEYUBA POS Windows otomatik güncelleme varlıklarını** barındırır.

## İçerik

Her kararlı sürümün GitHub Release bölümünde yalnızca şu üç dosya yayımlanır:

- `latest.yml` — sürüm ve SHA-512 bütünlük bilgisi
- `MEYUBA-POS-<version>-x64.exe` — Windows kurulum paketi
- `MEYUBA-POS-<version>-x64.exe.blockmap` — delta güncelleme haritası

## Güvenlik ve gizlilik

- Uygulamanın kaynak kodu bu depoya yüklenmez.
- `.env`, Supabase bilgileri, lisans anahtarları ve müşteri verileri burada bulunmaz.
- Dosyalar anonim HTTPS üzerinden indirilebilir; uygulama içi lisans kontrolü ayrıca devam eder.
- Yayınlar yalnızca kararlı `X.Y.Z` sürümleri için hazırlanır. `rc` / beta paketleri kararlı kanala gönderilmez.
- Windows uygulaması indirme işlemini kullanıcı onayından sonra başlatır ve kurulum için ayrıca yeniden başlatma onayı ister.

## Kullanıcı güncellemesi

MEYUBA POS içinde **Ayarlar → Güncellemeler** bölümünden kontrol, indirme ve yeniden başlatıp kurma işlemleri yapılır.
