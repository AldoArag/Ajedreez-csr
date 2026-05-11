<script setup>
import { onMounted, onBeforeUnmount, ref } from "vue";
import * as THREE from "three";
import { STLLoader } from "three/examples/jsm/loaders/STLLoader.js";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls.js";

const contenedor3D = ref(null);

let escena;
let camara;
let renderizador;
let controles;
let animacionId;

let raycaster;
let raton;

const arregloCasillas = [];
const piezas = [];

let piezaSeleccionada = null;

onMounted(() => {
  // ESCENA
  escena = new THREE.Scene();
  escena.background = new THREE.Color(0x111111);

  // CÁMARA
  camara = new THREE.PerspectiveCamera(
    45,
    window.innerWidth / window.innerHeight,
    0.1,
    1000,
  );

  camara.position.set(0, 35, 40);

  // RENDER
  renderizador = new THREE.WebGLRenderer({
    antialias: true,
  });

  renderizador.setSize(window.innerWidth, window.innerHeight);

  renderizador.shadowMap.enabled = true;

  contenedor3D.value.appendChild(renderizador.domElement);

  // LUCES
  const luzAmbiental = new THREE.AmbientLight(0xffffff, 1);

  escena.add(luzAmbiental);

  const luzDireccional = new THREE.DirectionalLight(0xffffff, 2);

  luzDireccional.position.set(20, 50, 20);

  luzDireccional.castShadow = true;

  escena.add(luzDireccional);

  // TABLERO
  const tamañoCasilla = 5;

  const geometriaCasilla = new THREE.BoxGeometry(
    tamañoCasilla,
    1,
    tamañoCasilla,
  );

  const materialBlanco = new THREE.MeshStandardMaterial({
    color: 0xffffff,
  });

  const materialNegro = new THREE.MeshStandardMaterial({
    color: 0x111111,
  });

  for (let fila = 0; fila < 8; fila++) {
    for (let col = 0; col < 8; col++) {
      const esBlanca = (fila + col) % 2 === 0;

      const casilla = new THREE.Mesh(
        geometriaCasilla,
        esBlanca ? materialBlanco : materialNegro,
      );

      casilla.receiveShadow = true;

      casilla.position.x = col * tamañoCasilla - 17.5;

      casilla.position.z = fila * tamañoCasilla - 17.5;

      casilla.position.y = 0;

      escena.add(casilla);

      arregloCasillas.push(casilla);
    }
  }

  /// ===============================
  // PIEZAS BLANCAS
  // ===============================

  // TORRES
  cargarPieza(
    "/torre.stl",
    arregloCasillas[0].position.x,
    arregloCasillas[0].position.z,
    0x00ff00,
  );

  cargarPieza(
    "/torre.stl",
    arregloCasillas[7].position.x,
    arregloCasillas[7].position.z,
    0x00ff00,
  );

  // CABALLOS
  cargarPieza(
    "/caballo.stl",
    arregloCasillas[1].position.x,
    arregloCasillas[1].position.z,
    0x00ff00,
  );

  cargarPieza(
    "/caballo.stl",
    arregloCasillas[6].position.x,
    arregloCasillas[6].position.z,
    0x00ff00,
  );

  // ALFILES
  cargarPieza(
    "/alfiere.stl",
    arregloCasillas[2].position.x,
    arregloCasillas[2].position.z,
    0x00ff00,
  );

  cargarPieza(
    "/alfiere.stl",
    arregloCasillas[5].position.x,
    arregloCasillas[5].position.z,
    0x00ff00,
  );

  // REINA
  cargarPieza(
    "/regina.stl",
    arregloCasillas[3].position.x,
    arregloCasillas[3].position.z,
    0x00ff00,
  );

  // REY
  cargarPieza(
    "/re.stl",
    arregloCasillas[4].position.x,
    arregloCasillas[4].position.z,
    0x00ff00,
  );

  // PEONES
  for (let i = 8; i <= 15; i++) {
    cargarPieza(
      "/pedone.stl",
      arregloCasillas[i].position.x,
      arregloCasillas[i].position.z,
      0x00ff00,
    );
  }

  // ===============================
  // PIEZAS NEGRAS
  // ===============================

  // TORRES
  cargarPieza(
    "/torre.stl",
    arregloCasillas[56].position.x,
    arregloCasillas[56].position.z,
    0x00ffff,
  );

  cargarPieza(
    "/torre.stl",
    arregloCasillas[63].position.x,
    arregloCasillas[63].position.z,
    0x00ffff,
  );

  // CABALLOS
  cargarPieza(
    "/caballo.stl",
    arregloCasillas[57].position.x,
    arregloCasillas[57].position.z,
   0x00ffff,
  );

  cargarPieza(
    "/caballo.stl",
    arregloCasillas[62].position.x,
    arregloCasillas[62].position.z,
    0x00ffff,
  );

  // ALFILES
  cargarPieza(
    "/alfiere.stl",
    arregloCasillas[58].position.x,
    arregloCasillas[58].position.z,
    0x00ffff,
  );

  cargarPieza(
    "/alfiere.stl",
    arregloCasillas[61].position.x,
    arregloCasillas[61].position.z,
    0x00ffff,
  );

  // REINA
  cargarPieza(
    "/regina.stl",
    arregloCasillas[59].position.x,
    arregloCasillas[59].position.z,
    0x00ffff,
  );

  // REY
  cargarPieza(
    "/re.stl",
    arregloCasillas[60].position.x,
    arregloCasillas[60].position.z,
    0x00ffff,
  );

  // PEONES
  for (let i = 48; i <= 55; i++) {
    cargarPieza(
      "/pedone.stl",
      arregloCasillas[i].position.x,
      arregloCasillas[i].position.z,
      0x00ffff,
    );
  }
  // RAYCASTER
  raycaster = new THREE.Raycaster();
  raton = new THREE.Vector2();

  renderizador.domElement.addEventListener("pointerdown", alHacerClic);

  // CONTROLES
  controles = new OrbitControls(camara, renderizador.domElement);

  controles.enableDamping = true;

  controles.target.set(0, 0, 0);

  // ANIMACIÓN
  const animar = () => {
    animacionId = requestAnimationFrame(animar);

    controles.update();

    renderizador.render(escena, camara);
  };

  animar();

  // RESPONSIVE
  window.addEventListener("resize", actualizarVentana);
});

