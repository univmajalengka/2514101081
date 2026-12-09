# Laporan Analisis & Perbaikan Error Aplikasi Pendaftaran Siswa

## 1. File `calon_siswa.sql` (Database)
* **Error 1:** Penulisan nama tabel dan kolom menggunakan spasi tanpa *backtick* (`CREATE TABLE calon siswa` dan `` `sekolah asal` ``).
  * **Pesan Error:** `#1064 - You have an error in your SQL syntax`
  * **Perbaikan:** Ubah menggunakan *underscore* menjadi `calon_siswa` dan `sekolah_asal` agar sesuai dengan query di PHP.
* **Error 2:** Spasi pada keyword `AUTO INCREMENT`.
  * **Perbaikan:** Ubah menjadi `AUTO_INCREMENT`.
* **Error 3:** Tanda *backtick* pada kolom `` `nama `` tidak ditutup sebelum tipe data `VARCHAR (64)`.
  * **Perbaikan:** Tutup menjadi `` `nama` VARCHAR(64) ``.
* **Error 4:** Typo pada collation `'latinl swedish_ci'` (menggunakan huruf `l` kecil dan spasi).
  * **Perbaikan:** Ubah menjadi `'latin1_swedish_ci'`.
* **Error 5:** Kurang tanda sama dengan (`=`) pada `ENGINE InnoDB` dan `AUTO INCREMENT 13`.
  * **Perbaikan:** Ubah menjadi `ENGINE=InnoDB` dan `AUTO_INCREMENT=13`.

## 2. File `koneksi.php`
* **Error 1:** Diawali tag penutup PHP `?>` sebelum tag pembuka `<?php`.
  * **Pesan Error:** Mencetak karakter `?>` di halaman browser dan memicu `Warning: Cannot modify header information - headers already sent`.
  * **Perbaikan:** Hapus tag `?>` di baris paling atas.
* **Error 2:** Blok kondisional `if(!$db){ }` langsung ditutup sebelum fungsi `die()`.
  * **Dampak:** Fungsi `die("Gagal terhubung...")` akan selalu dieksekusi meskipun koneksi ke database berhasil.
  * **Perbaikan:** Masukkan baris `die(...)` ke dalam kurung kurawal blok `if(!$db)`.
* **Error 3:** Password database diisi `"12345"`.
  * **Pesan Error:** `mysqli_connect(): (HY000/1045): Access denied for user 'root'@'localhost'`
  * **Perbaikan:** Sesuaikan dengan konfigurasi server lokal (pada Laragon/XAMPP default dikosongkan `""`).

## 3. File `form_daftar.html`
* **Error 1:** Penulisan tag doctype salah (`<DOCTYPE >`).
  * **Perbaikan:** Ubah menjadi `<!DOCTYPE html>`.
* **Error 2:** Tag `<title>` diletakkan di dalam `<body>`, bukan di dalam `<head>`.
  * **Perbaikan:** Pindahkan tag `<title>` ke dalam blok `<head>...</head>`.
* **Error 3:** Tag `<p></p>` kosong pada bagian input Agama.
  * **Perbaikan:** Bungkus `<label>` dan `<select>` agama di dalam satu tag `<p>...</p>`.
* **Error 4:** Urutan tag penutup terbalik (`</form>` ditutup lebih dulu sebelum `</fieldset>`).
  * **Perbaikan:** Tutup `</fieldset>` terlebih dahulu, baru diikuti `</form>`.

## 4. File `proses_pendaftaran.php`
* **Error 1:** Terdapat karakter *backslash* (`\`) sebelum tanda dolar (`$`) pada seluruh variabel (contoh: `\$_POST`, `\$nama`).
  * **Pesan Error:** `Parse error: syntax error, unexpected token "\"`
  * **Perbaikan:** Hapus semua karakter `\` sebelum tanda `$`.
* **Error 2:** Variabel `sekolah` tidak diawali tanda `$`.
  * **Pesan Error:** `Parse error: syntax error, unexpected token "="`
  * **Perbaikan:** Ubah menjadi `$sekolah = $_POST['sekolah_asal'];`.
* **Error 3:** Typo keyword SQL `VALUE` pada query `INSERT INTO`.
  * **Perbaikan:** Ubah menjadi `VALUES`.
* **Error 4:** Blok percabangan `if($query)` dan `else` kosong, sedangkan kedua fungsi `header('Location: ...')` diletakkan di luar kurung kurawal.
  * **Dampak:** Script selalu mengeksekusi pengalihan status gagal atau memunculkan error header.
  * **Perbaikan:** Masukkan masing-masing `header('Location: ...')` ke dalam blok `if` dan `else` yang sesuai.
* **Error 5:** Fungsi `die("Akses dilarang...");` berada di luar blok `else` dari pengecekan `isset($_POST['daftar'])`.
  * **Dampak:** Program selalu berhenti dengan pesan `"Akses dilarang..."` meskipun tombol daftar sudah ditekan.
  * **Perbaikan:** Pindahkan `die("Akses dilarang...");` ke dalam kurung kurawal `else { ... }`.