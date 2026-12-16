# GPT-6.3 Astra denemeleri

ClawinAI kanalındaki GPT-6.3 Astra videosunda gösterilen çalışmaların tamamı. Her dosya modelin tek seferde ürettiği haliyle duruyor; sonradan elle düzeltilmedi. Her biri tek bir HTML dosyası: indirip çift tıklamak yeterli.

## İçindekiler

### Ay Denizi (oyun)

Aynı iş dört kez verildi: iki farklı prompt, iki farklı düşünme ayarı.

| Dosya | Prompt | Düşünme ayarı | Üretim süresi | 5 saatlik kullanım hakkından |
|---|---|---|---|---|
| `oyun-ay-denizi/1-kisa-prompt-dusuk-ayar.html` | Kısa | Düşük | 2 dk 35 sn | %2 |
| `oyun-ay-denizi/2-kisa-prompt-yuksek-ayar.html` | Kısa | Yüksek | 14 dk 38 sn | %17 |
| `oyun-ay-denizi/3-uzun-prompt-dusuk-ayar.html` | Uzun | Düşük | 5 dk 21 sn | %6 |
| `oyun-ay-denizi/4-uzun-prompt-yuksek-ayar.html` | Uzun | Yüksek | 17 dk 38 sn | %21 |

`oyun-ay-denizi/0-iki-boyutlu-ilk-hali.html` dört sürümün çıkış noktası olan iki boyutlu ilk hal.

Kontroller: fare ile bakış, WASD ile hareket. Ses var; kulaklık önerilir.

### Fizik motoru

`fizik-motoru/index.html`: tarayıcıda çalışan üç boyutlu fizik deneme alanı. Uzun prompt, yüksek ayar, yaklaşık 15 dakika.

### Animasyon

`animasyon/index.html`: "Yapay zeka neden yanlış cevap verir?" başlıklı 12 saniyelik animasyon. Yeni bir sohbette, ek araç ve beceri olmadan üretildi.

## Promptlar

Kullanılan promptlar `promptlar/` klasöründe, değiştirilmeden:

- `oyun-kisa-prompt.txt` ve `oyun-uzun-prompt.txt`
- `iki-boyutlu-ilk-hali.txt`
- `fizik-motoru.txt`
- `animasyon.txt`

## Notlar

- Model: GPT-6.3 Astra, 20 dolarlık Plus planı, Codex üzerinden.
- Her çalışma tek deneme; en iyisi seçilmedi.
- Süreler ve kullanım yüzdeleri kendi ölçümüm.
