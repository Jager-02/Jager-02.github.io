# Análisis de Proyectos para Portafolio

Documento vivo con la ficha técnica, prioridad y estrategia de presentación de cada repositorio para enlazar en el portafolio.

## 1. `jager-02/lexer_analyzer`

* **Nivel de prioridad:** Media (Fundamentos de Ingeniería). Conviene ubicarlo después de tus proyectos web/backend o de análisis de datos.

* **Qué es:** Suite de dos proyectos progresivos de análisis de lenguajes en Python.

  * **Proyecto 1 (Analizador Léxico + Visualización):** Escáner léxico implementado desde cero que lee archivos `.code`, clasifica tokens y errores léxicos, genera reportes detallados en **HTML** y renderiza diagramas/grafos en formato **PNG** (`grafos/`), operable desde una interfaz gráfica (`interfaz.py`).

  * **Proyecto 2 (Analizador Léxico + Sintáctico):** Evolución del primero. Además del análisis léxico (`AnalizadorLexico.py`), incorpora un **analizador sintáctico (`AnalizadorSintactico.py`)** para validar la estructura gramatical de archivos `.lfp` (con clases `Token.py` y `Error.py` y punto de entrada en `main.py`).

* **Cómo presentarlo:** Destaca que entiendes cómo funcionan los lenguajes de programación por dentro, implementando autómatas y validación gramatical desde cero sin depender de librerías mágicas.

* **Herramientas utilizadas:**

  * **Python 3:** Lógica principal y modelado orientado a objetos (`Token`, `Error`, `AnalizadorLexico`, `AnalizadorSintactico`).

  * **HTML:** Generación dinámica de reportes legibles (`ReporteTokens.html`, `reporteerrores.html`).

  * **Generación de grafos (PNG):** Representación visual de las estructuras y resultados del análisis.

  * **Manuales PDF:** Documentación técnica y de usuario.

* **Qué aprendiste (y cómo venderlo):**

  * Diseño de **máquinas de estados / autómatas finitos** carácter por carácter.

  * Separación clara de responsabilidades en un procesador de lenguajes: primero tokenizar (léxico) y luego validar jerarquía y reglas (sintáctico).

  * Manejo estructurado de errores para reportar todos los fallos en una sola pasada.

* **Cómo se usa:**

  * *Proyecto 1:* Abrir `interfaz.py`, cargar un archivo `.code`, ejecutar el análisis y visualizar los reportes HTML y grafos PNG.

  * *Proyecto 2:* Ejecutar `src/main.py` cargando un archivo `.lfp` (ej. `basic-input.lfp` o `middle-input.lfp`) para validar léxico y sintaxis.

* **Tip de limpieza:** Eliminar carpetas `__pycache__/`, agregar un `.gitignore` de Python y renombrar la carpeta `Calificación P2-20240702T212653Z-001/` a algo más limpio como `pruebas-p2/`.

## 2. `jager-02/biblioteca_digital`

* **Nivel de prioridad:** Baja (Proyecto de fundamentos / POO). Es ideal como proyecto introductorio o de archivo para mostrar bases sólidas de programación orientada a objetos en Python, por debajo de proyectos con interfaz gráfica, web o compiladores.

* **Qué es:** Aplicación de consola (CLI) en Python para la gestión de una biblioteca digital. Permite administrar distintos tipos de recursos multimedia (**libros, revistas y videos**) mediante un sistema de menús interactivos.

* **Cómo presentarlo:** Enfócalo como una demostración limpia de **Programación Orientada a Objetos (POO)** y modularización en Python, destacando la herencia y el polimorfismo a partir de una clase base (`recurso.py`) extendida en `libro.py`, `revista.py` y `video.py`, y administrada por una clase gestora (`biblioteca.py`).

* **Herramientas utilizadas:**

  * **Python 3:** Lógica de negocio y aplicación de consola (`main.py`, `menus.py`).

  * **POO (Herencia, Encapsulamiento y Polimorfismo):** Jerarquía de clases dentro del paquete `biblioteca/`.

  * **Markdown:** Ya cuenta con su `README.md` inicial.

* **Qué aprendiste (y cómo venderlo):**

  * Diseño de jerarquías de clases reutilizables (`Recurso` como clase padre para evitar duplicación de código).

  * Separación de código en módulos (`main.py` para el flujo principal, `menus.py` para la interfaz en consola y el paquete `biblioteca/` para los modelos y la lógica).

  * Manejo de colecciones en memoria para registrar, consultar y gestionar diferentes tipos de objetos bajo una misma interfaz.

