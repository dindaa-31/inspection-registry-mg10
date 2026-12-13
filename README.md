# PRAKTIKUM BLOCKCHAIN MINGGU KE-10
## Correctness dan Kontrol Akses pada InspectionRegistry V2

## 1. Identitas Mahasiswa dan Repository

| Keterangan | Identitas |
|---|---|
| Nama | Dinda Maharani, Putri Victoria Vivena D.|
| NIM | 2413000016, 24130000007|
| Repository | https://github.com/dindaa-31/inspection-registry-mg10 |
| Branch | feature/inspection-registry-v2 |
| Commit Baseline V1 | d154efa |
| Commit Final V2 | 7de305cb0d4ac0c98a46bc0c321afa049490ceac |

*karena ini kelanjutan praktikum minggu 9 dan praktikum minggu 9 itu berkelompok, maka pada praktikum minggu 10 ini juga dilanjutkan pengerjaaan kelompok juga hingga praktikum minggu 11.*

Repository ini merupakan kelanjutan dari proyek InspectionRegistry pada praktikum minggu ke-9. Pada minggu ke-10, proyek dikembangkan menjadi InspectionRegistryV2 dengan penambahan kontrol akses, validasi status, pengujian otomatis, dan pencatatan alasan pencabutan inspeksi.


Kontrak V1 tetap dipertahankan sebagai baseline dan tidak ditimpa oleh kontrak V2.

---

## 2. Lingkungan Pengembangan

Praktikum dikerjakan menggunakan Ubuntu melalui WSL2 pada Windows 11 dengan lingkungan pengembangan sebagai berikut.

| Komponen | Versi / Konfigurasi |
|---|---|
| Sistem Operasi | Windows 11 dengan Ubuntu WSL2 |
| Node.js | 22.23.4 |
| npm | 10.9.9 |
| Hardhat | 3.21.2 |
| Solidity Compiler | 0.8.34 |
| OpenZeppelin Contracts | 5.4.0 |
| EVM Target | Osaka |

**Konfigurasi Solidity**

Pada `hardhat.config.ts`, compiler menggunakan Solidity versi 0.8.34. Terdapat dua profile, yaitu:

- `default`: menggunakan Solidity 0.8.34 tanpa pengaturan optimizer tambahan.
- `production`: menggunakan Solidity 0.8.34 dengan optimizer aktif dan 200 runs.

Proyek juga menggunakan Hardhat Network untuk pengujian lokal. Konfigurasi jaringan Sepolia tersedia pada file konfigurasi, tetapi praktikum ini menggunakan lingkungan simulasi lokal dan Remix VM, bukan deployment ke jaringan publik.

---

## 3. Instalasi dan Cara Menjalankan Proyek

Untuk menjalankan proyek dari awal, pastikan Node.js dan npm sudah terpasang. Setelah repository diunduh, masuk ke direktori proyek.

### 3.1 Instalasi Dependency

```bash
npm ci
```

Perintah ini digunakan untuk memasang seluruh dependency berdasarkan versi yang tercatat di `package-lock.json`.

### 3.2 Compile Kontrak

```bash
npx hardhat compile
```

Perintah ini digunakan untuk memeriksa dan mengompilasi kontrak Solidity.

### 3.3 Menjalankan Test V1

```bash
npx hardhat test solidity contracts/InspectionRegistry.t.sol
```

### 3.4 Menjalankan Test V2

```bash
npx hardhat test solidity contracts/InspectionRegistryV2.t.sol
```

### 3.5 Menjalankan Test Gabungan

```bash
npx hardhat test solidity
```

### 3.6 Menjalankan Seluruh Test Proyek

```bash
npx hardhat test
```

Perintah-perintah tersebut dapat digunakan untuk memeriksa kembali kontrak dan pengujian setelah repository diunduh.

---

## 4. Ringkasan Perubahan InspectionRegistry V1 ke V2

### 4.1 Kondisi V1

Pada versi V1, pengelolaan inspeksi masih menggunakan pendekatan yang lebih sederhana. Hak persetujuan inspeksi berkaitan dengan alamat regulator yang ditentukan pada kontrak.

### 4.2 Pengembangan V2

Pada versi V2, pengelolaan hak akses dikembangkan menggunakan `AccessControl` dari OpenZeppelin.

Perubahan yang dilakukan meliputi:

