<p align="center">
  <img src="docs/icono.png" width="120" alt="Icono de la app">
</p>

<h1 align="center">NeoGeo Player para Android</h1>

<p align="center">Emulador de Neo Geo con interfaz arcade, pantalla completa y palanca táctil.</p>

> ⚠️ Este proyecto **no incluye juegos ni BIOS**. Usa únicamente copias que poseas legalmente.

## 📥 Descargas

| Archivo | Enlace |
|---|---|
| 📦 APK para instalar en el teléfono | [Descargar APK](https://drive.google.com/file/d/1j6Ncg_e-OWeRMW2yOFwtpetRj63Vd4Na/view?usp=sharing) |
| 🧩 Proyecto completo (Android Studio) | [Descargar proyecto](https://drive.google.com/file/d/1n9SU-_wbvJTYRCByeu2GgkH1dQ0eZg18/view?usp=sharing) |

Para instalar el APK, ábrelo en el teléfono y permite la instalación desde esa fuente.

## 📱 Capturas de pantalla

La app en ejecución con KOF 2002 Magic Plus II, en el emulador de Android Studio (Pixel 3a, API 36).

<table>
<tr>
<td align="center"><img src="docs/biblioteca.png" width="400" alt="Biblioteca de juegos"><br>Biblioteca de juegos</td>
<td align="center"><img src="docs/cargando.png" width="400" alt="Iniciando un juego"><br>Iniciando un juego</td>
</tr>
<tr>
<td align="center"><img src="docs/titulo.png" width="400" alt="Pantalla de título"><br>Pantalla de título</td>
<td align="center"><img src="docs/presentacion.png" width="400" alt="Presentación"><br>Presentación</td>
</tr>
<tr>
<td align="center"><img src="docs/seleccion.png" width="400" alt="Selección de personajes"><br>Selección de personajes</td>
<td align="center"><img src="docs/pelea.png" width="400" alt="Combate"><br>Combate</td>
</tr>
</table>

## 🤖 Compatibilidad con Android

| Versión de Android | API | Estado |
|---|---|---|
| Anterior a 5.0 | menor que 21 | No compatible |
| 5.0 a 12L | 21 a 32 | Compatible según la configuración del proyecto, sin probar |
| 13, 14 y 15 | 33 a 35 | Compatible según la configuración del proyecto |
| 16 | 36 | Probado en el emulador (capturas de arriba) |
| 17 | 37 | Debería funcionar, sin probar |

- `minSdk` 21, `targetSdk` 33, `compileSdk` 33.
- Arquitecturas incluidas: `arm64-v8a` y `armeabi-v7a`.
- En un emulador x86_64 solo funciona si la imagen del sistema puede ejecutar apps ARM, como la de las capturas. Puede ir más lento que un teléfono real.

## ✨ Características

- Biblioteca para agregar, jugar y borrar juegos de Neo Geo desde la app
- Palanca de 8 direcciones y botones A, B, C, D, A+B, C+D, COIN y START
- Pantalla completa, con opción de recortar los bordes negros
- Guardar y cargar estado
- Compatible con mandos Bluetooth o USB
- Ajustes de filtro, opacidad de controles, vibración, sonido y ahorro de batería

## 🎮 Cómo usarla

1. Abre la app y pulsa **+ AGREGAR ROM**.
2. Elige uno o varios archivos `.zip`, sin descomprimirlos ni renombrarlos.
3. Toca un juego para abrirlo. Mantenlo presionado para borrarlo.
4. Pulsa **COIN** y luego **START**.

El botón **≡** abre el menú (guardar, cargar, cambiar juego y ajustes).

Algunos juegos necesitan además `neogeo.zip` (BIOS), y algunos "clones" el zip del juego original. El romset debe ser uno que FBNeo reconozca. Neo Geo CD no está incluido.

## 🕹️ Mando físico

| Mando | Juego |
|---|---|
| Cruceta / stick izquierdo | Moverse |
| A / B / X / Y (✕ / ○ / □ / △) | A / B / C / D |
| L1 | A+B |
| R1 | C+D |
| Select | COIN |
| Start | START |

Actualmente solo hay un jugador. Algunos mandos pueden asignar los botones de otra forma.

## 🛠️ Cómo compilar

### Requisitos

| Herramienta | Versión |
|---|---|
| Android Studio | Flamingo 2022.2.1 |
| JDK | 17 (incluido en Android Studio) |
| Android Gradle Plugin / Gradle | 8.0.2 / 8.0 |
| Android SDK Platform | 33 |
| NDK (Side by side) | 25.1.8937393 |
| CMake | 3.22.1 |

### 1. Abrir el proyecto

Descomprímelo y usa **File → Open** para elegir la carpeta `NeoGeoKOF`.

### 2. Instalar los componentes

En **Tools → SDK Manager**:
- **SDK Platforms:** Android 13.0 (API 33).
- **SDK Tools:** activa **Show Package Details** y marca NDK 25.1.8937393 y CMake 3.22.1.

Después usa **File → Sync Project with Gradle Files**.

### 3. Comprobar los núcleos

Deben existir estos dos archivos; si falta alguno, la compilación se detiene:

```
app/src/main/jniLibs/arm64-v8a/libfbneo_libretro_android.so
app/src/main/jniLibs/armeabi-v7a/libfbneo_libretro_android.so
```

### 4. Ejecutar en el teléfono

1. En el teléfono, toca 7 veces el **número de compilación** en Ajustes para activar las opciones de desarrollador.
2. Activa la **depuración USB**, conecta el cable y acepta el aviso.
3. Elige tu teléfono en la barra superior y pulsa **Run ▶**.

### 5. Generar el APK

Usa **Build → Build Bundle(s) / APK(s) → Build APK(s)**. Queda en:

```
app/build/outputs/apk/debug/app-debug.apk
```

Desde la terminal de Windows también puedes usar `gradlew.bat assembleDebug`.

## 🧩 Problemas comunes

| Problema | Solución |
|---|---|
| "Falta el núcleo del emulador" | Copia los archivos `.so` en `jniLibs` y vuelve a compilar. |
| "No se pudo iniciar la ROM" | Revisa la versión del romset y agrega `neogeo.zip`. |
| "Emulator is already running" | Cierra el emulador y borra los `.lock` de la carpeta del AVD, o usa tu teléfono. |
| No se escucha | Revisa **≡ → Sonido** y el volumen multimedia. |

## 📂 Estructura

| Ruta (dentro de `app/src/main`) | Contenido |
|---|---|
| `java/com/neoplayer/kof/` | Pantallas, controles, emulación, video y gestión de ROMs |
| `cpp/frontend.c` | Puente entre la app y el núcleo |
| `jniLibs/` | Núcleo FBNeo precompilado |
| `res/` | Icono y estilos |

## 👤 Autor

**Aldair** – Desarrollador de Software · [@Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software)

## ⚖️ Créditos y licencia

- Emulación: [FBNeo](https://github.com/finalburnneo/FBNeo), con licencia propia **no comercial**.
- Núcleo precompilado: [Swordfish90/LemuroidCores](https://github.com/Swordfish90/LemuroidCores).
- *Neo Geo* y *The King of Fighters* son marcas de sus respectivos propietarios. Proyecto independiente y sin fines comerciales.
