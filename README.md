# PMLSuneoKece
# Deteksi Realtime Nominal Uang Rupiah dengan YOLOv8

Proyek UAS Pembelajaran Mesin Lanjut (ECS60233) – Teknik Komputer, Universitas Andalas

## Anggota
- Fariz Arditio Arafat (2311513025)
- Muhammad Imam Syakri (2311513009)
- Andri Muhammad Arief (2311512035)

## Deskripsi
Sistem deteksi 7 nominal uang kertas Rupiah (Rp1.000–Rp100.000) untuk membantu kasir kantin kampus dan pengguna tunanetra. Dua model dibandingkan: YOLOv8n dan YOLOv8s.

## Dataset
500 citra: 350 data sekunder (Kaggle "Uang emisi 2022 baru" oleh fannyzahrahramadhan) dan 150 data primer (foto mandiri). Dibagi 350 latih / 75 validasi / 75 uji.

## Hasil (data uji)
| Model | Precision | Recall | mAP50 | mAP50-95 | FPS GPU T4 | FPS CPU | Ukuran |
|---|---|---|---|---|---|---|---|
| YOLOv8n | 98,34% | 99,61% | 100% | 98,79% | 36,8 | 8,3 | 6,5 MB |
| YOLOv8s | 99,08% | 99,70% | 100% | 98,88% | 40,0 | 3,2 | 22,5 MB |

YOLOv8n dipilih karena akurasinya setara, tetapi 2,6× lebih cepat di CPU dan 3,5× lebih kecil. Aplikasi webcam mencapai ±22 FPS di laptop demo.

## Isi Repositori
- `PML_Kel_Suneo_Kece_.ipynb` – notebook Google Colab (dataset, pelatihan, evaluasi, error analysis, uji realtime)
- `kasir_rupiah_realtime.py` – aplikasi deteksi realtime via webcam
- `best_yolov8n.pt` – bobot model terbaik

## Cara Menjalankan Demo Webcam
    pip install ultralytics opencv-python
    python kasir_rupiah_realtime.py --model best_yolov8n.pt --conf 0.593
