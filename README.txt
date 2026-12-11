GudangKu - Sistem Gudang Barang (Frontend + Backend)

CARA MENJALANKAN
1. Pasang Node.js (https://nodejs.org), versi 18 atau lebih baru.
2. Buka terminal di folder backend, lalu:
     npm install
     npm start
3. Buka http://localhost:3000 di browser.
   (Jangan buka index.html langsung dari folder, karena data diambil dari server.)

STRUKTUR
backend/
  server.js        server Express + semua endpoint API
  lib/Stack.js     Stack (LIFO) buatan sendiri
  lib/Queue.js     Queue (FIFO) berbasis linked list
  lib/search.js    Linear search, O(n)
  lib/sort.js      Merge sort, O(n log n)
  lib/storage.js   simpan/muat data ke file JSON
  data/gudang.json data barang + isi stack, queue, dan log
frontend/
  index.html, style.css, script.js   tampilan (memanggil API lewat fetch)

ENDPOINT
GET  /api/barang?q=&sort=&order=&status=   search + filter + sort
GET  /api/stack          POST /api/stack/push (id, qty)    POST /api/stack/pop
GET  /api/queue          POST /api/queue/enqueue (id, qty, cust)   POST /api/queue/dequeue
GET  /api/log

BAHAN PRESENTASI
- Stack: push dan pop O(1). Barang yang datang terakhir disimpan ke rak lebih dulu.
- Queue (linked list): enqueue di tail dan dequeue di head, keduanya O(1), tanpa menggeser elemen.
- Search: linear search karena data tidak harus terurut dan pencarian lintas beberapa kolom.
- Sort: merge sort, stabil dan O(n log n) pada semua kasus.
- Penyimpanan: file JSON. Bisa diganti SQLite/MySQL tanpa mengubah Stack/Queue.
