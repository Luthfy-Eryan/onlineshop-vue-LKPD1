<script setup>
const props = defineProps(['nama', 'jabatan', 'foto'])

const namaSingkat = props.nama
  .split(' ')
  .map((kata) => kata[0]?.toUpperCase())
  .slice(0, 2)
  .join('')
</script>

<template>
  <div class="team-card">
    <div class="avatar" :style="foto ? { backgroundImage: `url(${foto})` } : {}">
      <span v-if="!foto">{{ namaSingkat }}</span>
    </div>
    <div class="info">
      <h3>{{ nama }}</h3>
      <p>{{ jabatan }}</p>
    </div>
  </div>
</template>

<style scoped>
.team-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  border: 1px solid #d0d4f7;
  border-radius: 16px;
  background: #ffffff;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.12);
}

.avatar {
  width: 72px;
  height: 72px;
  flex-shrink: 0;
  border-radius: 50%;
  background: #667eea;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 700;
  font-size: 1rem;
  background-size: cover;
  background-position: center;
}

.avatar span {
  display: block;
}

.info h3 {
  margin: 0;
  font-size: 1.05rem;
}

.info p {
  margin: 4px 0 0;
  color: #555;
}
</style>
