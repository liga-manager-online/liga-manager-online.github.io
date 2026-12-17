# API JSON y vista de liga

1. [Resumen](#1-resumen)
2. [API JSON](#2-api-json)
3. [Vista de liga](#3-vista-de-liga)
4. [Ligas de football-data.org](#4-ligas-de-football-data-org)
5. [Calendario ICS desde la API](#5-calendario-ics-desde-la-api)

La extensión API hace utilizables los datos de tus ligas para otras páginas y programas: como **interfaz JSON** (solo lectura) y como **vista de liga** ya preparada, **generada en el servidor**, con diseños intercambiables. Ambas usan la misma lógica de cálculo que la interfaz normal del LMO; no hay un segundo cálculo mantenido por separado.

> **Nota:** La extensión API no forma parte del paquete del LMO, sino que es una **descarga aparte** ([GitHub](https://github.com/henshingly/lmo_json-api)). Descomprímela en tu directorio del LMO (crea `addon/api/` y `template/api/`).

---

## 1. Resumen

| Archivo | Finalidad |
|---|---|
| `addon/api/lmo-api.php` | Interfaz JSON (solo lectura) |
| `addon/api/init-api.php` | Inicialización ligera de la interfaz (sin sesión) |
| `template/api/lmo-liga.php` | Vista de liga completa en un solo archivo, con diseños (temas) |
| `template/api/api-liga.php` | La misma vista con datos de football-data.org |
| `template/api/api-liga-config.sample.php` | Modelo para los ajustes de `api-liga.php` |
| `template/api/themes/` | Diseños `karten` y `stadium` |
| `addon/api/lmo_json2ics.php` | Calendario ICS a partir de los datos de la API |

---

## 2. API JSON

Llamada: `addon/api/lmo-api.php?file=XXX.l98&resource=...`

La interfaz es de **solo lectura**, no requiere inicio de sesión, no establece cookies y permite consultas desde otros dominios (CORS). Las respuestas se almacenan en caché durante 60 segundos.

| Parámetro | Significado |
|---|---|
| `file` | Nombre de archivo de la liga con la extensión `.l98` (obligatorio, sin subcarpetas) |
| `resource` | Recurso deseado (véase abajo), por defecto `info` |
| `st` | Jornada, solo para `results` |
| `team` | Número de equipo como filtro, solo para `program` |
| `team1`, `team2` | Números de equipo, solo para `h2h` |
| `lang` | Idioma, p. ej. `Englisch` (nombre del archivo de idioma del LMO); si no, el idioma predeterminado |

| Recurso | Contenido |
|---|---|
| `info` | Metadatos de la liga |
| `table` | Clasificación (incl. campos adicionales específicos del deporte) |
| `results` | Resultados de una jornada |
| `program` | Calendario, opcionalmente de un equipo |
| `cross` | Tabla cruzada (todos los enfrentamientos como matriz) |
| `graph` | Evolución de la posición por jornada (curva de forma) |
| `h2h` | Enfrentamientos directos de dos equipos |

Ejemplo:

```
addon/api/lmo-api.php?file=1l_2024-25.l98&resource=table
```

El recurso `table` indica para cada equipo la marca de la tabla (`zone`): `meister`, `championsLeague`, `championsLeagueQuali`, `europaLeague`, `conferenceLeague`, `relegation`, `absteiger` o `null`. En `farbschema` figuran los colores correspondientes y, si se ha definido en la liga, el nombre propio (`name`). Si en todos aparece `null`, no hay marcas definidas en los [ajustes básicos](#edit-league/4-ajustes-basicos) de la liga.

---

## 3. Vista de liga

Llamada: `template/api/lmo-liga.php?file=XXX.l98&view=...&theme=...`

**Ejemplo en vivo:** [https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php](https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php)

Este archivo sustituye a las páginas HTML individuales y genera la vista directamente en el servidor. La liga puede estar en una subcarpeta (p. ej. `file=dfb/04er-liga.l98`). Sin `file` muestra una selección clicable de todas las ligas y subcarpetas.

| Parámetro | Significado |
|---|---|
| `file` | Liga, opcionalmente con subcarpeta |
| `dir` | Subcarpeta cuyas ligas se quieren listar |
| `view` | `uebersicht` (por defecto), `tabelle`, `ergebnisse`, `spielplan`, `kreuztabelle`, `fieberkurve`, `direkte-duelle` |
| `theme` | Diseño: `karten` o `stadium` |
| `st`, `team`, `team1`, `team2` | como en la API JSON |
| `lang` | Idioma |

**Diseño propio:** Crea en `template/api/themes/` una carpeta nueva con un `theme.php` (estructura como `stadium/theme.php`, cuyo encabezado indica las variables disponibles). Opcionalmente un `meta.php` indica el nombre visible para el selector de diseños.

**Iconos de equipo:** La vista muestra los iconos de `img/teams/`, con la misma búsqueda que en el resto del LMO (véase [iconos de equipo](#customization/1-iconos-de-equipo)). Si falta un icono, solo aparece el nombre.

---

## 4. Ligas de football-data.org

Llamada: `template/api/api-liga.php?file=BL1&view=...&theme=...`

Este archivo muestra ligas de [football-data.org](https://www.football-data.org) con los mismos diseños. No hace falta ningún archivo `.l98`; `file` es aquí el código de la competición (p. ej. `BL1`, `PL`, `SA`). Sin `file` aparece una selección.

1. Copia `api-liga-config.sample.php` como `api-liga-config.php`.
2. Introduce tu propia clave de API (gratuita en football-data.org). No publiques este archivo.
3. PHP necesita la extensión `curl` y permisos de escritura en `template/api/cache/`. Los datos se guardan en caché durante 15 minutos.

En la configuración defines también las ligas disponibles, las zonas de color y los escudos:

| `wappenQuelle` | Significado |
|---|---|
| `lmo` | iconos de `img/teams/`; si no hay, la imagen del proveedor (por defecto) |
| `nur-lmo` | solo iconos de `img/teams/`, sin imágenes del proveedor |
| `api` | solo imágenes del proveedor |
| `aus` | sin escudos |

> **Privacidad:** El navegador del visitante carga las imágenes del proveedor directamente desde el servidor de este. Con `nur-lmo` lo evitas.

`api-liga.php?file=BL1&icons=1` muestra qué icono se ha asignado a cada equipo. Los equipos no encontrados se asignan en la configuración, en `teamIcons`. Se admiten ligas, pero no competiciones de copa.

---

## 5. Calendario ICS desde la API

`addon/api/lmo_json2ics.php` crea un archivo de calendario a partir de los datos de la API: elige la liga, elige el equipo y descarga o suscríbete (`webcal://`). El script también puede estar en otro servidor y usar la API de un LMO ajeno. Las ligas en subcarpetas no aparecen.

Para tu propio LMO existe además el [addon ICS](#addon-ics), que coloca un enlace directamente en la tabla.
