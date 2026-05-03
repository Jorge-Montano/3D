<script setup>
import { ref, defineAsyncComponent } from 'vue'

// Lazy loading real
const Visor3D = defineAsyncComponent(() => import('../components/Visor3D.vue'))

const mostrar3D = ref(false)
</script>

<template>
  <div class="container">
    <h1>Explorador de Modelos 3D</h1>
    <p>Lazy Loading + Three.js + STL</p>

    <button v-if="!mostrar3D" @click="mostrar3D = true" class="btn">
      Cargar Modelo 3D
    </button>

    <Visor3D v-if="mostrar3D" />
  </div>
</template>

<style scoped>
.container {
  text-align: center;
  padding: 50px;
  font-family: Arial, sans-serif;
  background: #0f0f0f;
  color: white;
  min-height: 100vh;
}

.btn {
  padding: 12px 25px;
  font-size: 1.1rem;
  cursor: pointer;
  background: #ff4da6;
  color: white;
  border: none;
  border-radius: 10px;
  transition: 0.3s;
}

.btn:hover {
  background: #ff1a8c;
}
</style>
<style scoped>
.container {
  text-align: center;
  padding: 50px;
}

.btn {
  padding: 12px 25px;
  background: #111;
  color: white;
  border-radius: 8px;
  border: none;
}
</style>