// FUNCIÓN STL
function cargarPieza(ruta, x, z, color) {
  const cargador = new STLLoader();

  cargador.load(
    ruta,

    (geometria) => {
      geometria.computeBoundingBox();

      geometria.center();

      const material = new THREE.MeshStandardMaterial({
        color,
        metalness: 0.5,
        roughness: 0.4,
      });

      const pieza = new THREE.Mesh(geometria, material);

      // OBTENER TAMAÑO REAL
      const box = geometria.boundingBox;

      const size = new THREE.Vector3();

      box.getSize(size);

      // ESCALA AUTOMÁTICA
      const tamañoDeseado = 6;

      const escala = tamañoDeseado / Math.max(size.x, size.y, size.z);

      pieza.scale.setScalar(escala);

      // ROTACIÓN
      pieza.rotation.x = -Math.PI / 2;

      // POSICIÓN
      pieza.position.set(x, 3, z);

      pieza.castShadow = true;

      escena.add(pieza);

      piezas.push(pieza);

      console.log("PIEZA AGREGADA:", ruta);
    },

    undefined,

    (error) => {
      console.error("ERROR STL:", error);
    },
  );
}

// CLICK
function alHacerClic(evento) {
  const rect = renderizador.domElement.getBoundingClientRect();

  raton.x = ((evento.clientX - rect.left) / rect.width) * 2 - 1;

  raton.y = -((evento.clientY - rect.top) / rect.height) * 2 + 1;

  raycaster.setFromCamera(raton, camara);

  // PIEZAS
  const interseccionesPiezas = raycaster.intersectObjects(piezas);

  if (interseccionesPiezas.length > 0) {
    piezaSeleccionada = interseccionesPiezas[0].object;
  }

  // CASILLAS
  const interseccionesCasillas = raycaster.intersectObjects(arregloCasillas);

  if (interseccionesCasillas.length > 0 && piezaSeleccionada) {
    const casilla = interseccionesCasillas[0].object;

    piezaSeleccionada.position.x = casilla.position.x;

    piezaSeleccionada.position.z = casilla.position.z;
  }
}

// RESPONSIVE
function actualizarVentana() {
  camara.aspect = window.innerWidth / window.innerHeight;

  camara.updateProjectionMatrix();

  renderizador.setSize(window.innerWidth, window.innerHeight);
}

// LIMPIEZA
onBeforeUnmount(() => {
  cancelAnimationFrame(animacionId);

  window.removeEventListener("resize", actualizarVentana);

  if (renderizador) {
    renderizador.domElement.removeEventListener("pointerdown", alHacerClic);

    renderizador.dispose();
  }
});
</script>

<template>
  <div class="contenedor">
    <div ref="contenedor3D" class="visor3d"></div>

    <div class="titulo">
      <p>Haz clic en una pieza y luego en una casilla.</p>
    </div>
  </div>
</template>

<style scoped>
.contenedor {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: #050505;
}

.visor3d {
  width: 100%;
  height: 100%;
}

.titulo {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);

  padding: 12px 20px;

  background: rgba(0, 0, 0, 0.6);

  border: 1px solid rgba(255, 255, 255, 0.1);

  border-radius: 12px;

  backdrop-filter: blur(8px);

  color: white;

  font-family: Arial;

  z-index: 10;
}

.titulo p {
  margin: 0;
  font-size: 14px;
}
</style>
