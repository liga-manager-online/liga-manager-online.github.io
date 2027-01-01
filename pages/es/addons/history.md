# History (Tabla histórica)

1. [Requisitos del sistema](#1-requisitos-del-sistema)
2. [Instalación](#2-instalacion)
3. [Integración](#3-integracion)
4. [Parámetros](#4-parametros)
5. [Plantillas](#5-plantillas)
6. [Notas](#6-notas)
7. [Descarga](#7-descarga)
8. [Historial de versiones](#8-historial-de-versiones)

El addon **History** crea a partir de los archivos de liga de varias temporadas una **tabla histórica**: puntos, goles, victorias, empates, derrotas, campeonatos, descensos y temporadas por equipo a lo largo de todas las temporadas del archivo de ligas.

---

## 1. Requisitos del sistema

- Un LMO (clásico) en funcionamiento
- PHP 8.2 a 8.6 (como el LMO)
- Archivos de liga de temporadas anteriores en el archivo de ligas

---

## 2. Instalación

1. Copia las cuatro carpetas de la descarga en el directorio principal del LMO. **No** se modifica ningún archivo del LMO, solo se añaden nuevos.
2. En el área de administración abre **Opciones → Addons → history** y comprueba los ajustes de los archivos CSV.
   - `lmo_autocreate`: deja por ahora el `1`.
   - `lmo_ftpdir`, `lmo_ftpuser`, `lmo_ftpserver`, `lmo_ftppass`: **opcional**. PHP crea primero las carpetas de salida (`output/…`) por sí mismo. Solo si PHP no tiene permisos de escritura se usa el acceso FTP como alternativa.

En la primera llamada se crea en la carpeta `output` la misma estructura de carpetas que en el directorio de ligas; después se rellenan las carpetas con los archivos CSV de las ligas leídas.

---

## 3. Integración

Llamas al script con un `<iframe>` o con `include()`. Se evalúa la carpeta de archivo completa o una subcarpeta, opcionalmente también ligas individuales.

**HTML**

```html
<iframe src="<url_to_lmo>/addon/history/lmo-history.php?his_liga=xyz.l98&his_folder=archive/bundesliga"></iframe>
```

**PHP**

```php
<?php
require_once("PathToLMO/init.php");
$his_liga = "xyz.l98";                    // el archivo de la liga actual
$his_folder = "archive/bundesliga";        // carpeta con las ligas de temporadas anteriores
$his_headline = "Tabla histórica de la Bundesliga";
include (PATH_TO_ADDONDIR . "/history/lmo-history.php");
?>
```

Sin `$his_headline` el título es «History Tabelle».

---

## 4. Parámetros

| Parámetro | Significado |
|---|---|
| `his_liga` | Nombre de archivo de la liga actual |
| `his_folder` | Carpeta con el archivo de ligas; las subcarpetas se evalúan también |
| `his_ligen` | Ligas individuales para el cálculo, separadas por comas (usar solo en caso de emergencia) |
| `his_sort` | Orden, ver abajo |
| `his_template` | Plantilla de la salida, ver abajo |
| `his_logo` | Nombre del logotipo de la liga en `img/liga/big` y `img/liga/small` (sin extensión), opcional |
| `his_headline` | Título de la tabla |

**Orden (`his_sort`):**

- 0 puntos (predeterminado)
- 1 victorias
- 2 empates
- 3 derrotas
- 4 partidos
- 5 puntos a favor o goles
- 6 diferencia más/menos en los goles
- 7 promedio de puntos por partido
- 8 diferencia puntos a favor/en contra
- 9 puntos a favor
- 10 campeonatos
- 11 descensos
- 12 temporadas

---

## 5. Plantillas

| Plantilla | Presentación |
|---|---|
| `history` | predeterminada, tabla compacta |
| `history_mid` | vista intermedia |
| `history_all` | todas las columnas |
| `history_modern` | diseño moderno y adaptable con modo oscuro, los tres primeros puestos en color, las columnas menos importantes se ocultan en pantallas pequeñas |

Tus propias plantillas las guardas en la carpeta `template/history` e indicas su nombre (sin `.tpl.php`) en `his_template`.

---

## 6. Notas

- Las carpetas bajo `output/` deben tener permiso de escritura para PHP (normalmente 775).
- Los archivos CSV solo se recalculan si el archivo de liga es más reciente que el CSV existente.
- En caso de empate rige para cada orden: puntos, diferencia de goles, goles a favor y después el nombre del equipo (de A a Z).
- Los puntos en contra también se calculan para ligas sin puntos negativos (regla de 3 puntos). Puedes excluir temporadas concretas de un equipo mediante `config/history/exclude.txt`.
- Logotipo de la liga: las plantillas `history_all` y `history_modern` solo muestran un logotipo si se encuentra. Se busca por orden `his_logo`, el nombre de la carpeta de archivo y el nombre del archivo de liga.
- `his_folder`, `his_liga`, `his_ligen` y `his_template` se validan (sin `..`, solo plantillas existentes); los arrays en la URL se ignoran.

---

## 7. Descarga

- [History en GitHub](https://github.com/liga-manager-online/lmo_addon_history/releases/latest)

---

## 8. Historial de versiones

**1.7.4**

- PHP 8.4: `fgetcsv()` con el parámetro `$escape`, sin avisos en el registro de errores.

**1.7.3**

- Plantilla `history_modern`: la barra de título es tan ancha como la tabla.

**1.7.2**

- Puntos en contra también para ligas con la regla de 3 puntos; las temporadas de un equipo pueden excluirse de la clasificación.

**1.7.1**

- Los equipos con una sola temporada muestran 0 en lugar de campos vacíos en puntos en contra y diferencia.

**1.7.0**

- Nueva plantilla `history_modern`, logotipo de liga mediante `his_logo`, encabezado de columna «Equipo» correcto.

**1.6.0**

- Funciona con el LMO actual y PHP 8, validación de parámetros, regla de desempate uniforme, caché CSV, HTML5/UTF-8, plantillas adaptables.
