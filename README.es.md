# 🔧 Update Wise

> **Conoce lo que necesitas. Actualiza lo que importa.**

[🇬🇧 English](README.md)

<p align="center">
  <img src="assets/terminal.png" alt="Hardware Update Advisor en Linux" width="49%" />
  <img src="assets/terminalw.png" alt="Hardware Update Advisor en Windows" width="49%" />
</p>

<p align="center">
  <img src="assets/rise.png" alt="Rise, mascota de Update Wise" width="100%" />
</p>

<div align="center">

![Estado](https://img.shields.io/badge/estado-en--desarrollo-yellow)
![Versión](https://img.shields.io/badge/versión-0.1.0--dev-blue)
![Plataformas](https://img.shields.io/badge/plataformas-Linux%20%7C%20Windows-lightgrey)
![Lenguaje](https://img.shields.io/badge/lenguaje-C%2B%2B-blue)
[![Licencia: Propietaria](https://img.shields.io/badge/Licencia-Propietaria-red.svg)](LICENSE)

⭐ **¡Si encuentras interesante este proyecto, considera darle una estrella!** ⭐

</div>

---

## ✨ ¿Qué es?

Update Wise es una aplicación de escritorio multiplataforma diseñada para analizar el hardware de un computador, comprender cómo lo utiliza realmente el usuario y recomendar actualizaciones que aporten valor, **sin compras innecesarias ni recomendaciones engañosas**.

El proyecto se centra primero en el **análisis del rendimiento**. La compatibilidad, los precios, la disponibilidad local y otras funcionalidades están previstas para futuras versiones.

---

## 🧠 ¿Cómo funciona?

El sistema propuesto se divide en varias etapas:

```text
┌──────────────────────┐
│ Detección de hardware│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Cargas de trabajo    │
│ y objetivos de       │
│ rendimiento          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Modelo de rendimiento│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Análisis de cuellos  │
│ de botella           │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Requisitos de        │
│ actualización        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Recomendación de     │
│ productos            │
└──────────────────────┘
```

La distinción importante es que la aplicación **identificará las características necesarias antes de seleccionar un producto**.

---

## 📊 Evaluación del rendimiento

El proyecto utilizará su propio **índice multidimensional de rendimiento**.

En lugar de utilizar una única puntuación, el rendimiento se evaluará según diferentes cargas de trabajo:

```text
GPU
├── Juegos
├── Renderizado
├── Cómputo
└── Otras cargas de trabajo
```

Se planea utilizar una escala interna de **0 a 10.000 puntos**, proporcionando suficiente resolución para realizar comparaciones significativas.

La puntuación se derivará principalmente de **datos de benchmarks del mundo real**, obtenidos de fuentes externas.

Las capacidades adicionales del hardware también podrán influir en la idoneidad de un componente para una carga de trabajo específica.

---

## 🎯 Las recomendaciones dependen de la carga de trabajo

Un componente no es simplemente «bueno» o «malo».

Su utilidad depende de lo que el usuario quiera hacer.

Por ejemplo:

```text
              Juegos   Renderizado   Compilación
CPU A           82         74            94
CPU B           91         88            76
```

Por lo tanto, el sistema se centra en la **adecuación al propósito**, en lugar de establecer clasificaciones absolutas del hardware.

---

## 🔍 Detección de cuellos de botella

La aplicación no se limitará a identificar el componente con la puntuación más baja.

En su lugar, busca determinar si un componente realmente está limitando el rendimiento de la carga de trabajo seleccionada.

```text
Hardware
   +
Carga de trabajo
   +
Requisitos de rendimiento
        │
        ▼
┌──────────────────────┐
│ Motor de análisis de │
│ cuellos de botella   │
└──────────┬───────────┘
           │
           ▼
Componente que realmente limita
```

El sistema también debe ser capaz de determinar:

> **«No necesitas actualizar ningún componente».**

---

## 🧮 Análisis hipotético (What-if)

Una de las funcionalidades previstas es la capacidad de evaluar actualizaciones hipotéticas.

```text
Sistema actual
     │
     ├── Reemplazar GPU
     │       ↓
     │    +25 % de rendimiento estimado
     │
     ├── Reemplazar CPU
     │       ↓
     │    +8 %
     │
     └── Reemplazar CPU + GPU
             ↓
          +27 %
```

Esto permite determinar si invertir dinero en varios componentes realmente vale la pena.

---

## 🛒 Recomendaciones de productos

El proyecto separa dos procesos:

### 1. Recomendación técnica

```text
GPU
Rendimiento ≥ 8.200
VRAM ≥ 12 GB
```

### 2. Selección de productos

```text
Productos adecuados
       ↓
Precio
Disponibilidad
Presupuesto
Rendimiento
Otros criterios
       ↓
Recomendaciones clasificadas
```

La aplicación debe determinar **qué necesita el usuario antes de decidir qué producto recomendar**.

---

## 🌎 Disponibilidad local

Las versiones futuras podrían ofrecer disponibilidad de productos según la región del usuario.

Los objetivos iniciales incluyen:

- Mercado Libre.
- Tiendas locales cercanas.
- Otros distribuidores relevantes.

La ubicación será **opcional** y la aplicación no almacenará permanentemente la ubicación del usuario.

---

## 🔐 Privacidad

La privacidad es un principio fundamental del diseño del proyecto.

La aplicación está diseñada para:

- No requerir una cuenta.
- Evitar almacenar permanentemente la ubicación del usuario.
- Evitar recopilar información personal innecesaria.
- Mantener el análisis local siempre que sea posible.
- Indicar claramente cuándo intervienen servicios externos.
- Evitar enviar información del hardware a servicios externos, salvo que sea necesario y esté permitido.

Las credenciales de API y otros secretos sensibles del proyecto nunca se incluirán en el código fuente público.

---

## 🌐 Arquitectura de datos

El proyecto está siendo diseñado para admitir múltiples fuentes de datos externas.

En lugar de vincular directamente la aplicación a una única API:

```text
API externa
     ↓
Proveedor / Adaptador
     ↓
Modelo de datos interno
     ↓
Motor de análisis
```

De esta manera, se pueden reemplazar o agregar diferentes proveedores sin modificar el sistema central de recomendaciones.

---

## 🧭 Arquitectura: actual, propuesta y futura

> Etiquetas: `[Actual]` implementado · `[Propuesto]` propuesta aceptada, aún no implementada · `[Futuro]` idea, sin diseño definido.

**[Actual] — Lo que hace el código actualmente:**

```text
Detección en C++ (proveedores + enriquecedores, HardwareCollector)
         ↓  --json (contrato hardware.schema.json v1)
Ingesta en Python valida (jsonschema) → Catálogo SQLite
         ↓
Evaluación en Python → 0–100 por componente / equipo
```

- La detección (C++) responde a *«¿Qué hardware existe?»*; los enriquecedores únicamente completan especificaciones estáticas vacías (`fillIfEmpty`).
- La detección en Windows utiliza API especializadas (CPUID, DXGI, SMBIOS mediante `GetSystemFirmwareTable`, almacenamiento mediante `DeviceIoControl` y registro del sistema), sin WMI. La lógica pura de SMBIOS y texto cuenta con pruebas unitarias; las pruebas de integración de Windows compilan, pero todavía necesitan ejecutarse en hardware Windows real o CI.
- El monitoreo (C++, Linux) responde a *«¿Cuál es el estado actual?»*: `IHardwareMonitor` → `MonitorInfo` (topología, uso y temperatura de CPU, RAM desde `/proc`). El modelado (`LinearModel` mediante `MetricModelManager`, configurado por métrica) es una capa independiente de la detección.
- C++ y Python se comunican **exclusivamente mediante JSON validado**, sin importaciones cruzadas ni FFI.
- Las puntuaciones actuales son de 0 a 100 (la escala de 0 a 10.000 corresponde a la visión del producto; conversión ×100). Todos los rangos de evaluación son `provisional` hasta disponer de benchmarks de la Fase 2.

**[Propuesto] — Aceptado, pero no implementado:**

- Separar **Discovery** (`IHardwareProvider` → `HardwareSnapshot`, información estable) de **Monitoring** (`IHardwareMonitor` → `TelemetrySnapshot`, telemetría dinámica). La interfaz actual seguirá siendo pequeña; no se creará un proveedor monolítico.
- El enriquecimiento nunca se convertirá en monitoreo; el benchmarking tampoco se mezclará con el monitoreo.
- Fortalecer la detección en Windows: validación con hardware real/CI, campos de caché y arquitectura de CPU, y utilización de SetupAPI/CfgMgr32 únicamente si se necesita identidad PnP. WMI/CIM seguirá siendo un complemento.

**[Futuro] — Ideas sin diseño ni fecha:**

- Un `Agent` (Discovery + Monitoring + Benchmarking + System Control) y un `Controller` (`DISCOVER` / `MONITOR` / `BENCHMARK`). El benchmarking y el control del sistema seguirán siendo ideas hasta que exista una necesidad real.

Detalles completos: [`documentation/architecture.md`](documentation/architecture.md) · propuestas y 12 principios: [`documentation/props.md`](documentation/props.md) · fuentes de Windows: [`documentation/windows.md`](documentation/windows.md).

---

## 📚 Documentación

| Documento | Contenido |
|---|---|
| [`documentation/DOCS.md`](documentation/DOCS.md) | Referencia técnica completa (documento principal) |
| [`documentation/architecture.md`](documentation/architecture.md) | Mapa actual / propuesto / futuro + fases |
| [`documentation/props.md`](documentation/props.md) | Propuestas y principios arquitectónicos |
| [`documentation/core-detection.md`](documentation/core-detection.md) | Análisis detallado de la detección (C++) |
| [`documentation/core-database.md`](documentation/core-database.md) | Análisis detallado del catálogo SQLite (Python) |
| [`documentation/core-scoring.md`](documentation/core-scoring.md) | Análisis matemático de la evaluación (Python) |
| [`documentation/core-contracts.md`](documentation/core-contracts.md) | Contrato JSON (`hardware.schema.json`) |
| [`documentation/windows.md`](documentation/windows.md) | Proveedor de Windows + fuentes propuestas |
| [`documentation/CHANGELOG.md`](documentation/CHANGELOG.md) | Historial de cambios |

---

## 🖥️ Plataformas

| Plataforma | Prioridad |
|---|---|
| 🐧 Linux | Alta |
| 🪟 Windows | Alta |
| 🍎 macOS | Futuro |

**Requisitos del monitoreo en Linux** (`src/core/monitor`, implementado):

- `/proc/stat` (el uso de CPU requiere dos muestras).
- `/proc/meminfo` (`MemTotal` / `MemFree` / `MemAvailable`).
- `/sys/devices/system/cpu/cpuN/topology/` (núcleos físicos).
- `/sys/class/hwmon` (`coretemp` como opción preferida), utilizando `thermal_zone` con `x86_pkg_temp` como alternativa para la temperatura del paquete.
- `/proc/<pid>/status` (`Pid` / `Name` / `VmRSS`) para el monitor de procesos.

Si alguna fuente no está disponible, el sistema devuelve un estado «desconocido». El monitoreo nunca lanza excepciones y no requiere privilegios de administrador (a diferencia de la detección SMBIOS).

---

## 🛠️ Tecnologías

### Candidatas actuales

- **C++** — Aplicación central (detección y monitoreo, implementados).
- **FTXUI** — TUI provisional de monitoreo en tiempo real (`update-wise-tui`, únicamente Linux): pantalla completa con pestañas **CPU / RAM / PROC / Specs**; gráficos de temperatura por núcleo y uso por CPU lógica, tabla de procesos clasificados (RSS real frente a predicción del modelo por PID, teclas `m`/`n` para ordenar), un gráfico RSS por proceso y especificaciones de detección con etiquetas de procedencia. Ejes X/Y, muestras reales cada 500 ms y salida del modelo cada 100 ms.
- **Qt / otro framework de interfaz gráfica multiplataforma** — Interfaz de escritorio (todavía en evaluación; consulta [`documentation/ui-ux-proposal.md`](documentation/ui-ux-proposal.md)).
- **SQLite** — Catálogo local + ingesta y carga inicial (implementado en `src/core/database/`).
- **API externas** — Datos de benchmarks y productos (futuro).

El motor de evaluación (Python, NumPy/SciPy) está implementado con rangos `provisional`. Las demás decisiones tecnológicas siguen en evaluación durante la fase de diseño.

---

## 🗺️ Hoja de ruta

### 🚧 Fase 0 — Planificación

- [x] Definir el concepto del proyecto.
- [x] Definir el alcance inicial.
- [x] Definir el enfoque centrado en el rendimiento.
- [x] Definir la evaluación multidimensional.
- [x] Definir los principios de privacidad.
- [ ] Finalizar la arquitectura.
- [ ] Seleccionar el framework de interfaz gráfica.
- [ ] Investigar API de benchmarks.
- [ ] Diseñar el modelo de datos interno.

### 🔨 V1.0 — Asesor de rendimiento

- [x] Detección de hardware en Linux.
- [ ] Detección de hardware multiplataforma.
- [ ] Análisis de CPU.
- [ ] Análisis de GPU.
- [ ] Análisis de RAM.
- [ ] Análisis de almacenamiento.
- [ ] Preguntas dinámicas al usuario.
- [ ] Modelo de cargas de trabajo.
- [ ] Evaluación del rendimiento.
- [ ] Detección de cuellos de botella.
- [ ] Recomendaciones de actualización.
- [ ] Recomendaciones de «no necesitas actualizar».

### 🔨 V1.x — Compatibilidad

- [ ] Compatibilidad con la placa base.
- [ ] Compatibilidad del socket de CPU.
- [ ] Compatibilidad de RAM.
- [ ] Requisitos de la fuente de alimentación (PSU).
- [ ] Compatibilidad PCIe.
- [ ] Restricciones físicas.

### 🌎 Futuro

- [ ] Disponibilidad en tiendas locales.
- [ ] Integración con Mercado Libre.
- [ ] Seguimiento de precios de productos.
- [ ] Enlaces de afiliados.
- [ ] Recomendaciones de periféricos.
- [ ] Sistemas operativos adicionales.
- [ ] Funcionamiento con prioridad sin conexión (offline-first).
- [ ] Cargas de trabajo adicionales.

---

## 💡 Principios de diseño

### 1. La necesidad antes que el producto

Determinar qué necesita el usuario antes de recomendar un producto.

### 2. Sin actualizaciones innecesarias

Si el hardware actual es suficiente, la aplicación debe indicarlo.

### 3. Recomendaciones explicables

Los usuarios deben comprender **por qué se recomendó algo**.

### 4. Sin preferencias artificiales por marcas

Las recomendaciones no deben favorecer a fabricantes debido a acuerdos comerciales.

### 5. El rendimiento depende del contexto

La utilidad de un componente depende de la carga de trabajo.

### 6. Privacidad desde el diseño

Recopilar y conservar la menor cantidad posible de información personal.

### 7. Diseñar para el futuro, sin sobreingeniería en V1

La arquitectura debe permitir futuras ampliaciones sin introducir complejidad innecesaria en la primera versión.

---

## 🤝 Contribuciones

Actualmente, el proyecto se encuentra en la fase de planificación y diseño.

Las directrices de contribución se establecerán una vez que se finalicen la arquitectura inicial y la estructura del repositorio.

Las ideas, debates, investigaciones de benchmarks, sugerencias arquitectónicas y contribuciones técnicas serán bienvenidas en el futuro.

---

## 🚀 Ejecución

Clona el repositorio, configura el proyecto con CMake, compílalo y ejecuta la aplicación:

```bash
git clone <repository-url>
cd Hardware-Update-Advisor

cmake -S . -B build
cmake --build build

sudo ./build/hardware-update-advisor
```

Monitoreo en tiempo real (Linux):

```bash
# Muestrea este equipo 6 veces cada 500 ms:
# REAL (Detectado) frente a predicho (Calculado)
cmake --build build --target devtools-monitor

# Procesos en tiempo real (clasificados por RSS,
# predicciones del modelo por PID)
cmake --build build --target devtools-processes

# TUI provisional de monitoreo:
# pantalla completa, pestañas CPU / RAM / Specs
# (q para salir · ←/→ o 1-4 para cambiar de pestaña
# ↑/↓ o rueda para desplazarse · m/n para ordenar procesos
# r para volver a detectar)
cmake --build build --target update-wise-tui
./build/update-wise-tui
```

---

## ⭐ Apoya el proyecto

Si te gusta la idea, considera darle una ⭐ al repositorio.

Esto ayuda a que el proyecto gane visibilidad y facilita que otros desarrolladores interesados en el análisis de hardware y los sistemas de recomendación puedan descubrirlo.

---

## 📜 Licencia

**Licencia: Another**