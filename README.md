<div align="center">
  <img src="icon.svg" alt="Our Free Model — Plugin de modelos gratuitos para DeepSeek Harness" width="120">

# dsh-our-free-model

**Español** | [简体中文](README.md) | [English](README_EN.md)

  <img alt="Licencia" src="https://img.shields.io/badge/license-MIT-263146?style=flat-square">
  <img alt="Cero dependencias" src="https://img.shields.io/badge/dependencies-zero-4b6fff?style=flat-square">
  <img alt="Sin paso de compilación" src="https://img.shields.io/badge/build%20step-none-7da1de?style=flat-square">
  <img alt="Núcleo compatible" src="https://img.shields.io/badge/dsh-0.1.5--0.2.2--rc.5-2f6f4f?style=flat-square">
  <img alt="Estado" src="https://img.shields.io/badge/status-beta-f0a441?style=flat-square">
  <br>
  <a href="https://trendshift.io/repositories/261203"><img alt="GITHUB TRENDING N.º 1, repositorio del día" src="docs/images/trendshift-daily-laurel-gold.svg" width="250" height="55"></a>
  <a href="https://trendshift.io/weekly?language=JavaScript"><img alt="Trendshift JavaScript N.º 1 semanal (2026-10-05 a 2026-10-11, en actualización)" src="docs/images/trendshift-weekly-2026-10-11-first-gold.svg" width="250" height="55"></a>
  <br>
  <sub>Trendshift JavaScript N.º 1 semanal · 2026-10-05 a 2026-10-11 · En actualización hasta el 2026-10-11</sub>

</div>

<div align="center">

> Instala el plugin en dsh para usar el carril gratuito sin iniciar sesión, crear una cuenta ni introducir una API Key.
>
> *Install the plugin in dsh to use the free lane without signing in, creating an account, or entering an API key.*
>
> La lista de modelos se actualiza según el proveedor original (upstream), la disponibilidad se mide en tiempo real desde **la salida de red de tu propia máquina**, la intensidad de razonamiento envía un presupuesto real de tokens en lugar de solo prompts, e incluye además un puerto de reenvío local compatible con OpenAI.
>
> Montaje puro como plugin: sin modificar el núcleo, sin paso de compilación y con cero dependencias.

</div>

---

## Índice

