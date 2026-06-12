# 🩺 Prediksi Diabetes Menggunakan Artificial Neural Network (ANN)

## 📌 Deskripsi Proyek

Proyek ini bertujuan untuk membangun model prediksi diabetes menggunakan metode **Artificial Neural Network (ANN)** yang diimplementasikan secara manual menggunakan **NumPy** tanpa menggunakan framework Machine Learning seperti TensorFlow, Keras, PyTorch, maupun Scikit-Learn.

Model dilatih menggunakan **Pima Indians Diabetes Dataset** untuk mempelajari pola hubungan antara data kesehatan pasien dan status diabetes.

---

## 🎯 Tujuan Penelitian

- Mempelajari implementasi Artificial Neural Network dari dasar.
- Memahami proses Feedforward dan Backpropagation secara manual.
- Melakukan klasifikasi diabetes berdasarkan data kesehatan pasien.
- Mengevaluasi performa model menggunakan berbagai metrik evaluasi.

---

## 📂 Dataset

Dataset yang digunakan adalah:

📊 **Pima Indians Diabetes Dataset**

Dataset berisi data medis pasien wanita Pima Indian yang digunakan untuk memprediksi kemungkinan diabetes.

### Fitur Dataset

| No | Fitur | Keterangan |
|----|--------|------------|
| 1 | Pregnancies | Jumlah kehamilan |
| 2 | Glucose | Kadar glukosa darah |
| 3 | BloodPressure | Tekanan darah |
| 4 | SkinThickness | Ketebalan lipatan kulit |
| 5 | Insulin | Kadar insulin |
| 6 | BMI | Body Mass Index |
| 7 | DiabetesPedigreeFunction | Faktor keturunan diabetes |
| 8 | Age | Usia pasien |
| 9 | Outcome | Label (0 = Tidak Diabetes, 1 = Diabetes) |

---

## 🧠 Metode yang Digunakan

### Artificial Neural Network (ANN)

Arsitektur jaringan yang digunakan:

```text
Input Layer (8 Neuron)
        ↓
Hidden Layer (16 Neuron)
        ↓
Output Layer (1 Neuron)
```

### Fungsi Aktivasi

Menggunakan fungsi **Sigmoid**:

\[
\sigma(x) = \frac{1}{1 + e^{-x}}
\]

Output sigmoid berada pada rentang:

```text
0 - 1
```

yang merepresentasikan probabilitas pasien terkena diabetes.

---

## ⚙️ Tahapan Pengolahan Data

### 1. Import Library

Library yang digunakan:

- NumPy
- Pandas
- Matplotlib

---

### 2. Eksplorasi Data

Tahapan:

- Melihat tipe data setiap kolom
- Statistik deskriptif
- Distribusi kelas diabetes dan tidak diabetes

---

### 3. Penanganan Missing Value

Beberapa kolom memiliki nilai 0 yang secara medis tidak valid:

- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI

Nilai 0 diganti menggunakan rata-rata (mean) dari masing-masing kolom.

---

### 4. Pengecekan Data Duplikat

Dilakukan pemeriksaan data duplikat untuk memastikan kualitas data.

---

### 5. Normalisasi Data

Menggunakan metode **Min-Max Scaling**:

\[
X_{norm}=\frac{X-X_{min}}{X_{max}-X_{min}}
\]

Tujuan:

- Menyamakan skala seluruh fitur
- Mempercepat proses pembelajaran ANN

---

### 6. Pembagian Dataset

Dataset dibagi menjadi:

```text
80% Training Data
20% Testing Data
```

Training digunakan untuk belajar.

Testing digunakan untuk evaluasi model.

---

## 🔄 Proses Pembelajaran ANN

### Feedforward

Data mengalir dari:

```text
Input Layer
    ↓
Hidden Layer
    ↓
Output Layer
```

Menghasilkan probabilitas prediksi diabetes.

---

### Perhitungan Error

Menggunakan fungsi:

### Binary Cross Entropy

\[
Loss = -\frac{1}{n}\sum [y\log(\hat y)+(1-y)\log(1-\hat y)]
\]

Tujuan:

Mengukur seberapa besar kesalahan prediksi model.

---

### Backpropagation

Tahapan:

1. Menghitung error output
2. Menghitung gradien
3. Memperbarui bobot
4. Memperbarui bias

Menggunakan metode:

```text
Gradient Descent
```

untuk memperkecil error.

---

## 📈 Evaluasi Model

Metrik evaluasi yang digunakan:

### Accuracy

\[
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
\]

### Precision

\[
Precision=\frac{TP}{TP+FP}
\]

### Recall

\[
Recall=\frac{TP}{TP+FN}
\]

### F1-Score

\[
F1=2\frac{Precision \times Recall}{Precision+Recall}
\]

---

## 🔲 Confusion Matrix

Confusion Matrix digunakan untuk melihat:

| | Prediksi Tidak | Prediksi Diabetes |
|---|---|---|
| Aktual Tidak | TN | FP |
| Aktual Diabetes | FN | TP |

Keterangan:

- TP = True Positive
- TN = True Negative
- FP = False Positive
- FN = False Negative

---

## 📊 Visualisasi

Visualisasi yang dihasilkan:

### 1. Loss Training vs Validation

Menunjukkan penurunan error selama proses training.

### 2. Accuracy Training vs Validation

Menunjukkan peningkatan akurasi model.

### 3. Confusion Matrix

Menampilkan hasil klasifikasi model.

### 4. Distribusi Probabilitas Prediksi

Menunjukkan sebaran probabilitas output model.

### 5. Grafik Metrik Evaluasi

Perbandingan:

- Accuracy
- Precision
- Recall
- F1-Score

---

## 🩺 Validasi Data Pasien Baru

Model diuji menggunakan data pasien baru yang belum pernah dilihat sebelumnya.

Tahapan:

1. Data pasien baru dimasukkan.
2. Dilakukan normalisasi menggunakan nilai min-max data training.
3. Model menghasilkan probabilitas diabetes.
4. Probabilitas dikonversi menjadi klasifikasi:

```text
Probabilitas > 0.5 → Diabetes
Probabilitas ≤ 0.5 → Tidak Diabetes
```

---

## 💻 Teknologi yang Digunakan

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab

---

## 🚀 Cara Menjalankan

### Clone Repository

```bash
git clone https://github.com/username/repository.git
```

Masuk ke folder:

```bash
cd repository
```

Jalankan notebook:

```bash
ann_diabetes.ipynb
```

atau upload notebook ke Google Colab.

---

## 📚 Konsep Machine Learning yang Dipelajari

- Data Preprocessing
- Missing Value Handling
- Min-Max Normalization
- Train-Test Split
- Artificial Neural Network
- Sigmoid Activation Function
- Feedforward
- Backpropagation
- Gradient Descent
- Binary Cross Entropy
- Confusion Matrix
- Accuracy Evaluation

---

## 👨‍💻 Penulis

**Dede Ahmad Fauzan**

Mahasiswa Teknik Informatika Semester 4

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan penelitian akademik.