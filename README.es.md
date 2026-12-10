<div align="center">

<img src="wwwroot/icon.png" alt="Logo de LLM Tuner" width="96" />

# llm-tuner-web-site

**Sitio web bilingüe en Blazor WebAssembly de documentación y muestrario para `llm-tuner`.**

[![.NET 10.0](https://img.shields.io/badge/.NET-10.0-00e5ff)](llm-tuner-web-site.csproj) [![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-0f1722)](llm-tuner-web-site.csproj) [![Docs: v0.6.1](https://img.shields.io/badge/Docs-v0.6.1-00e5ff)](Layout/MainLayout.razor) [![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-0f1722)](LICENSE)

[English](README.md) · [Español](README.es.md)

</div>

`llm-tuner-web-site` es la aplicación web estática de documentación y muestrario para la CLI y la aplicación de escritorio de [`llm-tuner`](https://github.com/ronald32acunadev/llmtuner) (documentando actualmente `v0.6.1`). Ofrece a usuarios de LLMs locales una referencia rápida sin backend con cambio de idioma inglés/español en vivo, generador interactivo de comandos CLI, comparador de perfiles de carga, guía de servidor remoto y recorridos pantalla por pantalla desplegados en Firebase Hosting.

## Tabla de Contenidos

- [Arquitectura y Pila Tecnológica](#arquitectura-y-pila-tecnológica)
- [Requisitos Previos](#requisitos-previos)
- [Configuración de Desarrollo Local](#configuración-de-desarrollo-local)
- [Páginas y Flujos Principales](#páginas-y-flujos-principales)
- [Compilación y Despliegue](#compilación-y-despliegue)
- [Solución de Problemas y Contribuciones](#solución-de-problemas-y-contribuciones)
- [Licencia](#licencia)

## Arquitectura y Pila Tecnológica

El sitio es una SPA cliente en .NET 10 Blazor WebAssembly compilada a archivos estáticos, sin servidor backend, base de datos ni llamadas a APIs en tiempo de ejecución. El contenido bilingüe (`en` / `es`) y el estado reactivo de idioma viven en [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs), respaldados por los modelos de [`Models/SiteModels.cs`](Models/SiteModels.cs) y renderizados mediante páginas Razor enrutadas y componentes reutilizables.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#0f1722", "primaryTextColor": "#e2e8f0", "primaryBorderColor": "#00e5ff", "lineColor": "#00e5ff"}}}%%
flowchart LR
  Browser["Navegador (Blazor WASM)"] --> Router["App.razor + MainLayout"]
  Router --> Pages["Pages/*.razor"]
  Pages --> Components["DocsLayout, CommandBuilder, ProfileComparator"]
  Pages --> Data["DocumentationDataService (EN/ES)"]
  Components --> Data
  Components --> Interop["ClipboardService -> site.js"]
  Publish["dotnet publish -c Release"] --> Hosting["Firebase Hosting (Reescritura SPA)"]
  Hosting --> Browser
```

### Pila Tecnológica

| Capa | Tecnología | Fuente |
| :--- | :--- | :--- |
| Framework | .NET 10 (`net10.0`), Blazor WebAssembly (`10.0.12`) | [`llm-tuner-web-site.csproj`](llm-tuner-web-site.csproj) |
| Datos y Estado | Servicios scoped `DocumentationDataService`, `ClipboardService`, `ThemeService` | [`Program.cs`](Program.cs), [`Models/SiteModels.cs`](Models/SiteModels.cs) |
| Estilos | Tokens de diseño en modo oscuro (`:root`) y CSS de componentes | [`wwwroot/css/site.css`](wwwroot/css/site.css), [`wwwroot/css/app.css`](wwwroot/css/app.css) |
| Iconos y Tipografía | Line Awesome 1.3.0, fuentes Ubuntu e IBM Plex | [`wwwroot/index.html`](wwwroot/index.html) |
| Interop del Navegador | Helpers `window.llmTuner` para portapapeles y tema | [`wwwroot/js/site.js`](wwwroot/js/site.js) |
| Hosting | Firebase Hosting (proyecto `llm-tuner-b9184`) | [`firebase.json`](firebase.json), [`.firebaserc`](.firebaserc) |

### Estructura del Proyecto

```text
llm-tuner-web-site/
├── App.razor                          # Enrutador Blazor, MainLayout por defecto y fallback NotFound
├── Program.cs                         # Host WebAssembly y registro de servicios scoped
├── _Imports.razor                     # Directivas @using compartidas para Razor
├── llm-tuner-web-site.csproj          # Manifiesto de proyecto .NET 10 Blazor WebAssembly
├── firebase.json                      # Directorio público de Firebase Hosting y reescritura SPA
├── .firebaserc                        # Alias por defecto del proyecto Firebase (llm-tuner-b9184)
├── LICENSE                            # Licencia MIT
├── Layout/
│   └── MainLayout.razor               # Barra superior fija (insignia v0.6.1, selector EN/ES) y pie
├── Models/
│   └── SiteModels.cs                  # Modelos para comandos, perfiles, modos y secciones de docs
├── Pages/
│   ├── Home.razor                     # Portada (/ y /overview) con pestañas de instalación y métricas
│   ├── WhatIsIt.razor                 # Capacidades principales y pilares técnicos (/what)
│   ├── Showcase.razor                 # Recorrido de capturas de CLI y escritorio (/showcase)
│   ├── Commands.razor                 # Referencia de CLI, escritorio y servidor remoto (/commands)
│   ├── Profiles.razor                 # Documentación y comparador de perfiles (/profiles)
│   ├── Architecture.razor             # Cálculo GGUF/VRAM, rutas por SO y seguridad (/architecture)
│   └── NotFound.razor                 # Página de respaldo (/not-found)
├── Components/
│   ├── DocsLayout.razor               # Layout con barra lateral y secciones ancladas para documentación
│   ├── CommandBuilder.razor           # Generador interactivo de comandos CLI con soporte --server
│   ├── ProfileComparator.razor        # Comparativa lado a lado de perfiles speed / balanced / quality
│   ├── CopyButton.razor               # Botón de copiado al portapapeles en un clic
│   ├── LanguageToggle.razor           # Selector de idioma EN / ES en vivo
│   └── ThemeToggle.razor              # Componente de cambio de tema respaldado por ThemeService
├── Services/
│   ├── DocumentationDataService.cs    # Contenido bilingüe de documentación y estado de idioma
│   ├── ClipboardService.cs            # Envoltorio JS interop para navigator.clipboard
│   └── ThemeService.cs                # Envoltorio JS interop para estado de tema en localStorage
├── Properties/
│   └── launchSettings.json            # Perfiles locales http (5299) y https (7154)
├── docs/
│   └── userstories/                   # Especificaciones de funcionalidades y criterios de aceptación
└── wwwroot/
    ├── index.html                     # Página host estática, fuentes, Line Awesome y scripts
    ├── icon.png                       # Logo y favicon de la aplicación (PNG 512x512)
    ├── css/                           # Tokens de diseño (site.css) y estilos de componentes (app.css)
    ├── js/site.js                     # Helpers de interoperabilidad window.llmTuner
    └── screenshots/                   # 15 capturas reales: 8 de CLI y 7 de escritorio
```

## Requisitos Previos

| Requisito | Versión / Detalles | Necesario Para |
| :--- | :--- | :--- |
| [SDK de .NET](https://dotnet.microsoft.com/download) | `.NET 10.0` (`net10.0`) | Desarrollo local, compilación y publicación |
| [Firebase CLI](https://firebase.google.com/docs/cli) | `firebase-tools` autenticado en `llm-tuner-b9184` | Despliegue en Firebase Hosting (opcional) |

> [!NOTE]
> Esta es una aplicación Blazor WebAssembly estática del lado del cliente. No requiere archivos `.env`, claves de API ni servicios backend para ejecutarse en local; `ASPNETCORE_ENVIRONMENT=Development` ya está configurado en [`Properties/launchSettings.json`](Properties/launchSettings.json).

## Configuración de Desarrollo Local

Clona el repositorio, compila el proyecto e inicia el servidor de desarrollo local con recarga en caliente:

```bash
git clone https://github.com/ronald32acunadev/llm-tuner-web-site.git
cd llm-tuner-web-site
dotnet build
dotnet watch --launch-profile http
```

### Perfiles de Ejecución

| Perfil | Comando | URL Local |
| :--- | :--- | :--- |
| `http` | `dotnet watch --launch-profile http` | `http://localhost:5299` |
| `https` | `dotnet watch --launch-profile https` | `https://localhost:7154` (también escucha en `http://localhost:5299`) |

## Páginas y Flujos Principales

### Vistas Enrutadas

| Ruta | Componente | Propósito |
| :--- | :--- | :--- |
| `/`, `/overview` | [`Pages/Home.razor`](Pages/Home.razor) | Portada, pestañas de instalación (`npm`, `npx`, `git clone`), tarjetas de telemetría y directorio de módulos |
| `/what` | [`Pages/WhatIsIt.razor`](Pages/WhatIsIt.razor) | Diez pilares técnicos sobre sintonización determinista, topología multi-GPU, integración MCP y modo servidor remoto |
| `/showcase` | [`Pages/Showcase.razor`](Pages/Showcase.razor) | Recorrido pantalla por pantalla con 15 capturas reales (8 de CLI y 7 de escritorio) en `wwwroot/screenshots/` |
| `/commands` | [`Pages/Commands.razor`](Pages/Commands.razor) | Referencia completa de slash commands (`/load`, `/ps`, `/unload`, `/engines`, `/chat`, `/mcp`, `/presets`, `/serve`, `/settings`, `/help`), flujos de escritorio y gestión de motores, guía de servidor remoto y generador interactivo de comandos |
| `/profiles` | [`Pages/Profiles.razor`](Pages/Profiles.razor) | Análisis de los perfiles `speed`, `balanced` y `quality` junto con el componente `ProfileComparator` |
| `/architecture` | [`Pages/Architecture.razor`](Pages/Architecture.razor) | Rutas de configuración y presets por SO (`LLM_TUNER_CONFIG_DIR`), cálculo GGUF/VRAM, topología PCIe, huella de hardware y seguridad del servidor remoto |
| `/not-found` | [`Pages/NotFound.razor`](Pages/NotFound.razor) | Página de respaldo renderizada por [`App.razor`](App.razor) para rutas desconocidas |

### Funcionalidades Interactivas Clave

- **Documentación Bilingüe en Vivo (`EN` / `ES`)**: [`Components/LanguageToggle.razor`](Components/LanguageToggle.razor) actualiza [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs) y vuelve a renderizar todas las vistas sin recargar la página.
- **Layout Unificado de Documentación**: `/commands`, `/showcase` y `/profiles` comparten [`Components/DocsLayout.razor`](Components/DocsLayout.razor) con barra lateral fija en escritorio, menú plegable en móvil, encabezados con anclas y bloques de código copiables.
- **Generador Interactivo de Comandos CLI**: [`Components/CommandBuilder.razor`](Components/CommandBuilder.razor) permite elegir motor (`lmstudio` u `ollama`), identificador del modelo, sufijo abreviado de contexto (`4k`, `8k`, `16k`, `32k`, `64k`), perfil de carga, destino remoto opcional (`--server`) y banderas (`--yes`, `--force`, `--dry-run`, `--json`) con copiado en un clic.
- **Guía de Servidor Remoto**: La sección `Servidor remoto` en `/commands` documenta cómo compartir una máquina con GPU mediante `/serve`, autenticación con token Bearer, configuración desde la app de escritorio y uso con `--server` en la CLI.
- **Comparador de Perfiles de Carga**: [`Components/ProfileComparator.razor`](Components/ProfileComparator.razor) compara tipos de caché KV, variantes objetivo, compensaciones y escenarios recomendados entre `speed`, `balanced` (por defecto) y `quality`.
- **Especificaciones de Funcionalidades**: Las historias de usuario y criterios de aceptación se mantienen en [`docs/userstories/`](docs/userstories/).

## Compilación y Despliegue

### Verificación

Este repositorio no cuenta con un proyecto de pruebas automatizadas. Antes de confirmar cambios o desplegar, compila el proyecto y realiza una verificación manual en el navegador:

```bash
dotnet build
```

Comprueba las páginas modificadas tanto en inglés como en español, y abre directamente las rutas modificadas recargando el navegador para validar el enrutamiento SPA.

### Publicación en Producción y Firebase Hosting

`dotnet publish -c Release` genera el sitio estático en `bin/Release/net10.0/publish/wwwroot`, que coincide con `hosting.public` en [`firebase.json`](firebase.json) y su regla de reescritura hacia `/index.html`:

```bash
dotnet publish -c Release
firebase deploy --only hosting
```

> [!TIP]
> El repositorio actualmente rastrea salidas de compilación en `bin/` y `obj/`. Deja fuera del diff cualquier cambio incidental en `bin/` y `obj/` al preparar pull requests de código o documentación.

## Solución de Problemas y Contribuciones

### Solución de Problemas

| Síntoma | Causa | Solución |
| :--- | :--- | :--- |
| Las rutas directas (por ejemplo `/commands` o `/profiles`) devuelven 404 en un servidor estático | Falta la regla de reescritura SPA | Usa Firebase Hosting con [`firebase.json`](firebase.json) (`**` -> `/index.html`) o configura tu servidor estático para redirigir rutas desconocidas a `/index.html`. |
| Los cambios de texto solo aparecen en un idioma | Solo se actualizó la rama `en` o `es` | Actualiza las cadenas tanto en inglés como en español en [`Services/DocumentationDataService.cs`](Services/DocumentationDataService.cs) y en los archivos `.razor` afectados. |
| Diff grande inesperado después de ejecutar `dotnet build` | Cambiaron artefactos rastreados en `bin/` y `obj/` | Descarta los cambios incidentales en `bin/` y `obj/` antes de hacer commit. |

### Ayuda y Contribuciones

- **Incidencias y Soporte**: Reporta errores del sitio o mejoras de documentación en el [rastreador de incidencias del repositorio](https://github.com/ronald32acunadev/llm-tuner-web-site/issues). Para incidencias de la CLI o la aplicación de escritorio de `llm-tuner`, utiliza el [repositorio principal `llmtuner`](https://github.com/ronald32acunadev/llmtuner/issues).
- **Mantenedor**: Mantenido por Ronald Daniel Acuña Arias ([`@ronald32acunadev`](https://github.com/ronald32acunadev)).
- **Pull Requests**: Las contribuciones son bienvenidas siguiendo las convenciones del repositorio:
  - Usa mensajes de commit con Conventional Commits (por ejemplo `docs: update command reference`).
  - Usa sangría de cuatro espacios en C# y Razor, PascalCase para componentes y miembros públicos, y camelCase para variables locales.
  - Mantén sincronizados los textos en inglés y español cuando modifiques contenido visible.
  - Reutiliza los tokens CSS de [`wwwroot/css/site.css`](wwwroot/css/site.css) y coloca los estilos de componentes en [`wwwroot/css/app.css`](wwwroot/css/app.css).
  - Verifica con `dotnet build` y pruebas manuales en navegador, excluyendo cambios incidentales en `bin/` y `obj/`.

## Licencia

Licencia MIT — Copyright (c) 2026 Ronald Daniel Acuña Arias. Consulta [`LICENSE`](LICENSE) para el texto completo.
