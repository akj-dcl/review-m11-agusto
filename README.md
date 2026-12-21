# Review Paper dan GitHub: Klasifikasi Otomatis Tiket Pengaduan Teknologi Informasi

**Nama:** Agusto Keny Jia  
**NPM:** 1052600002  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Dalam layanan asistensi teknologi informasi, pengguna dapat menyampaikan kendala melalui tiket dengan deskripsi yang beragam. Pada lingkungan pemasyarakatan, misalnya, UPT dapat melaporkan kendala akses akun, gangguan aplikasi, jaringan, atau perangkat. Helpdesk perlu memahami isi pengaduan sebelum menentukan kategori dan meneruskan tiket kepada petugas yang sesuai.

Menurut saya, permasalahannya bukan hanya bagaimana tiket dapat diselesaikan, tetapi juga bagaimana tiket dapat diidentifikasi dengan tepat sejak awal. Apabila proses klasifikasi dilakukan secara manual dan volume pengaduan meningkat, terdapat potensi keterlambatan maupun kesalahan pengelompokan. Oleh karena itu, pendekatan Natural Language Processing (NLP) dapat digunakan untuk membantu memberikan rekomendasi kategori berdasarkan teks pengaduan. Keputusan akhir tetap perlu divalidasi oleh helpdesk.

**Jenis data:** teks (deskripsi tiket pengaduan TI).

## 2. Referensi