1. Menambahkan `DEFAULT_ADMIN_ROLE` untuk mengelola pemberian dan pencabutan role.
2. Menambahkan `VENDOR_ROLE` untuk membatasi pihak yang dapat mengirim inspeksi.
3. Menambahkan `REGULATOR_ROLE` untuk membatasi pihak yang dapat menyetujui dan mencabut persetujuan inspeksi.
4. Menambahkan modifier `atStatus` untuk memastikan tindakan hanya dilakukan ketika record berada pada status yang sesuai.
5. Menambahkan validasi alamat, ID, evidence hash, dan reason hash.
6. Menambahkan custom error untuk menjelaskan kondisi transaksi yang ditolak.
7. Menambahkan event untuk mencatat aktivitas pengiriman, persetujuan, dan pencabutan inspeksi.
8. Menambahkan mapping `revocationReasons` untuk menyimpan hash alasan pencabutan.
9. Menambahkan pengujian untuk memeriksa hak akses, perubahan status, rollback, dan event.

### 4.3 Perubahan ABI

ABI (Application Binary Interface) merupakan antarmuka yang digunakan untuk berinteraksi dengan smart contract.

Perubahan ABI antara V1 dan V2 meliputi:

| Bagian | Perubahan |
|---|---|
| Constructor | V2 menerima `admin_` dan `regulator_` sebagai parameter. |
| `submit()` | Menggunakan pembatasan `VENDOR_ROLE` dan validasi status. |
| `approve()` | Menggunakan pembatasan `REGULATOR_ROLE` dan validasi status. |
| `revoke()` | Menerima dua parameter, yaitu `id` dan `reasonHash`. |
| `StatusChanged` | Mencatat ID, status awal, status akhir, dan actor. |
| `InspectionSubmitted` | Mencatat ID, vendor, dan evidence hash. |
| `InspectionRevoked` | Event baru untuk mencatat ID, reason hash, dan actor. |
| Role management | Menambahkan fungsi pengelolaan role dari AccessControl. |
| Getter | Menambahkan akses pembacaan `revocationReasons`. |

V2 merupakan kontrak baru yang di-deploy secara terpisah. Data dari deployment V1 tidak otomatis berpindah ke V2.

---

## 5. Role Matrix dan State Transition

### 5.1 Role Matrix

| Role | Kewenangan |
|---|---|
| `DEFAULT_ADMIN_ROLE` | Memberikan dan mencabut role melalui mekanisme AccessControl. |
| `VENDOR_ROLE` | Mengirim data inspeksi melalui `submit()`. |
| `REGULATOR_ROLE` | Menyetujui inspeksi melalui `approve()` dan mencabut persetujuan melalui `revoke()`. |
| Tanpa role | Tidak dapat melakukan tindakan yang membutuhkan role tertentu. |

Pada pengujian, admin, vendor, regulator, dan pengguna tanpa role dibedakan menggunakan alamat yang berbeda.

Admin tidak otomatis menjadi vendor atau regulator. Setiap tindakan tetap membutuhkan role yang sesuai.

### 5.2 State Transition

Alur perubahan status pada InspectionRegistryV2 adalah:

```text
NONE
  |
  | submit() oleh Vendor
  v
SUBMITTED
  |
  | approve() oleh Regulator
  v
APPROVED
  |
  | revoke() oleh Regulator
  v
REVOKED
```

Penjelasan status:

- `NONE`: Record belum dibuat.
- `SUBMITTED`: Vendor telah mengirim data inspeksi.
- `APPROVED`: Regulator telah menyetujui inspeksi.
- `REVOKED`: Persetujuan inspeksi telah dicabut.

Setiap fungsi memeriksa status sebelumnya melalui modifier `atStatus`. Dengan demikian, perubahan status tidak dapat dilakukan secara sembarangan.

---

## 6. Tabel Pengujian Otomatis

Pengujian V2 terdiri dari 18 test. Setiap pengujian digunakan untuk memeriksa kondisi awal, pihak yang melakukan tindakan, hasil yang diharapkan, dan hasil aktual.

