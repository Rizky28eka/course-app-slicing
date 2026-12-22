<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Kursusin: aplikasi kursus online

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Kursusin adalah antarmuka kursus online. Beranda menyapa pelajar, menampilkan kategori dan kursus populer dalam kisi, dan halaman kursus memuat daftar materi, seperti pengantar design thinking.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan kursus contoh.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Proyek ini melatih kisi kursus bertingkat dan daftar materi dengan animasi masuk dari animate_do.

## Fitur

**Belajar**
- Beranda dengan sapaan, pencarian, dan kategori.
- Kisi kursus bertingkat.
- Detail kursus dengan daftar materi dan isi kursus.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `^3.8.0`) |
| Antarmuka | flutter_svg, Google Fonts, flutter_staggered_grid_view |
| Animasi | animate_do |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.32 atau rilis 3.x yang lebih baru (Dart SDK `^3.8.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/kursusin.git
cd kursusin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