| Primeros pasos | Funciones | Desarrollo y comunidad |
| :--- | :--- | :--- |
| [Descarga](#descarga)<br />[Qué es esto](#qué-es-esto)<br />[Capacidades principales](#capacidades-principales)<br />[Inicio rápido](#inicio-rápido)<br />[De dónde vienen los modelos](#de-dónde-vienen-los-modelos) | [Interfaz](#interfaz)<br />[Detalles de funciones](docs/features.md)<br />[Límites conocidos](#límites-conocidos)<br />[Red y privacidad](#red-y-privacidad) | [Desarrollo y contribuciones](#desarrollo-y-contribuciones)<br />[Colaboradores](#colaboradores)<br />[Índice de documentación](docs/README.md)<br />[Licencia](#licencia)<br />[Agradecimientos](docs/acknowledgements.md)<br />[Tendencia de Stars](#tendencia-de-stars) |

## Descarga

<div align="center">

### ⬇️ [**Versión de escritorio para Windows + Paquete de instalación del plugin**](https://github.com/Ebony-Vinyl/dsh-our-free-model/releases/latest)

**Última versión publicada tanto del plugin como de la app de escritorio, con archivos de suma de verificación (checksum)**

<a href="https://github.com/Ebony-Vinyl/dsh-our-free-model/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/Ebony-Vinyl/dsh-our-free-model?sort=semver&label=release&color=2f6f4f&style=for-the-badge"></a> <a href="https://github.com/Ebony-Vinyl/dsh-our-free-model/releases/latest"><img alt="Escritorio Windows" src="https://img.shields.io/github/v/release/Ebony-Vinyl/dsh-our-free-model?sort=semver&label=windows&color=4b6fff&style=for-the-badge"></a> <a href="https://www.npmjs.com/package/@ebony-vinyl/dsh-our-free-model"><img alt="npm" src="https://img.shields.io/npm/v/@ebony-vinyl/dsh-our-free-model?label=npm&color=cb3837&style=for-the-badge"></a>

| Artefacto | Descripción | Descarga |
| :--- | :--- | :--- |
| **Escritorio Windows** | `Our.Free.Model_<versión>_x64-setup.exe`, incluye entorno de ejecución, instalar y listo | [Descargar](https://github.com/Ebony-Vinyl/dsh-our-free-model/releases/latest) |
| **Paquete del plugin** | `dsh-our-free-model-<versión>.tgz`, para instalar en una instancia existente de dsh | [Descargar](https://github.com/Ebony-Vinyl/dsh-our-free-model/releases/latest) |
| **Compilación comunitaria macOS** | `Our.Free.Model_<versión>_aarch64.dmg`, Apple Silicon, sin firmar | [Ver](https://github.com/Ebony-Vinyl/dsh-our-free-model/releases?q=-macos-unofficial) |

</div>

> shields.io lee el número de versión en tiempo real desde el último Release, por lo que **esta sección no requiere edición tras publicar una versión**. El paquete de macOS se publica por separado bajo el release `-macos-unofficial`; en el primer arranque requiere permitir la ejecución en Gatekeeper (consulta las [instrucciones de instalación](docs/install.md#桌面安装包macos社区构建)).

## Qué es esto

`dsh-our-free-model` es un plugin proveedor de modelos para DeepSeek Harness (`dsh`). Tras instalarlo, aparecerán varios grupos adicionales de modelos en el selector del cuadro de entrada; entre ellos, el carril gratuito no requiere cuenta, API Key ni cuotas de respaldo.

El plugin funciona mediante montaje puro: no altera el núcleo de dsh, no tiene paso de compilación y carece de dependencias en tiempo de ejecución. La lista de modelos se consulta directamente desde los proveedores originales (upstream) en cada actualización y su disponibilidad se verifica en tiempo real desde la red local, sin almacenar instantáneas estáticas dentro del plugin.

Además del carril gratuito, en el mismo selector pueden integrarse modelos de tus propias cuentas, modelos con tus propias API Keys y cadenas de respaldo (fallback) que los conectan entre sí. Las trece páginas de configuración, la pasarela local (gateway) y el panel de consumo están integrados dentro del propio plugin, sin necesidad de instalar servicios externos.

## Capacidades principales

| Qué quieres hacer | Cómo lo resuelve OFM |
| :--- | :--- |
| Chatear directamente sin API Key | El carril gratuito conecta directamente con la pasarela sin contraseña de OpenCode y el grupo gratuito de Kilo pasa por su pasarela pública; ninguno requiere cuenta |
| Usar el saldo de tus cuentas existentes | Diez canales de cuenta listos para usar: LobsterAI, Qoder, Qoder China, TRAE, Cline, Loomy, Raccoon, MiniMax Code, ZCode y Gemini |
| Usar tus propias API Keys | Canal agregador con 77 proveedores integrados; al introducir tu Key, aparecen en la misma lista con formato `provider/model` |
| Controlar el gasto en razonamiento | Los modelos con selector de niveles envían `reasoning_effort` tal cual; el resto usa escalones de presupuesto con límites reales de tokens |
| Reutilizar desde otras herramientas locales | La pasarela local ofrece tres protocolos de red: Chat Completions, Responses y Anthropic Messages |
| Ahorrar tokens en salidas de herramientas | Reescribe `tool_result` in situ antes de enviar la petición; un `git diff` de 40 KB puede reducirse cerca de un 90 % |
| Respaldo automático en cadena | Encadena varios modelos como `combo:<nombre>`; si falla antes de emitir texto, salta silenciosamente al siguiente eslabón |
| Ver cuánto has consumido | Panel local: mapa de calor de tokens, curva acumulada, velocidad de salida y latencia del primer token (TTFT) |
| Instalar plugins de la comunidad | Centro de plugins para gestionar canales, mejoras y páginas con índice firmado y aislamiento en Worker |
| Actualizar sin reinstalar | Actualización en un clic desde ajustes: descarga, verificación, respaldo, reemplazo y recarga en caliente dentro de la app, con reversión automática si falla |

## Inicio rápido

### Instalar en dsh (recomendado)

Añade este repositorio desde el gestor de plugins de dsh o ejecuta por línea de comandos:

```bash
dsh plugin --profile web add /ruta-absoluta/dsh-our-free-model