* **Cómo se usa:**

  * Ejecutar `python main.py` desde la terminal y navegar por las opciones del menú interactivo en consola para gestionar los libros, revistas y videos.

* **Tip de limpieza:** El repositorio es muy ligero y ordenado, pero contiene carpetas `__pycache__/` y archivos `.pyc` en la raíz y dentro de `biblioteca/`. Basta con añadir un `.gitignore` de Python y eliminar el tracking de `__pycache__/` para dejarlo impecable.

## 3. `jager-02/autogestpro`

* **Nivel de prioridad:** **Alta (Proyecto Destacado / `featured: true`).** Es uno de los proyectos más completos y sólidos de tu portafolio para demostrar dominio de **C# (.NET)**, arquitectura por capas, interfaces de escritorio y **estructuras de datos avanzadas + Blockchain** implementadas desde cero.

* **Qué es:** Sistema de escritorio para la gestión integral de un taller automotriz (**AutoGestPro**), desarrollado en **3 fases evolutivas** en C#:

  * **Fase 1 (Base + Estructuras lineales y Matriz Dispersa):** Gestión de usuarios, vehículos, repuestos, servicios, facturación y bitácora con carga masiva JSON, usando **Lista Simple, Lista Doble, Lista Circular, Pila, Cola y Matriz Dispersa**.

  * **Fase 2 (Estructuras jerárquicas / Árboles + Roles):** Refactorización con menús separados para **Admin y Usuario**, incorporando **Árbol Binario de Búsqueda (BST), Árbol AVL y Árbol B** para optimizar búsquedas, además de reportes específicos por entidad.

  * **Fase 3 (Blockchain + Grafos):** Evolución final que integra una estructura de **Blockchain** (`Bloque.cs`, `Blockchain.cs`) para trazabilidad de datos/usuarios y un módulo de **Grafo de Relación** (`GrafoRelacion.cs`).

* **Cómo presentarlo:** Véndelo como un proyecto de ingeniería de software de principio a fin que demuestra **evolución iterativa**: comenzaste con estructuras lineales y terminaste aplicando árboles balanceados y **Blockchain**, todo detrás de una interfaz gráfica funcional con autenticación y reportes visuales.

* **Herramientas utilizadas:**

  * **C# y .NET:** Lenguaje principal y gestión de proyectos (`.sln`, `.csproj`).

  * **GTK# (Interfaces de escritorio):** Ventanas de login, menús por rol, tablas CRUD, facturación y carga masiva.

  * **JSON:** Carga masiva de usuarios, vehículos y repuestos.

  * **Graphviz:** Generación automática de reportes gráficos de las estructuras de datos.

  * **Markdown:** Manuales técnicos, de usuario y planificación documentados en el propio repositorio.

* **Qué aprendiste (y cómo venderlo):**

  * Implementación **desde cero en C#** de estructuras de datos lineales, no lineales (BST, AVL, B-Tree), grafos y **Blockchain**.

  * Organización de proyectos medianos/grandes en capas (`Entidades`/`Models`, `Estructuras`/`DataStructures`, `Interfaces`, `Reportes`, `Utils`, `core`).

  * Evolución y mantenimiento de un sistema en múltiples fases sin perder funcionalidad previa.

* **Cómo se usa:**

  * Abrir la solución correspondiente (`Fase 1/AutoGestPro/AutoGestPro.csproj` o `Fase 3/AutoGestPro/Fase_2.sln`) con .NET SDK y ejecutar `dotnet run`.

  * Iniciar sesión en la ventana de Login (Admin o Usuario), realizar la carga masiva con los archivos de prueba en `JSON/`, gestionar entidades/servicios/facturas y generar reportes con Graphviz.

* **Tip de limpieza:** El repositorio pesa ~24 MB principalmente por los PDFs y `.docx` duplicados entre `Fase 2/Documentacion/` y `Fase 3/Documentacion/`. También hay varios archivos `.cs` vacíos (0 bytes) como `Logger.cs`, `Validador.cs`, `LogsWindow.cs` y `ReportesWindow.cs`. Quitar los archivos vacíos y los PDFs pesados de enunciados lo hará mucho más ligero y profesional.

## 4. `jager-02/olc1-202006625-p1` (Sugerido: `ast-visitor-interpreter`)

