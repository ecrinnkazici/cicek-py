# Pointillism Flower 🌸

Python ile yazılmış, noktacılık (pointillism) tarzında bir çiçek animasyonu. Çiçek topraktan filizlenir, büyür, açar, parlar ve sonunda solar. Tüm görüntü binlerce küçük noktadan, kod ile üretilir; hazır görsel dosyası kullanılmaz.

## Gereksinimler

- Python 3
- NumPy
- Pillow
- Tkinter (yalnızca canlı pencere için)

```bash
pip install numpy pillow
```

Linux'ta Tkinter ayrıca kurulmalıdır (Debian/Ubuntu):

```bash
sudo apt install python3-tk python3-pil.imagetk
```

## Kullanım

Aşağıdaki örneklerde dosya adı `flower.py` varsayılmıştır.

| Komut | Ne yapar? | Çıktı |
|---|---|---|
| `python flower.py` | Animasyonu pencerede oynatır | Yok |
| `python flower.py --png` | Beş büyüme aşamasını kaydeder | `flower_1.png` – `flower_5.png` (1000×1000), `flower_stages.png` (yan yana) |
| `python flower.py --gif` | Tüm animasyonu GIF yapar (640×640, 12 fps) | `flower.gif` |

GIF oluşturma 500'den fazla kare ürettiği için biraz zaman alabilir.

## Klavye Kontrolleri

| Tuş | İşlev |
|---|---|
| `Space` | Duraklat / devam et |
| `R` | Baştan başlat |
| `S` | O anki kareyi `flower_frame.png` olarak kaydet |
| `Esc` | Çıkış |

## Animasyon Aşamaları

| Süre (sn) | Aşama |
|---|---|
| 0 – 24 | Filizlenme, büyüme ve açma |
| 24 – 30 | Tam çiçek ve parıltı |
| 30 – 39 | Solma ve yaprak dökme |
| 39 – 45 | Solmuş hâl |

## Ayarlar

Dosyanın başındaki sabitler değiştirilebilir:

| Sabit | Varsayılan | Açıklama |
|---|---|---|
| `SEED` | `5` | Rastgelelik tohumu; her değer biraz farklı bir çiçek üretir |
| `TIME_SCALE` | `1.0` | Büyük değer animasyonu yavaşlatır (yalnızca pencere modu) |
| `TICK_MS` | `10` | Kareler arasındaki bekleme süresi (ms) |
| `WIN_FRAC` | `0.92` | Pencerenin ekrana göre boyut oranı |
| `LOOP` | `False` | `True` ise animasyon 49. saniyede baştan başlar |

Büyüme zamanlaması `KEYS` dizisinden ayarlanır. Sütunlar sırasıyla: zaman, gövde, çiçek boyutu, açılma, solma, yaprak, parıltı.

Renkler `*_PAL` listelerinden, taç yaprağı katmanları ise `LAYERS` listesinden değiştirilebilir.

## Nasıl Çalışır?

- **Parçacıklar:** Toprak, gövde, yapraklar, taç yaprakları ve erkek organlar ayrı nokta kümeleridir.
- **Zaman çizelgesi:** `KEYS` değerleri arasında Catmull-Rom interpolasyonu ile yumuşak geçiş yapılır.
- **Gövde:** Kübik Bézier eğrisiyle çizilir.
- **Derinlik:** Taç yaprağı noktaları 3B olarak hesaplanır, 2B'ye yansıtılır ve derinliğe göre sıralanır.
