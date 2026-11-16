Aquí tienes la documentación completa en formato Markdown lista para copiar y pegar directamente en la **Wiki de GitHub** del repositorio.

---

# Wiki del Proyecto: Planificador Vial de Bogotá con Dijkstra (C++17)

**Curso:** Ciencias de la Computación I  
**Institución:** Universidad Distrital Francisco José de Caldas  
**Lenguaje y Estándar:** C++17 (CMake + `raylib` + `Dear ImGui` + `nlohmann/json` + `Catch2`)

---

## 1. ¿Qué hace la aplicación?

El **Planificador Vial de Bogotá** es una aplicación interactiva de escritorio que modela **22 puntos emblemáticos de Bogotá D.C.** (incluyendo las sedes de la Universidad Distrital: *Ingeniería Calle 40*, *Macarena* y *Facultad Tecnológica*) y **38 corredores viales reales** como un **grafo ponderado**.

La aplicación permite:
1. **Calcular la ruta óptima entre cualquier par de lugares** según dos criterios seleccionables en tiempo real:
   - **Menor Distancia (`DISTANCIA_KM`)**: Minimiza los kilómetros recorridos.
   - **Menor Tiempo Estimado (`TIEMPO_MINUTOS`)**: Minimiza los minutos de viaje considerando la distancia, la velocidad promedio de la vía y el nivel de congestión vehicular.
2. **Simular cierres viales y congestión de tráfico en vivo**: Cualquier avenida puede cerrarse o abrirse (con un clic derecho en el mapa o desde el panel lateral) y su multiplicador de tráfico puede ajustarse entre `0.8x` (vía despejada) y `3.0x` (trancón severo), recalculando instantáneamente el camino óptimo.
3. **Inspeccionar el algoritmo de Dijkstra paso a paso (*Snapshots*)**: Incluye un reproductor interactivo (`Inicio`, `Anterior`, `Play/Pausa`, `Siguiente`, `Fin`) que muestra en el mapa y en una tabla en vivo cómo evolucionan las distancias tentativas `d[v]`, los predecesores `pi[v]`, los nodos visitados y las relajaciones de aristas en cada iteración.

---

## 2. Arquitectura y Paso a Paso de Cómo se Desarrolló

El proyecto se diseñó bajo una arquitectura modular que separa estrictamente **la lógica algorítmica y las estructuras de datos** (`dijkstra_core`) de **la capa de presentación gráfica** (`planificador_bogota`) y **las pruebas unitarias** (`test_dijkstra`).

```text
planificador-dijkstra-cpp/
├── CMakeLists.txt               # Orquestación de compilación y descarga automática de librerías
├── README.md                    # Resumen general del repositorio
├── assets/
│   ├── mapa_bogota.png          # Lienzo cartográfico base de Bogotá (1280x720)
│   ├── fuente_ui.ttf            # Tipografía Segoe UI Regular para interfaz y mapa
│   └── fuente_ui_bold.ttf       # Tipografía Segoe UI Bold para títulos y etiquetas
├── data/
│   └── bogota.json              # Grafo real de Bogotá (22 lugares y 38 corredores viales)
├── include/
│   ├── Modelos.hpp              # Estructuras de datos de dominio
│   ├── Haversine.hpp            # Geometría esférica y cálculo de tiempos viales
│   ├── MinHeap.hpp              # Montículo binario mínimo indexado propio
│   ├── Grafo.hpp                # Lista de adyacencia y carga desde JSON
│   └── Dijkstra.hpp             # Algoritmo de Dijkstra con grabación de instantáneas
├── src/
│   ├── Haversine.cpp
│   ├── MinHeap.cpp
│   ├── Grafo.cpp
│   ├── Dijkstra.cpp
│   └── main.cpp                 # Interfaz gráfica con raylib + Dear ImGui (rlImGui)
└── tests/
    └── test_dijkstra.cpp        # Pruebas unitarias automatizadas con Catch2 v3
```

### Paso 1: Modelado de Datos (`include/Modelos.hpp`)
Se definieron las estructuras fundamentales del dominio:
- **`Lugar`**: Representa un vértice $v \in V$ con `id`, `nombre`, `localidad`, `latitud` y `longitud`.
- **`Arista`**: Representa un corredor vial $e = (u, v) \in E$ con `id`, `origen`, `destino`, `nombreVia`, `distanciaKm`, `velocidadPromedioKmh`, `factorTrafico`, `activa` (abierta/cerrada) y `bidireccional`. Incluye el método `obtenerPeso(CriterioPeso)` que retorna los kilómetros o los minutos según el modo elegido.
- **`PasoDijkstra`**: Guarda una fotografía (*snapshot*) del estado interno de Dijkstra en una iteración (nodo actual extraído, arista evaluada, si hubo o no relajación, descripción textual y copia de los vectores `distancias`, `predecesores` y `visitados`).
- **`ResultadoRuta`**: Agrupa la respuesta final (secuencia ordenada de nodos y aristas del camino óptimo, distancia total en km, tiempo total en minutos, cantidad de nodos explorados y el vector de `PasoDijkstra`).