* **Nombres sugeridos para el repositorio:** `ast-visitor-interpreter`, `py-ply-interpreter`, `olc1-ast-interpreter`.

* **Nivel de prioridad:** **Media-Alta** (Excelente complemento junto a `lexer-analyzer` y `Golampi` para demostrar dominio de compiladores y patrones de diseño).

* **Qué es:** Un intérprete desarrollado en Python utilizando la librería **PLY** (Python Lex-Yacc). A diferencia del analizador léxico manual (`lexer-analyzer`), aquí se construye un **Árbol de Sintaxis Abstracta (AST)** y se recorre utilizando el **patrón de diseño Visitor** para ejecutar instrucciones e imprimir la estructura del árbol.

* **Cómo presentarlo:** Enfócate en la **arquitectura y el patrón Visitor**: no solo parsea código, sino que separa limpiamente la estructura de datos (`nodoAST.py`) de las operaciones que se ejecutan sobre ella (`visitor_ejecucion.py` y `visitor_imprimir.py`).

* **Herramientas utilizadas:**

  * **Python 3**

  * **PLY (`lex` / `yacc`):** Generación de lexer y parser LALR (`parsetab.py`, `parser.out`).

  * **Estructuras de árbol (AST) y Patrón Visitor.**

* **Qué aprendiste (y cómo venderlo):**

  * Uso de generadores de analizadores (LALR) frente a implementación manual.

  * Diseño de un **AST** extensible.

  * Aplicación práctica del **patrón de diseño Visitor** para desacoplar lógica de negocio (ejecución) de herramientas de depuración (impresión).

* **Cómo se usa:**

  * Ejecutar `ejecucion.py` usando `Archivo de prueba.txt` como entrada para construir, imprimir y ejecutar el AST.

* **Tip de limpieza:** Eliminar carpetas `__pycache__/`, agregar `.gitignore` de Python (incluyendo `parser.out` y `parsetab.py` si no quieres archivos autogenerados) y retirar el enunciado `PY_F1_OLC1_VJ2025.pdf`.

## 5. `jager-02/golampi_interpreter`

* **Nivel de prioridad:** **Alta (Proyecto Destacado / `featured: true`).** Es uno de tus proyectos estrella: combina ingeniería de compiladores de nivel avanzado (**ANTLR4**) con desarrollo web (**PHP API + Frontend IDE**), excelente arquitectura OOP y soporte para características complejas de un lenguaje de programación.

* **Qué es:** Un intérprete completo y entorno de desarrollo web (**IDE**) para **Golampi**, un lenguaje de programación inspirado en Go. Cuenta con:
  * **Gramática formal en ANTLR4** (`src/Grammar/Golampi.g4`) compilada para el runtime de PHP (`antlr/antlr4-php-runtime`).
  * **Motor de interpretación en PHP (`src/Interpreter/`)** muy bien modularizado: clases abstractas (`Expression`, `Instruction`), `CompilerVisitor`, manejo de ámbitos/tabla de símbolos (`Environment.php`), excepciones de control de flujo (`BreakException`, `ContinueException`, `ReturnException`) y soporte para **arreglos, structs, punteros (`AddressOf`, `Dereference`), funciones y funciones nativas** (`now`, `substr`, `typeof`, `len`).
  * **Frontend Web tipo IDE (`index.html`)** conectado al backend mediante **`api.php`**, con capturas de pantalla (`images/`), documentación (`tecnico.md`, `usuario.md`) y suite de archivos de prueba (`test_files/*.go`).

* **Cómo presentarlo:** Posiciónalo en la parte superior de tu portafolio junto a **AutoGestPro** y **Pixel Art Web Studio**. Destaca que no es solo un parser de consola, sino un **producto web completo** con una arquitectura de software limpia (separación entre gramática, expresiones, instrucciones, tabla de símbolos, errores y API).

* **Herramientas utilizadas:**
  * **PHP & Composer:** Backend, API (`api.php`) y gestión de dependencias (`antlr/antlr4-php-runtime`).
  * **ANTLR 4.13.1:** Definición de gramática formal y generación automática de Lexer, Parser y Visitor.
  * **HTML / CSS / JavaScript:** Interfaz web interactiva tipo IDE (`index.html`).
  * **Markdown:** Manuales técnico (`tecnico.md`) y de usuario (`usuario.md`).

