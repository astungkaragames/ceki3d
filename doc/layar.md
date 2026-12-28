# Ceki 3D: layar yang tersedia

Dokumen ini menjelaskan semua layar di game Ceki 3D per 28 Desember 2026. Aturan dan istilahnya dijelaskan di [aturan-main.md](aturan-main.md). Kembali ke [daftar isi](index.md).

Ceki 3D adalah game kartu ceki gaya Bali untuk ponsel Android dan iPhone. Game ini hanya memakai posisi mendatar (landscape). Teksnya berbahasa Indonesia, dengan istilah ceki yang tidak diterjemahkan. Permainan berjalan tanpa internet.

## Alur layar

```mermaid
flowchart TD
    A[Logo studio] --> B[Layar awal]
    B -->|Ketuk nama pemain| C[Profil]
    B -->|Ikon roda gigi| D[Pengaturan]
    B -->|Quick Play| E[Pilih tingkat lawan]
    E -->|Kembali| B
    E -->|Mudah, Sedang, atau Sulit| F[Meja permainan]
    F -->|Ronde selesai| G[Hasil ronde]
    G -->|Ronde berikutnya| F
    F -->|Tombol menu| H[Menu meja]
    H -->|Kembali ke meja| F
    H -->|Ke layar awal| B
```

## 1. Logo studio

Logo Astungkara Games muncul perlahan selama 2 detik saat aplikasi dibuka, lalu memudar dan memperlihatkan layar awal. Tidak ada tombol.

## 2. Layar awal

Latarnya bale banjar, balai tempat warga Bali berkumpul, dengan meja kartu. Logo Ceki 3D ada di kiri dan sesekali berkilau. Musik menu diputar.

| Tempat | Isi | Kalau diketuk |
| --- | --- | --- |
| Kiri atas | Avatar, nama pemain, "Lv 1 \| 500 Kepeng", dan tanda Guest atau Google | Membuka profil |
| Kanan atas | Ikon roda gigi | Membuka pengaturan |
| Kanan atas | Ikon pengeras suara | Mematikan musik dan suara sekaligus, atau menyalakannya lagi |
| Kanan | Tombol QUICK PLAY | Membuka pilihan tingkat lawan |

Tingkat pemain selalu Lv 1, karena saat ini belum ada cara untuk naik tingkat. Guest berarti pemain belum menautkan akun Google.

## 3. Pilih tingkat lawan

Judulnya "Ketuk lawan untuk mulai". Ada tiga pilihan, masing-masing dengan gambar kartu:

| Tingkat | Keterangan di layar |
| --- | --- |
| Mudah | Sering salah buang kartu |
| Sedang | Ingat kartu yang sudah keluar |
| Sulit | Teliti menghitung peluang menang |

Tingkat yang terakhir dipilih ditonjolkan. Untuk pemain baru, itu Sedang. Mengetuk satu tingkat langsung memulai permainan. Ketiga lawan memakai tingkat yang sama. Tombol Kembali membuka layar awal lagi.

## 4. Meja permainan

Ini layar utama. Meja kayu terlihat dari sudut pandang pemain, dengan kartu yang tampak tiga dimensi. Musik gamelan yang lebih pelan diputar.

### Susunan meja

| Tempat | Isi |
| --- | --- |
| Kiri atas | Tombol menu. Di sebelahnya petunjuk giliran, kepeng pemain, dan isi pot |
| Kiri | Made: kepeng, jumlah kartu, kartu terbuka, dan tumpukan buangan |
| Atas | Ketut, dengan isi yang sama |
| Kanan | Putu, dengan isi yang sama |
| Tengah | Dek, dengan jumlah kartu yang tersisa, dan pesan singkat tentang kejadian terakhir |
| Bawah | Kartu di tangan pemain, disusun melengkung dan semuanya terlihat utuh |
| Kanan bawah | Tombol tindakan |

