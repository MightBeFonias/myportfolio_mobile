# myportfolio_mobile

[![CI](https://github.com/MightBeFonias/myportfolio_mobile/actions/workflows/main.yaml/badge.svg?branch=main)](https://github.com/MightBeFonias/myportfolio_mobile/actions/workflows/main.yaml)

MyPortfolio Mobile adalah aplikasi portofolio Flutter untuk Pemrograman Berbasis Platform (PBP).

## Fitur

- Daftar dan detail **Experience** serta **Award** menggunakan API Django dan dapat dibuka tanpa login.
- Login memakai token DRF. Akun superuser Django dapat menambahkan Experience dan Award melalui formulir yang tervalidasi. Logout mencabut token di Django.
- Menu Home dan drawer menyediakan akses ke daftar, formulir, serta login atau logout.

## Menjalankan aplikasi

Siapkan Flutter yang menyertakan Dart `>=3.13.7 <4.0.0`, lalu pilih emulator Android atau Chrome. [Panduan instalasi Flutter](https://docs.flutter.dev/install)

Di repositori Django `myportofolio`, aktifkan virtual environment dan jalankan:

```sh
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Di repositori Flutter, jalankan:

```sh
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8000
```

Untuk emulator Android, `flutter run` memakai Django lokal di `http://10.0.2.2:8000`. Untuk menguji deployment PWS dari Android, jalankan:

```sh
flutter run --dart-define=API_BASE_URL=https://fatih-naufal51-myportofolio.pws.cs.ui.ac.id
```

Pada Chrome, gunakan Django lokal seperti contoh di atas. Untuk mengakses PWS dari Flutter Web, daftarkan origin tempat Flutter Web berjalan pada `CORS_ALLOWED_ORIGINS` di Django.

- [Repositori backend Django](https://github.com/MightBeFonias/myportofolio)
- [Portofolio di PWS](https://fatih-naufal51-myportofolio.pws.cs.ui.ac.id/)
- [API Award](https://fatih-naufal51-myportofolio.pws.cs.ui.ac.id/api/v1/awards/) · [API Experience](https://fatih-naufal51-myportofolio.pws.cs.ui.ac.id/api/v1/experience/)
- [Build APK di GitHub Actions](https://github.com/MightBeFonias/myportfolio_mobile/actions/workflows/main.yaml). Buka run terbaru yang sukses, lalu unduh `app-release-apk` dari bagian **Artifacts**. APK memakai PWS kecuali variabel Actions `API_BASE_URL` ditetapkan ke alamat lain.

## Struktur aplikasi

| Berkas | Isi |
| --- | --- |
| [`lib/main.dart`](lib/main.dart) | Titik masuk, tema Material 3, serta Provider untuk API dan autentikasi. |
| [`lib/menu.dart`](lib/menu.dart) | Halaman utama dan kartu navigasi. |
| [`lib/models/`](lib/models/) | Model JSON untuk Experience dan Award. |
| [`lib/screens/`](lib/screens/) | Layar login, formulir, daftar, dan detail. |
| [`lib/services/`](lib/services/) | Klien HTTP dan state autentikasi. |
| [`lib/widgets/left_drawer.dart`](lib/widgets/left_drawer.dart) | Navigasi drawer. |
| [`test/widget_test.dart`](test/widget_test.dart) | Pengujian navigasi, daftar, dan formulir. |

## Tutorial 10

Workflow GitHub Actions menjalankan code generation, analisis, dan tes sebelum
membuat artefak `app-release-apk`. Variabel repositori Actions `API_BASE_URL`
dapat menunjuk ke backend HTTPS yang sudah di-deploy.

Codex membantu mengintegrasikan Experience dan Award dengan API Django,
menambahkan autentikasi serta workflow build, dan memverifikasi alur lokal.
[Instruksi Tutorial 10 PBP Fasilkom UI](https://pbp.cs.ui.ac.id/tutorial/tutorial-10.html)

## Assignment 9

1. **Model bertipe dan penjagaan field dari server**

   `@JsonSerializable(fieldRename: FieldRename.snake)` memetakan nama Dart seperti `awardedAt` ke `awarded_at` yang dipakai serializer Django. Tipe Dart menentukan field wajib dan opsional, sehingga widget bekerja dengan `DateTime` dan nilai default `image` berupa string kosong. Generator menggunakan konverter tanggal Award agar request berisi `YYYY-MM-DD`. Jika widget mengirim map dengan `awardedAt` atau mengirim timestamp ISO lengkap untuk field tanggal, Django dapat menolak request dengan `400`. `@JsonKey(includeToJson: false)` membuat UUID dan metadata bintang tetap bisa dibaca di detail tanpa ikut dalam payload POST. ID dibuat oleh server.

2. **Siklus hidup `Future` dan penanganan respons gagal**

   `initState()` mengambil daftar sekali ketika layar dibuat. `build()` bisa dipanggil ulang setelah perubahan tema, ukuran layar, atau state widget. Membuat future baru di setiap `build()` akan memicu GET berulang dan mengembalikan tampilan ke keadaan loading. `Retry` dan tarik untuk menyegarkan mengganti future secara sengaja. `ApiException` membawa kode HTTP. Daftar kosong berarti GET berhasil dengan `[]`, sedangkan `401` pada formulir berarti sesi lokal perlu dihapus dan pengguna perlu login ulang. Formulir mempertahankan input, lalu pengguna menekan Simpan kembali dengan token baru.

3. **`SessionAuthentication` dan `TokenAuthentication`**

   Pada web Django, `SessionAuthentication` mengenali pengguna dari cookie sesi dan memeriksa CSRF pada metode yang mengubah data. Jalur ini tetap dipakai situs web dan endpoint star yang mengandalkan sesi. Aplikasi Flutter mengirim username dan password ke `POST /api/v1/auth/token/`, menyimpan token hasil login dalam memori `AuthState`, lalu memakai `Authorization: Token <key>` untuk POST. Backend mencabut token saat logout. Header tersebut bekerja pada klien Android tanpa menyimpan cookie sesi browser. Kedua mekanisme memakai akun Django yang sama. Di endpoint portofolio, token diperiksa lebih dahulu agar token yang tidak valid menghasilkan `401`. Izin tulis yang ditentukan Django masih bisa menolak akun yang sudah login dengan `403`.

4. **Tahapan CI, build APK, dan berkas generasi**

   Job `build` menjalankan reusable workflow `very_good_workflows`. Workflow memasang Flutter sesuai versi yang ditetapkan, mengambil dependensi, lalu menjalankan langkah `setup` untuk menghasilkan model. Setelah itu pipeline memeriksa format, menjalankan `flutter analyze`, serta menjalankan pengujian dengan laporan coverage. Job `build_apk` menunggu `build` sukses, menyiapkan dependensi dan model pada runner terpisah, lalu menghasilkan dan mengunggah `app-release-apk`. Berkas `.g.dart` diabaikan karena isi model dan versi generator sudah menetapkan cara membangunnya. Regenerasi pada setiap job menghindari kode hasil generasi yang tertinggal saat model diubah. Versi `build_runner` yang dipakai bisa menandai `--delete-conflicting-outputs` sebagai opsi lama. Perintah `dart run build_runner build` menghasilkan berkas yang sama pada versi tersebut.

### AI Disclosure — Tugas 9

Saya menggunakan OpenAI Codex dengan prompt untuk mengerjakan Tugas 9 berdasarkan tautan resmi, mengikuti alur Tutorial 10, memakai `myportfolio_mobile`, dan membagi perubahan menjadi beberapa commit. Codex membandingkan rubrik dengan kode Tutorial 10, menyelaraskan detail dengan serializer Django, menambahkan pilihan untuk membuka ulang daftar setelah simpan, menguji pemulihan sesi `401`, menyesuaikan workflow APK, dan membantu menyusun jawaban Tugas 9. Sumber acuan mencakup instruksi tugas, Tutorial 10, serializer proyek, dan reusable workflow yang dipakai CI.

- [Instruksi resmi Tugas 9](https://pbp.cs.ui.ac.id/assignments/individual/tugas-9.html) · [Tutorial 10](https://pbp.cs.ui.ac.id/tutorial/tutorial-10.html)
- [Serializer backend](https://github.com/MightBeFonias/myportofolio/blob/master/main/serializers.py) · [Reusable workflow Flutter](https://github.com/VeryGoodOpenSource/very_good_workflows/blob/v2/.github/workflows/flutter_package.yml)