### Paso 2: Fórmula Geodésica de Haversine (`Haversine.hpp` / `Haversine.cpp`)
Para calcular distancias reales en kilómetros entre dos coordenadas geográficas $(\phi_1, \lambda_1)$ y $(\phi_2, \lambda_2)$ sobre la curvatura terrestre ($R = 6371\text{ km}$), se implementó la fórmula de Haversine:

$$a = \sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1)\cdot\cos(\phi_2)\cdot\sin^2\left(\frac{\Delta \lambda}{2}\right)$$

$$d = 2R \cdot \text{atan2}\left(\sqrt{a}, \sqrt{1 - a}\right)$$

Y para estimar el tiempo de viaje en minutos sobre cada corredor vial:

$$t_{\text{min}} = \left(\frac{d_{\text{km}}}{v_{\text{km/h}}}\right) \times 60 \times f_{\text{tráfico}}$$

### Paso 3: Cola de Prioridad Propia con Montículo Binario Mínimo (`MinHeap.hpp` / `MinHeap.cpp`)
En lugar de usar `std::priority_queue` de la STL (que no permite disminuir la prioridad de una clave existente directamente), se implementó desde cero la clase **`MinHeap`**:
- Almacena los pares `(nodo, prioridad)` en un arreglo dinámico `datos_` que representa el árbol binario completo.
- Mantiene un **vector de índices inverso** `posicionEnHeap_[idNodo]` que indica en tiempo $O(1)$ en qué posición del arreglo `datos_` se encuentra cada nodo.
- Operaciones implementadas:
  - `insertar(nodo, prioridad)`: Inserta al final y ejecuta `flotar()` (*sift-up*) en $O(\log V)$.
  - `extraerMinimo()`: Extrae la raíz `datos_[0]`, mueve el último elemento a la raíz y ejecuta `hundir()` (*sift-down*) en $O(\log V)$.
  - `disminuirPrioridad(nodo, nuevaPrioridad)` (*decrease-key*): Localiza el nodo en $O(1)$ usando `posicionEnHeap_`, actualiza su prioridad y lo flota hacia la raíz en $O(\log V)$.

### Paso 4: Representación del Grafo con Lista de Adyacencia (`Grafo.hpp` / `Grafo.cpp`)
Un grafo urbano es un **grafo disperso** ($E \ll V^2$), por lo que se utilizó una **Lista de Adyacencia** (`std::vector<std::vector<Arista>> listaAdyacencia_`):
- Lee el archivo `data/bogota.json` usando `nlohmann/json`.
- Si una vía es `bidireccional: true`, inserta automáticamente la arista dirigida en ambos sentidos (`u -> v` y `v -> u`) conservando el mismo `id` de vía para que al cerrarla o cambiar su tráfico se actualicen ambos sentidos simultáneamente.

### Paso 5: Algoritmo de Dijkstra con Grabación de Instantáneas (`Dijkstra.hpp` / `Dijkstra.cpp`)
La función `Dijkstra::calcularRuta(...)` ejecuta el algoritmo clásico con complejidad temporal **$O((V + E) \log V)$**:
1. Inicializa `distancias[origen] = 0.0` y el resto en $+\infty$, insertando `origen` en el `MinHeap`.
2. Mientras el `MinHeap` no esté vacío:
   - Extrae el vértice $u$ con menor distancia acumulada `d[u]`.
   - Si $u == \text{destino}$, detiene la búsqueda de forma óptima (*early exit*) y reconstruye el camino hacia atrás siguiendo `predecesores[]` y `aristaPredecesora[]`.
   - Recorre las aristas salientes de $u$ en la lista de adyacencia:
     - Si `arista.activa == false` (vía cerrada), la ignora.
     - Calcula el peso $w(u, v) \ge 0$ según el criterio (`DISTANCIA_KM` o `TIEMPO_MINUTOS`).
     - **Relajación**: Si $d[u] + w(u, v) < d[v]$, actualiza $d[v]$, registra $\pi[v] = u$ y actualiza la prioridad de $v$ en el `MinHeap` mediante `disminuirPrioridad(v, nuevaDistancia)`.
3. En cada extracción y evaluación de arista guarda un `PasoDijkstra` para alimentar el reproductor visual.

