# Proyek Klasifikasi Gambar: Indonesian Wayang

## Deskripsi
Proyek ini adalah implementasi sistem klasifikasi gambar untuk mengidentifikasi tokoh-tokoh cerita Mahabharata antara lain Abimanyu, Anoman (Hanuman), Arjuna, Bagong, Baladewa, Bima (Bhima), Buta, Cakil, Durna (Drona), Dursasana, Duryudana, Gareng, Gatotkaca, Karna, Kresna (Krishna), Nakula Sadewa, Patih Sabrang, Petruk, Puntadewa, Semar, Sengkuni, dan Togog berdasarkan dataset dari Kaggle. Proyek ini menggunakan arsitektur Convolutional Neural Network (CNN) dengan TensorFlow.

## Fitur
1. **Model Sequential Convolutional Neural Network (CNN)** dengan layer Conv2D dan MaxPooling2D.
2. **Akurasi Tinggi**: Menargetkan lebih dari > 85% untuk akurasi pelatihan dan validasi.
3. **Konversi Model Multi-Platform**:
   - format TF-Lite (`tflite/`): Untuk deployment pada Android atau embedded devices.
   - format TF.JS (`tfjs_model/`): Mampu berjalan di environment JavaScript dan web browser.
   - format SavedModel (`saved_model/`): Format dasar TensorFlow.

## Cara Menjalankan
1. Direkomendasikan untuk menjalankan `notebook.ipynb` pada **Google Colab** untuk mempercepat proses pelatihan dan memanfaatkan GPU T4 yang tersedia.
2. Upload dataset
3. Run All Cells hingga semua konfigurasi dan model terbentuk.
4. Output model dapat diakses pada direktori

## Struktur Folder:
- `indonesian-wayang/` : Berisi data gambar mentah dalam 22 folder (diunduh dari Kaggle).
- `notebook.ipynb` : Laptop utama tempat proses data splitting, augmentasi dan training dilakukan.
- `requirements.txt` : Dependensi environment jika ingin dijalankan di luar Colab.
- `saved_model/` : Hasil export default model (dihasilkan setelah menjalankan sel code).
- `tflite/` : Hasil export model TFLite (dihasilkan setelah menjalankan sel code).
- `tfjs_model/` : Hasil export model TFJS (dihasilkan setelah menjalankan sel code).
