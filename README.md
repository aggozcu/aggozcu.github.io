# AğGözcü: Proje Web Sitesi

TOBB ETÜ BİL/YAP 495 bitirme projesi AğGözcü'nün tanıtım sitesi.

**Canlı site:** https://aggozcu.github.io/
 Saf HTML/CSS ile yazıldı; derleme adımı gerekmez.

```
index.html            Tek sayfalık site
assets/css/style.css  Stiller (mobil uyumlu)
assets/js/main.js     Mobil menü
assets/img/           Logo ve mimari diyagramlar
raporlar/             Tüm raporların PDF ve DOCX dosyaları
```

## Yerelde görüntüleme

```bash
python3 -m http.server 8495
```

Ardından http://localhost:8495 adresini açın.

## Yayına almadan önce yapılacaklar

- [ ] `raporlar/` klasörüne eksik DOCX dosyalarını ekleyin ve `index.html`'de ilgili raporun
      PDF bağlantısının yanına DOCX bağlantısını ekleyin (PKE-Plan satırındaki örneği kopyalayın):
      `AgGozcu_Proje_Onerisi.docx`, `AgGozcu_Spesifikasyon_Raporu.docx`, `AgGozcu_Analiz_Raporu.docx`
      (Hoca her rapor için PDF + DOCX istiyor.)
- [ ] Ekip fotoğrafları: `assets/img/ekip/` içine koyun ve `index.html`'de ilgili
      `<div class="avatar">XX</div>` satırını
      `<img class="avatar" src="assets/img/ekip/ad.jpg" alt="Ad Soyad">` ile değiştirin.
- [ ] GitHub deposu açıldığında `#kod` bölümündeki "Yakında" etiketini depo bağlantısıyla değiştirin.
- [ ] Danışman atandığında ekip bölümüne danışman kartı ekleyin.

## Yeni rapor ekleme

1. PDF ve DOCX dosyalarını `raporlar/` klasörüne koyun.
2. `index.html` içindeki `<ol class="reports">` listesine mevcut bir `<li class="report">` bloğunu kopyalayıp düzenleyin.

## GitHub Pages ile yayınlama

Site bu depodan (`aggozcu/aggozcu.github.io`, `main` dalı, kök klasör) yayınlanır.
`main` dalına yüklenen her değişiklik 1–2 dakika içinde https://aggozcu.github.io/ adresine yansır.