### Paso 6: Visualización Interactiva (`src/main.cpp`)
- **Proyección Geográfica a Píxeles**: Convierte cada par `(latitud, longitud)` dentro del *Bounding Box* de Bogotá (`lat: [4.555, 4.770]`, `lon: [-74.165, -74.015]`) a coordenadas 2D sobre el lienzo `1280x720`.
- **Cámara 2D (`Camera2D`)**: Soporta zoom centrado en el cursor con la rueda del ratón y paneo arrastrando el mapa.
- **Interfaz Moderna (`Dear ImGui` + `rlImGui`)**: Tema oscuro con bordes redondeados, tipografía TrueType **Segoe UI** anti-aliased y panel dividido en 3 pestañas (`Ruta y Destinos`, `Paso a Paso (Dijkstra)` y `Vías y Tráfico`).

---

## 3. Guía Paso a Paso para Compilar y Ejecutar (Para tu Compañero)

El proyecto usa **`FetchContent` de CMake**, por lo que **no necesitas descargar ni instalar manualmente `raylib`, `ImGui`, `nlohmann/json` ni `Catch2`**. CMake las descarga y compila automáticamente la primera vez.

### Requisitos Previos

#### En Windows (Recomendado con MSYS2 MinGW-w64 UCRT64)
1. Instalar [MSYS2](https://www.msys2.org/) y abrir la terminal **MSYS2 UCRT64**.
2. Instalar el compilador C++ (`g++`), `git`, `cmake` y `ninja` ejecutando:
   ```bash
   pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja git
   ```
3. Asegúrate de tener `C:\msys64\ucrt64\bin` agregado a la variable de entorno `PATH` de Windows (o ejecuta los comandos directamente desde la consola **MSYS2 UCRT64**).

#### En Linux (Ubuntu / Debian)
```bash
sudo apt update
sudo apt install build-essential cmake ninja-build git libgl1-mesa-dev libx11-dev libxrandr-dev libxi-dev libxinerama-dev libxcursor-dev
```

---

### Pasos de Compilación

1. **Clonar el repositorio y entrar a la carpeta del proyecto:**
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd planificador-dijkstra-cpp
   ```

2. **Configurar el proyecto con CMake** (la primera vez descargará `raylib 5.5`, `ImGui 1.92.7`, `rlImGui`, `nlohmann/json` y `Catch2`):
   ```bash
   cmake -B build -DCMAKE_BUILD_TYPE=Release
   ```

3. **Compilar el ejecutable principal y las pruebas unitarias:**
   ```bash
   cmake --build build -j
   ```

---

### Cómo Ejecutar la Aplicación y las Pruebas

1. **Abrir la aplicación gráfica interactiva:**
   ```bash
   # En Windows (PowerShell / CMD / MSYS2):
   ./build/planificador_bogota.exe

   # En Linux / macOS:
   ./build/planificador_bogota
   ```

2. **Ejecutar las pruebas unitarias automatizadas (Catch2):**
   ```bash
   ctest --test-dir build --output-on-failure
   ```
   *(También puedes ejecutar `./build/test_dijkstra.exe -s` para ver el detalle de cada aserción de `Haversine`, `MinHeap`, `Grafo` y `Dijkstra`).*

---

## 4. Manual Rápido de Uso en la Interfaz

| Acción en el Mapa o Panel | Cómo hacerlo |
| :--- | :--- |
| **Elegir Nodo de Origen** | Haz **clic izquierdo** sobre cualquier nodo en el mapa o selecciónalo en el desplegable `Origen`. |
| **Elegir Nodo de Destino** | Haz **clic derecho** (o `Shift + clic izquierdo`) sobre cualquier nodo en el mapa o usa el desplegable `Destino`. |
| **Cerrar / Abrir una Vía** | Haz **clic derecho** directamente sobre la línea de la vía en el mapa o desmarca su casilla en la pestaña **`Vías y Tráfico`**. |
| **Cambiar Criterio (Distancia vs. Tiempo)** | En la pestaña **`Ruta y Destinos`**, alterna entre `Menor Distancia (km)` y `Menor Tiempo (min)`. |
| **Ver Ejecución Paso a Paso de Dijkstra** | Abre la pestaña **`Paso a Paso (Dijkstra)`** y pulsa **`Play`** o avanza con **`Sig.`** para ver cómo se relajan las aristas y cómo cambia la tabla `d[v]`. |
| **Moverse por el Mapa (Zoom y Paneo)** | Usa la **rueda del ratón** para hacer zoom y arrastra con el **botón central** (o `Alt + clic derecho`) para desplazar el mapa. |
