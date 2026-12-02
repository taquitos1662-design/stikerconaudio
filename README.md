# 🚀 BotStickers con Sonido
### Una versión optimizada por Broken Reality Studio

**Español** | [English](README.en.md)

Bot de WhatsApp para crear stickers a partir de imágenes, videos y audio. Compatible con Windows y Android mediante Termux.

> Desarrollado y personalizado por **Broken Reality Studio**.
>
> *Si te equivocas, no es un error, es una versión.*

---

## ✨ Características

- 🖼️ Conversión de imágenes a stickers.
- 🎥 Conversión de videos a stickers animados.
- 🔊 Stickers de video con sonido.
- ✂️ Recorte y conversión de videos.
- 📝 Stickers con texto personalizado.
- 🔗 Creación de stickers desde enlaces compatibles.
- ⚡ Procesamiento mediante FFmpeg.
- 🔄 Cola de conversiones para evitar saturaciones.
- 🛠️ Comandos de administración para el propietario.
- 💻 Compatible con Windows y Termux.

## 🔐 Seguridad y privacidad

El bot utiliza una conexión de dispositivo vinculado de WhatsApp mediante Baileys. No es una integración oficial de WhatsApp.

Antes de utilizarlo, ten en cuenta:

- Puedes inspeccionar el código fuente del proyecto.
- La sesión de WhatsApp se almacena localmente en `baileys_auth_info`.
- No compartas esa carpeta: contiene información que permite acceder a la sesión.
- La configuración del propietario se almacena en `config/owners.json`.
- Los ajustes se almacenan en `config/settings.json`.
- El uso de automatizaciones no oficiales puede provocar restricciones o bloqueos de WhatsApp.

No existe garantía de que una cuenta esté libre de bloqueos.

---

## 📱 Comandos

| Comando | Función |
|---|---|
| `#s` | Convierte una imagen o video en sticker |
| `#s "hola"` | Crea un sticker con texto |
| `#s <link>` | Crea un sticker desde un enlace compatible |
| `#s <link> completo` | Conserva el video completo |
| `#s+a` | Crea un sticker de video con sonido |
| `#s+a <link>` | Crea un sticker con sonido desde un enlace |
| `#toimg` | Convierte un sticker en imagen |
| `#tomp4` | Convierte un sticker animado en video |
| `#recortar` | Recorta un video a formato 1:1 |
| `#s-name "paquete" "autor"` | Cambia el paquete y autor de un sticker |

Puedes enviar el comando junto con el archivo o responder a un mensaje que contenga la imagen, video o audio correspondiente.

## 👑 Comandos del propietario

El propietario es el número personal configurado durante el primer inicio.

| Comando | Función |
|---|---|
| `#grupos on/off` | Activa o desactiva el bot en grupos |
| `#privado on/off` | Activa o desactiva el bot en chats privados |
| `#limite on/off` | Activa o desactiva los límites adicionales |
| `#listagrupos` | Muestra los grupos disponibles |
| `#permitir <número>` | Autoriza un grupo |
| `#quitar <número>` | Retira un grupo autorizado |
| `#paquete "nombre" "autor"` | Personaliza los stickers |
| `#paquete reset` | Restaura los valores originales |
| `#duracion` | Consulta los límites de duración |
| `#duracion <segundos>` | Cambia la duración de los stickers |
| `#duracion todos on/off` | Controla la duración para usuarios |

Los comandos del propietario solo funcionan desde el número configurado como dueño.

---

## ⚙️ Límites y rendimiento

El bot utiliza una cola de procesamiento para gestionar las conversiones.

Características:

- Hasta 3 conversiones simultáneas por defecto.
- Hasta 30 trabajos pendientes.
- Prioridad para los trabajos del propietario.
- Tiempo máximo de conversión configurable en el código.
- Limpieza de archivos temporales.
- Límites de uso para reducir la saturación.

Los límites adicionales se pueden activar mediante:

```text
#limite on
```

Para desactivarlos:

```text
#limite off
```

