# Manual de operación — CLASIFICAR-DIVISIONES-UNINORTE-SNIES

Guía operativa para usuarios finales y administradores de la herramienta de clasificación de programas académicos del SNIES en divisiones de la Universidad del Norte. Describe los datos de entrada, el modelo de clasificación, cada módulo, la interfaz de línea de comandos, los formatos de salida, los procedimientos operativos, las validaciones, las limitaciones y la solución de problemas.

Para una visión general, instalación y ejecución rápida, consulte [README.md](README.md).

## Contenido

1. [Introducción](#1-introducción)
2. [Datos de entrada](#2-datos-de-entrada)
3. [Modelo de clasificación](#3-modelo-de-clasificación)
4. [Módulos de la herramienta](#4-módulos-de-la-herramienta)
5. [Interfaz de línea de comandos](#5-interfaz-de-línea-de-comandos)
6. [Archivos de resultados](#6-archivos-de-resultados)
7. [Diccionarios y overrides](#7-diccionarios-y-overrides)
8. [Procedimientos operativos](#8-procedimientos-operativos)
9. [Validaciones y controles de integridad](#9-validaciones-y-controles-de-integridad)
10. [Consideraciones funcionales y limitaciones](#10-consideraciones-funcionales-y-limitaciones)
11. [Buenas prácticas](#11-buenas-prácticas)
12. [Solución de problemas](#12-solución-de-problemas)
13. [Anexos](#13-anexos)

---

## 1. Introducción

### 1.1 Objetivo

Asignar a cada programa académico una división de la Universidad del Norte y registrar el resultado en la columna `DIVISION_UNINORTE` de los archivos de programas y de estudiantes, conservando intactos todos los datos originales.

### 1.2 Principios de diseño

| Principio | Descripción |
|---|---|
| Determinismo | Las mismas entradas y las mismas reglas producen siempre las mismas salidas. |
| Trazabilidad | Cada división puede rastrearse hasta su origen: referencia institucional, override, registro histórico o votación. |
| Prevalencia institucional | Las decisiones institucionales (`ProgramasUN.xlsx` y overrides) prevalecen sobre la clasificación automática. |
| Integridad | Los datos originales se verifican contra la salida antes de publicarla. |
| Revisión humana | Los casos de baja confianza no se asignan en silencio: se envían a una lista de revisión. |

### 1.3 Audiencia

- **Usuarios finales:** ejecutan la herramienta, interpretan los resultados y resuelven los programas por revisar.
- **Administradores:** mantienen las reglas (`diccionarios.py`), la configuración (`config.py`) y las dependencias.

### 1.4 Glosario

| Término | Definición |
|---|---|
| SNIES | Sistema Nacional de Información de la Educación Superior. Cada programa tiene un código SNIES. |
| NBC | Núcleo Básico del Conocimiento del programa. |
| CINE | Clasificación Internacional Normalizada de la Educación; la herramienta usa el campo detallado. |
| División | Unidad académica de la Universidad del Norte a la que se asigna el programa. |
| Capa | Fuente de evidencia de la votación: Capa 1 (SNIES), Capa 2 (nombre) y Capa 3 (NBC y CINE). |
| Puntaje | Suma de los pesos de las capas que votan por la división ganadora. |
| Confianza | Nivel ALTA, MEDIA o BAJA derivado del puntaje y del margen sobre la segunda división. |
| Override | Corrección manual por nombre de programa registrada en `diccionarios.py`. |
| Retroalimentación | Historial de clasificaciones verificadas (`retroalimentacion.json`) que se reutiliza en cada ejecución. |
| Referencia fija | División que se impone a un SNIES: la de `ProgramasUN.xlsx` o la clasificación final de `Programas.xlsx`. |
| Forma canónica | Representación de un nombre sin conectores, con términos equivalentes unificados y palabras en orden alfabético. Permite reconocer el mismo nombre con otro orden de palabras. |
| Lista de revisión | Archivo de `Revision/` con los programas de confianza BAJA. |

---

## 2. Datos de entrada

### 2.1 Origen y responsabilidad de cada archivo

| Archivo | Origen | Observaciones |
|---|---|---|
| `Fuentes/Programas.xlsx` | Documento de salida de la herramienta [ETL-PROGRAMAS-SNIES](https://github.com/dirplaneacionun/ETL-PROGRAMAS-SNIES). | Catálogo de programas del SNIES. Se procesa primero. |
| `Fuentes/Consolidado.parquet` y los cinco archivos `Fuentes/Estudiantes *.parquet` | Documentos de salida de la herramienta [CONSOLIDAR-BASES-SNIES](https://github.com/dirplaneacionun/CONSOLIDAR-BASES-SNIES). | Bases consolidadas: inscritos, admitidos, matriculados, matriculados en primer curso y graduados. |
| `Fuentes/ProgramasUN.xlsx` | Documento de salida de la herramienta [ETL-PROGRAMAS-SNIES](https://github.com/dirplaneacionun/ETL-PROGRAMAS-SNIES) con los registros filtrados únicamente de la Universidad del Norte. | Contiene la columna adicional `DIVISION_UNINORTE`, construida con los criterios institucionales de la universidad. |

La herramienta **solo lee** los archivos de `Fuentes/`; nunca los modifica.

> **Restricción sobre `ProgramasUN.xlsx`.** Sus clasificaciones responden a criterios institucionales, por lo que solo pueden ajustarse de forma manual por el personal responsable. Un error detectado en este archivo se corrige en el archivo mismo, no en la herramienta. Para cualquier otro programa, la corrección se realiza mediante overrides por nombre (sección 7).

### 2.2 Archivos procesables

El menú y la opción `-a` utilizan este orden:

| N.º | Archivo |
|---|---|
| 1 | `Programas.xlsx` |
| 2 | `Consolidado.parquet` |
| 3 | `Estudiantes inscritos.parquet` |
| 4 | `Estudiantes admitidos.parquet` |
| 5 | `Estudiantes matriculados.parquet` |
| 6 | `Estudiantes matriculados en primer curso.parquet` |
| 7 | `Estudiantes graduados.parquet` |

### 2.3 Columnas

| Concepto | `Programas.xlsx` | Parquet | `ProgramasUN.xlsx` | Obligatoriedad |
|---|---|---|---|---|
| Código SNIES | `CODIGO_SNIES_DEL_PROGRAMA` | `CODIGO_SNIES_DEL_PROGRAMA` | `CODIGO_SNIES_DEL_PROGRAMA` | Requerida |
| Nombre del programa | `NOMBRE_DEL_PROGRAMA` | `PROGRAMA_ACADEMICO` | `NOMBRE_DEL_PROGRAMA` | Requerida |
| NBC | `NUCLEO_BASICO_DEL_CONOCIMIENTO` | `NUCLEO_BASICO_DEL_CONOCIMIENTO_NBC` | — | Requerida |
| CINE detallado | `CINE_F_2013_AC_CAMPO_DETALLADO` | `DESC_CINE_CAMPO_DETALLADO` | — | Opcional |
| División | — | — | `DIVISION_UNINORTE` | Requerida en `ProgramasUN.xlsx` |
| Periodo | — | `AÑO`, `SEMESTRE` | — | Opcional |

- Si falta una columna requerida, el archivo se omite con un mensaje de error y el resto continúa.
- Si falta el CINE detallado, se registra una advertencia y el NBC aporta el peso total de la Capa 3.
- `AÑO` y `SEMESTRE` se utilizan para determinar el registro más reciente de un SNIES cuando su división es dudosa.
- Los archivos a procesar **no** deben contener `DIVISION_UNINORTE`; si la contienen, la ejecución se detiene.

### 2.4 Lectura de los datos

- Los archivos Excel se leen conservando cada celda tal como viene: el texto sigue siendo texto y no se infieren números, de modo que códigos largos guardados como texto no se alteran.
- Los archivos Parquet se leen con su esquema original, que se reproduce en la salida.

---

## 3. Modelo de clasificación

### 3.1 Votación por capas

Cada registro recibe votos de tres capas. El puntaje de una división es la suma de los pesos de las capas que votan por ella.

| Capa | Evidencia | Peso |
|---|---|---|
| Capa 1 | División asociada al código SNIES (`ProgramasUN.xlsx`, retroalimentación y clasificación final de `Programas.xlsx`). | 0,50 |
| Capa 2 | División de un programa de nombre idéntico o similar. | 0,25 |
| Capa 3 | NBC (0,10) y CINE detallado (0,15). | 0,25 |

El peso de la Capa 1 es mayor o igual que la suma de las demás capas, de modo que la división de un SNIES conocido no se modifica por la acción conjunta de las otras capas. Las demás capas determinan la confianza.

#### Capa 2: coincidencia por nombre

Los nombres se normalizan (minúsculas, sin tildes ni puntuación). La búsqueda aplica, en orden:

1. Coincidencia exacta.
2. Coincidencia por forma canónica (mismo nombre con otro orden de palabras, otros conectores o términos equivalentes).
3. Coincidencia con caracteres dañados de la fuente: `¿` y `�` se tratan como una letra cualquiera.
4. Similitud por palabras de contenido: se excluyen conectores y palabras de nivel (especialización, maestría, doctorado, pregrado, tecnología, técnico, profesional, licenciatura y similares) y se comparan las palabras restantes. Una palabra coincide si es idéntica o comparte un prefijo de al menos 5 letras (en ese caso cuenta 0,8). La similitud es el número de coincidencias dividido por el menor número de palabras de ambos nombres y debe ser al menos **0,70**. El nombre evaluado debe tener al menos dos palabras de contenido.

Con igual similitud prevalece la referencia con más palabras coincidentes y, si persiste el empate, la primera. Los overrides cuyo nombre tiene una sola palabra de contenido, o que contienen caracteres dañados, solo coinciden por nombre exacto.

Para los programas sin SNIES conocido de `Programas.xlsx`, también votan por nombre los programas del mismo archivo cuyo SNIES ya tiene división verificada.

#### Capa 3: NBC y CINE

| Diccionario | Comportamiento |
|---|---|
| `NBC_EXCLUSIVO` | El NBC se asigna directamente a una división. |
| `NBC_AMBIGUO` | El NBC se resuelve con reglas ordenadas por campo (`nombre` o `cine_detallado`) y patrón; la primera coincidencia determina la división. Si ninguna coincide, se usa la división por defecto del NBC (puede no existir). |
| `NBC_ALIAS` | Equivalencias de variantes del NBC en la fuente con su clave del catálogo. |
| `CINE_EXCLUSIVO` | El CINE detallado se asigna directamente a una división. |

- Si NBC y CINE votan por la misma división, aportan 0,25 en conjunto.
- Si falta uno de los dos, el otro aporta los 0,25.
- Si discrepan, se resuelve un solo voto con el peso conjunto: cuando el CINE es genérico (por ejemplo, «No clasificado» o «Programas y certificaciones interdisciplinares»), prevalece el NBC; en los demás casos prevalece la división con más keywords de `KEYWORDS` presentes en el nombre y, en empate, el NBC.
- Un NBC «Sin clasificar» solo vota si una de sus reglas por nombre coincide; si no, no emite voto.

### 3.2 Decisión y confianza

| Confianza | Condición | Requiere revisión |
|---|---|---|
| ALTA | Puntaje ≥ 0,60 | No |
| MEDIA | Puntaje ≥ 0,35 y margen sobre la segunda división ≥ 0,10 | No |
| BAJA | Puntaje ≥ 0,15 y margen ≥ 0,05 | Sí |
| Sin ganador claro | Puntaje o margen inferiores a los de BAJA | Sí, con `OTRO` |

Reglas complementarias:

- Si no hay ganador claro pero el SNIES es conocido, se asigna la división del SNIES con confianza BAJA y revisión.
- Si no hay SNIES conocido y la votación empata en el primer lugar con la división del nombre, se asigna la del nombre.
- Sin ningún voto, el resultado es `OTRO` con confianza BAJA y revisión.

### 3.3 Refinamiento

Se aplica una sola pasada a los registros de confianza BAJA (y MEDIA con inconsistencia entre capas):

1. **Consenso por vecindario.** Los registros con la misma combinación de NBC y CINE detallado que otros clasificados con confianza ALTA adoptan su división si en el vecindario hay al menos 3 registros y una división reúne al menos el 90 %. Nunca se contradice un SNIES conocido.
2. **Keywords.** Para los registros de confianza BAJA restantes se puntúan las keywords de cada división en el nombre (coincidencia de texto o de prefijo); se adopta la división si su puntaje es suficiente y supera claramente a la segunda.
3. **Capa 3 sin SNIES conocido.** Los registros de confianza BAJA sin SNIES conocido toman la división votada por la Capa 3 (NBC o, si no votó, CINE), cuando existe.

El refinamiento puede sacar un registro de revisión, pero no reemplaza las decisiones institucionales posteriores.

### 3.4 Decisiones que prevalecen sobre la votación

Se aplican en este orden; cada etapa reemplaza a la anterior y deja el registro con confianza ALTA y sin revisión:

| Etapa | Descripción | Etiqueta de origen |
|---|---|---|
| 1. Override por nombre | Corrección de `NOMBRE_DIVISION_OVERRIDE`: nombre exacto, con caracteres dañados, truncado por la fuente (a partir de 80 caracteres) o con el mismo orden de palabras equivalente. | `OVERR.` |
| 2. División fija por SNIES | La clasificación final de `Programas.xlsx` para el mismo SNIES, aplicada a los archivos de estudiantes. | `PROGR.` |
| 3. `ProgramasUN.xlsx` | División institucional del SNIES. Prevalece sobre todo lo anterior. | `UN` |

Los SNIES que quedaron en revisión en `Programas.xlsx` también quedan en revisión, con la misma división, en los archivos de estudiantes.

### 3.5 Programas renombrados

Un SNIES puede aparecer con distintos nombres a lo largo del tiempo. La herramienta lo gestiona así:

- **Archivos de estudiantes.** Un registro cuyo nombre es distinto al vigente del programa y que tiene override propio conserva la división de ese override. Un nombre ya registrado en la retroalimentación conserva su división registrada (`REGIS.`). Un nombre nuevo de un SNIES registrado se clasifica por votación sin la Capa 1 (`N.NOMB`): si la confianza es ALTA o MEDIA se adopta; si es BAJA, se conserva la división del SNIES y el registro va a revisión.
- **`Programas.xlsx`.** Un programa renombrado sin override propio, o cuyo override fue eliminado, se reevalúa con el mismo criterio de nombre nuevo, para que no conserve en silencio la división de su nombre anterior.
- Un mismo SNIES puede tener divisiones distintas solo si corresponden a nombres distintos; un mismo SNIES con un mismo nombre tiene una sola división en todos los archivos.

### 3.6 Consistencia entre nombres equivalentes

Los nombres con la misma forma canónica (por ejemplo, «gestión e innovación de empresas» e «innovación y gestión de empresas») deben tener una sola división. Para los programas decididos por votación, se adopta la división ya decidida del nombre equivalente o, entre equivalentes nuevos sin referencia, la de mayor puntaje, con revisión.

### 3.7 Origen de la división

Cada registro se etiqueta internamente con el origen de su división. El resumen por archivo informa el porcentaje de registros por origen:

| Columna del resumen | Origen |
|---|---|
| `UN` | Fija por `ProgramasUN.xlsx`. |
| `PROGR.` | Fija por la clasificación final de `Programas.xlsx` para el mismo SNIES (solo archivos de estudiantes). |
| `OVERR.` | Override por nombre. |
| `SNIES` | Votación con SNIES conocido. |
| `NUEVO` | Votación sin SNIES conocido (programas nuevos). |
| `REGIS.` | Nombre ya registrado en la retroalimentación (solo archivos de estudiantes). |
| `N.NOMB` | Nombre nuevo de un SNIES registrado (solo archivos de estudiantes). |

### 3.8 Puntaje

`PUNTAJE_TOTAL` es el puntaje de la votación por capas, entre 0 y 1. No se recalcula cuando la división se fija por override, por referencia fija o por `ProgramasUN.xlsx`, por lo que no debe interpretarse como la confianza de la división final.

---

## 4. Módulos de la herramienta

### 4.1 `pipeline_divisiones.py` — orquestación

| Elemento | Función |
|---|---|
| `main` | Interpreta argumentos, presenta el menú, configura el registro y devuelve el código de salida. |
| `menu_seleccion` | Menú interactivo (hasta 3 intentos). |
| `ejecutar` | Flujo completo: validaciones, referencias, procesamiento por archivo, verificaciones finales y retroalimentación. |
| `procesar_archivo` | Clasifica, resume, compara, guarda y exporta la lista de revisión de un archivo (o solo clasifica y compara en simulación). |
| `clasificar_archivo_completo` | Votación, refinamiento y decisiones prevalentes de un archivo. |
| `imprimir_tabla_final` | Tabla resumen, programas por revisar y advertencias finales. |
| `_veredicto_final` | Línea final con resultado, tiempo y cambios, y código de salida. |

### 4.2 `clasificar_divisiones.py` — núcleo

| Grupo | Funciones principales |
|---|---|
| Referencias | `cargar_referencias`, `enriquecer_snies_map`, `enriquecer_nombre_map`, `preparar_ref_tokens`. |
| Votación | `capa2_nombre`, `capa3_votar`, `decidir_clasificacion`, `clasificar_dataframe`. |
| Refinamiento | `refinamiento` (consenso por vecindario y keywords). |
| Decisiones prevalentes | `aplicar_nombre_overrides`, `aplicar_division_por_snies`, `aplicar_division_por_nombre`, `unificar_division_por_snies`, `unificar_division_por_forma_canonica`, `revisar_referencias_dudosas`. |
| Retroalimentación | `cargar_retroalimentacion`, `fusionar_retroalimentacion`, `guardar_retroalimentacion`, `construir_registro`. |
| Verificaciones finales | `verificar_division_por_snies`, `verificar_division_por_forma_canonica`. |
| Salidas | `guardar_parquet`, `guardar_excel_con_formato`, `exportar_revision`, `comparar_con_salida_anterior`, `imprimir_resumen`. |

### 4.3 `diccionarios.py` — reglas de negocio

Contiene el catálogo `DIVISIONES` (la fuente única de divisiones válidas; `OTRO` se agrega automáticamente) y los diccionarios descritos en la [sección 7](#7-diccionarios-y-overrides).

### 4.4 `config.py` — configuración

Define rutas, archivos procesables, columnas por tipo de archivo, pesos, umbrales, parámetros de refinamiento y límites de conservación. Véase el [anexo B](#anexo-b-parámetros-de-configuración).

### 4.5 `validaciones.py` — validaciones

Valida pesos, catálogo, `ProgramasUN.xlsx`, diccionarios, columnas de cada archivo y archivos bloqueados, y verifica la integridad de cada salida contra su fuente.

### 4.6 `normalizar.py` — normalización

Normaliza textos (mayúsculas o minúsculas, sin tildes ni puntuación, espacios unificados, incluidos espacios no separables) y calcula la forma canónica de un nombre.

### 4.7 `utils.py` — registro y consola

Configura el registro (consola y archivo), el color, las barras de progreso, la búsqueda de archivos sin distinguir mayúsculas y la rotación de archivos antiguos.

---

## 5. Interfaz de línea de comandos

### 5.1 Menú interactivo

Al ejecutar sin `-a`, se presenta:

```
============================================================
  PIPELINE DE CLASIFICACION - UNINORTE
============================================================

Archivos disponibles:

  [0] TODOS
  [1] Programas.xlsx
  [2] Consolidado.parquet
  ...
Ingrese los numeros separados por coma (ej: 1,3,5) o 0 para procesar todos.

Seleccion:
```

- Se aceptan números separados por coma; `0` selecciona todos.
- Ante una entrada inválida se permiten hasta 3 intentos. Sin selección, o sin entrada estándar disponible, la ejecución se cancela con código 1.

### 5.2 Argumentos

| Argumento | Comportamiento |
|---|---|
| `-a N[,N...]`, `--archivos` | Selecciona archivos sin mostrar el menú. Un número fuera de rango o una entrada no numérica produce un mensaje y código 1. |
| `-s`, `--simular` | Ejecuta la clasificación y la comparación sin escribir `Salidas`, `Revision` ni `retroalimentacion.json`, y sin verificar bloqueos de archivos. Solo se escribe el archivo de registro. |
| `-v`, `--verbose` | Muestra en consola todo el detalle. |
| `-h`, `--help` | Muestra la ayuda. |

### 5.3 Elementos de la consola

Cada línea tiene el formato `HH:MM:SS [NIVEL] mensaje`.

| Elemento | Comportamiento esperado |
|---|---|
| Inicio | `Iniciando pipeline (N archivo(s)): ...`. En simulación: `Iniciando SIMULACION (sin escribir archivos)`. |
| Validaciones | `Validacion de referencias: OK`, `Validacion de diccionarios: OK`. |
| Huella del diccionario | `Diccionario: huella <código> (N overrides, N reglas NBC, ...)`. Identifica la versión de `diccionarios.py` con la que se produce la salida. |
| Retroalimentación | `Retroalimentacion: N entradas previas`. |
| Encabezado de archivo | Separador y `[n/N] Procesando: <archivo>`. |
| Comparación | `Sin cambios de division respecto a la salida anterior (N registros)` o `Cambios respecto a la salida anterior: N registros cambian de division (N SNIES)` seguido de las transiciones principales (`DIVISION ANTERIOR -> DIVISION NUEVA`). Si la fuente cambió de filas, se compara por (SNIES, nombre). |
| Guardado de Excel | `Guardando Excel (N filas, puede tardar)...` (proceso lento). |
| Resultado del archivo | `✔ <archivo>: N registros · N programas por revisar · <cambios> · integridad verificada · <tiempo>`. `✖` indica un archivo con error. |
| Verificaciones finales | Consistencia por SNIES y por nombres equivalentes entre archivos, y resumen de SNIES renombrados. |
| Retroalimentación | `Retroalimentacion guardada: N entradas totales (+N nuevas[, N actualizadas])`. |
| Tabla resumen | Por archivo: registros, porcentaje por origen (sección 3.7), registros por revisar y tiempo. |
| Programas por revisar | Lista de hasta 10 programas por archivo con SNIES, nombre, división propuesta y confianza, y la indicación para resolverlos. |
| Cierre | Rutas de las salidas y del registro, y la línea final. |

**Línea final**

| Línea | Significado |
|---|---|
| `COMPLETADO en <tiempo>: N/N archivos OK; ...` | Ejecución exitosa; informa los registros que cambiaron de división. |
| `SIMULACION COMPLETADA en <tiempo>: ...; no se escribio ningun archivo` | Simulación exitosa. |
| `TERMINADO CON ERRORES en <tiempo>: <motivos>` | Hubo archivos con error, retroalimentación no guardada o inconsistencias entre archivos. Código de salida 1. |

**Color** (solo en terminales interactivos; se desactiva con la variable `NO_COLOR`)

| Color | Uso |
|---|---|
| Verde | Resultado satisfactorio. |
| Amarillo | Advertencias y programas pendientes de revisión. |
| Rojo | Errores. |
| Atenuado | Detalle de depuración (con `-v`). |

**Barras de progreso.** Se muestran de forma transitoria (en el flujo de errores estándar) durante la clasificación de combinaciones únicas, el procesamiento de lotes de 500.000 filas y las fases del refinamiento. Se ocultan cuando la salida no es un terminal.

**Detalle.** Sin `-v`, la consola muestra un resumen; el archivo de registro de `Logs/` siempre contiene el detalle completo, sin color.

### 5.4 Códigos de salida

| Código | Significado |
|---|---|
| `0` | Ejecución completada sin errores. |
| `1` | Validación fallida, archivo con error, inconsistencia entre archivos, retroalimentación no guardada o argumentos inválidos. |
| `130` | Interrupción por el usuario (Ctrl+C). El mensaje indica si la retroalimentación ya se había guardado. |

---

## 6. Archivos de resultados

### 6.1 `Salidas/`

Cada archivo conserva el mismo nombre y formato que su fuente:

- Todas las columnas originales, con los mismos valores, tipos y orden de filas y columnas.
- Dos columnas adicionales al final:

| Columna | Tipo | Descripción |
|---|---|---|
| `DIVISION_UNINORTE` | Texto | División asignada: una de las nueve del catálogo u `OTRO`. |
| `PUNTAJE_TOTAL` | Decimal | Puntaje de la votación (sección 3.8). |

Los datos de trabajo (confianza, votos por capa, consenso, origen y la marca de revisión) no se exportan. Los archivos Excel se escriben con precisión completa de números decimales y sin formato adicional; los Parquet conservan el tipo de cada columna original.

### 6.2 `Revision/`

Un archivo `Revision <archivo>.xlsx` por cada archivo procesado, regenerado en cada ejecución. Sin programas pendientes contiene solo los encabezados. Cada fila es un programa (agrupado por SNIES, nombre, NBC, CINE y votos) ordenado por número de registros.

| Columna | Descripción |
|---|---|
| Columnas de origen | SNIES, nombre, NBC y CINE detallado del programa. |
| `DIVISION_UNINORTE` | División propuesta por la votación. |
| `CONFIANZA` | Nivel de confianza de la propuesta. |
| `VOTO_CAPA1`, `VOTO_CAPA2_NOMBRE`, `VOTO_CAPA3_NBC`, `VOTO_CAPA3_CINE` | División votada por cada capa (vacío si la capa no votó). |
| `PUNTAJE_TOTAL` | Puntaje de la votación. |
| `REGISTROS` | Número de registros del archivo que corresponden al programa. |
| `NOMBRE_NORMALIZADO` | Clave exacta con la que un override identifica el nombre. |
| `OVERRIDE_SUGERIDO` | Línea completa lista para pegar en `NOMBRE_DIVISION_OVERRIDE`, con la división propuesta. |

### 6.3 `Retroalimentacion/`

`retroalimentacion.json` es un objeto JSON cuyas claves son los códigos SNIES (los valores del ejemplo son ilustrativos):

```json
{
  "19": {
    "division": "ESCUELA DE NEGOCIOS",
    "origen": "OVERRIDE",
    "detalle": "administracion de empresas",
    "fecha": null,
    "nombre": "administracion de empresas",
    "nombres": {
      "administracion de empresas": {
        "division": "ESCUELA DE NEGOCIOS",
        "fuentes": ["Consolidado.parquet", "Programas.xlsx"],
        "desde": 2014,
        "hasta": 2025
      }
    }
  },
  "_meta": { "count": 32220, "formato": 4, "registro_nombres": true,
             "origenes": { "PROGRAMAS_UN": 358, "OVERRIDE": 12814, "HISTORICO": 19048 },
             "diccionario": "<huella>" }
}
```

| Campo | Descripción |
|---|---|
| `division` | División verificada del SNIES. |
| `origen` | `PROGRAMAS_UN` (fijada por `ProgramasUN.xlsx`), `OVERRIDE` (fijada por un override), `VOTACION` (votación confirmada) o `HISTORICO` (anterior a la trazabilidad de procedencia). |
| `detalle` | Nombre del override que fijó la división, si aplica. |
| `fecha` | Fecha (AAAA-MM-DD) del último cambio de división, o `null` si no cambió desde que se lleva el registro. |
| `nombre` | Nombre vigente con el que se verificó la división; permite detectar renombres. |
| `nombres` | Todos los nombres con que el programa aparece en las fuentes, con su división, archivos y años. |
| `_meta` | Cantidad de entradas, formato, procedencias y huella del diccionario con el que se guardó. |

Qué se guarda:

- Se guardan `ProgramasUN.xlsx`, los overrides y las clasificaciones de `Programas.xlsx` con confianza ALTA o MEDIA.
- No se guardan los programas decididos solo por votación sin SNIES verificado (se reevalúan en cada ejecución hasta que un override los fije) ni los de confianza BAJA.
- Las entradas de SNIES ausentes de las fuentes se conservan sin cambios.

**Copias de seguridad.** Antes de modificar el historial se crea `retroalimentacion_AAAA-MM-DD_HH-MM-SS.json.bak`, donde `AAAA-MM-DD_HH-MM-SS` es la fecha y la hora local de creación (año-mes-día_hora-minuto-segundo, en formato de 24 horas); se conservan las últimas 10. Si `retroalimentacion.json` está ilegible, la ejecución no continúa ni lo sobrescribe.

### 6.4 `Logs/`

`pipeline_AAAA-MM-DD_HH-MM-SS.log` (misma convención de fecha y hora que las copias de seguridad): registro completo de la ejecución, con todos los niveles, sin color y con las trazas de los errores. Se conservan los últimos 10.

---

## 7. Diccionarios y overrides

### 7.1 Diccionarios de `diccionarios.py`

| Diccionario | Contenido |
|---|---|
| `DIVISIONES` | Catálogo de las nueve divisiones. `DIVISIONES_VALIDAS` agrega `OTRO`. |
| `NBC_EXCLUSIVO` | NBC con una sola división posible. |
| `NBC_AMBIGUO` | NBC cuya división depende del programa: reglas ordenadas `(campo, patrón, división)` y división por defecto. Los campos válidos son `nombre` y `cine_detallado`. |
| `NBC_ALIAS` | Variantes del NBC en la fuente y su clave equivalente. |
| `CINE_EXCLUSIVO` | CINE detallado con una sola división posible. |
| `KEYWORDS` | Palabras clave por división, usadas para resolver conflictos NBC–CINE y en el refinamiento. |
| `CINE_VAGOS_PATTERNS` | Patrones de CINE genérico que no deben prevalecer sobre el NBC. |
| `TERMINOS_EQUIVALENTES` | Pares de palabras equivalentes (por ejemplo, `empresarial` → `empresa`) usadas en la forma canónica. |
| `NOMBRE_DIVISION_OVERRIDE` | Correcciones manuales: nombre normalizado → división. |

Las reglas de `NBC_AMBIGUO` se evalúan en orden y gana la primera coincidencia; por ello, las reglas específicas deben ubicarse antes que las generales.

### 7.2 Formato de un override

```python
"nombre normalizado del programa": "DIVISION DEL CATALOGO",
```

- El nombre se escribe **normalizado**: minúsculas, sin tildes (la `ñ` pasa a `n`), con la puntuación `, ; : . - / ( )` reemplazada por espacios y los espacios múltiples unificados. Ejemplo: `ESPECIALIZACIÓN EN SEGUROS` → `especializacion en seguros`.
- La división debe ser exactamente un valor del catálogo, incluido `OTRO`.
- Se aplica a **todos** los programas con ese nombre, de cualquier SNIES, en todos los archivos.
- Las variantes con caracteres dañados (`¿`, `�`), los nombres truncados por la fuente (desde 80 caracteres) y el mismo nombre con otro orden de palabras, conectores o términos equivalentes toman el override sin necesidad de agregarlos.
- Las erratas sin esos caracteres son nombres distintos y requieren su propia entrada.
- Las claves deben ser nombres de programa, no códigos SNIES: la división de un SNIES concreto la fijan `ProgramasUN.xlsx` y la retroalimentación.
- Las entradas nuevas se agregan al final del diccionario, agrupadas por tema con un encabezado `# --- Tema → DIVISION ---`. No se reordena ni se ordena alfabéticamente el diccionario: con igual similitud en la Capa 2, prevalece la referencia que aparece primero.

### 7.3 Efecto de un override

- Fija la división del programa con confianza ALTA y sin revisión.
- Se incorpora a la Capa 2 como referencia: programas nuevos con nombre similar votan esa división. Los overrides de una sola palabra de contenido solo coinciden por nombre exacto.
- La división queda guardada en la retroalimentación con procedencia `OVERRIDE`.

### 7.4 Validaciones automáticas de los diccionarios

Antes de cada ejecución se comprueba y, ante un error, se detiene el proceso:

- Toda división usada pertenece al catálogo.
- Los campos y patrones de las reglas de `NBC_AMBIGUO` son válidos y no vacíos.
- No hay claves repetidas con valores distintos (las repetidas con el mismo valor generan una advertencia).
- Un override con caracteres dañados no contradice a su nombre limpio equivalente.
- Un override y su nombre truncado, o dos overrides con el mismo nombre en otro orden de palabras, tienen la misma división.
- Las reglas de `NBC_AMBIGUO` son alcanzables: una regla cuyo patrón contiene el de una regla anterior del mismo campo nunca se aplicaría; es un error si fija otra división y una advertencia si es redundante.
- Los `TERMINOS_EQUIVALENTES` son palabras simples y no forman cadenas.
- Las claves de `NOMBRE_DIVISION_OVERRIDE` son nombres, no códigos.

Se generan advertencias, sin detener la ejecución, ante dos overrides iguales salvo una errata en el nivel (por ejemplo, `especilizacion` y `especializacion`) con divisiones distintas.

---

## 8. Procedimientos operativos

### 8.1 Ejecución completa ante una actualización de datos

1. Reemplazar los archivos de `Fuentes/` por los nuevos documentos generados por [ETL-PROGRAMAS-SNIES](https://github.com/dirplaneacionun/ETL-PROGRAMAS-SNIES) y [CONSOLIDAR-BASES-SNIES](https://github.com/dirplaneacionun/CONSOLIDAR-BASES-SNIES).
2. Cerrar en cualquier aplicación (por ejemplo, Excel) los archivos de `Salidas/`, `Revision/` y `retroalimentacion.json`.
3. Abrir una terminal en la carpeta del proyecto y ejecutar `python Scripts/pipeline_divisiones.py`.
4. Seleccionar `0` (todos).
5. Revisar la línea final. Con `COMPLETADO`, verificar en la tabla resumen la columna `REVISAR` y los cambios respecto a la salida anterior.
6. Si hay programas por revisar, continuar en 8.2.

### 8.2 Resolver programas por revisar

1. Abrir `Revision/Revision Programas.xlsx` (y las listas de los demás archivos si tienen filas). Revisar el nombre, el NBC, el CINE, los votos por capa y la división propuesta.
2. Decidir la división correcta del programa.
3. Copiar el valor de `OVERRIDE_SUGERIDO` al final de `NOMBRE_DIVISION_OVERRIDE` en `Scripts/diccionarios.py`, bajo un encabezado de tema. Si la división decidida difiere de la propuesta, modificar el valor entre comillas de la derecha.
4. Guardar y volver a ejecutar (8.1). El programa queda fijado y sale de la lista de revisión.

Debe registrarse un override aunque la división propuesta sea correcta: sin él, el programa se reevalúa y vuelve a la lista en cada ejecución.

### 8.3 Agregar o ajustar una regla

Cuando varios programas de una misma familia requieren revisión, además de los overrides conviene ajustar una regla para que los programas futuros reciban la división correcta:

1. Identificar el NBC de los programas y la regla de `NBC_AMBIGUO` (campo `nombre`, patrón y división) que corresponde.
2. Ubicar la regla antes de las reglas generales que podrían capturar el mismo nombre.
3. Si el CINE vota otra división y debe prevalecer el NBC, agregar la keyword correspondiente a la división en `KEYWORDS`.
4. Agregar overrides para los programas existentes: las reglas solo determinan los programas nuevos, ya que los SNIES conocidos conservan su división por la Capa 1.
5. Validar el cambio con la simulación (8.4).

### 8.4 Evaluar un cambio sin modificar resultados (simulación)

1. Ejecutar `python Scripts/pipeline_divisiones.py -a 0 -s`.
2. Revisar `Cambios respecto a la salida anterior` de cada archivo: solo deben cambiar los programas que se buscaba corregir.
3. Verificar que `Programas por revisar` sea el esperado.
4. Si el resultado es correcto, ejecutar sin `-s` para publicarlo.

La simulación no escribe `Salidas`, `Revision` ni la retroalimentación y puede ejecutarse con archivos de resultados abiertos.

### 8.5 Ejecución parcial

- `-a 1` procesa solo `Programas.xlsx`.
- `-a N` con archivos de estudiantes y sin `Programas.xlsx` clasifica este último en memoria, sin guardarlo, para mantener el resultado idéntico al de una ejecución completa; requiere que `Programas.xlsx` exista en `Fuentes/`.
- Los nombres de todos los Parquet presentes en `Fuentes/` se leen siempre, para que el resultado no dependa de la selección.
- Tras cambiar `diccionarios.py`, conviene ejecutar todos los archivos para mantener consistencia entre ellos. Una ejecución parcial deja los demás archivos con la versión anterior hasta la siguiente ejecución completa.

### 8.6 Recuperar la retroalimentación

Si `retroalimentacion.json` está corrupto o ilegible:

1. Cerrar cualquier aplicación que lo use.
2. Copiar la copia `.bak` más reciente de `Retroalimentacion/` (la de fecha y hora mayores en su nombre) y renombrarla a `retroalimentacion.json`.
3. Ejecutar de nuevo.

### 8.7 Actualizar una dependencia

1. Modificar la versión en `requirements.txt` e instalar.
2. Ejecutar una simulación y luego la ejecución completa.
3. Verificar que no haya errores, que la integridad se verifique en todos los archivos y que no existan cambios inesperados de división.

---

## 9. Validaciones y controles de integridad

### 9.1 Previas a la clasificación

| Control | Detalle |
|---|---|
| Pesos | Suman 1,00 y `PESO_CAPA1` es mayor o igual que la suma de las demás capas. Se advierte si `UMBRAL_MEDIA` no supera el peso de la Capa 2. |
| Catálogo | Sin divisiones vacías ni duplicadas; `OTRO` no se repite. |
| `ProgramasUN.xlsx` | Existe, contiene las columnas requeridas, usa solo divisiones del catálogo y no repite un SNIES con divisiones distintas. Un nombre con divisiones distintas genera una advertencia. |
| Diccionarios | Sección 7.4. |
| Archivos a procesar | Existen, son legibles y no contienen `DIVISION_UNINORTE`. |
| Archivos de destino | No están bloqueados por otra aplicación (no aplica en simulación). |
| Retroalimentación | Legible, con claves numéricas y divisiones válidas. Las entradas inválidas se descartan con advertencia. |

### 9.2 Posteriores a cada archivo

| Control | Detalle |
|---|---|
| Integridad de la salida | Se escribe en un archivo temporal y se compara con la fuente: mismas filas, columnas originales en el mismo orden, y mismos valores y tipos. Si falla, la salida anterior se conserva junto con su lista de revisión. |
| Comparación | Se informa cuántos registros cambian de división frente a la salida vigente. |

### 9.3 Posteriores a todos los archivos

| Control | Detalle |
|---|---|
| Un SNIES con un nombre, una división | Un mismo SNIES con un mismo nombre debe tener una sola división en todos los archivos. |
| Nombres equivalentes | Los nombres con la misma forma canónica deben tener una sola división. |

El incumplimiento de estos controles produce `TERMINADO CON ERRORES` y el código de salida 1; los pares en revisión no cuentan como error, porque figuran en las listas de revisión.

---

## 10. Consideraciones funcionales y limitaciones

- **Dependencia de las entradas.** La calidad de la clasificación depende de la calidad de `Fuentes/`. Un cambio de nombres de columna en las herramientas ETL o CONSOLIDAR exige actualizar `config.py`.
- **Archivos fijos.** Los siete archivos procesables y sus nombres están definidos en `config.py`; un archivo con otro nombre no se procesa.
- **Programas nuevos.** Los programas sin SNIES conocido se clasifican solo con el nombre, el NBC y el CINE; son los de menor precisión y los más frecuentes en la lista de revisión.
- **`ProgramasUN.xlsx` es de solo lectura para la herramienta.** Prevalece sobre cualquier otra decisión.
- **Alcance de las reglas.** Las reglas de NBC y keywords se aplican a programas nuevos o sin SNIES conocido; no modifican la división de un SNIES ya verificado. Para ello se requiere un override.
- **Overrides globales por nombre.** Un override se aplica a todos los programas con ese nombre; no distingue por SNIES, institución ni nivel.
- **Orden de los overrides.** El orden afecta únicamente desempates de la Capa 2; no debe reordenarse.
- **Programas ausentes.** Si una nueva versión de `Programas.xlsx` omite programas, la retroalimentación conserva sus entradas, pero sus registros en los archivos de estudiantes pasan de la división fija a la votación, en la que la Capa 1 tiene el mayor peso.
- **Archivos de versiones anteriores.** Procesar una versión antigua de `Programas.xlsx` reemplaza `Salidas/Programas.xlsx` y actualiza el nombre vigente de sus SNIES con los nombres de esa versión.
- **Versiones de dependencias.** El guardado de Excel con precisión completa depende de funciones internas de `openpyxl` 3.1.x; las versiones están fijadas por esta razón.
- **Entorno validado.** Windows 11 y Python 3.14.6.
- **Tiempo de ejecución.** Del orden de 5 a 6 minutos con el volumen actual (el archivo consolidado supera los 3,1 millones de registros); `Programas.xlsx` es el archivo más lento por la escritura y verificación de Excel.
- **Comparación entre ejecuciones.** Compara únicamente la división; la lista de revisión de cada ejecución se informa por separado.

---

## 11. Buenas prácticas

1. Ejecutar siempre todos los archivos tras modificar `diccionarios.py` o actualizar `Fuentes/`.
2. Evaluar los cambios de reglas con la simulación (`-s`) antes de publicarlos.
3. Cerrar los archivos de resultados antes de ejecutar y revisar siempre la línea final.
4. Resolver los programas de `Revision/` con un override, aun cuando la propuesta sea correcta, para fijar la decisión.
5. Agrupar los overrides por tema con un encabezado y agregarlos al final del diccionario.
6. Verificar en `Cambios respecto a la salida anterior` que solo cambien los programas esperados.
7. Conservar la carpeta `Retroalimentacion/` y respaldar `retroalimentacion.json` fuera del proyecto antes de operaciones de riesgo.
8. No modificar `ProgramasUN.xlsx` salvo por el personal responsable de los criterios institucionales.
9. No actualizar dependencias sin ejecutar el flujo completo y verificar los resultados.
10. Consultar el archivo más reciente de `Logs/` ante cualquier error o advertencia.

---

## 12. Solución de problemas

| Mensaje o síntoma | Causa | Acción |
|---|---|---|
| `No se encontro ProgramasUN.xlsx en la carpeta Fuentes.` | Falta la referencia institucional. | Copiar `ProgramasUN.xlsx` a `Fuentes/`. |
| `ProgramasUN.xlsx no tiene las columnas: [...]` | Encabezados distintos a los esperados. | Verificar `CODIGO_SNIES_DEL_PROGRAMA`, `NOMBRE_DEL_PROGRAMA` y `DIVISION_UNINORTE`. |
| `ProgramasUN.xlsx tiene N fila(s) con division fuera del catalogo` | Valor de división inexistente. | Corregirlo en el archivo (responsable institucional). |
| `ProgramasUN.xlsx tiene N SNIES repetido(s) con divisiones distintas` | Dos divisiones para un SNIES. | Unificar la división en el archivo. |
| `Archivo '<nombre>' no encontrado en ...` | Falta un archivo seleccionado. | Copiarlo a `Fuentes/` con el nombre exacto. |
| `El archivo '<nombre>' ya contiene la columna DIVISION_UNINORTE` | La fuente ya fue clasificada. | Usar el archivo original de la herramienta ETL o CONSOLIDAR. |
| `[<archivo>] Faltan columnas requeridas: ...` | Faltan SNIES, nombre o NBC. | Verificar los encabezados (sección 2.3). El archivo se omite y se informa como error. |
| `Columna '...' (cine_detallado) no encontrada` | Falta el CINE. | Es una advertencia: la clasificación continúa solo con el NBC. |
| `N archivo(s) abiertos en otra aplicacion (p. ej. Excel) o de solo lectura` | Archivo de resultados en uso. | Cerrarlo y volver a ejecutar, o usar `-s`. |
| `No se pudo guardar '<archivo>'. El archivo esta abierto en otra aplicacion.` | El archivo se abrió durante la ejecución. | Cerrarlo y volver a ejecutar; se conserva la salida anterior. |
| `Errores en diccionarios (N)` | Reglas o overrides inválidos. | Corregir las entradas listadas (sección 7.4). |
| `Pesos de votacion invalidos (config.py)` | Los pesos no cumplen las condiciones. | Restablecer los valores de la sección 3.1. |
| `retroalimentacion.json esta corrupto o tiene un formato invalido` | Historial ilegible. | Restaurar la copia `.bak` (sección 8.6). |
| `N SNIES de retroalimentacion.json tienen la division de un override que ya no existe` | Se eliminó un override. | Es una advertencia: esos SNIES se reevalúan; restaurar el override si fue un error. |
| `N SNIES con divisiones distintas para un mismo nombre` | Inconsistencia entre archivos. | Fijar la división del nombre con un override y volver a ejecutar. |
| `N grupo(s) de nombres equivalentes ... con divisiones distintas` | Nombres equivalentes con divisiones diferentes. | Alinear la división con overrides. |
| `N SNIES ... tenian mas de una division por votacion: se unificaron ... y quedan en revision` | Un SNIES tuvo votos distintos por nombre. | Resolverlos desde la lista de revisión con overrides. |
| `Omitido: faltan las referencias de los parquets` | `Programas.xlsx` no pudo clasificarse o no se leyeron los parquets. | Revisar los errores anteriores y volver a ejecutar. |
| `La salida anterior no es comparable` | La salida previa carece de columnas o su estructura es distinta. | Informativo: no afecta al resultado. |
| `Parche de precision float64 no disponible` | Versión de `openpyxl` distinta a la fijada. | Instalar las versiones de `requirements.txt`. |
| `TERMINADO CON ERRORES` | Alguno de los anteriores. | Revisar los mensajes `[ERROR]` y `[WARNING]` y el archivo de `Logs/`. |
| Sin color en la consola | Salida redirigida, terminal sin soporte o `NO_COLOR` definida. | Comportamiento esperado. |

---

## 13. Anexos

### Anexo A. Catálogo de divisiones

| División | Valor en `DIVISION_UNINORTE` |
|---|---|
| Ciencias Básicas | `CIENCIAS BASICAS` |
| Ciencias de la Salud | `CIENCIAS DE LA SALUD` |
| Derecho, Ciencia Política y Relaciones Internacionales | `DERECHO, CIENCIA POLITICA Y RELACIONES INTERNACIONALES` |
| Escuela de Arquitectura, Urbanismo y Diseño | `ESCUELA DE ARQUITECTURA, URBANISMO Y DISEÑO` |
| Escuela de Negocios | `ESCUELA DE NEGOCIOS` |
| Humanidades, Artes y Ciencias Sociales | `HUMANIDADES, ARTES Y CIENCIAS SOCIALES` |
| Ingenierías | `INGENIERIAS` |
| Instituto de Educación | `INSTITUTO DE EDUCACION` |
| Instituto de Idiomas | `INSTITUTO DE IDIOMAS` |
| Sin división correspondiente | `OTRO` |

### Anexo B. Parámetros de configuración

| Parámetro | Valor | Descripción |
|---|---|---|
| `PESO_CAPA1` | 0,50 | Peso de la Capa 1 (SNIES). |
| `PESO_CAPA2_NOMBRE` | 0,25 | Peso de la Capa 2 (nombre). |
| `PESO_CAPA3_CINE` | 0,15 | Peso del CINE detallado. |
| `PESO_CAPA3_NBC` | 0,10 | Peso del NBC. |
| `UMBRAL_SIMILITUD_NOMBRE` | 0,70 | Similitud mínima de la Capa 2. |
| `UMBRAL_ALTA` | 0,60 | Puntaje mínimo de confianza ALTA. |
| `UMBRAL_MEDIA` | 0,35 | Puntaje mínimo de confianza MEDIA. |
| `MARGEN_MEDIA` | 0,10 | Margen mínimo de confianza MEDIA. |
| `UMBRAL_BAJA` | 0,15 | Puntaje mínimo de confianza BAJA. |
| `MARGEN_BAJA` | 0,05 | Margen mínimo de confianza BAJA. |
| `REFINAMIENTO_HABILITADO` | `True` | Activa el refinamiento. |
| `CONSENSO_MIN_REGISTROS` | 3 | Registros mínimos de un vecindario NBC + CINE. |
| `CONSENSO_UMBRAL_DOMINANCIA` | 0,90 | Dominancia mínima para adoptar el consenso. |
| `BATCH_SIZE` | 500.000 | Filas por lote en archivos Parquet grandes. |
| `MAX_LOGS` | 10 | Registros conservados. |
| `MAX_BACKUPS_RETRO` | 10 | Copias de seguridad de la retroalimentación conservadas. |
| `MAX_REVISION_CONSOLA` | 10 | Programas por revisar listados en consola por archivo. |
| `COLUMNAS_REMOVER` | Lista | Columnas de trabajo excluidas de las salidas (incluida `REQUIERE_REVISION`). |
| `COLUMNAS_PERIODO_PARQUET` | `AÑO`, `SEMESTRE` | Columnas de periodo de los Parquet. |

### Anexo C. Dependencias

| Paquete | Versión | Propósito |
|---|---|---|
| pandas | 3.0.3 | Procesamiento de datos |
| numpy | 2.5.1 | Cálculo numérico |
| pyarrow | 25.0.1 | Archivos Parquet |
| openpyxl | 3.1.5 | Archivos Excel |
| tqdm | 4.70.0 | Barras de progreso |
| colorama | 0.4.6 | Color de la consola (opcional) |
| python-dateutil, six, tzdata, et_xmlfile | Fijadas en `requirements.txt` | Dependencias transitivas |
