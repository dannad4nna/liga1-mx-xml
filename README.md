# Liga MX en XML: resultados y validación con XML Schema

Proyecto que representa los resultados y estadísticas de los partidos de la **Liga MX** (Liga Mexicana de Fútbol) mediante un documento **XML**, validado con un **XML Schema (XSD)**.

Los datos corresponden a la jornada del **domingo 27 de septiembre de 2026** y fueron tomados de [ESPN México](http://www.espn.com.mx/futbol/resultados).

- **Autor:** Danna Ibarra

---

## Estructura del repositorio

```
liga-mx-xml/
├── README.md
├── xml/
│   └── resultados.xml
└── xsd/
    └── resultados.xsd
```

| Archivo | Descripción |
|---|---|
| `xml/resultados.xml` | Documento XML con los resultados y estadísticas de la jornada. |
| `xsd/resultados.xsd` | XML Schema que define la estructura y las reglas de validación del documento. |

---

## Estructura del documento XML

```
resultados (liga, temporada)
 └─ jornada (numero, fecha)
     └─ partido (id)
         ├─ estadio
         ├─ local
         │   ├─ nombre
         │   └─ goles
         ├─ visitante
         │   ├─ nombre
         │   └─ goles
         ├─ detalleGoles
         │   └─ gol (minuto, equipo) → nombre del jugador
         └─ estadisticas
             ├─ posesionLocal
             ├─ posesionVisitante
             ├─ tiros (local, visitante)
             ├─ tirosAPuerta (local, visitante)
             ├─ faltas (local, visitante)
             ├─ amarillas (local, visitante)
             ├─ rojas (local, visitante)
             └─ esquinas (local, visitante)
```

### Elementos principales

| Elemento | Descripción |
|---|---|
| `resultados` | Elemento raíz. Atributos: `liga` y `temporada`. |
| `jornada` | Agrupa los partidos de una jornada. Atributos: `numero` y `fecha` (formato `AAAA-MM-DD`). |
| `partido` | Un juego. Atributo `id` (entero positivo, único dentro de la jornada). |
| `estadio` | Nombre del estadio donde se jugó. |
| `local` / `visitante` | Equipo con su `nombre` y los `goles` anotados. |
| `detalleGoles` | Lista opcional de goles. Cada `gol` indica el jugador (contenido), el `minuto` y el `equipo`. |
| `estadisticas` | Bloque opcional con posesión, tiros, tiros a puerta, faltas, tarjetas y tiros de esquina. |

---

## Reglas de validación (XSD)

El esquema `xsd/resultados.xsd` verifica, entre otras cosas, que:

- Los **goles** de cada equipo sean enteros no negativos (máximo 20).
- La **posesión** sea un entero entre 0 y 100.
- El **minuto** de cada gol sea un entero positivo (máximo 130, para incluir tiempo agregado).
- Las estadísticas por equipo (`tiros`, `faltas`, `amarillas`, etc.) incluyan los atributos `local` y `visitante`, ambos enteros no negativos.
- La `fecha` de la jornada sea una fecha válida (`xs:date`).
- Los elementos aparezcan en el **orden** definido y los atributos obligatorios estén presentes.

---
---

## Fuente de los datos

Resultados y estadísticas obtenidos de [ESPN México – Fútbol – Resultados](http://www.espn.com.mx/futbol/resultados), correspondientes a la jornada del 27 de septiembre de 2026. Este proyecto es de carácter académico.