La velocidad depende del dispositivo donde se ejecuta el bot y de la complejidad del archivo.

---

## 🔗 Stickers desde enlaces

Se admiten enlaces compatibles de:

- TikTok
- Facebook
- X (Twitter)
- YouTube
- Instagram
- Pinterest

Algunas funciones requieren herramientas adicionales:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [Instaloader](https://instaloader.github.io/)

Estas herramientas son opcionales. Las funciones normales de stickers siguen disponibles sin ellas.

Los enlaces deben ser públicos y compatibles con las herramientas utilizadas. Respeta los derechos de autor y las condiciones de cada plataforma.

---

# 💻 Instalación en Windows

### Requisitos

- Windows 10 u 11.
- Node.js 20 o superior.
- FFmpeg.

### 1. Instalar Node.js

[Descargar Node.js](https://nodejs.org/)

### 2. Instalar FFmpeg

En PowerShell:

```powershell
winget install Gyan.FFmpeg
```

Comprueba que esté disponible:

```cmd
ffmpeg -version
```

### 3. Descargar el proyecto

Entra en:

[Broken Reality - BotStickers](https://github.com/taquitos1662-design/stikerconaudio)

Descarga el ZIP y extrae el proyecto.

### 4. Instalar dependencias

Abre CMD dentro de la carpeta del proyecto:

```cmd
npm install
```

### 5. Iniciar

```cmd
npm start
```

El bot iniciará y te permitirá configurar la conexión con WhatsApp.

### Volver a iniciar

```cmd
npm start
```

La sesión permanece guardada localmente mientras no la elimines.

---

# 📱 Instalación en Termux

### Requisitos

- Android.
- Termux.
- Conexión a Internet.

Descarga Termux desde [F-Droid](https://f-droid.org/packages/com.termux/) o su [GitHub oficial](https://github.com/termux/termux-app/releases).

### 1. Preparar Termux

```bash
pkg update -y && pkg upgrade -y
```

### 2. Instalar herramientas

```bash
pkg install -y nodejs-lts ffmpeg git python
```

### 3. Descargar el proyecto

```bash
git clone https://github.com/taquitos1662-design/stikerconaudio ~/botstickers
```

### 4. Instalar dependencias

```bash
cd ~/botstickers
npm install
```

### 5. Iniciar

```bash
bash start.sh
```

La primera vez tendrás que configurar la conexión con WhatsApp.

### Volver a iniciar

```bash
cd ~/botstickers && bash start.sh
```

---

## 🔄 Actualización

Para actualizar manualmente desde Termux:

```bash
cd ~/botstickers
git pull
npm install
bash start.sh
```

En Windows, descarga la nueva versión del repositorio y conserva por separado tus archivos de sesión y configuración.

No reemplaces ni publiques tus credenciales.

---

## 🛑 Detener el bot

### Windows

Presiona:

```text
CTRL + C
```

### Termux

Presiona:

```text
CTRL + C
```

---

## 🧹 Eliminar el bot

### Windows

1. Detén el bot.
2. Cierra la sesión desde Dispositivos vinculados en WhatsApp.
3. Elimina la carpeta del proyecto.

### Termux

Detén el bot y ejecuta:

```bash
rm -rf ~/botstickers
```

También puedes cerrar la sesión desde WhatsApp, en Dispositivos vinculados.

---

## 🏢 Créditos

**Broken Reality Studio**

Proyecto personalizado y optimizado a partir del trabajo original de [OPglobalBOT](https://github.com/opgbl/BotStickers).

Gracias a los desarrolladores y colaboradores que hicieron posible el proyecto original.

---

<sub>Broken Reality Studio · BotStickers · Proyecto independiente</sub>
"Sesión cerrada por WhatsApp". Para volver a usarlo, sigue los pasos de
"Problemas de conexión o volver a vincular" de Termux o de Windows.

Si cambias de teléfono o vuelves a vincular el bot, quita también el 
dispositivo viejo desde Dispositivos vinculados.
"# stikerconaudio"
