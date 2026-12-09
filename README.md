<div align="center">

# 🟢 OSINT Terminal

### Reconocimiento de fuentes abiertas desde una interfaz inspirada en una terminal

[![Versión](https://img.shields.io/badge/versión-2.1.0-00cc33?style=for-the-badge)](https://github.com/KevPatterson/OSINT_Terminal_App)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-00e5ff?style=for-the-badge)](#-licencia)

**Una interfaz unificada para realizar consultas OSINT sobre nombres de usuario, dominios y direcciones IP, además de generar búsquedas avanzadas con Google Dorks.**

[Inicio rápido](#-inicio-rápido) ·
[Funciones](#-funciones) ·
[Fuentes de información](#-fuentes-de-información) ·
[Privacidad](#-privacidad-y-alcance) ·
[Uso responsable](#-uso-responsable)

</div>

---

## Descripción general

OSINT Terminal es una aplicación web de reconocimiento mediante fuentes abiertas (*Open Source Intelligence*). Presenta los resultados en una interfaz de terminal con etapas de progreso, paneles de resultados, historial local y accesos a herramientas externas.

La aplicación consulta directamente servicios públicos desde el navegador. No requiere desplegar un backend propio ni configurar una base de datos central para utilizar sus funciones principales.

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3>⌨️ Interfaz de terminal</h3>
<p>Consultas por modos, progreso visual y resultados organizados para facilitar la lectura.</p>
</td>
<td width="50%" valign="top">
<h3>🔎 Varias fuentes</h3>
<p>Combina información de servicios públicos como GitHub, Hacker News, crt.sh e ip-api.com.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🗂️ Historial local</h3>
<p>Guarda hasta 100 consultas recientes en el almacenamiento local del navegador para volver a revisarlas.</p>
</td>
<td width="50%" valign="top">
<h3>🧰 Herramientas adicionales</h3>
<p>Incluye accesos directos a servicios externos para ampliar una investigación.</p>
</td>
</tr>
</table>

## Funciones

### Modos de reconocimiento

| Modo | Información consultada |
|---|---|
| **USERNAME** | Perfil público de GitHub, repositorios, organizaciones y datos de usuario de Hacker News |
| **DOMAIN** | Registros de transparencia de certificados y datos de geolocalización y red asociados al dominio |
| **IP ADDRESS** | Datos de geolocalización aproximada, ISP, ASN, DNS inverso e indicadores de proxy, hosting o conexión móvil cuando están disponibles |
| **DORKS** | Generación de consultas Google Dorks organizadas en diez categorías |

### Herramientas incorporadas

- Historial de consultas con búsqueda, filtrado y opción de repetir análisis.
- Panel de accesos a herramientas OSINT externas.
- Generador de consultas con opciones para copiarlas o abrirlas en Google.
- Indicadores de progreso por etapas.
- Interfaz adaptable a escritorio y dispositivos móviles.
- Gestión de errores cuando una fuente no responde o limita las consultas.

### Categorías de Google Dorks

El generador agrupa plantillas de consulta en diez categorías:

<table width="100%">
<tr>
<td width="50%" valign="top">

- Archivos expuestos
- Páginas de inicio de sesión
- Directorios sensibles
- Archivos de configuración
- Búsqueda de correos electrónicos

</td>
<td width="50%" valign="top">

- Subdominios
- Perfiles en redes sociales
- Cámaras y dispositivos IoT
- Información sensible
- Pastebin y posibles filtraciones

</td>
</tr>
</table>

Las consultas generadas son búsquedas para motores externos. No acceden por sí mismas a archivos privados ni demuestran que la información encontrada sea vulnerable.

### Herramientas externas enlazadas

La aplicación ofrece accesos directos a servicios como:

<table width="100%">
<tr>
<td width="50%" valign="top">

- [Shodan](https://www.shodan.io/)
- [VirusTotal](https://www.virustotal.com/)
- [URLScan.io](https://urlscan.io/)
- [SecurityTrails](https://securitytrails.com/)
- [DNSDumpster](https://dnsdumpster.com/)
- [Have I Been Pwned](https://haveibeenpwned.com/)

</td>
<td width="50%" valign="top">

- [Wayback Machine](https://web.archive.org/)
- [Hunter.io](https://hunter.io/)
- [IntelX](https://intelx.io/)
- [Censys](https://search.censys.io/)
- [OSINT Framework](https://osintframework.com/)
- [BGP Toolkit](https://bgp.he.net/)

</td>
</tr>
</table>

Estos enlaces abren los servicios correspondientes. No significan que todas sus funciones estén integradas dentro de OSINT Terminal ni que sus consultas sean gratuitas o estén disponibles sin cuenta.

## Fuentes de información

| Fuente | Uso dentro de la aplicación |
|---|---|
| [GitHub REST API](https://docs.github.com/en/rest) | Consulta perfiles, repositorios y organizaciones públicas |
| [Hacker News API](https://github.com/HackerNews/API) | Recupera información pública de usuarios |
| [crt.sh](https://crt.sh/) | Consulta registros públicos de Certificate Transparency |
| [ip-api.com](https://ip-api.com/) | Obtiene datos de geolocalización aproximada y red para dominios e IP |

La disponibilidad, los límites de consulta, los campos devueltos y las políticas de cada fuente dependen del proveedor y pueden cambiar. Los fallos o límites de terceros pueden provocar resultados parciales.

## Tecnologías

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3>Aplicación</h3>

- **React 19**
- **JavaScript**
- **Vite 7**
- **Tailwind CSS 3**
- React Router
</td>
<td width="50%" valign="top">
<h3>Interfaz y componentes</h3>

- Radix UI
- Lucide React
- React Hook Form
- Zod
- class-variance-authority
- Embla Carousel
</td>
</tr>
</table>

<p align="center">
<img src="https://skillicons.dev/icons?i=react,vite,js,tailwind,html,css&perline=6" alt="Tecnologías principales de OSINT Terminal" />
</p>

## 🚀 Inicio rápido

### Requisitos previos

- Node.js **20.19+** o **22.12+**.
- npm.
- Git.

La versión de Node.js requerida corresponde a la compatibilidad de Vite 7. Consulta la [documentación oficial de Vite](https://v7.vite.dev/guide/migration).

### Instalación

~~~bash
# 1. Clonar el repositorio
git clone https://github.com/KevPatterson/OSINT_Terminal_App.git

# 2. Entrar en el proyecto
cd OSINT_Terminal_App

# 3. Instalar dependencias
npm install

# 4. Iniciar el servidor de desarrollo
npm run dev
~~~

Abre en el navegador:

~~~text
http://localhost:4028
~~~

El puerto `4028` está definido en la configuración de Vite y se utiliza en modo estricto.

### Scripts disponibles

~~~bash
# Servidor de desarrollo
npm run dev

# Compilación para producción
npm run build

# Revisar el build localmente
npm run preview

# Analizar el código con ESLint
npm run lint
~~~

El resultado de producción se genera en la carpeta `dist/`.

## Cómo utilizarlo

1. Selecciona uno de los modos disponibles: **USERNAME**, **DOMAIN**, **IP ADDRESS** o **DORKS**.
2. Introduce el identificador, dominio, dirección IP o término correspondiente.
3. Ejecuta la consulta desde el botón de análisis o mediante la tecla Enter.
4. Revisa las etapas del proceso y los resultados mostrados.
5. Consulta el historial o continúa la investigación mediante las herramientas externas.

### Ejemplos de entrada

| Modo | Ejemplo |
|---|---|
| USERNAME | `torvalds` |
| DOMAIN | `example.com` |
| IP ADDRESS | `8.8.8.8` |
| DORKS | Un dominio o término que quieras utilizar como objetivo de búsqueda |

Los ejemplos son ilustrativos. El volumen y detalle de los resultados dependen de la información pública disponible y de las respuestas de los servicios consultados.

## Estructura del proyecto

~~~text
OSINT_Terminal_App/
├── public/                  # Recursos estáticos
├── src/
│   ├── components/          # Componentes compartidos
│   │   └── ui/              # Terminal, historial, Dorks y resultados
│   ├── pages/               # Vistas de la aplicación
│   ├── styles/              # Estilos globales y Tailwind
│   ├── utils/               # Utilidades
│   ├── App.jsx
│   ├── Routes.jsx
│   └── index.jsx
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
~~~

## Privacidad y alcance

OSINT Terminal no incorpora un backend propio para las consultas principales. El navegador realiza solicitudes a los proveedores externos indicados en la sección de fuentes de información.

Ten en cuenta lo siguiente:

- El nombre de usuario, dominio o dirección IP consultados se envían al servicio externo correspondiente.
- El historial de consultas se conserva en el almacenamiento local del navegador mediante `localStorage`.
- La aplicación conserva como máximo las últimas 100 consultas en ese historial.
- El historial no equivale a una base de datos sincronizada ni se comparte automáticamente entre dispositivos.
- La disponibilidad de los resultados depende de los servicios externos y de sus políticas.
- No introduzcas información privada, credenciales, datos personales sensibles ni objetivos cuya consulta no estés autorizado a realizar.

## Uso responsable

Esta herramienta está diseñada para aprendizaje, investigación y reconocimiento de información pública.

- Utiliza los datos obtenidos de forma legal y respetando la privacidad de terceros.
- Comprueba la legitimidad y el alcance de cada investigación.
- No interpretes la geolocalización IP como una ubicación física exacta.
- Verifica la información con fuentes adicionales antes de tomar decisiones.
- Respeta las condiciones de uso y los límites de los servicios consultados.

OSINT Terminal organiza información pública; no garantiza que los resultados sean completos, actuales o concluyentes.

## Contribuciones

Las mejoras, correcciones y sugerencias son bienvenidas.

1. Crea un fork del repositorio.
2. Abre una rama para tu contribución.
3. Implementa y prueba los cambios.
4. Actualiza la documentación cuando sea necesario.
5. Envía un Pull Request describiendo claramente la mejora.

Para reportar errores o proponer funcionalidades, utiliza [GitHub Issues](https://github.com/KevPatterson/OSINT_Terminal_App/issues).

## Licencia

El README anterior declaraba la licencia MIT e incluía su texto completo. Sin embargo, en la estructura actual de la rama principal no aparece un archivo independiente `LICENSE`. Se conserva aquí el texto de la licencia declarado por el proyecto; se recomienda añadir el archivo independiente para que GitHub pueda identificarla de forma estándar.

~~~text
MIT License

Copyright (c) 2024 OSINT Terminal

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

---

<div align="center">

**Desarrollado por [Kevin Reinaldo Patterson Forján](https://github.com/KevPatterson)**

[Repositorio](https://github.com/KevPatterson/OSINT_Terminal_App) ·
[Issues](https://github.com/KevPatterson/OSINT_Terminal_App/issues) ·
[Perfil de GitHub](https://github.com/KevPatterson)

**⭐ Si te resulta útil, puedes apoyar el proyecto con una estrella.**

</div>
