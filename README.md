🎮 Steam Game Recommender System
📌 Deskripsi Proyek

Proyek ini bertujuan membangun sistem rekomendasi game Steam menggunakan metode Content-Based Filtering.

Sistem merekomendasikan game berdasarkan kemiripan karakteristik konten seperti:

Genre
Category
Short Description

Representasi teks dibangun menggunakan TF-IDF (Term Frequency–Inverse Document Frequency) dan tingkat kemiripan antar game dihitung menggunakan Cosine Similarity.

📂 Dataset

Dataset yang digunakan:

Steam Games Dataset 2025

Tabel yang digunakan:

applications
application_genres
genres
application_categories
categories
application_platforms
platforms

Setelah proses cleaning dan filtering:

Total game: 150.279
Jumlah fitur TF-IDF: 5.000
🔄 Project Workflow
Data Acquisition
ETL (Extract, Transform, Load)
Data Quality Audit
Data Cleaning
Feature Engineering
Exploratory Data Analysis (EDA)
TF-IDF Vectorization
Cosine Similarity
Recommendation System
Evaluation
🛠️ Metode
Content-Based Filtering

Metode ini merekomendasikan game berdasarkan kemiripan atribut game.

TF-IDF

Digunakan untuk mengubah data teks menjadi representasi numerik.

Cosine Similarity

Digunakan untuk mengukur tingkat kemiripan antar game.
