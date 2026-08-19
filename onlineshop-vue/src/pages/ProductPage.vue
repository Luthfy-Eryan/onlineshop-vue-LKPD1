<script setup>
import ProductCard from '../components/ProductCard.vue'
const daftarProduk = [
 { id: 1, nama: 'Kaos Punya Rafif', harga: 75000, gambar:
'/images/4.jpg' },
 { id: 2, nama: 'Topi Punya Lutpi', harga: 35000, gambar:
'/images/4.jpg' },
 { id: 3, nama: 'Tas Punya Danar', harga: 120000, gambar:
'/images/4.jpg' },
]
</script>
<template>
 <main>
 <h1>Produk Kami</h1>
 <div class="grid">
 <ProductCard
 v-for="produk in daftarProduk"
 :key="produk.id"
 :nama="produk.nama"
 :harga="produk.harga"
 :gambar="produk.gambar"
 />
 </div>
 </main>
</template>
<style scoped>
.grid {
 display: flex;
 gap: 16px;
 flex-wrap: wrap;

}
</style>