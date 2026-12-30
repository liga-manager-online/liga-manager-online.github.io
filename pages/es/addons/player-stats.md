# Estadísticas de jugadores

1. [Configuración](#1-configuracion)

![Vista de usuario](./assets/media/spielerstatistik01.png)

Con este addon puedes registrar y publicar estadísticas de jugadores para Liga Manager Online. La configuración flexible permite usarlo en muchos deportes distintos.

Puedes crear tres tipos de columnas: **texto**, **números** y **fórmulas**. El orden de las columnas se cambia en el área de administración con el ratón o con el dedo: agarra el símbolo ↔ en el encabezado de la columna, arrástrala a la nueva posición y suéltala. El orden se guarda de inmediato y también vale en la vista de visitantes; los visitantes no pueden cambiarlo. La primera columna (Name) permanece siempre delante. Las fórmulas y la ordenación predeterminada configurada se mueven con ella. Guarda antes las entradas pendientes de la tabla con **Actualizaciones de estadísticas de juego**. Tras crear los jugadores aparece debajo la alineación, donde introduces los valores correspondientes de cada jugador. En las columnas de fórmula puedes calcular con las columnas numéricas (p. ej. promedio de goles).

**Integrar fotos de jugadores**

- **Carpeta:** Guarda las fotos en el directorio `img/spieler/`. El LMO busca primero allí, después en `img/spieler/big/` y por último en `img/spieler/small/`. Se usa el primer resultado.
- **Nombre de archivo:** El nombre de archivo es el nombre del jugador exactamente como aparece en la primera columna (Name) de la estadística, más la extensión, por ejemplo `Max Mustermann.jpg`. El LMO prueba por orden (en cada carpeta y con cada tipo de archivo):
  1. el nombre sin el carácter `/`,
  2. el nombre con diéresis y acentos transcritos; los espacios y puntos se conservan. Se prueban ambas transcripciones: `ä`→`ae`, `ö`→`oe`, `ü`→`ue`, `ß`→`ss` o simplificado `ä`→`a`, `ö`→`o`, `ü`→`u`, `é`→`e`. Ejemplo: `Jörg Müller` → `Joerg Mueller.jpg` o `Jorg Muller.jpg`. También se encuentran archivos en los que simplemente faltan las diéresis (`Jrg Mller.jpg`),
  3. el nombre sin ningún carácter especial. Solo se conservan las letras `a-z`, `A-Z` y las cifras `0-9`. Se omiten espacios, puntos, guiones y apóstrofos. Ejemplos: `Jörg Müller` → `JoergMueller.jpg` o `JorgMuller.jpg`, `Jean-Pierre O'Neil` → `JeanPierreONeil.jpg`,
  4. el nombre del punto 3 sin cifras finales ni los caracteres `I`, `(`, `A`, `)`. Así, `Max Mustermann 2` encuentra la foto `MaxMustermann.jpg`.
- **Recomendación:** Nombra los archivos según el paso 3, es decir, solo con letras y cifras, por ejemplo `MaxMustermann.jpg`. Funciona en cualquier servidor, también en sistemas con otra codificación de caracteres.
- **Tipos de archivo:** Primero se busca `.svg`, luego los tipos de `config/classlib/cfg.txt` en el orden indicado allí (por defecto GIF, JPG, PNG, JPEG, y WebP en instalaciones nuevas). Si una foto existe en varios tipos, gana el primer resultado.
- **Mayúsculas y minúsculas:** En servidores Linux cuentan. `max mustermann.jpg` no se encuentra para `Max Mustermann`.
- **Iconos de columna en la misma carpeta:** En `img/spieler/` también están los iconos de los encabezados de columna (por ejemplo `Tore.svg`). Un jugador que se llame exactamente como una columna recibiría ese icono como foto.
- **Visualización:** Todas las fotos se muestran con la misma altura; el ancho resulta automáticamente de la proporción. La altura se ajusta en la configuración de la estadística de jugadores, en **Altura de las fotos de los jugadores** (por defecto 64 píxeles, `0` = tamaño original). El navegador solo escala la visualización y siempre carga el archivo completo, así que cuida un tamaño de archivo razonable.
- **Ampliación:** Al hacer clic en una foto se abre ampliada (superposición) con el nombre del jugador debajo. Se cierra con un clic, con la tecla Esc o con la cruz arriba a la derecha. Se usa el mismo archivo, así que guarda una foto suficientemente grande para una ampliación nítida.

**Integrar enlaces de jugadores**
Para enlazar jugadores, crea en el área de administración una columna **«Enlace Jugadores»** (texto 032 en `lang/spieler/lang-Espanol.txt`; en otros idiomas el texto correspondiente de `lang/spieler/lang-[idioma].txt`, p. ej. «Spielerlink» en alemán). Se puede guardar un enlace por jugador; si falta, no se enlaza nada. El encabezado se reconoce en cualquier idioma, por lo que la estadística también funciona si la página se muestra en un idioma distinto de aquel en el que se creó la columna. Debe escribirse, eso sí, exactamente igual que el texto del idioma correspondiente.

**Integrar gráficos de columna**
En lugar de encabezados de texto también puedes usar iconos para las columnas. Para ello guarda una imagen con el nombre de la columna en el directorio `img/spieler/`. Se aplican los mismos formatos que en los iconos de equipos y ligas (SVG preferido; si no, los tipos de archivo de `config/classlib/cfg.txt`: por defecto GIF, JPG y PNG, y WebP en instalaciones nuevas). Ya se incluyen ejemplos.

**Estadísticas de varios clubes con escudos**
Si usas **«Equipo»** (texto 025 en `lang/spieler/lang-Espanol.txt`; en otros idiomas el texto correspondiente de `lang/spieler/lang-[idioma].txt`, p. ej. «Verein» en alemán) como encabezado de columna, se activa la compatibilidad con clubes: selección desplegable, escudos de club (si existen) y enlaces a las páginas web de los clubes. Si existe un escudo, la estadística muestra solo el escudo (el nombre del club aparece como información emergente); si no, el nombre del club como texto. El encabezado se reconoce en cualquier idioma, por lo que la estadística también funciona si la página se muestra en un idioma distinto de aquel en el que se creó la columna. Debe escribirse, eso sí, exactamente igual que el texto del idioma correspondiente.

---

## 1. Configuración

### Vista del visitante

| Ajuste | Significado |
|---|---|
| Visualización por página | Número de entradas mostradas; `0` = sin límite |
| Preordenación | Columna por la que ordenar primero |
| Ordenación | Orden de la preordenación |
| Columna de ordenación adicional | Muestra una columna de ordenación aparte; si no, se ordena mediante los encabezados de la tabla |
| Visualización por club | Activa la división por clubes |
| Mostrar valores cero | Muestra también los campos vacíos; las cadenas se muestran siempre |

### Vista de administración

| Ajuste | Significado |
|---|---|
| Preordenación admin | Columna por la que ordenar primero |
| Administrador auxiliar | Da a los administradores auxiliares acceso a las estadísticas de jugadores |
| Administrador auxiliar (columnas) | Da además a los administradores auxiliares acceso a la gestión de columnas |
