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

**Notebook acuan:** [IT_Ticket_Classification.ipynb](https://github.com/Afrin1012/IT-support-ticket-classification/blob/main/IT_Ticket_Classification.ipynb)

**Buka di Colab:** [Google Colab](https://colab.research.google.com/github/Afrin1012/IT-support-ticket-classification/blob/main/IT_Ticket_Classification.ipynb)

**Status:** belum dilakukan. Lengkapi bagian ini setelah menjalankan notebook secara pribadi.

- Tanggal uji coba: [isi tanggal]
- Langkah yang dilakukan: [isi langkah aktual]
- Hasil atau pesan error: [isi sesuai output Colab]
- Analisis singkat: [jelaskan yang Anda pelajari atau upaya perbaikan apabila terjadi error]

<!-- Unggah screenshot hasil/pesan error aktual ke repositori, lalu masukkan tautan Markdown gambar di sini. Jangan mengisi angka atau hasil yang belum diperoleh. -->

## 9. Sumber

1. Pereira, L. S. B., Pizzio, R., Bonho, S., de Souza, L. M. F., & Junior, A. C. A. (2023). *Machine Learning for Classification of IT Support Tickets*. 2023 International Conference on Cyber Management and Engineering (CyMaEn). IEEE. https://doi.org/10.1109/CyMaEn57228.2023.10051041. [Teks lengkap paper](https://www.researchgate.net/publication/368906495_Machine_Learning_for_Classification_of_IT_Support_Tickets)
2. Pereira, L. S. B. (2022). *Classification of IT Support Tickets* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.7648117
3. Afrin1012. *IT Support Ticket Classification & Priority Prediction* [Repositori GitHub, implementasi pendamping]. https://github.com/Afrin1012/IT-support-ticket-classification
