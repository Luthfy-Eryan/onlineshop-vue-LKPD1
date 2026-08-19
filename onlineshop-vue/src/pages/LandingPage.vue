<template>
 <main>
 <h1>Selamat Datang di Onlineshop Sekolah</h1>
 <p>Belanja gampang, sekolah senang.</p>
 <video controls width="480" muted loop>
 <source src="/video/xiaos-azure-ascent.1920x1080.mp4" type="video/mp4" />
 Browser kamu tidak mendukung pemutaran video.
 </video>
    <button @click="$router.push('/product')">Lihat Produk</button>
    <button @click="$router.push('/about')">Tentang Kami</button>
</main>
 <div class="container">
    <div class="card">
        <p>💋</p>
        <h3>Kualitas Bebas</h3>
        <p>Produk berkualitas tinggi dengan harga terjangkau.</p>
    </div>
    <div class="card">
        <p>💰</p>
        <h3>Harganya mah edan pokokna mah</h3>
        <p>Harganya bikin kamu ketagihan sampai ngomong "mejeuh eyy".</p>
    </div>
    <div class="card">
        <p>🚀</p>
        <h3>Pengiriman Secepat kilat</h3>
        <p>Pengiriman nya langsung pake Bugatti Chiron Super Sport 300+</p>
    </div>
</div>
</template>
<style scoped>
button {
 margin-top: 16px;
 padding: 8px 16px;
 border-radius: 8px;
 background-color: #667eea;
 color: white;
 font-weight: bold;
 border: none;
 cursor: pointer;
}

button:hover {
 background-color: #5561b8;
}

video {
 margin-top: 16px;
 border-radius: 10px;
 display: block;
 justify-content: center;
}

 main {
 padding: 20px;
 text-align: center;
 color: white;
 border-radius: 10px;
 background: linear-gradient(135deg, #667eea 0%, #764ba2);
}

.container {
 display: flex;
 justify-content: center;
 gap: 20px;
 padding: 20px;
 margin-top: 0;
}

.card {
 background: linear-gradient(135deg, #667eea 0%, #764ba2);
 padding: 20px;
 border-radius: 10px;
 width: 200px;
 text-align: center;
 box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
 transition: transform 0.2s;
}

</style>