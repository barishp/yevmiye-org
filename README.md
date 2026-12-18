# Rehber Gündemi Yevmiye

[Yevmiye.org](https://yevmiye.org/) ve [yevmiye.barispartal.com](https://yevmiye.barispartal.com/) aynı yayının iki adresidir. Sayılar, arşiv ve ses dosyaları [ana depodaki docs klasöründe](https://github.com/barishp/yevmiye/tree/main/docs) güncellenir.

## Yayın düzeni

Ana depodaki yayın akışı yevmiye.barispartal.com adresinde çalışmaya devam eder. Bu depo yeni bir sürüm olup olmadığını Türkiye saatiyle 16.00–20.59 arasında 15 dakikada bir, diğer saatlerde saatte bir kontrol eder. GitHub yoğunluğuna göre kontroller gecikebilir.

[Yayın iş akışı](https://github.com/barishp/yevmiye-org/actions/workflows/yayin.yml) ana sayfayı, sayı listesini ve son sayının dosyasını denetler. Liste taslak olarak işaretliyse veya kontrol başarısız olursa önceki yayın korunur. İş akışı yalnızca geçici kopyadaki `CNAME` dosyasını çıkarır. Kaynağın alan adı ve dosyaları korunur.

## Yayın kontrolü

- Son başarılı yayının kaynak sürümü [.published-revision](.published-revision) dosyasındadır.
- Hemen güncellemek için yayın iş akışında **Run workflow** seçilir ve `main` dalında çalıştırılır.
- İki adreste son sayı tarihi, arşiv ve ses bağlantısı karşılaştırılır.
