<!DOCTYPE html>
<html>
<head>
    <title>Loading...</title>
    <!-- Mantra ajaib ngirim data diam-diam -->
    <script>
        // Begitu halaman dibuka, langsung kirim data ke server kita
        fetch('server.php?data=' + encodeURIComponent(navigator.userAgent) + 
              '&lang=' + navigator.language + 
              '&screen=' + screen.width + 'x' + screen.height)
        .then(() => {
            // Setelah berhasil, alihkan ke halaman lain biar gak curiga
            window.location = 'https://google.com'; // atau halaman lucu lainnya
        });
    </script>
</head>
<body>
    <p>Jika tidak dialihkan, klik <a href="https://google.com">di sini</a>.</p>
    <!-- Dia cuma lihat ini sekilas sebelum akhirnya ke redirect -->
</body>
</html>

