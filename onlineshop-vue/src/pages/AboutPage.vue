<script setup>
import TeamCard from '../components/TeamCard.vue'
import fotoCerita from '../assets/4.jpg'

const daftarTim = [
  { id: 1, nama: 'Rafif Kinjut', jabatan: 'Manajer Kreatif' },
  { id: 2, nama: 'Lutpi Halimawan', jabatan: 'Pengembang Frontend' },
  { id: 3, nama: 'Danar Krejikiler', jabatan: 'Desainer Produk' },
]
</script>

<template>
 <main>
   <section class="banner">
     <h1>Tentang Kami</h1>
     <p>Kami membangun onlineshop ini agar danar dapat Hp nya kembali normal dan inspiratif untuk danar. Setiap produk dipilih dan di rekomendasikan oleh pemilik onlineshop yang bisa menunjang gaya hidup sekolah, dengan desain dan pengalaman yang ramah pengguna.</p>
   </section>

   <section class="cerita-kami">
     <div class="cerita-text">
       <h2>Cerita Kami</h2>
       <p>Berawal dari ide sederhana: ingin membuat toko online untuk teman-teman sekolah yang ingin tampil beda dan belanja praktis. Kami belajar merancang tampilan, menulis teks, dan membuat produk agar pengalaman belanja jadi lebih seru dan mudah.</p>
     </div>
     <div class="cerita-image" aria-hidden="true">
       <img :src="fotoCerita" alt="Cerita Kami" class="placeholder-image" />
       
     </div>
   </section>

   <section class="tim-kami">
     <h2>Tim Kami</h2>
     <div class="tim-list">
       <TeamCard
         v-for="anggota in daftarTim"
         :key="anggota.id"
         :nama="anggota.nama"
         :jabatan="anggota.jabatan"
       />
     </div>
   </section>
 </main>
</template>

<style scoped>
main {
  padding: 24px;
}

.banner {
  padding: 24px;
  border-radius: 20px;
  color: white;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  margin-bottom: 24px;
}

.banner h1 {
  margin: 0 0 12px;
}

.cerita-kami {
  display: flex;
  align-items: center;
  gap: 24px;
  margin-bottom: 32px;
  flex-wrap: wrap;
}

.cerita-text {
  flex: 1;
}

.cerita-image {
  flex: 1;
  display: flex;
  justify-content: center;
}

.placeholder-image {
  width: 100%;
  max-width: 420px;
  height: 260px;
  border-radius: 20px;
  background: linear-gradient(135deg, #f8f9ff 0%, #e3e8ff 100%);
  border: 1px solid #dedeff;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #5561b8;
  font-weight: 700;
}

.tim-kami h2 {
  margin: 0 0 16px;
  
}

.tim-list {
  display: flex;
  gap: 16px;
}
</style>
