# Cat Expression Classification CNN Accelerator on FPGA (SoC)

Repository ini berisi rancangan dan implementasi akselerator perangkat keras Convolutional Neural Network (CNN) berbasis Verilog HDL untuk mengklasifikasikan 4 ekspresi wajah kucing (Angry, Happy, Sad, Surprised) pada citra grayscale beresolusi 64x64 piksel, ditujukan untuk target arsitektur Intel Cyclone V (SoC FPGA).

---

## 1. Struktur & Kegunaan Masing-Masing Folder

| Folder | Kegunaan & Isi Utama |
| :--- | :--- |
| **dataset/** | Menyimpan dataset mentah asli (960 gambar) yang terbagi ke dalam train, valid, dan test beserta anotasi koordinat wajah kucing sebelum diproses. |
| **dataset_64x64_bmp/** | Menyimpan sampel citra uji hasil preprocessing berformat .bmp berukuran 64x64 piksel (60x60 piksel wajah hasil auto-crop + 2 piksel blank/zero-padding di setiap tepi). |
| **algorithm/** | Menyimpan skrip dan notebook Python untuk membaca citra .bmp, melatih model CNN (akurasi 86.46%), serta mengekspor bobot terkuantisasi ke format .hex. |
| **verilog/** | Menyimpan kode sumber Verilog HDL (`CustomIP.v`, `CustomIP_Classifier.v`), testbench ModelSim, dan file memori (.hex) yang diverifikasi pada ModelSim & Quartus Prime (akurasi 85.42%). |
| **laporan/** | Menyimpan dokumentasi lengkap hasil pengujian, tangkapan layar prediksi Python, gelombang waveform konvolusi ModelSim, dan bukti akurasi RTL. |

## 2. Alur Pengerjaan (Step-by-Step)

**Step 1: Pengumpulan & Preprocessing Dataset Citra**
Dataset berjumlah 960 citra wajah kucing (4 ekspresi) dibagi menjadi 864 data latih dan 96 data uji. Citra di-auto-crop, dikonversi ke grayscale, di-resize ke 60x60, dan diberi 2 piksel zero-padding menjadi 64x64 piksel (.bmp).

**Step 2: Perancangan & Pelatihan Algoritma CNN di Python**
Model CNN 3-blok dilatih menggunakan Python pada 864 data latih, mencapai akurasi training 99.54% dan akurasi testing 86.46% (83/96 citra tepat).

**Step 3: Kuantisasi Parameter ke Fixed-Point 8-Bit (.hex)**
Bobot filter, fully-connected, dan bias dikonversi ke signed int8/int16. Parameter diekspor ke 6 file heksadesimal untuk dimuat hardware via `$readmemh`.

**Step 4: Perancangan Arsitektur RTL Hardware (Verilog HDL)**
*   **CustomIP.v:** Akselerator konvolusi 2D (kernel 3x3) dengan MAC paralel & ReLU.
*   **CustomIP_Classifier.v:** Lapisan klasifikasi akhir terkuantisasi 8-bit (4 kelas ekspresi).

**Step 5: Simulasi Fungsional & Validasi Akurasi**
*   **ModelSim:** 0 error pada 50 MHz, waktu eksekusi ~0,154 ms.
*   **Akurasi Batch RTL:** 82/96 citra benar (85.42%).
*   **Google Colab (Icarus Verilog):** Output & akurasi identik (85.42%) tanpa ModelSim lokal.

## 3. Perbandingan Akhir: Python vs Hardware Verilog

| Parameter Evaluasi | Model Software (Python) | Akselerator Hardware (Verilog RTL) |
| :--- | :--- | :--- |
| **Presisi Aritmatika** | Floating-Point 32-bit (FP32) | Fixed-Point Quantized 8-bit (INT8) |
| **Total Sampel Uji** | 96 Citra (64x64 Grayscale) | 96 Citra (64x64 Grayscale) |
| **Jumlah Prediksi Benar** | 83 / 96 Citra | 82 / 96 Citra |
| **Akurasi Pengujian** | 86.46% | 85.42% |
| **Selisih Akurasi (Loss)** | - | 1.04% |
| **Waktu Komputasi (50 MHz)**| - | 153.950 ns (~0,154 ms) |

---

## 🚀 4. Related Projects & Evolution (LSI Design Contest 2027)
Proyek CNN kucing ini menjadi fondasi riset dan arsitektur dasar untuk submission tim kami di **30th LSI Design Contest 2027**. Untuk kontes, kami mengadaptasi dan mengoptimalkan arsitektur ini untuk menargetkan **AMD Xilinx Spartan-7 (XC7S25)** pada board ZERO7 Raspberry Pi HAT, dengan implementasi datapath INT8 fully pipelined untuk klasifikasi 4 kelas CIFAR-4 (Cat, Dog, Deer, Horse).

👉 **Cek submission kontes resmi, laporan lengkap, dan implementasi RTL-nya di sini:** 
### [LSI-Contest-2027-CNN-XC7S25](https://github.com/rainer-zr/LSI-Contest-2027-CNN-XC7S25)

---

## 🎥 5. Tugas & Demonstrasi Lainnya: Implementasi SoC Nios V/c
Selain akselerator CNN, kami juga menyelesaikan tugas perancangan System-on-Chip (SoC) menggunakan soft-processor RISC-V.

**Deskripsi Tugas:**
Implementasi sistem System-on-Chip (SoC) berbasis soft-processor RISC-V (Intel Nios V/c Compact Microcontroller) yang terhubung dengan Custom IP pengendali LED melalui antarmuka Avalon Memory-Mapped (Avalon-MM) pada board FPGA Terasic DE10-Nano (5CSEBA6U23I7).

👉 **Tonton Video Tutorial & Demonstrasi Implementasi di YouTube:** 
### [Link Video Demonstrasi Nios V/c](https://youtu.be/uAUgWcvEiss)

---

## 👥 6. Penyusun

*   **Rainer Zaviere Raffi** (101022300061)
*   **Annisa Ririen Nasyifa Lennggogeny** (101022330123)