| No. | Nama Test | State Awal | Actor | Aksi | Expected Result | Actual Result |
|---|---|---|---|---|---|---|
| 1 | `testSubmitStoresRecord` | NONE | Vendor | `submit()` dengan ID dan evidence valid | Record tersimpan dengan data benar dan status SUBMITTED | Berhasil |
| 2 | `testHappyPathThroughRevoke` | NONE | Vendor dan Regulator | Submit, approve, lalu revoke | Status akhir REVOKED dan reason tersimpan | Berhasil |
| 3 | `testUnregisteredVendorCannotSubmit` | NONE | Stranger | Submit tanpa VENDOR_ROLE | Ditolak dengan error unauthorized dan record tidak berubah | Berhasil |
| 4 | `testVendorCannotApprove` | SUBMITTED | Vendor | Memanggil `approve()` | Ditolak karena tidak memiliki REGULATOR_ROLE dan record tetap sama | Berhasil |
| 5 | `testApproveUnknownRevertsWithExactError` | NONE | Regulator | Approve ID yang belum terdaftar | Ditolak dengan InvalidStatus yang sesuai | Berhasil |
| 6 | `testDuplicateCannotOverwriteRecord` | SUBMITTED | Vendor | Submit menggunakan ID yang sama | Ditolak dan record lama tidak tertimpa | Berhasil |
| 7 | `testEmptyIdReverts` | NONE | Vendor | Submit dengan ID kosong | Ditolak dengan EmptyId | Berhasil |
| 8 | `testEmptyEvidenceReverts` | NONE | Vendor | Submit dengan evidence hash kosong | Ditolak dengan EmptyEvidence | Berhasil |
| 9 | `testRevokeBeforeApprovalReverts` | SUBMITTED | Regulator | Revoke sebelum approve | Ditolak karena status belum APPROVED | Berhasil |
| 10 | `testEmptyReasonLeavesApprovedRecordUnchanged` | APPROVED | Regulator | Revoke dengan reason hash kosong | Ditolak dan record serta alasan tetap tidak berubah | Berhasil |
| 11 | `testRevokedRecordCannotBeApprovedAgain` | REVOKED | Regulator | Approve kembali | Ditolak karena status bukan SUBMITTED | Berhasil |
| 12 | `testVendorCannotGrantItselfRegulatorRole` | Tidak memiliki REGULATOR_ROLE | Vendor | Memanggil `grantRole()` untuk dirinya sendiri | Ditolak karena tidak memiliki hak admin | Berhasil |
| 13 | `testRevokedVendorCannotSubmitNewRecord` | SUBMITTED pada record lama | Vendor yang rolenya dicabut | Submit dengan ID baru | Ditolak dan riwayat record lama tetap ada | Berhasil |
| 14 | `testAdminCanReplaceRegulator` | SUBMITTED | Admin, regulator lama, regulator baru | Cabut role regulator lama, berikan ke regulator baru, lalu approve | Regulator lama ditolak dan regulator baru berhasil approve | Berhasil |
| 15 | `testApprovalEmitsExactAuditEvent` | SUBMITTED | Regulator | Approve dan memeriksa event | StatusChanged berisi ID, status awal, status akhir, dan actor yang tepat | Berhasil |
| 16 | `testUnauthorizedCallLeavesNoContractLogs` | SUBMITTED | Vendor | Approve tanpa hak akses sambil merekam log | Ditolak dan tidak menghasilkan log kontrak | Berhasil |
| 17 | `testRevokeEmitsExactInspectionRevokedEvent` | APPROVED | Regulator | Revoke dan memeriksa event | InspectionRevoked mencatat ID, actor, dan reasonHash yang benar | Berhasil |
| 18 | `testRejectedSecondRevokeKeepsStoredReason` | REVOKED | Regulator | Melakukan revoke kedua dengan alasan berbeda | Ditolak dan alasan lama tetap tersimpan | Berhasil |

### 6.1 Hasil Pengujian V1

Pengujian V1 digunakan untuk memastikan kontrak baseline tetap berfungsi.

Hasil yang diperoleh:

- 6 passing
- 0 failing

### 6.2 Hasil Pengujian V2

Pengujian V2 digunakan untuk memastikan seluruh fitur baru dan pembatasan akses bekerja sesuai ketentuan.

Hasil yang diperoleh:

- 18 passing
- 0 failing

### 6.3 Hasil Pengujian Gabungan

Pengujian gabungan digunakan untuk memastikan pengembangan V2 tidak merusak fungsi V1.

| Versi | Jumlah Test | Hasil |
|---|---:|---|
| V1 | 6 | 6 passing |
| V2 | 18 | 18 passing |
| Total | 24 | 24 passing, 0 failing |

Pengujian dilakukan menggunakan perintah:

```bash
npx hardhat test solidity
```

---

## 7. Bukti Rollback: Record Tidak Berubah Ketika Transaksi Gagal

Rollback merupakan kondisi ketika transaksi gagal dan perubahan state yang dilakukan selama transaksi tersebut dibatalkan.

Salah satu pengujian yang membuktikan hal ini adalah `testVendorCannotApprove()`.

