# Staj ve İş İlanı Panosu

**Ad soyad:** Elif Ece Kısa

**Site:** https://elifece91.github.io/webtek-ilan-panosu/

## Adımlar

- **Adım 0 (depo ve yayın):** GitHub'da depoyu açtım, ilk `index.html` dosyasını gönderdim ve siteyi GitHub Pages ile yayınladım.
- **Adım 1 (iskelet):** Sayfayı `header`, `nav`, `main`, `section` ve `footer` ile kurdum. Menüdeki bağlantılar İlanlar ve Başvuru bölümlerine gidiyor.
- **Adım 2 (form):** Başvuru formunda her alanın `label` ile bağlı bir etiketi var. Zorunlu alanlar için `required`, e-posta ve bağlantı için `type="email"` ile `type="url"`, telefon için `pattern` kullandım. `form.js` sayfanın yenilenmesini engelliyor, ileti gösteriyor ve formu temizliyor.
- **Adım 3 (tema):** Renkleri `stil.css` dosyasında CSS değişkenleriyle tanımladım. Ana renk, kendi tonum olan `--ton` değerinden üretiliyor.
- **Adım 4 (ızgara):** Kartları `auto-fit` ve `minmax` kullanan bir Grid ile dizdim. Sütun sayısı ekran genişliğine göre değişiyor.
- **Adım 5 (ilanlar):** İlanlar `fetch` ile `ilanlar.json` dosyasından okunup karta dönüşüyor. Yanıt başarısızsa durum kodunu içeren bir hata gösteriliyor. İki de ilan ekledim.
- **Adım 6 (süzgeç):** İlanlar alana göre süzülüyor, pozisyon ve firma adında aranabiliyor. İkisi birlikte çalışıyor.
- **Adım 7 (listem):** Karttaki düğme ilanı listeye ekliyor ya da çıkarıyor. Liste `localStorage`'da tutulduğu için sayfa yenilenince kaybolmuyor.
- **Adım 8 (modüller):** Veriyi getiren kodu `veri.js` dosyasına taşıdım. `app.js` bu fonksiyonu `import` ile alıyor.

## Yapay zekâ kullanımı

- **Adım 0-4:** Claude konuları adım adım anlattı ve kodları yazmamda yardım etti. Ben yazıp projeye ekledim, takıldığım hataları birlikte bulduk.
- **Adım 5:** Claude'dan form.js'teki hatayı bulmada, kodu anlamada ve iki ilanın açıklama metinlerinde yardım aldım.
- **Adım 6-8:** Kodları Claude yardımıyla yazdım. Kodları açıklamasını istedim ve açıklamalarını okuyup anladıktan sonra projeye parça parça ekledim.
- **Kontrol ve README:** Kodun kontrolünü Claude yaptı ben de tarayıcı çıktısını kontrol ettim. Readme cümlelerimi toparlamakta da yardım aldım.
