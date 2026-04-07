# Notes App

**Nama:** Anisah Octa Rohila  
**NIM:** 123140137  
**Kelas:** Pengembangan Aplikasi Mobile RB  

## Deskripsi Aplikasi

Notes App adalah aplikasi mobile berbasis Android yang dirancang untuk membantu pengguna dalam mengelola catatan harian. Aplikasi ini dibangun menggunakan Kotlin dan Jetpack Compose, dengan fokus pada navigasi antar layar yang lancar sesuai tugas praktikum minggu 5.

## Fitur Utama

- **Bottom Navigation**: Navigasi dengan 3 tab utama yaitu Notes, Favorites, dan Profile.
- **Navigasi Detail Catatan**: Dari daftar catatan ke detail catatan dengan passing noteId.
- **Tambah Catatan**: Menggunakan Floating Action Button (FAB) untuk menambah catatan baru.
- **Edit Catatan**: Fitur untuk mengedit catatan yang sudah ada.
- **Back Navigation**: Navigasi kembali yang berfungsi dengan benar di seluruh aplikasi.

## Teknologi yang Digunakan

- **Kotlin**: Bahasa pemrograman utama untuk pengembangan aplikasi Android.
- **Jetpack Compose**: Framework UI modern untuk membangun antarmuka pengguna yang deklaratif.
- **Navigation Component**: Komponen untuk mengelola navigasi antar layar dalam aplikasi.

## Struktur Folder

- `navigation/`: Berisi kode terkait navigasi aplikasi, seperti definisi route dan NavHost.
- `screens/`: Berisi komponen layar utama seperti NotesScreen, FavoritesScreen, ProfileScreen, dan NoteDetailScreen.
- `components/`: Berisi komponen UI reusable seperti NoteItem, FAB, dan BottomNavigationBar.

## Screenshot Aplikasi

Berikut adalah beberapa screenshot dari aplikasi Notes App:

- ![Tampilan Menu Profile](assets/ss1.png)  
  *Tampilan menu profile pengguna.*

- ![Menu Catatan Saya](assets/ss2.png)  
  *Menu yang menampilkan daftar catatan saya.*

- ![Menu Favorit](assets/ss3.png)  
  *Menu yang menampilkan catatan favorit.*

- ![Tampilan Saat Catatan Dibuka](assets/ss4.png)  
  *Tampilan detail saat catatan dibuka.*

- ![Menu Saat Ingin Menambahkan Catatan Baru](assets/ss5.png)  
  *Menu untuk menambahkan catatan baru.*

## Navigation Flow

Aplikasi menggunakan bottom navigation untuk berpindah antara tiga tab utama: Notes, Favorites, dan Profile. Dari layar Notes, pengguna dapat menekan item catatan untuk navigasi ke NoteDetailScreen dengan passing noteId. FAB di layar Notes memungkinkan navigasi ke layar tambah catatan. Navigasi kembali diimplementasikan dengan benar menggunakan Navigation Component, memungkinkan pengguna kembali ke layar sebelumnya tanpa masalah.

## Cara Menjalankan Project

1. Pastikan Anda memiliki Android Studio terinstal di perangkat Anda.
2. Clone atau download project ini ke direktori lokal.
3. Buka project di Android Studio.
4. Sinkronkan project dengan Gradle.
5. Jalankan aplikasi pada emulator atau perangkat Android yang terhubung.
   - Gunakan run configuration dari toolbar Android Studio atau jalankan perintah berikut di terminal:
     ```
     .\gradlew.bat :composeApp:assembleDebug
     ```

## Penutup

Terima kasih telah membaca README ini. Aplikasi Notes App ini merupakan hasil dari tugas praktikum pengembangan aplikasi mobile. Jika ada pertanyaan atau saran, silakan hubungi pengembang.
