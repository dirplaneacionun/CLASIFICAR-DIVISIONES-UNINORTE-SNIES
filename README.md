# CLASIFICAR-DIVISIONES-UNINORTE-SNIES

Herramienta de línea de comandos que asigna cada programa académico del Sistema Nacional de Información de la Educación Superior (SNIES) a una **división de la Universidad del Norte**. La asignación se incorpora, como la columna `DIVISION_UNINORTE`, a los archivos de programas y de estudiantes (inscritos, admitidos, matriculados, matriculados en primer curso y graduados) sin alterar ninguno de sus datos originales.

> La guía operativa completa, con el detalle de cada módulo, flujo y mensaje, se encuentra en [MANUAL.md](MANUAL.md).

## Contenido

1. [Propósito](#1-propósito)
2. [Funcionalidades](#2-funcionalidades)
3. [Arquitectura y flujo funcional](#3-arquitectura-y-flujo-funcional)
4. [Requisitos](#4-requisitos)
5. [Instalación](#5-instalación)
6. [Archivos de entrada](#6-archivos-de-entrada)
7. [Configuración](#7-configuración)
8. [Ejecución](#8-ejecución)
9. [Resultados](#9-resultados)
10. [Estructura del proyecto](#10-estructura-del-proyecto)
11. [Guía de uso](#11-guía-de-uso)
12. [Consideraciones operativas](#12-consideraciones-operativas)
13. [Solución de problemas](#13-solución-de-problemas)
14. [Preguntas frecuentes](#14-preguntas-frecuentes)

---

## 1. Propósito

Los archivos del SNIES identifican cada programa por su código SNIES, su nombre, su Núcleo Básico del Conocimiento (NBC) y su campo detallado CINE, pero no indican a qué división de la Universidad del Norte corresponde. La herramienta resuelve esa correspondencia de forma **determinista, trazable y reproducible**: dos ejecuciones con las mismas entradas producen exactamente las mismas salidas, y cada decisión puede rastrearse hasta la regla, el override o el registro histórico que la originó.

La herramienta no utiliza modelos de aprendizaje automático. Combina referencias institucionales, un historial de clasificaciones verificadas, reglas por NBC y CINE, y correcciones manuales por nombre de programa.

## 2. Funcionalidades

| Capacidad | Descripción |
|---|---|
| Clasificación por votación en tres capas | Combina el SNIES conocido (Capa 1), la similitud del nombre del programa (Capa 2) y los diccionarios de NBC y CINE (Capa 3), con pesos y umbrales configurables. |
| Referencias institucionales prevalentes | La división de los programas de `ProgramasUN.xlsx` se impone siempre. Los overrides por nombre prevalecen sobre la votación. |
| Retroalimentación continua | Las clasificaciones verificadas se conservan en `retroalimentacion.json` y se reutilizan en ejecuciones posteriores. Se detectan renombres de programas. |
| Lista de revisión | Los programas de baja confianza se exportan a `Revision/` con la línea de override sugerida, lista para incorporarla al diccionario. |
| Integridad de los datos | Cada salida se verifica contra su fuente (valores, tipos, orden de filas y columnas) antes de publicarse. |
| Escritura segura | Las salidas se escriben en un archivo temporal y reemplazan a la versión anterior solo si la verificación es exitosa. |
| Comparación con la ejecución anterior | Informa cuántos registros cambian de división respecto de la salida vigente. |
| Modo de simulación | Clasifica y compara sin escribir ninguna salida, lista de revisión ni retroalimentación. |
| Consola y registros | Resumen por archivo con color, barras de progreso y un archivo de registro completo por ejecución. |

## 3. Arquitectura y flujo funcional

### 3.1 Módulos

| Módulo (`Scripts/`) | Responsabilidad |
|---|---|
| `pipeline_divisiones.py` | Punto de entrada. Menú interactivo, argumentos de línea de comandos, orquestación del flujo, resumen final y código de salida. |
| `clasificar_divisiones.py` | Núcleo de clasificación: votación por capas, refinamiento, overrides, divisiones fijas por SNIES, retroalimentación, guardado, listas de revisión y comparación con la salida anterior. |
| `diccionarios.py` | Reglas de negocio: catálogo de divisiones, NBC, CINE, keywords, términos equivalentes y overrides por nombre. |
| `config.py` | Rutas, archivos procesables, columnas, pesos, umbrales y límites de la herramienta. |
| `validaciones.py` | Validaciones previas a la ejecución y verificación de integridad de las salidas. |
| `normalizar.py` | Normalización de textos y nombres de programa. |
| `utils.py` | Configuración del registro (consola y archivo), color, barras de progreso y rotación de archivos. |

### 3.2 Flujo de una ejecución

```
Fuentes/ ──► Validaciones previas ──► Carga de referencias ──► Programas.xlsx ──► Parquets ──► Resumen
             (pesos, catálogo,        (ProgramasUN,           (se clasifica      (se clasifican
              ProgramasUN,             retroalimentación)      primero y          con las referencias
              diccionarios,                                    enriquece las      enriquecidas)
              archivos bloqueados)                             referencias)
```

1. **Validaciones previas.** Pesos de votación, catálogo de divisiones, `ProgramasUN.xlsx`, diccionarios y disponibilidad de los archivos de destino.
2. **Carga de referencias.** `ProgramasUN.xlsx` y `retroalimentacion.json`.
3. **Clasificación de cada archivo.** Votación por capas, refinamiento, overrides por nombre, división fija por SNIES, y reglas de consistencia entre nombres equivalentes y entre archivos.
4. **Publicación.** Verificación de integridad, reemplazo atómico de la salida y exportación de la lista de revisión.
5. **Cierre.** Verificación de consistencia entre archivos, actualización de la retroalimentación, tabla resumen y veredicto final.

`Programas.xlsx` siempre se procesa primero: su clasificación final enriquece las referencias (Capa 1, Capa 2 y división fija) con las que se clasifican los archivos de estudiantes. Si se selecciona un archivo de estudiantes sin `Programas.xlsx`, este se clasifica en memoria, sin guardarse, para que el resultado sea idéntico al de una ejecución completa.

### 3.3 Prioridad de las decisiones

De menor a mayor prioridad (cada etapa reemplaza a la anterior):

1. Votación por capas y refinamiento.
2. Override por nombre de programa (`NOMBRE_DIVISION_OVERRIDE`).
3. División fija por SNIES: la clasificación final de `Programas.xlsx`, aplicada a los archivos de estudiantes.
4. División de `ProgramasUN.xlsx`.

Los registros decididos por las etapas 2 a 4 quedan con confianza ALTA y sin revisión, salvo los SNIES que quedaron en revisión en `Programas.xlsx`, que se mantienen en revisión en los archivos de estudiantes.

## 4. Requisitos

| Componente | Requisito |
|---|---|
| Sistema operativo | Windows 11 (entorno de validación). |
| Python | 3.14 (versión validada: 3.14.6). |
| Gestor de paquetes | `pip`. |
| Archivos de entrada | Los ocho archivos descritos en la [sección 6](#6-archivos-de-entrada), ubicados en `Fuentes/`. |

### Dependencias

Las versiones están fijadas en `requirements.txt` porque la verificación de integridad de las salidas se valida con esas versiones exactas.

| Paquete | Versión | Uso |
|---|---|---|
| pandas | 3.0.3 | Procesamiento de datos |
| numpy | 2.5.1 | Cálculo numérico |
| pyarrow | 25.0.1 | Lectura y escritura de archivos Parquet |
| openpyxl | 3.1.5 | Lectura y escritura de archivos Excel |
| tqdm | 4.70.0 | Barras de progreso |
| colorama | 0.4.6 | Color de la consola (opcional: sin él la consola se muestra sin estilos) |

Además se instalan las dependencias transitivas `python-dateutil`, `six`, `tzdata` y `et_xmlfile`, también fijadas.

## 5. Instalación

1. Ubicar la carpeta del proyecto y abrir una terminal en ella.
2. Crear y activar un entorno virtual (recomendado):

   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Verificar la instalación:

   ```bash
   python Scripts/pipeline_divisiones.py --help
   ```

Las carpetas `Salidas`, `Revision`, `Retroalimentacion` y `Logs` se crean automáticamente si no existen. `Fuentes/` debe contener los archivos de entrada.

## 6. Archivos de entrada

Todos los archivos de entrada residen en `Fuentes/` y la herramienta **nunca los modifica**.

| Archivo | Origen | Descripción |
|---|---|---|
| `Fuentes/Programas.xlsx` | Documento de salida de la herramienta [ETL-PROGRAMAS-SNIES](https://github.com/dirplaneacionun/ETL-PROGRAMAS-SNIES) | Catálogo de programas del SNIES a clasificar. |
| `Fuentes/Consolidado.parquet`<br>`Fuentes/Estudiantes inscritos.parquet`<br>`Fuentes/Estudiantes admitidos.parquet`<br>`Fuentes/Estudiantes matriculados.parquet`<br>`Fuentes/Estudiantes matriculados en primer curso.parquet`<br>`Fuentes/Estudiantes graduados.parquet` | Documentos de salida de la herramienta [CONSOLIDAR-BASES-SNIES](https://github.com/dirplaneacionun/CONSOLIDAR-BASES-SNIES) | Bases consolidadas de estudiantes por programa. |
| `Fuentes/ProgramasUN.xlsx` | Documento de salida de la herramienta [ETL-PROGRAMAS-SNIES](https://github.com/dirplaneacionun/ETL-PROGRAMAS-SNIES) | Registros filtrados únicamente de la Universidad del Norte. Incluye la columna adicional `DIVISION_UNINORTE`, construida con los criterios institucionales de la universidad. |

> **`ProgramasUN.xlsx` es una referencia institucional.** Sus clasificaciones responden a criterios de la universidad, por lo que solo pueden ajustarse de forma manual por el personal responsable. La herramienta lo lee y lo respeta en todas las ejecuciones, pero nunca lo modifica. Cualquier corrección sobre programas que no sean de la Universidad del Norte se realiza mediante overrides por nombre en `diccionarios.py`.

### Columnas utilizadas

| Concepto | `Programas.xlsx` | Archivos Parquet | `ProgramasUN.xlsx` |
|---|---|---|---|
| Código SNIES (requerida) | `CODIGO_SNIES_DEL_PROGRAMA` | `CODIGO_SNIES_DEL_PROGRAMA` | `CODIGO_SNIES_DEL_PROGRAMA` |
| Nombre del programa (requerida) | `NOMBRE_DEL_PROGRAMA` | `PROGRAMA_ACADEMICO` | `NOMBRE_DEL_PROGRAMA` |
| NBC (requerida) | `NUCLEO_BASICO_DEL_CONOCIMIENTO` | `NUCLEO_BASICO_DEL_CONOCIMIENTO_NBC` | — |
| CINE detallado (opcional) | `CINE_F_2013_AC_CAMPO_DETALLADO` | `DESC_CINE_CAMPO_DETALLADO` | — |
| División (requerida en la referencia) | — | — | `DIVISION_UNINORTE` |
| Periodo | — | `AÑO`, `SEMESTRE` | — |

Los archivos de entrada **no** pueden contener la columna `DIVISION_UNINORTE`, con excepción de `ProgramasUN.xlsx`. Si un archivo a procesar ya la contiene, la ejecución se detiene.

## 7. Configuración

Los parámetros se encuentran en `Scripts/config.py`. Las reglas de clasificación (NBC, CINE, keywords y overrides) se encuentran en `Scripts/diccionarios.py`.

### 7.1 Votación

| Parámetro | Valor | Descripción |
|---|---|---|
| `PESO_CAPA1` | 0,50 | Peso de la coincidencia por SNIES. |
| `PESO_CAPA2_NOMBRE` | 0,25 | Peso de la coincidencia por nombre del programa. |
| `PESO_CAPA3_CINE` | 0,15 | Peso del voto del CINE detallado. |
| `PESO_CAPA3_NBC` | 0,10 | Peso del voto del NBC. |
| `UMBRAL_SIMILITUD_NOMBRE` | 0,70 | Similitud mínima de nombres para que la Capa 2 vote. |
| `UMBRAL_ALTA` | 0,60 | Puntaje mínimo para confianza ALTA. |
| `UMBRAL_MEDIA` / `MARGEN_MEDIA` | 0,35 / 0,10 | Puntaje y margen mínimos para confianza MEDIA. |
| `UMBRAL_BAJA` / `MARGEN_BAJA` | 0,15 / 0,05 | Puntaje y margen mínimos para confianza BAJA; por debajo se asigna `OTRO`. |

Los pesos deben sumar 1,00 y `PESO_CAPA1` debe ser mayor o igual que la suma de las demás capas. La herramienta valida estas condiciones antes de ejecutar.

### 7.2 Refinamiento

| Parámetro | Valor | Descripción |
|---|---|---|
| `REFINAMIENTO_HABILITADO` | `True` | Activa el refinamiento de los registros de baja confianza. |
| `CONSENSO_MIN_REGISTROS` | 3 | Mínimo de registros con confianza ALTA para formar un consenso por vecindario NBC + CINE. |
| `CONSENSO_UMBRAL_DOMINANCIA` | 0,90 | Proporción mínima de una división dentro de un vecindario para adoptarla. |

### 7.3 Archivos, rutas y límites

| Parámetro | Valor | Descripción |
|---|---|---|
| `FUENTES_DIR`, `SALIDAS_DIR`, `REVISION_DIR`, `RETROALIMENTACION_DIR`, `LOGS_DIR` | Subcarpetas de la carpeta del proyecto | Se calculan a partir de la ubicación de los scripts; no dependen del nombre de la carpeta raíz. |
| `ARCHIVOS_PROCESABLES` | 7 archivos | Archivos que la herramienta procesa, en el orden del menú. |
| `BATCH_SIZE` | 500.000 | Filas por lote al procesar archivos Parquet grandes. |
| `MAX_LOGS` | 10 | Archivos de registro que se conservan. |
| `MAX_BACKUPS_RETRO` | 10 | Copias de seguridad de la retroalimentación que se conservan. |
| `MAX_REVISION_CONSOLA` | 10 | Programas por revisar que se listan en consola por archivo. |
| `COLUMNAS_REMOVER` | Columnas internas | Columnas de trabajo que no se exportan en las salidas. |

### 7.4 Variable de entorno

| Variable | Efecto |
|---|---|
| `NO_COLOR` | Si está definida, desactiva el color de la consola. |

## 8. Ejecución

Desde la carpeta del proyecto:

```bash
python Scripts/pipeline_divisiones.py
```

Sin argumentos, muestra un menú para elegir los archivos a procesar.

### 8.1 Argumentos

| Argumento | Descripción |
|---|---|
| `-a N[,N...]`, `--archivos` | Números de los archivos a procesar según el menú (`0` = todos). Omite el menú. |
| `-s`, `--simular` | Simulación: clasifica y compara con las salidas actuales sin escribir `Salidas`, `Revision` ni la retroalimentación. |
| `-v`, `--verbose` | Muestra en consola todo el detalle, incluida la depuración. El archivo de registro siempre lo contiene. |
| `-h`, `--help` | Muestra la ayuda. |

### 8.2 Ejemplos

```bash
# Ejecución completa (selección por menú)
python Scripts/pipeline_divisiones.py

# Todos los archivos, sin menú
python Scripts/pipeline_divisiones.py -a 0

# Solo Programas.xlsx y Consolidado.parquet
python Scripts/pipeline_divisiones.py -a 1,2

# Simulación completa: no escribe ningún archivo de resultados
python Scripts/pipeline_divisiones.py -a 0 -s
```

### 8.3 Códigos de salida

| Código | Significado |
|---|---|
| `0` | Ejecución completada sin errores. |
| `1` | Validación fallida, error de procesamiento o argumentos inválidos. |
| `130` | Ejecución interrumpida por el usuario. |

Con el volumen de datos actual (el archivo consolidado supera los 3,1 millones de registros), una ejecución completa toma aproximadamente de 5 a 6 minutos; la duración depende del equipo.

## 9. Resultados

| Carpeta | Contenido |
|---|---|
| `Salidas/` | Copia de cada archivo de entrada procesado, con las columnas originales intactas y dos columnas adicionales al final: `DIVISION_UNINORTE` y `PUNTAJE_TOTAL`. |
| `Revision/` | Una lista `Revision <archivo>.xlsx` por archivo procesado, con los programas que requieren revisión. Se genera en cada ejecución; sin pendientes contiene solo los encabezados. |
| `Retroalimentacion/` | `retroalimentacion.json` (historial de clasificaciones verificadas) y sus copias de seguridad `retroalimentacion_AAAA-MM-DD_HH-MM-SS.json.bak`. |
| `Logs/` | Un archivo `pipeline_AAAA-MM-DD_HH-MM-SS.log` por ejecución, con el detalle completo. |

En los nombres de las copias de seguridad y de los registros, `AAAA-MM-DD_HH-MM-SS` es la fecha y la hora local de creación (año-mes-día_hora-minuto-segundo, en formato de 24 horas). Los guiones reemplazan los dos puntos de la hora, que no son válidos en nombres de archivo de Windows.

Los valores posibles de `DIVISION_UNINORTE` son las nueve divisiones del catálogo y `OTRO`:

- CIENCIAS BASICAS
- CIENCIAS DE LA SALUD
- DERECHO, CIENCIA POLITICA Y RELACIONES INTERNACIONALES
- ESCUELA DE ARQUITECTURA, URBANISMO Y DISEÑO
- ESCUELA DE NEGOCIOS
- HUMANIDADES, ARTES Y CIENCIAS SOCIALES
- INGENIERIAS
- INSTITUTO DE EDUCACION
- INSTITUTO DE IDIOMAS
- OTRO (programas sin división de la Universidad del Norte correspondiente)

## 10. Estructura del proyecto

```
CLASIFICAR-DIVISIONES-UNINORTE-SNIES/
├── Scripts/
│   ├── pipeline_divisiones.py       # Punto de entrada: menú, argumentos y orquestación
│   ├── clasificar_divisiones.py     # Núcleo de clasificación, retroalimentación y salidas
│   ├── diccionarios.py              # Catálogo de divisiones, reglas y overrides por nombre
│   ├── config.py                    # Rutas, pesos, umbrales y límites
│   ├── normalizar.py                # Normalización de textos y nombres
│   ├── validaciones.py              # Validaciones previas y verificación de integridad
│   └── utils.py                     # Registro, color, barras de progreso y rotación de archivos
│
├── Fuentes/                         # Entradas (solo lectura)
│   ├── Programas.xlsx
│   ├── ProgramasUN.xlsx
│   └── *.parquet                    # Consolidado y archivos de estudiantes
│
├── Salidas/                         # Archivos clasificados
├── Revision/                        # Programas por revisar
├── Retroalimentacion/               # Historial y copias de seguridad
├── Logs/                            # Registro de cada ejecución
├── requirements.txt                 # Dependencias con versiones fijadas
├── README.md
└── MANUAL.md
```

## 11. Guía de uso

Flujo recomendado ante una actualización de datos:

1. **Actualizar `Fuentes/`** con los archivos generados por [ETL-PROGRAMAS-SNIES](https://github.com/dirplaneacionun/ETL-PROGRAMAS-SNIES) y [CONSOLIDAR-BASES-SNIES](https://github.com/dirplaneacionun/CONSOLIDAR-BASES-SNIES).
2. **Cerrar** en Excel los archivos de `Salidas/` y `Revision/`.
3. **Ejecutar** el pipeline completo y revisar la línea final (`COMPLETADO` o `TERMINADO CON ERRORES`).
4. **Revisar los programas pendientes.** Si la consola informa programas por revisar, abrir `Revision/Revision Programas.xlsx`.
5. **Resolver cada programa:** copiar la columna `OVERRIDE_SUGERIDO` al final del diccionario `NOMBRE_DIVISION_OVERRIDE` en `Scripts/diccionarios.py`, ajustando la división si corresponde.
6. **Volver a ejecutar.** El programa queda fijado de forma permanente y sale de la lista de revisión.

Para evaluar el efecto de un cambio en `diccionarios.py` sin modificar resultados, ejecutar primero con `-s`.

## 12. Consideraciones operativas

- **Cierre de archivos.** Un archivo de resultados abierto en otra aplicación no puede reemplazarse. La herramienta lo detecta antes de clasificar y aborta con el detalle de los archivos bloqueados. En modo de simulación no es necesario cerrarlos.
- **Atomicidad.** Cada salida se verifica antes de reemplazar a la anterior. Si la verificación falla, se conserva la salida anterior junto con su lista de revisión.
- **Historial.** `retroalimentacion.json` nunca se sobrescribe si está ilegible; antes de cada cambio se crea una copia en `Retroalimentacion/`.
- **Versiones fijadas.** El guardado de Excel con precisión completa de números decimales depende de funciones internas de `openpyxl`; no se deben actualizar las dependencias sin ejecutar el pipeline completo y verificar los resultados.
- **Programas nuevos.** Los programas sin SNIES conocido son los de menor precisión, porque dependen solo del nombre, del NBC y del CINE. Se envían a revisión cuando la confianza es baja.
- **Conservación de registros.** Se conservan los últimos 10 archivos de registro y las últimas 10 copias de la retroalimentación.

## 13. Solución de problemas

| Mensaje o síntoma | Causa | Acción |
|---|---|---|
| `... archivo(s) abiertos en otra aplicacion (p. ej. Excel) o de solo lectura` | Un archivo de `Salidas/`, `Revision/` o la retroalimentación está abierto. | Cerrarlo y volver a ejecutar. |
| `El archivo '...' ya contiene la columna DIVISION_UNINORTE` | La fuente ya incluye la columna. | Utilizar el archivo original generado por la herramienta ETL o CONSOLIDAR correspondiente. |
| `Faltan columnas requeridas` | La fuente no incluye el código SNIES, el nombre o el NBC con los nombres de columna esperados. | Verificar los encabezados según la [sección 6](#6-archivos-de-entrada). |
| `ProgramasUN.xlsx tiene ... fila(s) con division fuera del catalogo` | La referencia usa una división inexistente en el catálogo. | Corregir el valor en `ProgramasUN.xlsx` (responsable institucional). |
| `ProgramasUN.xlsx tiene ... SNIES repetido(s) con divisiones distintas` | Un mismo SNIES aparece con dos divisiones. | Unificar la división en `ProgramasUN.xlsx`. |
| `Errores en diccionarios` | Una regla o un override es inválido (división inexistente, clave repetida con valores distintos, contradicción entre variantes de un mismo nombre). | Corregir las entradas indicadas en el mensaje. |
| `retroalimentacion.json esta corrupto o tiene un formato invalido` | El historial está ilegible. | Restaurar la copia `.bak` más reciente (la de fecha y hora mayores en su nombre) en `Retroalimentacion/`. |
| `SNIES con divisiones distintas para un mismo nombre` | Inconsistencia entre archivos para un mismo SNIES y nombre. | Fijar la división del nombre con un override y volver a ejecutar. |
| Programas por revisar | Programas con confianza BAJA. | Resolverlos según la [guía de uso](#11-guía-de-uso). |
| La consola no muestra color | Salida redirigida, terminal sin soporte o `NO_COLOR` definida. | Comportamiento esperado; el archivo de registro nunca incluye color. |

El detalle técnico de cualquier error se encuentra en el archivo más reciente de `Logs/`.

## 14. Preguntas frecuentes

**¿La herramienta modifica los archivos de `Fuentes/`?**
No. Solo los lee. Las salidas se escriben siempre en `Salidas/`.

**¿Por qué las salidas no incluyen la columna `REQUIERE_REVISION`?**
Los programas que requieren revisión se publican en `Revision/`; las salidas conservan únicamente las columnas originales, `DIVISION_UNINORTE` y `PUNTAJE_TOTAL`.

**¿Se puede corregir la división de un programa que no es de la Universidad del Norte?**
Sí, mediante un override por nombre en `diccionarios.py`. La corrección se aplica a todos los programas con ese nombre, en todos los archivos.

**¿Qué ocurre si procesa un `Programas.xlsx` con menos registros que el anterior?**
La retroalimentación no pierde entradas. Los programas ausentes dejan de actualizarse y sus registros en los archivos de estudiantes se clasifican por votación, en la que la división guardada en la retroalimentación (Capa 1) tiene el mayor peso. `Salidas/Programas.xlsx` se reemplaza por la nueva versión.

**¿Puedo ejecutar solo algunos archivos?**
Sí, con `-a`. Si se omite `Programas.xlsx`, la herramienta lo clasifica en memoria para mantener el mismo resultado que una ejecución completa.

**¿Cómo se comprueba el efecto de un cambio de reglas antes de aplicarlo?**
Con `-s`. La simulación informa cuántos registros cambiarían de división sin escribir ningún archivo de resultados.

**¿La herramienta usa inteligencia artificial?**
No. Es un sistema de reglas y votación determinista; sus resultados son explicables y reproducibles.

---

Para la descripción detallada del modelo de clasificación, los diccionarios, los formatos de salida y los procedimientos operativos, consulte [MANUAL.md](MANUAL.md).
