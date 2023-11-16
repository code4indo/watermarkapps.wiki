Menjadi Kontributor 

Untuk menambahkan file `docker-compose.yml` ke repository asli setelah Anda melakukan fork dan membuat perubahan pada fork Anda, Anda harus membuat sebuah Pull Request. Berikut adalah langkah-langkah yang perlu Anda ikuti:

### 1. Fork Repository
- Pastikan Anda sudah melakukan fork dari repository asli ke akun GitHub Anda.

### 2. Clone Fork ke Lokal Anda
- Clone fork repository ke sistem lokal Anda:
  ```bash
  git clone https://github.com/[username]/[repo-name].git
  ```
- Ganti `[username]` dengan username GitHub Anda dan `[repo-name]` dengan nama repository.

### 3. Buat Branch Baru
- Buat branch baru untuk perubahan Anda:
  ```bash
  git checkout -b add-docker-compose
  ```
- `add-docker-compose` adalah nama branch baru. Anda bisa memberinya nama yang berbeda.

### 4. Tambahkan File `docker-compose.yml`
- Tambahkan file `docker-compose.yml` ke folder lokal repository Anda.
- Lakukan perubahan yang diperlukan pada file tersebut.

### 5. Commit dan Push Perubahan
- Commit perubahan Anda ke branch baru:
  ```bash
  git add docker-compose.yml
  git commit -m "Add docker-compose.yml"
  ```
- Push branch baru ke GitHub:
  ```bash
  git push origin add-docker-compose
  ```

### 6. Buat Pull Request
- Buka GitHub dan navigasi ke fork repository Anda.
- Akan ada opsi untuk "Compare & pull request" pada branch baru Anda.
- Klik pada itu, dan Anda akan diarahkan ke halaman untuk membuat Pull Request.
- Isi judul dan deskripsi yang jelas mengenai perubahan yang Anda lakukan.
- Pastikan Anda memilih branch yang tepat di repository asli sebagai target Pull Request.

### 7. Menunggu Review
- Setelah Pull Request dibuat, pemilik repository asli akan melihat perubahan Anda.
- Pemilik repo mungkin akan memberikan komentar atau meminta revisi.
- Ikuti diskusi dan buat perubahan yang diperlukan, jika ada.

### 8. Merge (jika Diterima)
- Jika pemilik repository asli menerima perubahan Anda, mereka akan menggabungkan (merge) Pull Request Anda ke dalam branch utama (master) dari repository asli.

Dengan mengikuti langkah-langkah ini, Anda dapat berkontribusi pada repository asli dengan cara yang terorganisir dan efisien. Ingat bahwa penerimaan Pull Request tergantung pada pemilik repository asli dan mungkin memerlukan beberapa iterasi dan komunikasi.


### Disisi repo Asli 

Berikut adalah langkah-langkah yang dilakukan oleh pemilik asli repository setelah menerima Pull Request:

1. **Review Pull Request**: Periksa perubahan pada Pull Request.
2. **Diskusi (jika diperlukan)**: Berikan komentar atau diskusi pada Pull Request.
3. **Tes dan Verifikasi Perubahan**: Lakukan tes pada perubahan yang diusulkan.
4. **Merge Pull Request**: Klik tombol "Merge pull request" pada GitHub.
5. **Konfirmasi Merge**: Pilih opsi merge yang diinginkan (misalnya, "Create a merge commit").
6. **Tutup Pull Request**: Setelah berhasil merge, Pull Request akan secara otomatis ditutup oleh GitHub.
7. **Hapus Branch (opsional)**: Hapus branch feature yang telah digabung, jika tidak lagi diperlukan.