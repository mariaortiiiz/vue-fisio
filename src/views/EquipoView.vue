<!-- src/views/EquipoView.vue -->
<template>
<div class="equipo">
  <h1>Nuestro Equipo</h1>
  <div class="grid">
    <div v-for="member in team" :key="member.id" class="card">
      <img :src="member.image" :alt="member.name" class="photo">
      <h3>{{ member.name }}</h3>
      <p class="specialty">{{ member.specialty }}</p>
      <p>{{ member.bio }}</p>
    </div>
  </div>
</div>
</template>

<script setup>
import { team } from '../data/team'
</script>

<style scoped>
.equipo {
max-width: 1200px;
margin: 0 auto;
padding: 20px;
}
h1 {
text-align: center;
color: #2c3e50;
}
.grid {
display: grid;
grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
gap: 20px;
margin-top: 30px;
}
.card {
border: 1px solid #e0e0e0;
border-radius: 10px;
padding: 20px;
background: white;
box-shadow: 0 2px 8px rgba(0,0,0,0.1);
text-align: center;
}
.photo {
width: 120px;
height: 120px;
border-radius: 50%;
object-fit: cover;
margin-bottom: 15px;
}
.specialty {
color: #42b883;
font-weight: bold;
margin: 10px 0;
}
</style>