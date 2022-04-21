Madoka-Higuchi-Custom-Tab
=========================
Halaman tab baru custom dengan gambar Madoka Higuchi di dalamnya, dan to do list simpel menggunakan JavaScript localStorage, jadi Anda tidak akan kehilangan daftar tugas jika Anda menutup browser atau mematikan perangkat. Jangan khawatir, ada bilah pencarian untuk menjelajahi web melalui mesin pencari <a href="google.com">Google</a>. 

<a href="https://navdplay.github.io/Madoka-Higuchi-Custom-Tab">Demo</a>
<br>
<a href="https://github.com/NavdPlay/Madoka-Higuchi-Custom-Tab/archive/refs/heads/main.zip">Download</a><br>
[Cara Install](#cara-install)

Note!!!
=========================
- Masih ada beberapa bug untuk localStorage yang digunakan untuk fungsionalitas to do list. Tapi bug ini jarang terjadi.
- Halaman masih belum responsive, karena memang ditujukan untuk browser laptop/PC.

Cara Install
=========================
Pertama, unduh repositori ini sebagai zip (Anda bisa menggunakan link download di atas), lalu ekstrak.

Karena sebagian besar browser tidak mengizinkan Anda membuat halaman tab baru custom, Anda harus mengunduh extansion untuk browser Anda (lihat daftar di bawah).

| Chrome | <a href="https://chrome.google.com/webstore/detail/custom-new-tab-url/mmjbdbjnoablegbkcklggeknkfcjkjia/">Custom New Tab URL</a>  |
|--------|---------------------|
| Opera  | <a href="https://addons.opera.com/en/extensions/details/homepage-in-new-tab/">Homepage in New Tab</a> |

Browser yang sudah di test baru Chrome dan Opera (GX), oleh karena itu saya hanya memiliki 2 rekomendasi ekstensi, tetapi mungkin akan ada pengujian di masa mendatang di beberapa browser seperti Edge, Firefox, dll.

Setelah Anda menginstal ekstensi untuk browser Anda, buka halaman pengaturan ekstensi, dan akan ada input untuk URL khusus Anda. Biasanya Anda dapat mengetik seperti di bawah ini:
```
file:\\\path-to-extracted-zip\Madoka-Higuchi-Custom-Tab-main\index.html
```
ubah ```path-to-extracted``` sebagai lokasi dimana anda menyimpan hasil ekstrak sebelumnya.
Catatan: Lokasi file tergantung di mana Anda mengunduh zip dan mengekstraknya.

Jika Anda menggunakan Chrome, halaman tab baru Anda siap digunakan, Anda dapat menekan tombol tab baru atau dengan ```Ctrl+T```.
Jika Anda menggunakan Opera, Anda perlu melakukan beberapa konfigurasi, karena Anda tidak dapat menggunakan halaman kustom Anda sebagai halaman baru jika Anda menekan tombol plus. Menggunakan ```Ctrl+T``` juga tidak akan berfungsi, tetapi kita dapat mengonfigurasi beberapa shortcut. Berikut langkah-langkahnya:

1. Buka pengaturan Opera dan cari configure shortcut. Atau pergi ke ```opera://settings/keyboardShortcuts```
2. Di halaman shortcut, cari ```New Tab``` shortcut, Anda dapat menghapus shortcut dengan mengarahkan kursor dan menekan simbol "x", atau Anda dapat mengubah shortcutnya, saya memilih ```Ctrl+Q``` shortcut yang baru.
3. Masih di halaman configure shortcut, scroll hingga ke bawah, Anda akan melihat daftar extension dengan shortcut sendiri, kecuali jika Anda mengubahnya, defaultnya adalah tidak ada shortcut untuk setiap extension . Jadi yang perlu Anda lakukan adalah mencari extension "Homepage in New Tab", dan atur shortcutnya ke ```Ctrl+T```.

Sekarang Anda seharusnya dapat membuka halaman tab baru custom Anda dengan menggunakan shortcut ```Ctrl+T```.


Cara Mengganti Nama Di Halaman New Tab
=========================
1. Buka editor kode Anda, jika Anda tidak memilikinya Anda dapat menggunakan Notepad yang sebagian besar komputer sudah memiliki secara default.
2. Di kiri atas window editor kode, tekan "File" lalu tekan "Open", atau cukup gunakan ```Ctrl+O```.
3. Setelah itu cari di mana Anda menyimpan zip hasil ekstrak, buka folder dan pilih ```index.html```, pastikan Anda mengubah dari "Text Documents (*.txt)" menjadi "All Files" di kanan bawah jendela Open File, sehingga file-file dalam folder terlihat.
4. Setelah Anda membuka ```index.html```, cari "your-name" dengan menggunakan ```Ctrl+F```, lalu ganti "your-name" dengan nama pilihan Anda.

Sekarang Anda harus memiliki nama kustom Anda sendiri di halaman new tab.

Enjoy!

