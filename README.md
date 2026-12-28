<div align="center">

<img src="assets/icon-192.png" alt="Repro Audiolibros" width="84" height="84" />

# Repro Audiolibros

### Convierte tus archivos PDF y EPUB en audiolibros locales con voz nativa y lectura corrida.

Importa tus libros en formato **PDF** o **EPUB**, conserva portadas e índices de capítulos automáticamente, escucha con **voz nativa de Android** sin depender de la nube y retoma siempre en el punto exacto donde lo dejaste.

<br/>

<a href="https://github.com/fexpositog-lab/repro-audiolibros-releases/releases/latest/download/repro-audiolibros.apk">
  <img src="assets/btn-download-android.svg" alt="Descargar Repro Audiolibros APK para Android" width="340" />
</a>

<br/>

<a href="https://github.com/fexpositog-lab/repro-audiolibros-releases">
  <img src="assets/btn-star.svg" alt="¿Te gusta? Deja una estrella en GitHub" width="210" />
</a>

<br/>

Android 8+ &nbsp;·&nbsp; PDF y EPUB &nbsp;·&nbsp; 100% Local y Offline &nbsp;·&nbsp; Sin cuentas ni anuncios

<a href="#capturas">Capturas</a> &nbsp;·&nbsp; <a href="#caracteristicas">Características</a> &nbsp;·&nbsp; <a href="#instalacion">Instalación APK</a> &nbsp;·&nbsp; <a href="#privacidad">Privacidad</a> &nbsp;·&nbsp; <a href="https://github.com/fexpositog-lab/repro-audiolibros-releases/releases">Versiones</a>

<br/>

<a href="https://github.com/fexpositog-lab/repro-audiolibros-releases/stargazers">
  <img src="https://img.shields.io/github/stars/fexpositog-lab/repro-audiolibros-releases?style=flat&logo=github&label=Star&color=FFD60A&labelColor=1F2937" alt="GitHub Stars" />
</a>
<a href="https://github.com/fexpositog-lab/repro-audiolibros-releases/releases">
  <img src="https://img.shields.io/github/downloads/fexpositog-lab/repro-audiolibros-releases/total?style=flat&label=downloads&color=22C55E&labelColor=1F2937" alt="Total Downloads" />
</a>
<a href="https://github.com/fexpositog-lab/repro-audiolibros-releases/releases/latest">
  <img src="https://img.shields.io/github/v/release/fexpositog-lab/repro-audiolibros-releases?style=flat&label=version&color=FB923C&labelColor=1F2937" alt="Latest Release" />
</a>

<img src="https://img.shields.io/badge/Android-8%2B-3DDC84?style=flat&logo=android&logoColor=white&labelColor=1F2937" alt="Android 8+" />
<img src="https://img.shields.io/badge/Formatos-PDF_%26_EPUB-38BDF8?style=flat&labelColor=1F2937" alt="Formatos PDF y EPUB" />
<img src="https://img.shields.io/badge/Privacidad-IndexedDB_Local-64748B?style=flat&labelColor=1F2937" alt="Privacidad IndexedDB Local" />

</div>

---

<a id="capturas"></a>
## Capturas de pantalla

<div align="center">

| Biblioteca e importación | Reproductor táctil |
| :---: | :---: |
| <img src="assets/screenshots/01-biblioteca.jpg" alt="Biblioteca e importación" width="240" /> | <img src="assets/screenshots/02-reproductor.jpg" alt="Reproductor táctil" width="240" /> |

| Lectura continua | Ajustes y actualizaciones |
| :---: | :---: |
| <img src="assets/screenshots/03-lectura.jpg" alt="Lectura continua" width="240" /> | <img src="assets/screenshots/04-ajustes.jpg" alt="Ajustes y actualizaciones" width="240" /> |

</div>

---

<a id="instalacion"></a>
## Instalación en Android (APK)

