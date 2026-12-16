# Motor Atölyesi

Tarayıcıda çalışan 3D motor simülasyonu. Kendi motorunu tasarla, araca ya da makineye tak, sür ve arızalarını teşhis et.

**Canlı site:** `https://KULLANICIADI.github.io/DEPOADI/` (kendi adresinle değiştir)

## Neler var

- **Motor tasarımı:** sıralı, V, boxer, radyal, Wankel, Stirling ve buhar motoru. Silindir sayısı, hacim, sıkıştırma, yakıt, turbo/süperşarj, supap mekanizması, soğutma ve egzoz.
- **Araçlar:** araba, kart, motosiklet, traktör, kamyon, forklift, tank, buldozer, itfaiye, ATV, kar motosikleti, tekne, jet ski, gemi, denizaltı, tren, jeneratör, uçak, helikopter, testere, çim biçme makinesi, kompresör.
- **Simülasyon:** yanma, ısınma, yağ basıncı, vuruntu, aşınma, yakıt ve menzil, akü ve şarj, DPF/AdBlue, aksesuar kayışı, duman rengi teşhisi, fren, süspansiyon, rüzgâr tüneli, deniz durumu.
- **Görünüm:** kesit modu, yavaş çekim, termal kamera, gerilim haritası, gece ve ışıklar, fotoğraf modu.
- **Motor tarihi müzesi:** 1860'tan 2020'ye 9 motor, yan yana karşılaştırma.

## Çalıştırma

Sunucu gerekmez. `index.html` dosyasını tarayıcıda aç. Telefonda da çalışır.
3D kütüphanesi (three.js r128) internetten yüklenir, bu yüzden ilk açılışta bağlantı gerekir.

## GitHub Pages ile yayınlama

1. Bu dosyaları (`index.html`, `README.md`, `.nojekyll`) depoya yükle.
2. **Settings → Pages** bölümünde Source olarak *Deploy from a branch*, branch olarak `main` ve klasör olarak `/ (root)` seç.
3. Birkaç dakika sonra site yukarıdaki adreste açılır.

## Klavye

Gaz `W`, fren `S`, debriyaj `Shift`, vites `1-7` / `Q` `E`, boş `N`, geri `R`, marş `Enter`.

## Teknik not

Tek dosyalık uygulamadır, kendi başına çalışır. Sürüm: v37.
