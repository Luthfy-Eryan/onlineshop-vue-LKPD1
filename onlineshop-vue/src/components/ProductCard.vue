<script setup>
import { ref } from 'vue'
defineProps(['nama', 'harga', 'gambar'])
const gambarDipilih = ref(null)

function bukaPreview(src) {
  gambarDipilih.value = src
}

function tutupPreview() {
  gambarDipilih.value = null
}

function tambahKeKeranjang(nama) {
  const suara = new Audio('/audio/notifikasi.mp3')
  suara.play()
  alert(`${nama} ditambahkan ke keranjang!`)
}
</script>

<template>
  <div class="card">
    <img :src="gambar" :alt="nama" @click="bukaPreview(gambar)" />
    <h3>{{ nama }}</h3>
    <p>Rp {{ harga.toLocaleString('id-ID') }}</p>
    <button @click="tambahKeKeranjang(nama)">Tambah ke Keranjang</button>
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
  text-align: center;
  width: 200px;
  box-shadow: 0 2px 4px rgba(100, 59, 120, 0.9);
}
img {
  width: 150px;
  height: 150px;
  object-fit: cover;
  display: block;
  margin: 0 auto;
}
button {
  margin-top: 8px;
  padding: 6px 12px;
  border: none;
  border-radius: 6px;
  background: #2E75B6;
  color: white;
  cursor: pointer;
}

button:hover {
  background: #1F4E79;
}
</style>