* **Qué aprendiste (y cómo venderlo):**
  * Diseño de lenguajes de programación reales con **ANTLR4** y el **patrón Visitor**.
  * Manejo de **ámbitos (scopes)**, tabla de símbolos encadenada, recursividad, punteros por referencia y estructuras compuestas (`struct` y arreglos).
  * Uso de excepciones personalizadas para controlar el flujo de ejecución (`return`, `break`, `continue`).
  * Integración de un motor de interpretación pesado detrás de una **API en PHP** consumida por una interfaz web.

* **Cómo se usa:**
  * Iniciar un servidor local de PHP en la raíz del proyecto (`php -S localhost:8000`) y abrir `http://localhost:8000` en el navegador para usar el editor web, cargar cualquiera de los ejemplos de `test_files/` y ejecutar/visualizar reportes.

* **Tip de limpieza:** El repositorio está muy bien organizado e incluso ya trae capturas y manuales en Markdown. Lo único opcional a mejorar para dejarlo 10/10 es agregar `vendor/` y el `.jar` de ANTLR (`antlr-4.13.1-complete.jar`, que pesa ~2.1 MB) al `.gitignore` indicando en el `README.md` que las dependencias se instalan con `composer install`.

## 6. `jager-02/email_sender`

* **Nivel de prioridad:** **Media-Alta (Proyecto de Automatización / Impacto Real).** Aunque es más compacto que `AutoGestPro` o `Golampi`, destaca mucho ante reclutadores porque resuelve una necesidad real de negocio en producción (notificaciones académicas para el Colegio Mesoamericano) con seguridad, manejo de errores y doble modo de uso (GUI y CLI).

* **Qué es:** Sistema de automatización en Python (**Notificador Académico**) que lee un reporte de tareas pendientes desde Excel (`tareas.xlsx`), cruza los registros con una base de datos local de contactos en JSON (`estudiantes.json`), **agrupa estrictamente todas las tareas de un mismo estudiante en distintos cursos** y envía un único correo HTML consolidado a cada padre de familia o tutor mediante SMTP con TLS. Cuenta con:

  * **Interfaz Gráfica (`gui.py`):** Selector de archivos con detección automática, carga de credenciales desde `.env`, **vista previa** (marcando en naranja alumnos sin coincidencia en el JSON), envío en segundo plano con barra de progreso para no congelar la ventana y registro de actividad con códigos de color.

  * **Modo Terminal (`main.py`):** Pensado para ejecución desatendida y automatización programada con `cron` (Linux/macOS) o el Programador de Tareas (Windows).

* **Cómo presentarlo:** Véndelo como una **herramienta de automatización orientada a usuario final y operaciones reales**: demuestra que no solo escribes scripts para ti, sino que piensas en la experiencia de usuario (vista previa antes de enviar, botón para mostrar/ocultar contraseña, lanzadores `run.sh` y `run.bat`), tolerancia a fallos (si un correo o contacto falla, el ciclo no se detiene) y buenas prácticas de seguridad con variables de entorno.

* **Herramientas utilizadas:**

  * **Python 3.9+:** Lógica principal, procesamiento de datos y manejo de excepciones.

  * **pandas & openpyxl:** Lectura de Excel (`tareas.xlsx`), limpieza de espacios (`.strip()`) y agrupación con `groupby` por estudiante.

  * **tkinter:** Interfaz gráfica multiplataforma (`gui.py`).

  * **smtplib & email.mime:** Construcción de correos HTML estructurados y envío seguro por SMTP con TLS (usando contraseñas de aplicación).

  * **python-dotenv:** Gestión segura de credenciales SMTP mediante `.env` y plantilla `.env.example`.

  * **JSON:** Base de datos local de contactos (`estudiantes.json`).

  * **Shell / Batch (`run.sh`, `run.bat`):** Lanzadores multiplataforma para Linux/macOS y Windows.

* **Qué aprendiste (y cómo venderlo):**

  * Transformación y cruce de datos heterogéneos (**Excel + JSON**) con reglas de negocio estrictas (un solo correo consolidado por estudiante aunque aparezca en varios cursos).

  * Seguridad básica en automatizaciones: separación de secretos fuera del código fuente usando `.env` y autenticación SMTP con TLS.

  * Diseño de **interfaces gráficas responsivas** ejecutando tareas de red en segundo plano con progreso en tiempo real y logs claros.

  * Manejo defensivo de errores (`try-except` por correo y warnings en consola) para procesos en lote confiables.