| Informasi | Keterangan |
|---|---|
| **Judul paper** | Machine Learning for Classification of IT Support Tickets |
| **Penulis dan tahun** | Leonardo Santiago Benitez Pereira, Robinson Pizzio, Samir Bonho, Leonardo Mozzer Ferraz de Souza, dan Antonio Carlos Arnoni Junior (2023) |
| **Publikasi** | 2023 International Conference on Cyber Management and Engineering (CyMaEn), IEEE |
| **DOI** | [10.1109/CyMaEn57228.2023.10051041](https://doi.org/10.1109/CyMaEn57228.2023.10051041) |
| **Dataset acuan** | [Classification of IT Support Tickets – Zenodo](https://zenodo.org/records/7648117) |
| **Repositori GitHub pendamping** | [Afrin1012/IT-support-ticket-classification](https://github.com/Afrin1012/IT-support-ticket-classification) |

**Catatan:** kode dan dataset penelitian asli dirujuk melalui Zenodo. Repositori GitHub di atas merupakan implementasi independen yang menggunakan dataset acuan yang sama, bukan repositori resmi penulis paper.

## 3. Metode

Penelitian Pereira dkk. menggunakan pendekatan Deep Learning berupa **fully connected artificial neural network (ANN)** untuk mengklasifikasikan tiket ke dalam tujuh kategori. Representasi masukan dibangun dari 500 kata yang paling sering muncul pada data latih. Model memiliki empat hidden layer dengan aktivasi ReLU dan dropout 30%, kemudian menghasilkan probabilitas kategori melalui softmax [1].

Repositori pendamping menggunakan pendekatan berbeda, yaitu **TF-IDF dan Logistic Regression** sebagai model klasifikasi kategori. TF-IDF mengubah teks menjadi fitur numerik berdasarkan pentingnya kata dalam kumpulan dokumen, sedangkan Logistic Regression mempelajari hubungan fitur dengan kelas target [3]. Pendekatan ini dapat dijadikan baseline sebelum mengembangkan model yang lebih kompleks.

## 4. Alur Proses

1. **Data:** penelitian menggunakan 2.229 tiket TI dari perusahaan jasa dukungan TI di Brasil. Tiket dikelompokkan oleh tiga tenaga profesional ke dalam tujuh kategori, antara lain Fileservice, Support General, Software, O365, Active Directory, Computer-Services, dan End of Life [1][2].
2. **Pra-pemrosesan:** informasi personal dan sensitif disamarkan. Pada paper, teks direpresentasikan menggunakan 500 kata yang paling sering ditemukan pada data latih. Pada repo pendamping, teks dibersihkan dan direpresentasikan menggunakan TF-IDF [1][3].
3. **Pemodelan:** paper melatih ANN menggunakan TensorFlow selama 100 epoch dengan batch size 32. Sementara itu, repo pendamping menyediakan pipeline klasifikasi dengan Logistic Regression [1][3].
4. **Evaluasi:** penelitian mengalokasikan 30% data untuk pengujian serta 10% dari data latih untuk validasi. Penulis melaporkan akurasi, rata-rata precision, dan rata-rata recall sebesar 75%. Performa antar kategori tidak merata; recall Active Directory hanya 35%, sedangkan recall End of Life mencapai 100% [1].

Alur penerapan untuk mini project:

```mermaid
flowchart TD
    A[Deskripsi tiket pengaduan] --> B[Pra-pemrosesan teks]
    B --> C[Ekstraksi fitur teks]
    C --> D[Model klasifikasi]
    D --> E[Prediksi kategori tiket]
    E --> F[Validasi oleh helpdesk]
```

Angka 75% di atas merupakan hasil yang dilaporkan dalam paper, bukan hasil uji coba notebook saya.

## 5. Kelebihan

- Permasalahan yang diselesaikan berhubungan langsung dengan proses pelayanan dukungan TI, khususnya pengelompokan tiket sebelum penanganan.
- Dataset berasal dari tiket nyata yang telah dianonimkan dan tersedia untuk penelitian lanjutan, sehingga hasil penelitian dapat dijadikan dasar eksperimen.
- Penelitian tidak berhenti pada model klasifikasi, tetapi menunjukkan kemungkinan integrasi dengan aplikasi ticketing melalui prototipe web.
- Repo pendamping memberikan alternatif model yang lebih sederhana, sehingga dapat menjadi pembanding bagi ANN ketika mempertimbangkan kebutuhan komputasi dan kemudahan implementasi.

## 6. Keterbatasan

- Data penelitian didominasi bahasa selain bahasa Indonesia. Model belum dapat diasumsikan memiliki performa yang sama jika digunakan pada pengaduan UPT.
- Distribusi kategori tidak merata. Recall yang rendah pada Active Directory menunjukkan bahwa hasil agregat belum cukup untuk menilai kemampuan model pada setiap jenis pengaduan.
- Kesalahan klasifikasi dapat menyebabkan tiket diteruskan kepada petugas yang tidak sesuai. Model sebaiknya berfungsi sebagai pemberi rekomendasi, bukan penentu keputusan secara mutlak.
- Repositori pendamping tidak mengulang ANN pada paper. README repo juga menyebutkan kategori yang berbeda dengan tabel kategori paper; karena itu, label aktual dari dataset perlu diperiksa sebelum menafsirkan hasil. Label prioritas tambahan pada repo dibangun berdasarkan aturan kata kunci, bukan label prioritas asli dari petugas [3].

## 7. Insight

Hal yang menarik bagi saya adalah bahwa pengembangan AI untuk layanan helpdesk tidak harus dimulai dengan memilih model yang paling kompleks. Permasalahan utama perlu diidentifikasi terlebih dahulu, termasuk kategori pengaduan, kualitas label, bahasa yang digunakan pengguna, dan dampak jika prediksi salah.

Untuk mini project, saya ingin memulai dari klasifikasi kategori tiket pengaduan berbahasa Indonesia, misalnya gangguan aplikasi, jaringan, akun dan hak akses, serta perangkat. Saya dapat membandingkan TF-IDF dengan Logistic Regression sebagai baseline dan model berbasis transformer jika data serta sumber daya memungkinkan. Selain akurasi, saya ingin memperhatikan macro-F1 dan recall tiap kategori karena jumlah pengaduan antar kategori kemungkinan tidak seimbang.

Dalam konteks layanan pemasyarakatan, AI lebih tepat digunakan sebagai pendukung keputusan helpdesk. Apabila keyakinan prediksi rendah, petugas tetap dapat menentukan kategori secara manual. Data untuk eksperimen harus berupa data publik atau sintetis, atau data internal yang sudah mendapat izin dan disamarkan; data personal, informasi sensitif, kredensial, serta rincian pengaduan internal tidak boleh dipublikasikan di GitHub.

> Sebelum dikumpulkan, sesuaikan insight ini dengan pemahaman Anda sendiri berdasarkan paper dan pengalaman uji coba.


## 8. Uji Coba di Google Colab

**Tanggal pengujian:** 21 Desember 2026

**Notebook acuan:** [IT_Ticket_Classification.ipynb](https://github.com/Afrin1012/IT-support-ticket-classification/blob/main/IT_Ticket_Classification.ipynb)

### 8.1 Kendala dan Penyelesaian

Dalam menjalankan notebook, saya menemukan beberapa kendala berikut:

| Kendala | Penyebab | Penyelesaian |
|---|---|---|
| FileNotFoundError | Dataset CSV belum tersedia di Colab | Mengunduh dan mengunggah dataset secara manual |
| HTTP Error 403 | Permintaan pengunduhan otomatis ditolak oleh server Zenodo | Melakukan pengunduhan melalui browser |
| ValueError pada train_test_split | Kolom ID terbaca sebagai label sehingga terbentuk 2.229 kategori unik | Mengubah kolom label menjadi `category_truth` |

Setelah dilakukan perbaikan, dataset berhasil divalidasi dengan jumlah 2.229 tiket dan 7 kategori.

<img width="1512" height="982" alt="Screenshot 2026-12-21 at 20 38 40" src="https://github.com/user-attachments/assets/1e33039b-db46-4082-9862-ea577eae3db1" />


### 8.2 Hasil Perbandingan Model

Pengujian menggunakan 5-fold cross-validation menghasilkan rata-rata akurasi sebagai berikut:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 83,96% |
| Linear SVC | 84,18% |
| Naive Bayes | 80,88% |
| Random Forest | 74,76% |

Meskipun Linear SVC memperoleh rata-rata akurasi cross-validation tertinggi, notebook menggunakan Logistic Regression untuk klasifikasi akhir dan Live Demo.

<img width="1512" height="982" alt="Screenshot 2026-12-21 at 21 07 52" src="https://github.com/user-attachments/assets/ec32079d-5fcf-4033-afca-b6cd553f760f" />


### 8.3 Hasil Evaluasi Logistic Regression

Dataset dibagi menjadi 80% data latih dan 20% data uji.

| Metrik | Hasil |
|---|---:|
| Accuracy | 87% |
| Macro Precision | 0,87 |
| Macro Recall | 0,80 |
| Macro F1-score | 0,83 |
| Jumlah data uji | 446 |
| Prediksi benar | 388 |
| Prediksi salah | 58 |

<img width="1512" height="982" alt="Screenshot 2026-12-21 at 21 07 58" src="https://github.com/user-attachments/assets/da9a764d-349d-4830-880e-d9f33e4d6db5" />


### 8.4 Analisis Hasil

Berdasarkan hasil pengujian, model mampu mengklasifikasikan tiket dengan akurasi sebesar 87%. Namun, menurut saya, akurasi yang tinggi belum cukup untuk menyimpulkan bahwa model mampu mengidentifikasi seluruh kategori secara optimal.

Hal ini terlihat pada kategori Active Directory yang memiliki recall sebesar 52%. Sebanyak 11 dari 27 tiket pada kategori tersebut justru diprediksi sebagai Support General.

Hasil pengujian ini juga tidak dapat langsung dibandingkan dengan akurasi 75% pada paper karena terdapat perbedaan metode dan skenario evaluasi. Potensi data leakage juga perlu diperiksa apabila ekstraksi fitur TF-IDF dilakukan sebelum pembagian data.
<img width="1512" height="982" alt="Screenshot 2026-12-21 at 21 07 58" src="https://github.com/user-attachments/assets/6b591e78-c99f-445d-8749-bc6633ee8b1e" />

### 8.5 Live Demo

Model berhasil memberikan rekomendasi kategori dan prioritas berdasarkan deskripsi tiket. Sebagai contoh, pengaduan terkait gangguan jaringan menghasilkan kategori Support General dengan prioritas High.

Dalam penerapannya pada layanan asistensi teknologi informasi di lingkungan pemasyarakatan, hasil prediksi tersebut sebaiknya digunakan sebagai rekomendasi awal yang tetap membutuhkan validasi oleh helpdesk. Label prioritas pada notebook juga dibentuk berdasarkan aturan kata kunci, sehingga belum merepresentasikan penilaian prioritas aktual dari petugas.

**Status pengujian: Berhasil.**
<img width="1512" height="982" alt="Screenshot 2026-12-21 at 21 06 44" src="https://github.com/user-attachments/assets/56fdc64c-9937-4d02-ad06-e7154301b6f3" />

<img width="1512" height="982" alt="Screenshot 2026-12-21 at 21 16 06" src="https://github.com/user-attachments/assets/565b4121-b9f0-45b9-92f7-98eb9cbfb163" />


## 9. Sumber

1. Pereira, L. S. B., Pizzio, R., Bonho, S., de Souza, L. M. F., & Junior, A. C. A. (2023). *Machine Learning for Classification of IT Support Tickets*. 2023 International Conference on Cyber Management and Engineering (CyMaEn). IEEE. https://doi.org/10.1109/CyMaEn57228.2023.10051041. [Teks lengkap paper](https://www.researchgate.net/publication/368906495_Machine_Learning_for_Classification_of_IT_Support_Tickets)
2. Pereira, L. S. B. (2022). *Classification of IT Support Tickets* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.7648117
3. Afrin1012. *IT Support Ticket Classification & Priority Prediction* [Repositori GitHub, implementasi pendamping]. https://github.com/Afrin1012/IT-support-ticket-classification
