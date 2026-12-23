<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Icono de TokenGauge">
</p>
<h1 align="center">TokenGauge</h1>
<p align="center">Tu cuota de Claude Code y Codex en la barra de menús de tu Mac.</p>
<p align="center"><a href="README.md">English</a> &nbsp; <strong>Español</strong></p>
<p align="center">
  <a href="https://github.com/StevenACZ/TokenGauge/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/TokenGauge?label=versi%C3%B3n&color=2563eb" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-4b5563?logo=apple&logoColor=white" alt="macOS 14 o posterior">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-16a34a" alt="Licencia MIT"></a>
  <a href="https://github.com/StevenACZ/TokenGauge"><img src="https://img.shields.io/github/stars/StevenACZ/TokenGauge?label=estrellas&color=f59e0b" alt="Estrellas en GitHub"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/TokenGauge/releases/latest"><img src="https://img.shields.io/badge/Descargar_para_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Descargar para Mac"></a>
  <a href="https://tokengauge.stevenacz.com/es/"><img src="https://img.shields.io/badge/Sitio_web-4b5563?style=for-the-badge" alt="Sitio web"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="660" alt="El panel de TokenGauge con los límites de Claude, un pronóstico y el calendario de actividad">
</p>

## Funciones

- **Codex, Claude o los dos:** mira cuánto te queda de la sesión de 5 horas y de los límites semanales, y cuándo se reinician.
- **¿Te va a alcanzar?** Un pronóstico te dice si cada límite llega a su reinicio con tu ritmo actual.
- **Una barra de menús que se entiende:** porcentajes, barras o anillos, en tres tamaños, con los límites que elijas.
- **Actividad por día, semana o año:** un calendario con tus rachas, modelos y nivel de razonamiento.
- **Varias cuentas de Claude:** agrega otras sesiones de Claude Code, en esta Mac o en otra, cada una con su color.
- **Modo privado:** oculta el correo de tu cuenta antes de compartir la pantalla.
- **Inglés y español:** sigue el idioma del sistema, o eliges uno en Configuración.

Necesitas [Codex CLI](https://developers.openai.com/codex/cli/) o [Claude Code](https://code.claude.com/docs/en/quickstart) con la sesión de tu suscripción iniciada. No hacen falta los dos.

## Instalación

Necesitas una Mac con Apple Silicon (M1 o posterior) y macOS 14 o posterior.

**Descarga:** baja el DMG de la [última versión](https://github.com/StevenACZ/TokenGauge/releases/latest), ábrelo y arrastra TokenGauge a Aplicaciones. Está firmado y notarizado.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask tokengauge
```

TokenGauge busca versiones nuevas en GitHub una vez al día. Las instalas con un clic y puedes apagar la búsqueda en Configuración.

## Permisos

- **Llavero:** macOS puede preguntarte una vez para que TokenGauge lea la sesión de Claude Code que ya tienes.
- **Red local:** solo si agregas una cuenta de Claude que vive en otra Mac.
- Nunca pide Accesibilidad, Grabación de pantalla, Automatización ni Acceso total al disco.

## Privacidad

Sin analíticas y sin servidores propios. TokenGauge lee números, fechas y nombres de modelos de tu actividad local, nunca tus mensajes ni las respuestas. Las consultas de cuota van a tu proveedor y la búsqueda de versiones va a GitHub. Más detalle en [datos y privacidad](docs/data-and-privacy.md) (en inglés).

## Compilar desde el código

Necesitas Swift 6.2 o posterior.

```sh
git clone https://github.com/StevenACZ/TokenGauge.git
cd TokenGauge
make ci-check
make stage
```

`make install-dev` instala una copia firmada en `/Applications` y necesita una identidad Apple Development.

## Más información

- [Guía completa: vistas, números y varias cuentas de Claude](docs/guide.md) (en inglés)
- [Datos y privacidad](docs/data-and-privacy.md) (en inglés)
- [Guía de publicación](docs/RELEASING.md) (en inglés)
- [Cambios](CHANGELOG.md), [contribuir](CONTRIBUTING.md) y [seguridad](SECURITY.md) (en inglés)

## Licencia

[MIT](LICENSE)

TokenGauge es un proyecto independiente, sin relación con OpenAI ni Anthropic. Los nombres y marcas pertenecen a sus dueños. Los avisos de Sparkle están en [docs/licenses](docs/licenses).