* **Cómo se usa:**

  * *Configuración:* Copiar `.env.example` a `.env` y completar `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER` y `SMTP_PASSWORD` (contraseña de aplicación en Gmail o cuenta de Outlook/Office 365). Preparar `estudiantes.json` y `tareas.xlsx` con las columnas `Estudiante`, `Actividad`, `Fecha_Entrega` (y opcionalmente `Curso`).

  * *Modo Interfaz Gráfica:* Ejecutar `./run.sh` (Linux/macOS) o `run.bat` (Windows), revisar la **Vista Previa** y presionar **Enviar Correos**.

  * *Modo Terminal:* Activar el entorno virtual (`venv`) y ejecutar `python main.py`.

* **Tip de limpieza:** Asegúrate de incluir `.env`, `venv/`, `estudiantes.json` y `tareas.xlsx` (si contienen datos reales de alumnos o padres) en el `.gitignore`. En el repositorio público deja únicamente `.env.example` y archivos de ejemplo con datos ficticios; si algún `.env` o credencial real alcanzó a subirse, elimínalo del historial de Git y revoca/genera una nueva contraseña de aplicación.

## 7. `jager-02/golampi_compiler`

* **Nivel de prioridad:** **Alta (Proyecto Destacado / `featured: true`).** Es el complemento y evolución natural de `golampi_interpreter`. Demuestra un nivel técnico muy alto en ciencias de la computación e ingeniería de software: no solo interpretas un lenguaje, sino que **generas código ensamblador ARM64 real** con un pipeline completo de compilación y una interfaz web para interactuar con él.

* **Qué es:** Compilador completo para **Golampi** (lenguaje inspirado en Go) que traduce código fuente directamente a **ensamblador ARM64**, desarrollado en PHP con **ANTLR 4.13.2**. Su arquitectura está claramente dividida en fases:
  * **Análisis Léxico y Sintáctico (`grammar/Golampi.g4`, `src/parser/`):** Gramática formal en ANTLR4 con manejadores personalizados de errores (`LexerErrorListener.php`, `ParserErrorListener.php`).
  * **Análisis Semántico (`src/Semantic/`):** Tabla de símbolos (`Symbol.php`), manejo de ámbitos (`Environment.php`) y validación de tipos/reglas mediante `SemanticVisitor.php`.
  * **Generación de Código (`src/Codegen/ARM64Visitor.php`):** Traductor del árbol sintáctico a instrucciones en ensamblador **ARM64** (`Compiler.php` orquesta el pipeline).
  * **Interfaz Web / API (`public/`):** Frontend web (`index.html`) conectado a `api.php` para compilar y visualizar salidas desde el navegador.
  * **Documentación y Pruebas (`docs/`, `tests/`):** Incluye `gramatica.md`, `manual-tecnico.md`, `manual-usuario.md` y una suite de pruebas progresivas (básico, intermedio, funciones, arreglos 1D y arreglos N-dimensionales).

* **Cómo presentarlo:** Posiciónalo en el **Top de tu portafolio** junto a `golampi_interpreter` y `AutoGestPro` (incluso puedes enlazarlos como una **evolución en dos etapas: Intérprete → Compilador ARM64**). Destaca la separación limpia de fases (`Lexer/Parser → Semantic → Codegen`), el uso del patrón **Visitor** a gran escala y la capacidad de traducir estructuras complejas (funciones y arreglos multidimensionales) a código de bajo nivel.

* **Herramientas utilizadas:**
  * **PHP & Composer:** Backend, orquestación del compilador (`src/Compiler.php`), API (`public/api.php`) y gestión de dependencias (`composer.json`, `composer.lock`).
  * **ANTLR 4.13.2:** Definición de gramática formal (`Golampi.g4`) y generación de Lexer, Parser y Visitor base.
  * **Ensamblador ARM64:** Lenguaje destino generado por `ARM64Visitor.php`.
  * **HTML / CSS / JavaScript:** Interfaz web (`public/index.html`).
  * **Markdown:** Documentación técnica, de usuario y gramática formal (`docs/*.md`).

* **Qué aprendiste (y cómo venderlo):**
  * Diseño e implementación de un **pipeline completo de compilación** (léxico, sintáctico, semántico y generación de código).
  * **Generación de código de bajo nivel (ARM64):** traducción de expresiones, control de flujo, funciones y arreglos 1D/N-D a ensamblador.
  * Manejo de errores desacoplado con listeners personalizados en ANTLR4.
  * Estructuración profesional de proyectos PHP (`src/`, `public/`, `grammar/`, `tests/`, `docs/`).

