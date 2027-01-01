# Calendario del club

El addon Calendario del club crea un calendario global de tu club a partir de todas las ligas del LMO, con ligas y equipos de libre elección. Los archivos de salida pueden integrarse en tu página web mediante un enlace.

![Vista del calendario del club](./assets/media/vereinsplan01.png)

**Características:**

- Amplias opciones de configuración en el área de administración
- Salida como vista dinámica (función de deslizamiento por meses) o como vista estática
- Creación de calendarios globales, de local y de visitante
- Lista compacta de resultados referida a la jornada actual
- Exportación a PDF de los calendarios del club
- Compatibilidad con muchas variables de salida del LMO en las plantillas incluidas
- Diseño moderno y adaptable (tarjetas, tabla o línea de tiempo) con modo claro y oscuro
- Vistas previas al elegir la plantilla y la hoja de estilo

---

1. [Requisitos del sistema](#1-requisitos-del-sistema)
2. [Configuración](#2-configuracion)
3. [Integración](#3-integracion)
4. [Descarga](#4-descarga)
5. [Historial de versiones](#5-historial-de-versiones)

![Llamada de administración del calendario del club](./assets/media/vereinsplan02.png)

---

## 1. Requisitos del sistema

- Un LMO 4.2.0 o posterior funcionando (PHP 8). La integración en la interfaz de administración ya forma parte del LMO, por lo que ya no son necesarios cambios manuales en archivos del LMO.
- La exportación a PDF necesita la biblioteca de clases PDF (`addon/classlib/classes/pdf` con la clase PDF de [Wayne Munro, R&OS Ltd](http://www.ros.co.nz/pdf)). Se entrega con el LMO a partir de la versión 4.2.0; el complemento PDF no es necesario.

---

## 2. Configuración

El addon **Calendario del club** se gestiona mediante la interfaz de administración del LMO.

![Configuración del calendario del club](./assets/media/vereinsplan03.png)

**Diseño:** Las configuraciones nuevas usan la plantilla adaptable `vereinsplan-modern` (HTML5, UTF-8) con la hoja de estilo `vereinsplan-karten`. Como alternativa puedes elegir `vereinsplan-tabelle` (tabla compacta, en el móvil como tarjetas) y `vereinsplan-zeitleiste`. Las tres siguen automáticamente el modo claro u oscuro del dispositivo y los partidos en casa de tu club aparecen resaltados. En el paso 2 de la configuración, una vista previa muestra el aspecto de la plantilla y la hoja de estilo.

Las plantillas clásicas (`vereinsplan`, `vereinsplan-mid`, `vereinsplan-full`) y la hoja de estilo `vereinsplan` siguen disponibles. Las plantillas eliminadas `vereinsplan-v112` y `vereinsplan-xhtml1-*` se sustituyen automáticamente en las configuraciones existentes por `vereinsplan` o `vereinsplan-full`.

**Columna liga** puede mostrar el logo de la liga: se toma de `img/liga/small` (o `big`). Como en todo LMO, se busca primero el nombre de archivo de la liga (sin `.l98`) y después el nombre de la liga sin temporada, cada uno también con otras grafías (sin espacios ni caracteres especiales, ä→ae, ö→oe, ü→ue, ß→ss o sin diéresis); por ejemplo, "1. Fussball Bundesliga 2026/27" encuentra `1FussballBundesliga.svg`, así un logo sirve para todas las temporadas. Sin logo se muestra el nombre de la liga como texto.

**Selección de equipos:** Al guardar una configuración nueva se preseleccionan los equipos cuyo nombre coincide con el nombre del club. La configuración puede terminarse con un solo equipo seleccionado.

### Los cuatro pasos de un vistazo

1. **Elegir el archivo de configuración:** Selecciona la configuración (archivo `.cfg` en la carpeta `config/vereinsplan`) que quieres editar o activar. Pueden existir varias configuraciones a la vez, por ejemplo una por club o equipo. En «Vista del guardado de resultados de la liga» decides si la sección «Calendario del club» del formulario de edición de la liga aparece solo para administradores completos o para todos los usuarios que pueden editar ligas. Allí también se puede preseleccionar «Crear archivos del plan del club».
2. **Ajustes básicos:** nombre de la configuración, datos del club, aspecto, columnas, vista deslizante, PDF y archivos de salida (véase más abajo).
3. **Elegir ligas:** Se muestran todas las ligas encontradas en la carpeta de ligas. «Seleccionar todo», «Anular selección» e «Invertir selección» facilitan la elección. El calendario del club no admite todos los tipos de rondas eliminatorias.
4. **Elegir equipos:** Por cada liga elegida se marcan los equipos de tu club. Con «finalizar» se guarda la configuración. Después el complemento muestra los enlaces al calendario y a los resultados que insertas en tu página web (véase [Integración](#3-integracion)).

### Ajustes básicos en detalle (paso 2)

**Configuración y carpeta de ligas**

| Ajuste | Significado |
|---|---|
| Sobrescribir la configuración actual / nueva configuración | El `.cfg` cargado se sobrescribe o se guarda con otro nombre (la extensión `.cfg` es fija). El nombre determina también los nombres de los archivos de salida. |
| Carpeta de ligas | Carpeta con los archivos de liga, relativa a la carpeta del LMO (por defecto `ligen/`). |

**Club**

| Ajuste | Significado |
|---|---|
| Nombre del club (largo) / (corto) | Nombre del club para títulos y encabezados. Al guardar una configuración nueva se preseleccionan también los equipos cuyo nombre o nombre corto coincide. |
| Pabellón, estadio | Si este nombre aparece en la nota de un encuentro (por ejemplo en torneos), el encuentro cuenta como partido en casa del club. |

**Control de formato**

| Ajuste | Significado |
|---|---|
| Formato de fecha | Aspecto de la fecha en notación PHP `date()`, p. ej. `d.m.y` da 23.01.27 y `d.m.Y` da 23.01.2027. |
| Mostrar siempre la fecha | Desactivado (por defecto): la fecha solo aparece en el primero de varios encuentros seguidos del mismo día; en los siguientes el campo queda vacío. Activado: la fecha aparece en cada encuentro. Vale para todas las salidas (calendario total, de local y de visitante). |
| Formato de hora | Aspecto de la hora, p. ej. `H:i` da 15:30. |
| Marcador de relleno | Carácter para el resultado de encuentros aún no jugados (por defecto `-`). |
| Factor de caché | Tras este número de accesos se genera de nuevo la salida. Con `0` se genera en cada acceso; cuantos más visitantes tenga la página, más alto puede ser el valor. |
| Resaltar el equipo elegido | Los partidos en casa del club se marcan en la salida. |

**Aspecto**

| Ajuste | Significado |
|---|---|
| Plantilla del calendario / hoja de estilo base | Estructura y diseño del calendario. La vista previa muestra cómo queda la elección. Recomendado: `vereinsplan-modern` con `vereinsplan-karten`, `vereinsplan-tabelle` o `vereinsplan-zeitleiste`. |
| Plantilla de resultados / hoja de estilo deslizante | Estructura de la lista compacta de resultados y hoja de estilo de la vista deslizante. |
| Admitir XHTML | Solo necesario para páginas XHTML antiguas; las plantillas modernas son HTML5. |

**Columnas de la salida**

| Ajuste | Significado |
|---|---|
| Nombre del equipo | Se muestra el nombre largo, medio o corto del equipo. |
| Logotipo del equipo | Logotipo pequeño, grande, grande con texto u oculto (logotipos de `img/teams/small` o `big`, buscados por el nombre largo del equipo, como en el LMO). |
| Enlazar calendario (ventana nueva) | Enlace al calendario del equipo. |
| Símbolo de la página web / enlazar (ventana nueva) | Símbolo y enlace a la página web del equipo, si está indicada en el LMO. |
| Columna Liga | Como símbolo de liga, como texto, como logotipo de liga (`img/liga`, si no texto) u oculta. Con texto se puede ajustar el encabezado; «Enlazar liga» lleva a la tabla de la liga. |
| Columna Nota | Como símbolo de nota, como texto u oculta; se pueden ajustar encabezado y símbolo. |
| Columna Informe | Enlace al informe del partido u oculta; se pueden ajustar encabezado, símbolo y ventana nueva. |

**Vista deslizante (solo salida dinámica)**

| Ajuste | Significado |
|---|---|
| Crear vista deslizante | El calendario se genera además con meses desplegables. |
| Incluir Slider-JS | Incluye el JavaScript necesario. Desactívalo si tu página ya lo contiene. |
| Inicio | Al abrir, el mes más reciente está desplegado, todos los meses están plegados o todos están desplegados. |

**PDF**

| Ajuste | Significado |
|---|---|
| Crear documento PDF | Crea además un archivo PDF del calendario. |
| Mostrar enlace al PDF (ventana nueva) | Muestra en la salida el enlace al PDF. |
| PDF en horizontal | La página se imprime en horizontal en lugar de en vertical. |
| Mostrar columna Liga / Nota | Decide si estas columnas aparecen en el PDF. |
| Página nueva por mes | Cada mes empieza en una página nueva del PDF. |
| 1.er y 2.º logotipo del club | Dos logotipos en la cabecera del PDF (nombre de archivo sin extensión, ancho y alto, y posición x/y en puntos PDF; los valores por defecto sirven para A4). |

**Archivos de salida**

Por cada configuración, la carpeta `output` recibe los archivos `<nombre>.txt` (calendario), `<nombre>.pdf.txt` (enlace al PDF) y `<nombre>_res.txt` (resultados). «Crear los archivos al final» los crea en cuanto termina el asistente. Después el complemento los actualiza automáticamente cada vez que se guarda una liga en el área de administración con «Crear archivos del plan del club» activado allí.

### Notas

- **La fecha, una vez por día:** Si varios equipos del club juegan el mismo día (por ejemplo el 23.01. en dos ligas), la fecha solo aparece en la primera tarjeta. Con «Mostrar siempre la fecha» aparece en todas.
- **Encuentros sin fecha:** Si un encuentro aún no tiene hora de comienzo en el LMO, se muestra en una sección aparte «Encuentros sin fecha».
- **Logotipo de la liga:** El logotipo se busca por el nombre de la liga sin temporada, así que un logotipo sirve para todas las temporadas.
- **Hacer visibles los cambios:** El calendario es un archivo ya generado. Tras cambiar ajustes o logotipos hay que crearlo de nuevo («Crear plan del club» en el área de administración o guardar una liga).

![Calendario del club con el nuevo diseño de tarjetas](./assets/media/vereinsplan04.png)

---

## 3. Integración

> Con cada versión se incluyen instrucciones de instalación detalladas.

Los calendarios terminados se pueden integrar en tu página web de dos maneras:

- **Como enlace o página del LMO:** calendario total `addon/vereinsplan/showvereinsplan.php`, otra configuración `addon/vereinsplan/showvereinsplan.php?cfg=<nombre>`, PDF `addon/vereinsplan/vereinsplan-pdf.php`. Al final del asistente el complemento muestra los enlaces correspondientes.
- **Como archivo de texto:** los archivos `<nombre>.txt` y `<nombre>_res.txt` de la carpeta `output` contienen el código HTML terminado y se pueden incluir en tus propias páginas (por ejemplo con un `include` de PHP).

Se necesitan permisos de escritura para las carpetas `config/vereinsplan` y `output`. Tras cada cambio de los ajustes hay que crear el calendario de nuevo (véanse las notas de la sección 2).

---

## 4. Descarga

- [Calendario del club versión 1.5.0](https://github.com/liga-manager-online/lmo_addon_vereinsplan/releases/latest)
- [Últimos ajustes (GitHub)](https://github.com/liga-manager-online/lmo_addon_vereinsplan/commits/main)

---

## 5. Historial de versiones

**1.0.0**

- Salida básica

**1.1.0**

- Ordenación de las ligas en la interfaz de configuración
- Directorio de ligas seleccionable en la interfaz de configuración
- Diversas funciones de deslizamiento en el archivo de salida
- Creación de PDF en combinación con el addon LMO PDF Printer 1.0 Alpha 1
- Y mucho más

**1.3.0**

- Admite enlaces: calendario del equipo, página web, clasificación o crónica del partido
- Incluye escudos de equipo
- Creación de PDF mediante la Classlib PDF integrada del LMO
- Amplias ampliaciones de la configuración en el área de administración
- Admite muchas variables de salida del LMO en la plantilla
- Corrección de errores del foro del LMO
- Y mucho más

**1.5.0**

- Nuevo diseño: plantilla `vereinsplan-modern` con las hojas de estilo de tarjetas, tabla y línea de tiempo (móvil y PC, modo claro y oscuro), valor predeterminado para las configuraciones nuevas
- Vistas previas al elegir la plantilla y la hoja de estilo
- Los equipos se preseleccionan según el nombre del club; «finalizar» ya es posible con un solo equipo
- Plantillas antiguas unificadas y convertidas a HTML5/UTF-8; los nombres anteriores se sustituyen automáticamente
- Gráficos GIF sustituidos por SVG
- «Mostrar enlace PDF» estaba siempre desactivado en el área de administración

**1.4.1**

- Seguridad: los parámetros se validan, los formularios de administración están protegidos contra solicitudes falsificadas (CSRF) y los archivos de configuración solo se guardan en la carpeta de configuración con la extensión `.cfg`
- Las configuraciones nuevas se guardaban con la extensión incorrecta `.tvh` en lugar de `.cfg`

**1.4.0**

- Adaptación a LMO 4.2.0 y PHP 8
- Integración en la interfaz de administración mediante hooks en el núcleo del LMO
- Exportación a PDF mediante la Classlib PDF propia del LMO (Cezpdf)
- Numerosas correcciones de errores
