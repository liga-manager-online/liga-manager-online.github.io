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

**Columna liga** puede mostrar el logo de la liga: se toma de `img/liga/small` (o `big`). Se busca el nombre de la liga sin temporada, como en LMO con los logos de equipos también con otras grafías (sin espacios ni caracteres especiales, ä→ae, ö→oe, ü→ue, ß→ss o sin diéresis); por ejemplo, "1. Fussball Bundesliga 2026/27" encuentra `1FussballBundesliga.svg`, así un logo sirve para todas las temporadas. Sin logo se muestra el nombre de la liga como texto.

**Selección de equipos:** Al guardar una configuración nueva se preseleccionan los equipos cuyo nombre coincide con el nombre del club. La configuración puede terminarse con un solo equipo seleccionado.

![Calendario del club con el nuevo diseño de tarjetas](./assets/media/vereinsplan04.png)

---

## 3. Integración

> Con cada versión se incluyen instrucciones de instalación detalladas.

---

## 4. Descarga

- [Calendario del club versión 1.5.0](https://github.com/henshingly/lmo-vereinsplan/releases/latest)
- [Últimos ajustes (GitHub)](https://github.com/henshingly/lmo-vereinsplan/commits/main)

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
