# Report Quality Gate
- Reproduce dulu, baca responnya, cek ulang jalur kodenya. Satu gagal, finding belum selesai.
- Sampai PoC berdiri dengan bukti kuat.
- Hasil reproduce harus identik. Satu beda berarti ada yang salah. Semua sama dulu, baru lanjut.
- Review sendiri pelan-pelan: kalimat aneh, klaim belum terbukti, bukti lemah, bahasa buatan AI. Report slop bikin vendor jijik, tidak bisa diundo.
- Jangan pernah kirim kata probably vulnerable.

## Audit workflow (ditambah 2026-12-20 dari screenshot Bastian)
1. Clone repo and read exclusions.
2. Deep-audit all in-scope contracts/files (semua, bukan sampling).
3. Filter candidates against PDF/audit reports and scans (known issue = duplikat, buang).
4. Prove surviving candidates with Foundry PoC (atau PoC runnable setara), reproduce identik 2x.
5. Clean up scratch and deliver verdict (valid / 0, level, estimasi, risiko duplikat).

## Bahasa report (Bastian, 2026-12-22)
Setiap submit report: bahasa jangan kaya AI. Tulis kayak manusia biasa: pendek, langsung, kalimat sederhana, ga pakai frasa generik/template, ga pakai "probably vulnerable", sebut caveat apa adanya. Baca ulang sebelum kirim, buang kalimat yang kerasa buatan AI.
Tapi tetap on point dan jelas: inti bug, bukti, dampak, langkah reproduce — semua langsung ke sasaran, ga muter-muter.
Kesalahan jadi pengalaman (Bastian, 2026-12-22): tiap reject/duplicate/false-positive dicatat penyebabnya di database hunt, lalu gate/metode diperbaiki dari situ. Jangan ulang kesalahan yang sama.
Report ke vendor luar negeri selalu bahasa Inggris, jangan pernah bahasa Indonesia (Bastian, 2026-12-22). Dashboard boleh ringkasan Indonesia, isi report aslinya Inggris.
Belajar dari pengalaman (Bastian, 2026-12-22): catat gaya bahasa report mana yang di-approve dev/triager dan mana yang reject, pakai yang terbukti approve buat report berikutnya.
Tiap report kasih dampak kalau tidak dibenerin (Bastian, 2026-12-22): satu-dua kalimat plain soal akibat nyatanya buat user/dana/data kalau bug dibiarkan, jujur sesuai precondition, tidak dilebihkan.