### 7.1 Kondisi Awal

Vendor terlebih dahulu melakukan submit sehingga record berada pada status SUBMITTED.

Record memiliki empat field:

1. `vendor`
2. `evidenceHash`
3. `status`
4. `updatedAt`

Keempat field tersebut disimpan sebagai snapshot sebelum percobaan approve dilakukan.

### 7.2 Tindakan

Vendor mencoba memanggil `approve()`, padahal vendor tidak memiliki `REGULATOR_ROLE`.

Sebelum pemanggilan dilakukan, waktu pengujian juga diubah agar perubahan timestamp dapat terdeteksi apabila terjadi.

### 7.3 Hasil

Transaksi ditolak dengan error `AccessControlUnauthorizedAccount`.

Setelah transaksi gagal, test membandingkan snapshot sebelum dan sesudah pemanggilan. Fungsi `_snapshot()` menggunakan `keccak256(abi.encode(...))` terhadap keempat field record.

Hasil yang diharapkan dan diperoleh:

| Field | Sebelum | Sesudah |
|---|---|---|
| `vendor` | Alamat vendor | Tetap sama |
| `evidenceHash` | Hash bukti awal | Tetap sama |
| `status` | SUBMITTED | Tetap SUBMITTED |
| `updatedAt` | Timestamp awal | Tetap sama |

Dengan demikian, seluruh field pada record tetap sama setelah transaksi ditolak.

Pemeriksaan serupa juga dilakukan pada `testEmptyReasonLeavesApprovedRecordUnchanged()` dan `testRejectedSecondRevokeKeepsStoredReason()` untuk memastikan alasan pencabutan tidak berubah ketika transaksi gagal.

---

## 8. Mutation Testing dan Pemulihan Kontrak

Mutation testing dilakukan untuk memastikan test yang dibuat mampu mendeteksi apabila kontrol keamanan pada kontrak dihilangkan.

### 8.1 Menghilangkan Kontrol

Pada fungsi `approve()` di file `InspectionRegistryV2.sol`, modifier `onlyRole(REGULATOR_ROLE)` dihapus sementara. Modifier `atStatus` tetap dipertahankan.

Perubahan sementara:

```solidity
function approve(bytes32 id)
    external atStatus(id, Status.SUBMITTED)
```

Tujuannya adalah menguji apakah vendor yang tidak memiliki REGULATOR_ROLE masih dapat melakukan approve.

### 8.2 Hasil Mutation Testing

Setelah modifier dihilangkan, pengujian V2 menunjukkan:

- 15 passing
- 3 failing

Tiga test yang gagal adalah:

1. `testVendorCannotApprove()`
2. `testUnauthorizedCallLeavesNoContractLogs()`
3. `testAdminCanReplaceRegulator()`

Hasil tersebut menunjukkan bahwa test berhasil mendeteksi hilangnya pembatasan hak akses pada fungsi approve().

### 8.3 Pemulihan Kontrol

Setelah mutation testing selesai, modifier `onlyRole(REGULATOR_ROLE)` dikembalikan.

Fungsi `approve()` pada versi final:

```solidity
function approve(bytes32 id)
    external onlyRole(REGULATOR_ROLE) atStatus(id, Status.SUBMITTED)
{
    Record storage record = records[id];
    record.status = Status.APPROVED;
    record.updatedAt = uint64(block.timestamp);

    emit StatusChanged(id, Status.SUBMITTED, Status.APPROVED, msg.sender);
}
```

### 8.4 Hasil Setelah Pemulihan

Setelah modifier dikembalikan, pengujian V2 kembali menunjukkan:

- 18 passing
- 0 failing

Pengujian gabungan V1 dan V2 menunjukkan:

- 24 passing
- 0 failing

Dengan demikian, perubahan pada mutation testing hanya dilakukan sementara. Versi kontrak yang digunakan sebagai versi final adalah versi yang sudah memiliki kembali modifier `onlyRole(REGULATOR_ROLE)`.

---

## 9. Perubahan Individual: Pilihan B – Alasan Pencabutan yang Bisa Diaudit

Perubahan individual yang dipilih adalah Pilihan B, yaitu alasan pencabutan yang bisa diaudit.

Pada perubahan ini, alasan pencabutan disimpan dalam bentuk `reasonHash` pada mapping `revocationReasons`.

Selain menyimpan alasan, fungsi `revoke()` juga mengeluarkan event `InspectionRevoked` yang mencatat ID inspeksi, reasonHash, dan actor yang melakukan pencabutan.