- Setiap pemain punya warna dan huruf sendiri: A untuk pemain, P untuk Putu, K untuk Ketut, M untuk Made. Tumpukan buangan memakai tanda yang sama.
- Pemain yang sedang mendapat giliran ditonjolkan.
- Pemain yang mecari atau mejaga mendapat tanda dengan kata itu, dan semua pemain bisa melihatnya.
- Kartu dari ngejuk terbuka di depan pemainnya, dengan tanda "Terbuka" dan cahaya merah.
- Dek berupa barisan kartu tertutup yang memendek saat isinya berkurang. Ujung tempat kartu diambil mengarah ke pemain yang mulai duluan, yaitu pemenang ronde sebelumnya kalau ada.

### Kartu di tangan

Game menyusun kartu di tangan secara otomatis: kelompok lengkap lebih dulu, lalu pasangan, lalu kartu lepas. Di atas kartu ada tulisan Soca, Serigat, Lawang, Pasangan, atau Baru. "Baru" adalah kartu yang baru diambil dari dek. Pemain tidak bisa mengatur urutannya sendiri.

### Membagi kartu

Di awal ronde, dek dikocok dan kartu dibagikan satu per satu. Setelah itu muncul pesan tentang siapa yang mulai, misalnya "Putu mulai duluan".

### Giliran pemain

| Keadaan | Petunjuk di layar | Tombol |
| --- | --- | --- |
| Harus mengambil | "Giliranmu. Ambil kartu" | Ngejuk (dengan nama kartu buangannya, kalau ada) dan Ngupak |
| Harus membuang, belum memilih | "Buang satu kartu" | Buang, belum aktif |
| Harus membuang, sudah memilih | Nama kartu dan keluarganya, misalnya "Gunung, keluarga 3" | Buang dengan nama kartunya |
| Bisa menang | "Kartu ini melengkapi kartumu!" | Ngamatiang atau Ngandang (dengan jumlah kepeng yang didapat) dan Lewati |

Tindakan yang sama juga bisa dilakukan langsung pada kartu:

- Ketuk dek untuk ngupak.
- Ketuk buangan yang bercahaya emas untuk ngejuk.
- Ketuk satu kartu untuk memilih, lalu ketuk lagi untuk membuang.
- Geser kartu ke atas untuk langsung membuang.

Tidak ada batas waktu untuk giliran pemain.

### Bantuan untuk pemain

- Saat harus membuang, cahaya emas menandai kartu yang membuat pemain mecari atau mejaga kalau dibuang. Setelah kartu itu dipilih, tombolnya bertuliskan "Lalu kamu mejaga" atau "Lalu kamu mecari".
- Saat pemain menunggu dan bukan gilirannya, kotak "Kartu yang dicari" memperlihatkan gambar yang bisa menang dan jumlah lembar yang belum terlihat. Gambar yang semua lembarnya sudah terlihat dibuat pudar.
- Mengetuk tumpukan buangan atau kartu terbuka milik siapa pun memperbesar semua kartunya. Ketuk lagi untuk menutup.
- Mengetuk kartu yang baru diambil dengan ngejuk memunculkan "Kartu ini baru diambil, belum boleh dibuang".

Semua bantuan ini selalu aktif di semua tingkat lawan.

### Giliran pemain lain

Setiap pemain komputer berhenti sekitar satu detik sebelum bertindak. Kejadiannya ditulis singkat di tengah, misalnya:

- "Putu ngupak dari dek"
- "Ketut ngejuk Gunung dari Putu"
- "Made mejaga"
- "Putu menunjukkan kartu ke Made", kalau pemain lain sedang menunggu

Kalau pemain sendiri sedang mecari atau mejaga, kartu dek milik lawan muncul besar di tengah. Kalau kartunya tidak cocok, tertulis "Putu menunjukkan Gunung. Bukan kartumu". Kalau cocok, muncul tombol Ngamatiang dan Lewati.

### Akhir ronde

