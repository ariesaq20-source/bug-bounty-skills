# Direct AI startup bug bounty — pola g0far

Playbook meniru pola hunting @g0farrr (g0far) dari post publiknya 18 Dec 2026
(post 2133872841120784680, dibaca parent agent lewat browser task) plus
konteks publik targetnya. Ini skill pendamping
[bug_bounty_submission_gate](~/workspace/custom-skills/bug_bounty_submission_gate/SKILL.md)
dan web_api_bug_bounty_playbook — gate di sana tetap berlaku penuh: white-hat,
scope resmi, PoC runnable, duplicate cross-check, submit hanya atas instruksi
eksplisit Bastian per laporan. Skill ini tidak melonggarkan gate apa pun.

## Bukti yang benar-benar ada (jangan ditambah-tambah)

Satu post publik yang terverifikasi, 18 Dec 2026:

- Target: Murmur AI, cloud.murmur.dev — platform coding-agent (Macroscope).
  Murmur masuk public beta 11 Dec 2026 (pengumuman resmi), jadi bug-nya
  ditemukan ±7 hari setelah permukaan publik dibuka.
- Kelas bug: workspace isolation / broken access control di API. API key
  yang ter-scope ke satu workspace bisa menjangkau service-profile agent di
  workspace lain dalam tenant yang sama dengan menambahkan field owner subject
  ke agent reference. Dampak yang disebut di subjek email: cross-workspace
  read, task write, proxy credential minting.
- Timeline versi dia: mulai hunting 06.00, nemu + submit 07.00, valid High
  ±30 menit kemudian, $500 masuk rekening sekitar 12.00 hari yang sama
  (screenshot BCA Rp9.105.000). Dia menyebutnya pembayaran tercepat selama
  3 bulan main bug bounty, dan tim security memuji laporannya jelas dan
  well-controlled.
- Jalur submit: email direct ke tim security, bukan platform publik. Balasan
  menyebut payment/tax details dari laporan sebelumnya dan minta invoice
  baru — sinyal relasi direct yang sudah berjalan, bukan kontak pertama.
- Yang TIDAK diungkap post-nya: tools, recon steps, cara nemu target, cara
  pertama kali kontak, apakah ada program bounty resmi Murmur. Search publik
  18 Dec 2026 tidak mengindeks post bug bounty lain dari akun ini, jadi
  pola di bawah adalah inferensi dari satu kasus + konteks target, bukan
  profil lengkap dia. Timeline timeline-nya juga klaim dia sendiri.

## Pola yang bisa ditiru

1. **Target permukaan yang baru dibuka.** Public beta / launch / fitur baru
   startup AI yang baru hitungan hari: authorization boundary-nya belum
   disapu hunter lain, timnya masih kecil dan responsif, dan belum ada
   antrean duplikat kayak Patchstack/Wordfence. Pantau pengumuman launch
   (Product Hunt, X, blog engineering) dan hunt di minggu pertama, bukan
   bulan ketiga.
2. **Kelas bug favorit: isolasi tenant/workspace.** Di produk AI multi-tenant
   (workspace, org, project, agent, API key scoped), uji batas antar-tenant
   dengan dua workspace milik sendiri: API key workspace A + referensi
   resource workspace B, field owner/org/workspace yang bisa diinjeksi,
   service account / bot identity, credential minting untuk proxy/agent.
   Ini kelas High yang buktinya bersih dan tidak butuh scanner.
3. **Satu sesi fokus, submit hari yang sama.** Kecepatan adalah edge-nya:
   temuan yang sama seminggu kemudian bisa jadi duplikat. Begitu PoC dua
   akun sendiri membuktikan boundary jebol, berhenti memperluas, tulis
   laporan, submit — jangan stockpile.
4. **Laporan yang gampang ditriage.** Tim memuji "clear and well-controlled":
   subjek menyebut dampak persisnya (cross-workspace read/write/credential),
   langkah reproduksi minimal dengan akun sendiri, dampak dibuktikan bukan
   diasumsikan, tidak menyentuh data user lain. Laporan kayak gini yang
   dibayar hari yang sama.
5. **Jalur direct, relasi dibangun dari laporan pertama.** Startup AI sering
   tidak punya program platform; kontaknya security.txt, halaman security,
   atau email resmi. Laporan pertama yang rapi membuka relasi: laporan
   berikutnya dibayar lebih cepat karena payment/tax/invoice sudah beres.
   Siapkan invoice template dan detail pembayaran sebelum submit pertama.
6. **Payout realistis $500 untuk High direct.** Bukan pool rebutan, bukan
   cap platform. Di bawah filter Bastian (<$500 oke, gratis, tanpa IDV)
   ini pas, tapi tidak ada jaminan startup mau bayar — sebagian cuma kasih
   terima kasih. Anggap bonus, bukan janji.

## Filter Bastian yang tetap mengikat

- Gratis total: free tier / public beta saja, tanpa kartu, tanpa Credits.
- Tanpa verifikasi ID: jalur direct email biasanya tanpa IDV platform, tapi
  payout bisa minta invoice + tax form (W-8BEN) — itu bukan IDV, dan
  keputusannya di Bastian per kasus.
- Hanya target dengan jalur laporan resmi yang terverifikasi (security.txt
  belum expired, halaman security, SECURITY.md, atau program yang
  dipublikasikan). Jangan menebak alamat security@, jangan testing produk
  yang tidak mengundang pengujian — tanpa safe harbor tertulis, risikonya
  nyata dan harus disebut ke Bastian sebelum hunt, bukan sesudah.
- Testing hanya dengan dua workspace/akun sendiri, bukti minimum lalu
  berhenti, tidak membaca data tenant lain.
- Submit hanya atas instruksi eksplisit Bastian untuk laporan itu.

## Yang tidak bisa ditiru persis

- Relasi direct dia yang sudah berjalan (payment details tersimpan) — kita
  mulai dari nol, laporan pertama hampir pasti lebih lambat.
- Timeline 1 jam nemu bug: itu hasil permukaan segar + kelas bug yang
  sudah dia kuasai, bukan standar. Ekspektasi jujur kita: satu sesi fokus
  per target baru, hasil tidak dijamin.
- Profil lengkapnya tidak terverifikasi dari search publik; kalau parent
  agent membuka timeline X-nya lewat browser task, update skill ini dengan
  post lain yang benar-benar terbaca, jangan dari ingatan.
