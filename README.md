<div align="center">

# 🗂️ BÜRO: Dosya No 06

**Ankara'da geçen, üçüncü şahıs 3B bir polisiye soruşturma oyunu.**
Olay yerini incele, delil topla, şüpheliyi sorguda çelişkiye düşür, dosyayı kapat.

![Godot](https://img.shields.io/badge/Godot-4.7-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-oyun%20mantığı-355570)
![Expo](https://img.shields.io/badge/Expo-58-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-mobil%20kabuk-3178C6?logo=typescript&logoColor=white)
![Durum](https://img.shields.io/badge/durum-geliştiriliyor-orange)

<img src="docs/ekran/olay-yeri.jpg" width="820" alt="Şantiyedeki olay yeri">

</div>

## Oyun

Oyuncu, Başkomiser **Ferit Tunç**'un ekibine yeni katılan bir komiser. Her bölüm aynı döngüyle ilerliyor:

1. **Büro**: Ekip toplanıyor, telefonla ihbar geliyor, dosya açılıyor.
2. **Olay yeri**: İşaretli noktaları incele, delilleri topla. Olay yeri uzmanı **Baykuş** numune alıyor, istihbaratçı **Gölge** plaka ve hat sorguluyor.
3. **Delil masası**: Otopsi raporu, telefon kayıtları ve ekip mesajlaşması ile delilleri birbirine bağla.
4. **Sorgu**: Şüphelinin ifadesini dinle, doğru anda doğru delili göster. Her isabetli delil şüphelinin stresini ve nabzını yükseltir, yalanı çökertir ve sonunda itirafa götürür. Alakasız delil "boş vuruş" sayılır.
5. **Dosya kapanır**: Savcıya haber verilir, kapanış raporu çıkar. Toplanan kanıt, alınan itiraf ve boş vuruş sayısına göre dosya *Sıkı dosya*, *Eksik delil* ya da *Dağınık kapandı* olarak notlanır.

| Dosya | Başlık | Mekân |
|---|---|---|
| 01 | Kuledeki Sır | Vadi Kule inşaatı |
| 02 | Cebeci'de Son Sınav | Cebeci, Öveç Sokak'ta bir daire |
| 03 | Pavyonda Hesap Gecesi | Maltepe, pavyon |
| 04 | Nöbetin Sonu | Bahçelievler 4. Cadde, nöbetçi eczane |
| 05 | Mühür Geç Geldi | Ulus Zabıta Otoparkı |

<table>
  <tr>
    <td width="50%"><img src="docs/ekran/buro.jpg" alt="Büro"><br><sub><b>Büro</b>: ekip, delil panosu ve Ankara haritası</sub></td>
    <td width="50%"><img src="docs/ekran/sorgu.jpg" alt="Sorgu odası"><br><sub><b>Sorgu odası</b>: delil göster, çelişkiyi yakala</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/ekran/ankara-gece.jpg" alt="Gece Ankara"><br><sub>Olay yerleri Ankara apartman dokusuyla çevrili, gece sahneleri</sub></td>
  </tr>
</table>

## Teknik Öne Çıkanlar

- **Veri odaklı bölümler**: Her dosya tek bir JSON (`godot/data/episode_0N.json`). Kadro, olay yeri noktaları, deliller, sorgu ağacı, çelişkiler ve tutuklama koşulları burada; yeni bölüm eklemek kod gerektirmiyor.
- **Sorgu motoru**: Delil–şüpheli eşleşmesine göre tepki veren bir sorgu sistemi. Her şüphelinin stres ve nabız değeri var; stres, karakterin duruş ve yüz animasyonunu değiştiriyor, eşiği aşınca itiraf sinematiği oynuyor. Başkomiser Ferit sorgu boyunca şüphelinin tepkilerini yorumluyor ("Gözü kaydı.", "Sıkıştır.").
- **Karakter sistemi**: Tripo ile üretilmiş fotogerçekçi 3B gövdeler, humanoid rig ve gölgelendiriciyle yapılan yüz animasyonu (göz kırpma, konuşma, bakış yönü, ifade).
- **Prosedürel mekânlar**: Büro, sorgu odası ve beş olay yeri kodla kuruluyor (`scenes/sets/*_set.gd`). Ankara apartmanları, şantiye, otopark.
- **Sinematik katman**: İtiraf, yalan yakalama ve delil vurgusu anları için kamera ve ekran efektleri.
- **Testler**: Karakter kadrosu, bölüm verisinin tutarlılığı, sahne kurulumu ve bir bölümün baştan sona otomatik oynanışı.
- **Mobil kabuk**: Expo + React Native ile aynı senaryoyu telefonda oynatan erken prototip (`src/`).

## Proje Yapısı

```
godot/
├── autoload/      # oyun durumu, senaryo, sinematik, ses
├── scenes/        # büro, olay yeri, sorgu, karakter rig'i, menü
│   └── sets/      # beş olay yeri setinin kurulumu
├── data/          # bölüm, karakter ve dosya verileri (JSON)
├── characters/    # karakter sahneleri
├── assets/        # modeller, dokular, sesler
├── tests/         # otomatik testler
└── tools/         # sahne görüntüsü alma, model üretim betikleri
src/               # Expo mobil kabuk (TypeScript)
```

## Çalıştırma

**Oyun (Godot 4.7):**

```bash
godot --path godot       # oyunu başlat
godot -e --path godot    # editörde aç
```

**Testler:**

```bash
cd godot
for t in characters_test episodes_test scene_test playthrough; do
  godot --headless --path . res://tests/$t.tscn
done
```

**Mobil kabuk:**

```bash
npm install
npx expo start
```

## Varlıklar

Mobilya, şehir ve gövde parçalarının bir kısmı [Kenney](https://kenney.nl) ve [Quaternius](https://quaternius.com) CC0 paketlerinden, PBR dokuları [Poly Haven](https://polyhaven.com)'den. Ana karakterler ve sahneye özel nesneler [Tripo](https://www.tripo3d.ai) ile üretildi.

## Lisans

Kod [MIT lisansı](LICENSE) ile açık. Üçüncü taraf varlıklar kendi lisanslarına tabidir.

---

<div align="center"><sub>Hasan Hüseyin Demirbağ · geliştirme sürüyor</sub></div>
