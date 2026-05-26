<script setup>
const student = {
  name: 'Bayu Farid',
  nim: '411251181',
  course: 'Pemrograman Fullstack',
  meeting: 'Pertemuan 9',
}

const techStack = ['Vue 3', 'Vite', 'JavaScript', 'CSS3']

const features = [
  'Halaman frontend terpisah dari project backend',
  'Informasi mahasiswa dan tugas ditampilkan jelas',
  'Layout responsif untuk desktop dan mobile',
  'Siap dikembangkan untuk integrasi API backend',
]

const nextSteps = [
  'Hubungkan frontend dengan endpoint backend',
  'Tambahkan halaman CRUD sesuai kebutuhan tugas',
  'Deploy frontend setelah pengujian selesai',
]
</script>

<template>
  <main class="page-shell">
    <section class="hero-card">
      <p class="eyebrow">Tugas Matakuliah</p>
      <h1>Frontend Vue.js untuk {{ student.course }}</h1>
      <p class="lead">
        Project frontend baru untuk melengkapi repository fullstack sehingga memiliki dua bagian:
        backend dan frontend.
      </p>

      <div class="identity-grid">
        <article>
          <span>Nama</span>
          <strong>{{ student.name }}</strong>
        </article>
        <article>
          <span>NIM</span>
          <strong>{{ student.nim }}</strong>
        </article>
        <article>
          <span>Matakuliah</span>
          <strong>{{ student.course }}</strong>
        </article>
        <article>
          <span>Pertemuan</span>
          <strong>{{ student.meeting }}</strong>
        </article>
      </div>
    </section>

    <section class="content-grid">
      <article class="panel">
        <h2>Stack</h2>
        <ul class="tag-list">
          <li v-for="item in techStack" :key="item">{{ item }}</li>
        </ul>
      </article>

      <article class="panel">
        <h2>Fitur Utama</h2>
        <ul class="bullet-list">
          <li v-for="feature in features" :key="feature">{{ feature }}</li>
        </ul>
      </article>

      <article class="panel panel-wide">
        <h2>Rencana Pengembangan</h2>
        <ol class="number-list">
          <li v-for="step in nextSteps" :key="step">{{ step }}</li>
        </ol>
      </article>
    </section>
  </main>
</template>