* **Cómo se usa:**
  * *Modo Web:* Levantar un servidor local de PHP apuntando a la carpeta `public/` (por ejemplo, `php -S localhost:8000 -t public`) y abrir `http://localhost:8000` en el navegador para cargar y compilar los archivos de prueba de `tests/`.
  * *Modo CLI / Pruebas:* Ejecutar `php test_compiler.php` desde la raíz del proyecto para validar la compilación con las entradas de `tests/`.

* **Tip de limpieza:** El repositorio pesa ~4.7 MB principalmente por dos archivos pesados que no aportan valor al código fuente: `docs/Enunciado.pdf` (~2.1 MB) y `antlr-4.13.2-complete.jar` (~2.1 MB). Agregar el `.jar` al `.gitignore` (indicando la versión en el `README.md`) y remover los PDFs de enunciado/hoja de calificación lo dejará ultraligero (< 500 KB) y mucho más limpio.

## 8. `jager-02/champions-league-predictor-2026-27`

* **Nivel de prioridad:** **Alta (Proyecto Destacado / `featured: true`).** Es el proyecto ideal para equilibrar tu portafolio hacia **Data Science, Ingeniería de Datos y Machine Learning**: muestra un pipeline end-to-end real (ingestión multi-fuente → limpieza/unificación → feature engineering → modelado estadístico → simulación → dashboard web desplegable en Streamlit).

* **Qué es:** Sistema completo de analítica deportiva y predicción de partidos para la **UEFA Champions League** (temporadas 2024/25, 2025/26 y 2026/27). Incluye:
  * **Ingesta y unificación de datos (`download_api_data.py`, `download_uefa_data.py`, `unify_data.py`, `clean_data.py`, `check_duplicates.py`):** Recolección de partidos y tablas desde **API-Football**, **UEFA** y **Kaggle**, deduplicación y mapeo unificado de IDs de equipos en `data/processed/`.
  * **Ingeniería de características (`build_last5_features_demo.py`, `complete_phase3_features.py`, `enrich_match_metadata.py`):** Cálculo de variables pre-partido (estado **Elo**, forma de los últimos 5 partidos y metadatos de jornada), exportadas en **CSV y Parquet**.
  * **Modelado y simulación (`train_ucl_poisson_model.py`, `simulate_ucl_top8.py`, `update_ucl_predictions.py`):** Entrenamiento de un modelo de **Poisson** (persistido en `models/ucl_poisson_modelo_2024_2026.joblib`), evaluación en holdout (`ucl_metricas_holdout_2025_2026.json`) y simulación de probabilidades de **Top 8**.
  * **Aplicación interactiva (`app.py`, `.streamlit/config.toml`):** Dashboard en **Streamlit** para consultar predicciones de partidos y probabilidades de clasificación.

* **Cómo presentarlo:** Posiciónalo en la parte superior de tu portafolio para demostrar versatilidad más allá de compiladores y backend. Enfatiza que no es un notebook aislado, sino un **pipeline de producción modular** con manejo de datos en **Parquet**, validación temporal en holdout, persistencia de modelos y una interfaz interactiva lista para desplegar en Streamlit Community Cloud.

* **Herramientas utilizadas:**
  * **Python:** Scripts modulares de ETL, modelado, simulación y actualización.
  * **Streamlit:** Dashboard web interactivo (`app.py` con configuración en `.streamlit/config.toml`).
  * **pandas / scikit-learn / joblib:** Procesamiento tabular, modelado estadístico (Poisson) y serialización del modelo.
  * **CSV & Apache Parquet:** Almacenamiento eficiente de datasets procesados y features pre-partido.
  * **APIs externas (API-Football & UEFA) + Kaggle:** Fuentes de datos crudas (`data/raw/`).
  * **Dev Container (`.devcontainer/`):** Entorno de desarrollo reproducible.

* **Qué aprendiste (y cómo venderlo):**
  * Diseño de un **pipeline ETL completo** integrando múltiples fuentes con esquemas distintos y resolución de entidades (`ucl_mapa_ids_equipos_2024_2027.csv`).
  * **Ingeniería de características sin fuga de datos (data leakage):** generación de estados Elo y métricas de últimos 5 partidos estrictamente pre-partido.
  * Evaluación rigurosa con **holdout temporal** (temporada 2025/26) y simulación probabilística para tablas de clasificación.
  * Despliegue de productos de datos interactivos con **Streamlit** y entornos reproducibles.