1. Pulsa el botón **Descargar para Android APK** de arriba (o ve a la [última release](https://github.com/fexpositog-lab/repro-audiolibros-releases/releases/latest)).
2. Abre el archivo `repro-audiolibros.apk` descargado desde tu navegador o gestor de archivos.
3. Si Android lo solicita, activa *Permitir instalar aplicaciones de fuentes desconocidas* para tu navegador.
4. La aplicación incluye un **comprobador automático de actualizaciones** en cada apertura (cuando hay conexión) y un banner no invasivo con acceso directo a *Ajustes* para mantenerla siempre al día.

---

<a id="caracteristicas"></a>
## Características principales

### Biblioteca, PDF y EPUB
- **Importación local directa:** Carga libros **PDF** y **EPUB** directamente desde tu dispositivo en segundos, con metadatos, portadas automáticas (incluyendo renderizado de la página 1 en PDF) y progreso visual por libro.
- **Detección inteligente de capítulos:** Respeta el índice ToC y el *spine* en EPUB, divide múltiples capítulos dentro de un mismo XHTML mediante anclas `#fragment`, usa encabezados como respaldo y excluye el índice de navegación del flujo de lectura.
- **Limpieza opcional de ruido en PDF:** Filtra automáticamente encabezados repetidos, pies de página y números de página para una narración mucho más fluida.

### Reproductor táctil y voz nativa
- **Voz nativa de Android:** Reproducción integrada directamente en el sistema sin necesidad de configurar servidores externos ni depender de claves API.
- **Reproducción continua nativa en segundo plano:** Cola TTS nativa por capítulo dentro del servicio Android en primer plano (`mediaPlayback` + `WakeLock`), evitando pausas o cortes con la pantalla apagada y con reintento automático y salto al siguiente capítulo.
- **Notificación multimedia persistente y controles Bluetooth:** Tarjeta multimedia en la barra de notificaciones y pantalla de bloqueo con portada, título, capítulo/párrafo y botones *Anterior*, *Reproducir/Pausar*, *Siguiente* y *Cerrar (`✕`)*, además de control completo desde auriculares Bluetooth (AVRCP).
- **Barra de progreso táctil:** Desliza o toca para saltar grandes tramos del libro con vista previa en vivo de tiempo transcurrido, duración total, capítulo y párrafo destino.
- **Velocidades ampliadas:** Selector rápido con velocidades de `0.75×` a `2×`, incluyendo **`1.3×`** y **`1.4×`**.
- **Audio cuidado al detalle:** Pausas naturales («respiración»), diferenciación opcional de citas, diálogos y notas al pie, diccionario local de pronunciación, filtro DSP ligero, sonido ambiente local y *Sleep Timer*.

### Lectura corrida, Modo Coche y temas
- **Lectura continua:** Vista tipo ebook sin tarjetas entre párrafos para deslizar cómodamente con el dedo, con botón estático *«← Ir a Biblioteca»*, marcadores y sincronización con el párrafo actual.
- **Modo Coche:** Interfaz simplificada de alto contraste con botones grandes, gestos táctiles y pantalla activa (*Wake Lock*).
- **Navegación en 4 pestañas:** Barra inferior fija (*Biblioteca*, *Reproductor*, *Lectura* y *Ajustes*), selector de tema **Auto / Día / Noche** arriba a la derecha y acción **«Atrás»** inteligente (1ª pulsación vuelve a Biblioteca; 2ª seguida cierra la app si no hay reproducción en segundo plano o minimiza si sigue reproduciendo).

### Actualizador y copias locales
- **Actualización automática en cada apertura:** Si hay conexión, comprueba silenciosamente si existe una nueva release en GitHub y muestra un aviso flotante no invasivo (*«Ir a Ajustes»* o cerrar con `✕`), además del indicador de estado en la pestaña *Ajustes*.
- **Descarga segura e integrada:** Verificación de origen oficial y hash **SHA-256** antes de abrir el instalador de Android.
- **Portabilidad local:** Exporta e importa copias de seguridad `.json` con progreso, marcadores, reglas de pronunciación y preferencias almacenadas en **IndexedDB**.

---

<a id="privacidad"></a>
## Privacidad y almacenamiento local

- **100% local en tu dispositivo:** Libros, portadas, capítulos, progreso, marcadores, diccionario de pronunciación y ajustes se guardan exclusivamente en **IndexedDB**, sin cuentas, sin nube y sin telemetría.
- **Sin claves ni URLs privadas:** No requiere registro ni envía el contenido de tus libros a servidores externos.
- **Diccionario no destructivo:** Las reglas de pronunciación transforman únicamente el texto enviado al motor de voz, nunca el texto mostrado en pantalla.
- **Seguridad en el renderizado:** Todo texto procedente de PDF o EPUB se sanitiza antes de insertarse en la interfaz.

---

## Autor y soporte

Desarrollado por **Paco Expósito**.

Si te resulta útil **Repro Audiolibros** y quieres apoyar su desarrollo continuo:
[Invitar a un café en Ko-fi](https://ko-fi.com/fexpositog)
