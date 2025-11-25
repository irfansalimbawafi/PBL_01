# Project Based Learning 01 - Manajemen File Server
Langkah - langkah :
1) Menbuat struktur direktori:
mkdir -p Marketing/Documents Marketing/Archives Engineering/Documents Engineering/Archives HR/Documents HR/Archives
2) Memindahkan dan Backup File:
mv /home/irfan/Marketing/Engineering01.pdf /home/irfan/Engineering/Documents
cp /home/irfan/Marketing/Marketing01.pdf /home/irfan/Marketing/Archives
3) Mengatur Permission
groupadd marketing
chown -R :marketing /home/irfan/Marketing
chmod -R 770 /home/irfan/Marketing
4) Mencari File PDF:
find ~/ -type f -name "*.pdf" -mtime -7 > daftar_pdf.txt