* **Cómo se usa:**
  * Instalar dependencias (`pip install -r requirements.txt`) y ejecutar la interfaz web con `streamlit run app.py`.
  * Para actualizar datos y predicciones de la temporada en curso, ejecutar los scripts del pipeline en orden (`download_uefa_data.py` → `unify_data.py` → `complete_phase3_features.py` → `update_ucl_predictions.py` → `simulate_ucl_top8.py`).

* **Tip de limpieza:** El repositorio pesa ~18.8 MB casi por completo por dos JSON crudos muy grandes en `data/raw/uefa/` (`ucl_matches_2025_2026_offset_0.json` de ~11.3 MB y `ucl_matches_2026_2027_offset_0.json` de ~6.1 MB). Si mantienes los datos procesados en **Parquet/CSV** dentro del repo y excluyes `data/raw/uefa/*.json` con `.gitignore` (documentando cómo regenerarlos con `download_uefa_data.py`), el repositorio bajará de ~18.8 MB a menos de 1.5 MB. También conviene quitar `test.py` y `build_last5_features_demo.py` si ya fueron absorbidos por el pipeline principal.

## 9. `jager-02/pixel_art_data_studio`

* **Nivel de prioridad:** **Media (Estructuras de Datos en Python).** Buen proyecto de soporte para demostrar implementación manual de estructuras de datos y manejo de archivos XML con interfaz gráfica. Conviene ubicarlo por debajo de `AutoGestPro` (que ya lleva este concepto a C# con árboles y Blockchain) y de los proyectos destacados.

* **Qué es:** Aplicación de escritorio en Python (**Pixel Art Data Studio**) orientada a la gestión de artistas, solicitantes e imágenes en pixel art cargadas desde XML. Implementa **7 estructuras de datos desde cero** dentro de `Proyecto_1/listas/`:
  * **Lista Simple** (`listaSimple.py`)
  * **Lista Doble** (`listaDoble.py`)
  * **Lista Simple Circular** (`listaCircular.py`)
  * **Lista Doblemente Circular** (`listaDobleCircular.py`)
  * **Pila** (`pila.py`)
  * **Cola** (`cola.py`)
  * **Matriz Dispersa** (`matrizDispersa.py`, `listaCabecera.py`, `nodoCabecera.py`, `nodoCelda.py`)
  * Además, cuenta con interfaces separadas por rol en `Proyecto_1/interfaz/` (`administrador`, `artista`, `solicitante`, `usuario` y menú principal) y generación de reportes gráficos en `Reportes/`.

* **Cómo presentarlo:** Destácalo como una demostración práctica de **estructuras de datos puras sin librerías externas** aplicadas a un caso visual (pixel art), con trazabilidad gráfica mediante Graphviz.

* **Herramientas utilizadas:**
  * **Python 3:** Lógica de negocio, modelos (`clases/`) y estructuras de datos (`listas/`).
  * **XML:** Carga de entradas (`artistas.xml`, `solicitantes.xml` e imágenes como `amongus.xml`, `capibara.xml`, `ironman.xml`, `mario.xml`, `rana.xml`).
  * **Graphviz:** Generación de reportes visuales (`.dot`, `.png`, `.svg`, `.jpg`).
  * **Interfaces gráficas por rol:** Módulos en `Proyecto_1/interfaz/`.

* **Qué aprendiste (y cómo venderlo):**
  * Implementación manual de punteros/nodos en Python para estructuras lineales y bidimensionales (matriz dispersa).
  * Parseo y transformación de archivos **XML** a estructuras en memoria.
  * Depuración visual de estructuras complejas exportando grafos en **Graphviz**.

* **Cómo se usa:**
  * Ejecutar `python Proyecto_1/main.py`, iniciar sesión según el rol deseado y cargar los archivos XML de `Archivos de prueba/` para gestionar solicitudes y generar los reportes gráficos.

* **Tip de limpieza:** El repositorio pesa **~21.6 MB**, pero casi todo ese peso viene de un solo archivo autogenerado: `Reportes/matrizDispersa_1.svg` (~15.4 MB) y `Reportes/matrizDispersa_1.dot` (~2.1 MB), además de los PDFs en `Documentacion/`. Si dejas solo 1 o 2 reportes de ejemplo ligeros (PNG) y añades `Reportes/*.svg` y `Reportes/*.dot` al `.gitignore`, el repo bajará de ~21.6 MB a menos de 2 MB. También conviene quitar la carpeta `pruebas/` si solo contiene borradores antiguos.

## 10. `jager-02/pixel_art_web_studio`

* **Nivel de prioridad:** **Alta (Proyecto Destacado / `featured: true`).** Es la evolución full-stack de `pixel_art_data_studio` y un proyecto clave en tu portafolio para demostrar **desarrollo web con Django, arquitectura Backend/Frontend desacoplada y despliegue con Docker/Render**.

* **Qué es:** Aplicación web full-stack para crear, editar y administrar galerías de imágenes pixel art con persistencia en XML. Se divide en dos capas principales:
  * **Backend (`Backend/`):** Controladores (`imagenController.py`, `usuarioController.py`), modelos (`Imagen.py`, `Pixel.py`, `Usuario.py`), persistencia XML (`database/imagenes.xml`, `database/usuarios.xml`) y una **Matriz Dispersa implementada desde cero** (`models/matrizDispersa/`).
  * **Frontend (`Frontend/`):** Aplicación web en **Django** con vistas y plantillas organizadas por rol: panel de administrador (`admin.html`, `carga.html`, `estadisticas.html`, `users.html`, `xmlusers.html`) y vistas de usuario (`usuario.html`, `galeria.html`, `crear.html`, `editar.html`, `ayuda.html`, `login.html`), junto con estilos CSS dedicados por módulo.
  * **Despliegue (`Dockerfile`, `start.sh`, `render.yaml`):** Configurado para ejecutarse en contenedores Docker y desplegarse en **Render**.

* **Cómo presentarlo:** Posiciónalo en tu bloque principal de proyectos destacados junto a `golampi_compiler`, `golampi_interpreter`, `autogestpro` y `champions-league-predictor-2026-27`. Destaca cómo evolucionaste una app de escritorio (`pixel_art_data_studio`) a un **servicio web full-stack contenerizado** con vistas por rol, carga masiva XML y flujo de despliegue en la nube.

* **Herramientas utilizadas:**
  * **Python & Django:** Framework web full-stack, vistas, templates, formularios y enrutamiento (`Frontend/app/`).
  * **HTML / CSS / JavaScript:** Interfaz web separada para autenticación, panel admin y espacio de usuario (`static/css/`, `templates/`).
  * **XML:** Persistencia local de usuarios e imágenes y carga masiva (`Archivos de prueba/`).
  * **Matriz Dispersa (desde cero):** Representación eficiente de lienzos pixel art (`Backend/models/matrizDispersa/`).
  * **Docker & Render:** Contenerización (`Dockerfile`, `.dockerignore`, `start.sh`) y despliegue (`render.yaml`).

* **Qué aprendiste (y cómo venderlo):**
  * Migración y evolución de una aplicación de escritorio a una **arquitectura web full-stack** separando `Backend/` y `Frontend/`.
  * Desarrollo de aplicaciones en **Django** con múltiples vistas, gestión de roles y archivos estáticos organizados.
  * **Contenerización con Docker** y preparación de scripts de arranque (`start.sh`) para despliegue en plataformas cloud como **Render**.

* **Cómo se usa:**
  * *Local:* Instalar dependencias (`pip install -r requirements.txt`), levantar el backend (`python Backend/main.py`) y el servidor de Django (`python Frontend/manage.py runserver`).
  * *Docker:* Construir y ejecutar la imagen usando el `Dockerfile` y `start.sh` (o desplegar directamente usando `render.yaml`).

* **Tip de limpieza:** El repositorio pesa **~41.8 MB**, pero **~36.2 MB provienen de un único archivo XML de prueba**: `Archivos de prueba/Imagenes/gato.xml` (36.17 MB). Si eliminas `gato.xml` (o lo sustituyes por una versión comprimida/más pequeña) y quitas los PDFs/DOCX pesados de `Documentación/` (y el `Documentacion.pdf` duplicado dentro de `Frontend/app/static/files/`), el repositorio bajará de ~41.8 MB a menos de 4 MB, haciéndolo mucho más ágil para clonar y desplegar. También conviene borrar `tailwind.config.js` si está vacío (0 bytes).