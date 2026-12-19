# Dependency Management Strategy

## Permasalahan
Service A dan Service B membutuhkan versi
dependensi libX yang berbeda.

## Strategi
Menggunakan isolasi Docker container.

## Implementasi
Service A dan Service B memiliki Dockerfile
dan container masing-masing.

## Alasan Pemilihan
Isolasi container memungkinkan setiap service
menggunakan versi dependensi sendiri tanpa
mengganggu service lainnya.

## Trade-off
Kelebihan:
- Tidak terjadi konflik versi.
- Lingkungan setiap service terpisah.
- Lebih mudah mengontrol dependensi.

Kekurangan:
- Membutuhkan sumber daya tambahan.
- Pengelolaan container menjadi lebih banyak.