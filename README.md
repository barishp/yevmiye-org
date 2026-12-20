# Rehber Gündemi Yevmiye

[Yevmiye.org](https://yevmiye.org/) ve [yevmiye.barispartal.com](https://yevmiye.barispartal.com/) aynı yayının iki adresidir. Sayılar, arşiv ve ses dosyaları [ana depodaki docs klasöründe](https://github.com/barishp/yevmiye/tree/main/docs) güncellenir.

## Yayın düzeni

Günlük yayın görevinde ve aynı yöntemle yapılan düzeltmelerde yayıncı, değişiklikleri ana depoya gönderir göndermez bu deponun `main` dalındaki `.requested-revision` dosyasına kaynağın tam commit kimliğini yazar. Böylece yevmiye.barispartal.com yayınının bitmesi beklenmeden yevmiye.org dağıtımı başlar. İki adres aynı kaynaktan beslenir. GitHub Pages dağıtım ve önbellek süreleri farklı olabilir.

İstek dosyası yalnızca aktarımı başlatır. İş akışı yayımlanacak sürümü doğrudan `barishp/yevmiye` deposunun `main` dalından alır. Yayın tamamlanınca `.published-revision` güncellenir. Bu kayıt yeni bir yayın başlatmaz.

Yedek kontrol, bağımsız değişiklikleri veya ulaşmayan yayın isteklerini yakalar. Türkiye saatiyle 16.00–20.59 arasında 15 dakikada bir, diğer saatlerde saatte bir çalışacak şekilde ayarlanmıştır. GitHub yoğunluğuna göre bu kontroller gecikebilir.

[Yayın iş akışı](https://github.com/barishp/yevmiye-org/actions/workflows/yayin.yml) ana sayfayı, sayı listesini ve son sayının dosyasını denetler. Liste taslak olarak işaretliyse veya kontrol başarısız olursa önceki yayın korunur. İş akışı yalnızca geçici kopyadaki `CNAME` dosyasını çıkarır. Kaynağın alan adı ve dosyaları korunur.

## Yayın kontrolü

- Son başarılı yayının kaynak sürümü [.published-revision](.published-revision) dosyasındadır.
- Hemen güncellemek için yayın iş akışında **Run workflow** seçilir ve `main` dalında çalıştırılır.
- İki adreste son sayı tarihi, arşiv ve ses bağlantısı karşılaştırılır.