Kartu yang menang muncul besar di tengah dengan tulisan seperti "Putu ngamatiang!". Kalau pemain sendiri yang menang, ada cahaya emas, kelopak bunga kamboja yang berjatuhan, dan musik kemenangan. Kalau lawan yang menang, hanya ada cahaya kecil dan suara pendek. Ketuk layar untuk melewati efek ini. Kalau dek habis, tertulis "Dek habis".

## 5. Hasil ronde

Muncul di atas meja setelah ronde selesai:

- Judul: "Ngamatiang!", "Ngandang!", atau "Seri".
- Satu kalimat penjelasan, misalnya "Putu membuka Gunung dan Made mendapat pot".
- Empat kelompok kartu pemenang dengan nama kelompoknya. Kartu yang membuatnya menang ditandai. Bagian ini tidak ada kalau seri.
- Kepeng yang didapat atau dibayar setiap pemain. Kalau pemain sendiri menang, angkanya bergerak naik dari nol.
- Tombol "Ronde berikutnya".

Permainan berlanjut ronde demi ronde tanpa batas, sampai pemain keluar lewat menu meja.

## 6. Menu meja

Permainan berhenti sementara selama menu ini terbuka. Tombolnya:

- "Kembali ke meja" untuk melanjutkan.
- "Ke layar awal" untuk keluar. Di tombol ini tertulis "Kepeng di pot tidak kembali", karena bayaran awal ronde itu hilang.

## 7. Profil

Terbuka di atas layar awal.

- Tiga avatar: bunga kamboja, laki-laki, dan perempuan. Setiap pemain mulai dengan bunga kamboja.
- Nama pemain, paling panjang 50 huruf. Boleh memakai huruf Latin, angka, spasi, titik, tanda hubung, dan apostrof. Pemain baru mendapat nama seperti "Warga 1234" setelah pertama kali tersambung ke internet.
- Tanda "Guest" atau "Terhubung dengan Google".
- Tombol "Lanjutkan dengan Google", hanya di iPhone dan hanya untuk Guest. Dengan akun Google, pemain bisa memakai nama, avatar, dan kepengnya di ponsel lain.
- Tombol Tutup dan Simpan.

Kalau akun Google itu sudah punya pemain lain, muncul pertanyaan "Akun sudah dipakai". Pemain bisa memilih Batal atau "Pakai pemain itu". Pilihan kedua mengganti nama, avatar, dan kepeng di ponsel ini.

## 8. Pengaturan

Terbuka di atas layar awal.

- Status akun: Guest atau "Terhubung dengan Google".
- ID Pemain, dengan tombol Salin.
- Tombol musik dan tombol suara, masing-masing bisa dinyalakan atau dimatikan.
- "Putuskan tautan Google", hanya untuk pemain yang sudah menautkan akun. Ada pertanyaan konfirmasi.
- "Hapus akun". Setelah konfirmasi, nama, avatar, dan kepeng dihapus, lalu pemain mulai lagi sebagai Guest baru. Tindakan ini membutuhkan internet.
- Tombol Tutup.

## Hal yang tidak ada di layar

Ini keadaan game sekarang, supaya pemberi pendapat tidak perlu menebak:

- Tidak ada tutorial atau halaman yang menjelaskan aturan di dalam game.
- Poin ngamatiang dan ngandang tidak ditampilkan.
- Tidak ada riwayat ronde atau statistik.
- Pengaturan, termasuk musik dan suara, hanya bisa dibuka dari layar awal, tidak dari meja.

## Pertanyaan untuk pendapat kedua

1. Apakah pemain yang belum mengenal ceki bisa memahami giliran pertamanya hanya dari layar yang ada?
2. Apakah istilah ceki di tombol, seperti Ngejuk dan Ngupak, cukup jelas dengan keterangan di bawahnya?
3. Apakah informasi di meja terlalu banyak, terlalu sedikit, atau pas untuk layar ponsel?
4. Apakah bantuan seperti cahaya emas dan "Kartu yang dicari" membuat permainan terlalu mudah bagi pemain berpengalaman?
5. Apakah hasil ronde menjelaskan dengan cukup jelas mengapa seseorang menang?
