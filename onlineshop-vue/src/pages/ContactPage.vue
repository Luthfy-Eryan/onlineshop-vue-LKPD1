<template>
  <main>
    <section class="banner">
      <h1>Contact</h1>
      <p>Kasih Penjelasan,atau saran untuk website onlineshop ini,jangan lupa beri subrek dan like</p>
    </section>

    <section class="contact-layout">
      <div class="contact-info">
        <h2>Info Kontak</h2>
        <p><span aria-hidden="true">📍</span> Jl. Cangkuang, Sanggar Indah Banjaran</p>
        <p><span aria-hidden="true">📞</span> 08xx-xxxx-xxxx</p>
        <p><span aria-hidden="true">✉️</span> garcello543@gmail.com</p>
      </div>

      <form class="contact-form">
        <h2>Formulir</h2>
        <label for="nama">Nama</label>
        <input id="nama" type="text" placeholder="Masukkan nama kamu" />

        <label for="email">Email</label>
        <input id="email" type="email" placeholder="nama@email.com" />

        <label for="pesan">Pesan</label>
        <textarea id="pesan" rows="5" placeholder="Tulis pesan kamu"></textarea>

        <button type="button">Kirim</button>
      </form>
    </section>
  </main>
</template>

<style scoped>
main {
  padding: 24px;
}

.banner {
  padding: 24px;
  margin-bottom: 24px;
  border-radius: 20px;
  color: white;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.banner h1 {
  margin: 0 0 8px;
}

.contact-layout {
  display: flex;
  gap: 24px;
  align-items: stretch;
}

.contact-info,
.contact-form {
  flex: 1;
  padding: 24px;
  border: 1px solid #dedeff;
  border-radius: 16px;
  background: #f8f9ff;
}

.contact-info h2,
.contact-form h2 {
  margin: 0 0 20px;
  color: #2c3e50;
}

.contact-info p {
  margin: 0 0 16px;
  color: #4d5570;
}

.contact-info span {
  display: inline-block;
  width: 28px;
}

.contact-form {
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 6px;
  color: #2c3e50;
  font-weight: 700;
}

input,
textarea {
  width: 100%;
  margin-bottom: 16px;
  padding: 12px;
  border: 1px solid #c8ccef;
  border-radius: 8px;
  background: white;
  color: #2c3e50;
  font: inherit;
}

textarea {
  resize: vertical;
}

input:focus,
textarea:focus {
  outline: 2px solid #667eea;
  border-color: transparent;
}

button {
  align-self: flex-start;
  padding: 10px 24px;
  border: none;
  border-radius: 999px;
  background: #667eea;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #5561b8;
}

@media (max-width: 700px) {
  main {
    padding: 16px;
  }

  .contact-layout {
    flex-direction: column;
  }
}
</style>
