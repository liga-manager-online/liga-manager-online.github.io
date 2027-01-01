# Parche de dardos y voleibol

1. [Requisitos del sistema](#1-requisitos-del-sistema)
2. [Instalación](#2-instalacion)
3. [Voleibol](#3-voleibol)
4. [Dardos](#4-dardos)
5. [Descarga](#5-descarga)

El parche amplía el LMO con dos deportes: **voleibol**, con resultados por sets, puntos de set y puntos de juego, y **dardos**, con legs, partidos cancelados y partidos de desempate.

> **Nota:** El parche no forma parte del paquete del LMO, sino que es una **descarga aparte** ([GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)). A diferencia de un addon, **sustituye archivos del LMO**.

---

## 1. Requisitos del sistema

- LMO 4.2.0 o superior
- PHP 8.2 o superior, sin más extensiones

---

## 2. Instalación

1. Haz una copia de seguridad de tu directorio del LMO.
2. Copia el contenido de la carpeta `lmo/` en el directorio principal del LMO y sobrescribe los archivos existentes, también en `lang/`.
3. Crea una liga nueva y elige en el primer paso el **Deporte**. En las ligas existentes lo encuentras en los [ajustes básicos](#edit-league/4-ajustes-basicos).

Las ligas existentes siguen funcionando sin cambios.

> **Importante después de cada actualización del LMO:** Una actualización sobrescribe los archivos del parche. Vuelve a instalar después la versión **actual** del parche. Una versión anterior puede eliminar de nuevo funciones nuevas del LMO.

---

## 3. Voleibol

Una liga se considera de voleibol si se ha elegido el deporte **Volleyball** o si el nombre de la liga contiene la palabra «Volleyball».

**Sets para ganar:** En los ajustes básicos eliges 3 (por defecto) o 2 sets para ganar.

**Introducir resultados:** En el campo del resultado va el marcador por sets, por ejemplo `3:1`. Los sets individuales se escriben en el campo de notas, separados por comas o puntos y coma:

```
(25:23,25:18,23:25,27:25)
```

A partir de ahí el LMO calcula los puntos de set y los puntos de juego.

**Presentación de la tabla:** Depende de un sufijo al final del nombre de la liga. Los visitantes no ven el sufijo.

| Nombre de la liga | Presentación |
|---|---|
| `Volleyball Temporada XY` | corta |
| `Volleyball Temporada XY -M` | media, con puntos de 3P a 0P |
| `Volleyball Temporada XY -X` | completa, con todos los resultados de 3:0 a 0:3 |
| `Volleyball Temporada XY -O` | orden antiguo con diferencia en lugar de cociente |

**Puntos:** Los puntos por victoria y derrota se ajustan como siempre en los ajustes básicos.

---

## 4. Dardos

Con el deporte **Dart**, el editor de resultados ofrece además:

- **legs** ganados por local y visitante
- **partidos cancelados, suspendidos y aplazados** con la indicación correspondiente en el calendario
- un **partido de desempate** tras el final del partido

---

## 5. Descarga

- [Parche de dardos y voleibol en GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)