### 9.1 Test Tambahan Pertama

**`testRevokeEmitsExactInspectionRevokedEvent()`**

Test ini memastikan bahwa ketika regulator melakukan revoke, event `InspectionRevoked` dikeluarkan dengan informasi yang benar.

Informasi yang diperiksa meliputi:

- ID inspeksi.
- Actor yang melakukan pencabutan.
- Reason hash yang digunakan.
- Alasan pencabutan yang tersimpan pada mapping.

### 9.2 Test Tambahan Kedua

**`testRejectedSecondRevokeKeepsStoredReason()`**

Test ini memastikan bahwa pencabutan kedua terhadap record yang sudah berstatus REVOKED ditolak.

Selain memastikan transaksi ditolak, test juga membandingkan kondisi record dan memastikan reasonHash lama tidak berubah.

### 9.3 Alasan Pemilihan Desain

Pilihan ini digunakan karena proses pencabutan inspeksi perlu memiliki informasi alasan yang dapat diperiksa kembali.

Dengan menyimpan reasonHash dan mengeluarkan event, sistem memiliki informasi tambahan untuk kebutuhan audit. Penyimpanan hash juga membuat alasan yang sudah tercatat dapat dibandingkan dengan data bukti yang disimpan di luar blockchain.

Namun, hash tidak membuktikan bahwa isi dokumen atau alasan tersebut benar. Keaslian dan kebenaran dokumen tetap perlu diperiksa melalui sumber aslinya.

---

## 10. Jawaban Analisis dan Keterbatasan Sistem

### 10.1 Mengapa Admin Tidak Otomatis Dapat Menyetujui Inspeksi?

Admin dan regulator memiliki tanggung jawab yang berbeda.

Admin bertugas mengelola hak akses pengguna, seperti memberikan atau mencabut role. Regulator bertugas memeriksa dan menyetujui inspeksi.

Karena itu, alamat yang memiliki `DEFAULT_ADMIN_ROLE` tidak otomatis dapat melakukan approve(). Fungsi tersebut tetap membutuhkan `REGULATOR_ROLE`.

Pemisahan ini membantu mengurangi risiko penyalahgunaan kewenangan dan membuat tanggung jawab setiap pihak lebih jelas.

### 10.2 Apa Perbedaan revokeRole() dan revoke()?

Kedua fungsi tersebut memiliki tujuan yang berbeda.

- `revokeRole()` digunakan oleh admin untuk mencabut hak akses atau role yang dimiliki suatu alamat.
- `revoke()` digunakan oleh regulator untuk mencabut persetujuan inspeksi yang sebelumnya sudah berstatus APPROVED.

Jadi, `revokeRole()` berkaitan dengan hak akses pengguna, sedangkan `revoke()` berkaitan dengan status inspeksi.

Pencabutan role tidak menghapus record inspeksi yang sudah tersimpan.

### 10.3 Mengapa Duplicate ID Harus Tetap Ditolak Setelah REVOKED?

ID digunakan sebagai identitas unik untuk setiap record inspeksi.

Jika ID yang sudah pernah digunakan dapat dipakai kembali setelah status REVOKED, data lama berpotensi tertimpa oleh data baru. Hal tersebut dapat menghilangkan riwayat inspeksi dan membuat proses audit menjadi tidak jelas.

Karena itu, ID yang sudah digunakan tetap dianggap terpakai meskipun statusnya sudah REVOKED. Inspeksi baru sebaiknya menggunakan ID yang berbeda.

### 10.4 Analisis Checks–Effects–Interactions (CEI)

CEI merupakan pola pengembangan smart contract yang mengatur urutan pelaksanaan fungsi agar lebih aman.

- **Checks:** Memeriksa hak akses, validasi input, dan kondisi status sebelum tindakan dilakukan.
- **Effects:** Memperbarui data atau state pada storage setelah seluruh pemeriksaan berhasil.
- **Interactions:** Melakukan interaksi dengan kontrak atau alamat eksternal setelah perubahan state dilakukan.

Pada InspectionRegistryV2, pemeriksaan dilakukan melalui modifier `onlyRole` dan `atStatus`, serta validasi input di dalam fungsi.

Setelah pemeriksaan berhasil, kontrak memperbarui data inspeksi dan mengeluarkan event.

Kontrak pada praktikum ini tidak melakukan transfer ETH atau pemanggilan kontrak eksternal pada fungsi bisnisnya. Emit event bukan interaksi eksternal yang menyerahkan kontrol eksekusi kepada kontrak lain.

