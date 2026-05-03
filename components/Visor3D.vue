<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import * as THREE from 'three'
import { STLLoader } from 'three/examples/jsm/loaders/STLLoader.js'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const contenedor3D = ref(null)

let escena, camara, renderizador, controles, animacionId, mesh

onMounted(() => {
  // 🎬 ESCENA
  escena = new THREE.Scene()
  escena.background = new THREE.Color(0x111111)

  // 📷 CÁMARA
  camara = new THREE.PerspectiveCamera(75, 900/500, 0.1, 1000)

  // 🖥️ RENDER
  renderizador = new THREE.WebGLRenderer({ antialias: true })
  renderizador.setSize(900, 500)
  contenedor3D.value.appendChild(renderizador.domElement)

  // 💡 LUCES
  escena.add(new THREE.AmbientLight(0xffffff, 1.5))

  const luz1 = new THREE.DirectionalLight(0xffffff, 2)
  luz1.position.set(100, 100, 100)
  escena.add(luz1)

  const luz2 = new THREE.DirectionalLight(0xff99cc, 1)
  luz2.position.set(-50, 50, -50)
  escena.add(luz2)

  // 🧭 GRID + EJES
  const grid = new THREE.GridHelper(200, 20)
  escena.add(grid)

  const axes = new THREE.AxesHelper(100)
  escena.add(axes)

  // 📦 CARGAR STL
  const loader = new STLLoader()

  loader.load('/modelo.stl', (geometry) => {
    geometry.center()

    const material = new THREE.MeshStandardMaterial({
      color: 0xff4da6,
      metalness: 0.2,
      roughness: 0.5
    })

    mesh = new THREE.Mesh(geometry, material)

    // 🔥 ESCALA (ajusta si lo necesitas)
    mesh.scale.set(80, 80, 80)

    // 🔥 ROTACIÓN
    mesh.rotation.x = -Math.PI / 2

    escena.add(mesh)

    // 📷 POSICIÓN DE CÁMARA
    camara.position.set(0, 150, 250)
    camara.lookAt(0, 0, 0)
  })

  // 🖱 CONTROLES
  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true

  // 🔄 ANIMACIÓN
  const animar = () => {
    animacionId = requestAnimationFrame(animar)

    if (mesh) {
      mesh.rotation.z += 0.01 // animación suave
    }

    controles.update()
    renderizador.render(escena, camara)
  }

  animar()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animacionId)
  if (renderizador) renderizador.dispose()
})
</script>

<template>
  <div style="display:flex; justify-content:center; margin-top:20px;">
    <div ref="contenedor3D"></div>
  </div>
</template>