Oleh karena itu, tidak diperlukan penambahan pemanggilan kontrak eksternal hanya untuk menerapkan pola CEI.

### 10.5 Apa Risiko Jika Notify Contract Dipanggil Sebelum Status Berubah Menjadi APPROVED dan Kontrak Tersebut Melakukan Callback ke approve()?

Jika notify contract dipanggil sebelum status inspeksi diperbarui, kontrak eksternal dapat melakukan callback ketika status yang masih terbaca adalah SUBMITTED.

Namun, callback tersebut belum tentu berhasil. Fungsi approve() tetap memiliki pemeriksaan `REGULATOR_ROLE` dan `atStatus`.

Jika caller dari callback tidak memiliki REGULATOR_ROLE, transaksi akan ditolak oleh pemeriksaan hak akses.

Jika caller memiliki role yang sesuai, callback berpotensi menjalankan approve() ketika status masih SUBMITTED. Setelah callback berhasil mengubah status menjadi APPROVED, pemanggilan approve() berikutnya akan ditolak karena status sudah tidak sesuai.

Karena itu, perubahan state sebaiknya dilakukan sebelum interaksi eksternal. Pola CEI membantu mengurangi risiko reentrancy, tetapi tetap perlu memperhatikan hak akses, alur callback, dan kemungkinan interaksi pada fungsi lain.

### 10.6 Keterbatasan Sistem

Salah satu keterbatasan InspectionRegistryV2 adalah kontrak hanya menyimpan hash bukti dan alasan pencabutan, bukan dokumen aslinya.

Dengan demikian, kontrak tidak dapat memeriksa isi dokumen atau memastikan bahwa dokumen inspeksi benar-benar valid. Pemeriksaan dokumen asli tetap harus dilakukan melalui penyimpanan atau sumber data di luar blockchain.

---

## 11. Refleksi Individual

Pada pengembangan InspectionRegistryV2, terdapat perubahan dari sistem V1 yang menggunakan satu alamat regulator menjadi sistem yang menerapkan pembagian hak akses menggunakan AccessControl. Salah satu pengujian yang membantu mendeteksi kesalahan adalah testVendorCannotApprove(), yang memastikan vendor tidak dapat menyetujui inspeksi. Pengujian tersebut terbukti penting ketika modifier onlyRole(REGULATOR_ROLE) dihilangkan sementara dan test terkait menjadi gagal. Selain itu, fungsi revoke() sudah dilengkapi validasi alasan pencabutan dan penyimpanan reasonHash. Namun, sistem masih memiliki keterbatasan karena hanya menyimpan hash bukti, bukan memverifikasi kebenaran dokumen secara langsung. Ke depannya, sistem masih dapat dikembangkan dengan mekanisme pengelolaan versi dokumen dan integrasi penyimpanan bukti di luar blockchain.

---

## 12. Deklarasi Pemanfaatan AI

Dalam pengerjaan praktikum ini, AI digunakan sebagai alat bantu untuk memahami materi, menganalisis hasil pengujian, dan menyusun dokumentasi. AI tidak digunakan sebagai pengganti proses pengerjaan dan pengujian secara mandiri.

AI yang digunakan adalah **ChatGPT dari OpenAI**.

Pemanfaatan AI meliputi:

1. Membantu memahami konsep Role-Based Access Control (RBAC), modifier, state transition, error handling, event, dan Checks–Effects–Interactions (CEI).
2. Membantu memahami perbedaan kewenangan admin, vendor, dan regulator serta perbedaan `revokeRole()` dan `revoke()`.
3. Membantu menjelaskan perubahan dari InspectionRegistry V1 ke V2 dan perubahan ABI.
4. Membantu memahami struktur serta tujuan pengujian otomatis, termasuk pengujian unauthorized, invalid state, rollback, dan event.
5. Membantu menganalisis hasil mutation testing ketika modifier `onlyRole(REGULATOR_ROLE)` dihilangkan sementara.
6. Membantu menyusun jawaban pertanyaan analisis, dokumentasi README, tabel pengujian, dan refleksi individual.
7. Membantu memberikan arahan ketika ditemukan kesalahan saat menjalankan perintah atau memeriksa kontrak.

Hasil bantuan AI diverifikasi kembali dengan membandingkannya terhadap panduan praktikum, kode kontrak, kode test, hasil compile, dan hasil pengujian yang dijalankan sendiri menggunakan Hardhat serta demonstrasi pada Remix VM.
