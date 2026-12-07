# Buscador de espectros: búsqueda por similitud, anotación y recorte de audio para el aprendizaje de la fonética

## 1. Descripción del problema

* **Contexto.** En fonética acústica, el espectrograma es la herramienta básica para observar el habla: en él se leen los formantes de las vocales, el ruido de las fricativas, el silencio y la explosión de las oclusivas o las barras de sonoridad, entre otros rasgos. Quien empieza en la materia se enfrenta a una dificultad: es complicado entender de golpe todas las características que puede tener un espectro y, más aún, reconocer que un mismo sonido se ve parecido, pero no idéntico, entre repeticiones, hablantes y condiciones de grabación.
* **Problema 1: comparar espectros.** Una forma natural de aprender es comparar muchos casos de un mismo patrón. Hoy esa comparación se hace a ojo, recorriendo el audio y recordando cómo se veía un fragmento anterior. Las herramientas habituales muestran el espectrograma, pero no ayudan a encontrar otros tramos que se le parezcan.
* **Problema 2: recorte y clasificación.** Además, quienes cursan fonética deben entregar con frecuencia trabajos que implican segmentar un audio, etiquetar los segmentos y guardarlos como archivos separados. Es una tarea operativa, la «talacha», que consume tiempo que podría dedicarse al análisis lingüístico.
* **Relevancia para la lingüística.** La lectura de espectrogramas y la segmentación de grabaciones son la base de la fonética acústica y también de la documentación lingüística, donde los corpus de audio se segmentan y etiquetan antes de analizarse. Reducir el tiempo de la parte mecánica y facilitar la comparación visual beneficia directamente el análisis.
* **A quién sirve.** A estudiantes de fonética que están aprendiendo a leer espectros, a docentes que preparan material y revisan entregables, y a quienes documentan lenguas y necesitan segmentar y etiquetar grabaciones con rapidez.
* **Pregunta que guía el proyecto.** ¿Cómo apoyar el aprendizaje de la lectura de espectrogramas y reducir el tiempo de segmentación de audio mediante una herramienta accesible que busque espectros similares, con cierta tolerancia, y exporte recortes etiquetados?

---

## 2. Antecedentes y estado del arte

Se revisaron tres herramientas usadas en la enseñanza y la práctica de la fonética, y se añaden referencias sobre los métodos que inspiran la solución.

* **Praat (Boersma y Weenink)** es el estándar gratuito y multiplataforma para el análisis acústico: espectrogramas, formantes, frecuencia fundamental, intensidad, anotación en TextGrid y automatización mediante scripts. Permite seleccionar y extraer fragmentos desde la interfaz y también extraer los intervalos etiquetados de un TextGrid. Sin embargo, guardar muchos segmentos como archivos con nombres propios suele requerir varios pasos manuales o escribir un script, lo que supone una fricción importante para quien empieza. Tampoco ofrece una función para buscar tramos con un espectrograma parecido al seleccionado.
* **Phonology Assistant (SIL International)** está enfocado en el análisis fonológico y la prueba de reglas a partir de datos léxicos, tonales o frasales ya transcritos. No trabaja con el espectrograma del audio, no recorta audio y no busca espectros.
* **Speech Analyzer (SIL International)** es un programa para el análisis acústico del habla: frecuencia fundamental, espectros y mediciones de duración. Según la documentación revisada, no recorta audios en lote ni busca espectros similares.
* **Métodos relacionados.** La búsqueda de un fragmento dentro de un audio comparando su espectrograma tiene antecedentes en las técnicas de identificación de audio, como la descrita por Wang (2003), que representa el sonido en el plano tiempo-frecuencia. Esas técnicas buscan coincidencias casi exactas; este proyecto adapta la idea a un uso lingüístico, donde lo que interesa es encontrar sonidos parecidos pero no idénticos. Para la anotación por capas, ELAN y Praat son referentes; el proyecto exporta e importa TextGrid para integrarse con ese ecosistema.

### Comparativa de herramientas

| Función | Praat | Phonology Assistant | Speech Analyzer | Este proyecto |
| :--- | :--- | :--- | :--- | :--- |
| **Oscilograma y espectrograma** | Sí | No (trabaja con datos transcritos) | Sí | Sí |
| **Buscar espectros similares** | No | No | No | Sí, con tolerancia ajustable |
| **Anotación por capas (TextGrid)** | Sí | No | No | Sí, con importación y exportación |
| **Exportar recortes de audio con etiqueta** | Con pasos manuales o scripts | No | No documentado | Sí, en un ZIP con CSV |
| **Requiere instalación** | Sí | Sí | Sí | No (corre en el navegador) |

> *Nota:* Los datos de la tabla corresponden a la documentación consultada y deben contrastarse con las versiones actuales de cada programa.

* **Ubicación del proyecto.** No pretende sustituir a Praat. Es una herramienta acotada que cubre dos huecos concretos, la búsqueda por similitud espectral y el recorte etiquetado en lote, y que se conecta con Praat mediante el formato TextGrid.

---

## 3. Propuesta de solución

* **Objetivo general.** Desarrollar una herramienta web que permita visualizar un audio, buscar tramos con espectrograma similar a uno seleccionado y recortar y etiquetar segmentos para su exportación.

### Objetivos específicos
1. Mostrar oscilograma y espectrograma alineados, con escalas de amplitud y frecuencia y zoom.
2. Buscar tramos de espectro similar con tolerancia en duración, frecuencia y detalle de la imagen.
3. Organizar los resultados en una lista que se pueda ordenar, filtrar por porcentaje, fijar y recorrer.
4. Anotar el audio en capas compatibles con Praat (TextGrid), con importación y exportación.
5. Exportar los segmentos elegidos como archivos de audio con su etiqueta en el nombre, junto con una tabla de tiempos.

* **Alcance.** La herramienta trabaja con un audio a la vez, procesado en el navegador. Incluye la búsqueda por similitud de imagen espectral, la anotación por capas y el recorte. No incluye medición automática de formantes ni de frecuencia fundamental, ni clasificación automática de fonemas, ni búsqueda en varios archivos.

### Justificación de herramientas y métodos
* **Artefacto de Claude.** Se eligió porque requiere muy poca infraestructura tecnológica: no hay nada que instalar ni servidor que mantener, basta con abrir un enlace. Esto es importante para que estudiantes puedan usarlo sin configuración. Además, el audio se procesa en el propio navegador y no se envía a ningún servidor, lo que protege grabaciones sensibles.
* **Comparación de la imagen del espectrograma.** Se compara el espectrograma como imagen mediante correlación cruzada normalizada. Se eligió porque es interpretable, funciona con un solo ejemplo, no necesita entrenar modelos ni disponer de un corpus, y es coherente con la forma en que se aprende a leer espectros: por semejanza visual.
* **Tolerancias.** Como los sonidos reales nunca son idénticos, la comparación admite variaciones de duración, pequeños desplazamientos en frecuencia y un suavizado de la imagen.
* **Formato TextGrid.** Permite continuar el trabajo en Praat sin conversiones.

---

## 4. Prototipo

### Funciones principales
* Carga de audio y visualización de oscilograma y espectrograma con escalas, zoom y desplazamiento, además de una franja de vista general.
* Selección de un segmento y reproducción.
* Búsqueda de tramos similares con tres tolerancias y un umbral de similitud mínima.
* Lista de resultados con filtro por porcentaje, orden, fijado de resultados que se conservan entre búsquedas, recorrido con *Anterior* y *Siguiente* (la vista sigue al fragmento que suena) y resaltado de colores sobre el espectrograma.
* Capas de anotación estilo TextGrid alineadas con el audio; la selección atraviesa todas las capas y un menú permite marcarla de una vez como intervalo. Importación y exportación de TextGrid y exportación de anotaciones en CSV.
* Capa de recortes, que pueden dejar huecos entre sí, con casillas para elegir cuáles exportar y edición de sus límites; la exportación genera un ZIP con un WAV por recorte y un CSV con los tiempos.

### Decisiones técnicas
* **Espectrograma:** transformada de Fourier de tiempo corto con ventana de 1024 muestras (ventana de Hann) y avance de unos 10 ms. La potencia se agrupa en 64 bandas espaciadas en escala mel hasta 12 kHz y se expresa en decibelios con un rango dinámico de 70 dB.
* **Búsqueda:** el tramo seleccionado se desliza por todo el espectrograma y se calcula la correlación cruzada normalizada con cada posición. Las tolerancias se implementan comparando versiones del tramo estiradas o encogidas en el tiempo, probando desplazamientos verticales por bandas y difuminando la imagen antes de comparar. Se descartan las zonas casi planas (silencio) y se conserva solo el mejor resultado de cada zona para evitar duplicados.
* **Interoperabilidad:** el lector de TextGrid acepta el formato largo y el corto; la exportación genera formato largo.
* **Exportación de audio:** los recortes se guardan como WAV de 16 bits con los mismos canales y frecuencia de muestreo del audio original.

* **Proceso de construcción.** El prototipo se desarrolló de forma iterativa, conversando con Claude: primero la visualización, después la selección y la búsqueda, luego la lista de resultados, las capas de anotación y los recortes, y por último la importación de TextGrid. En cada ronda se probó la interfaz y se pidieron ajustes a partir de las necesidades observadas. Como complemento, se generó una versión con arquitectura Python y React para el repositorio pero no se logró concluir.
* **Limitaciones del prototipo.** La búsqueda compara la forma del espectro, no la identidad fonológica; el rendimiento con audios muy largos depende del navegador; y la descarga de archivos depende del entorno en que se abra el artefacto.

---

## 5. Resultados

Se realizaron pruebas de funcionamiento con un audio en quechua, mediante las cuales se comprobó el funcionamiento de las distintas funcionalidades propuestas en el prototipo. Si bien se detectaron fallas en algunos flujos de usuario como la selección y el recorte de audio desde la lista de búsqueda, el funcionamiento desde las capas es adecuado. Asimismo, se requiere una muestra más grande para verificar la precisión. En general, las pruebas se superaron de manera satisfactoria.

---

## 6. Conclusiones

La herramienta responde a los dos problemas planteados: ofrece una forma de buscar espectros parecidos, con tolerancia, a partir de un ejemplo, y automatiza el recorte y la exportación de segmentos etiquetados.

La hipótesis de que la herramienta reduce la curva de aprendizaje y el tiempo de entregables queda planteada como objetivo, y todavía no se ha evaluado con usuarios.

### Limitaciones
* La similitud de imagen no equivale a equivalencia fonética: dos sonidos distintos pueden verse parecidos, y el mismo sonido puede variar con el hablante, el ruido y la grabación.
* Los parámetros de tolerancia se ajustan a mano y los mejores valores dependen del tipo de sonido.
* Solo se probó con un audio, de modo que los resultados no son generalizables.
* Se trabaja con un audio a la vez y no se miden formantes ni frecuencia fundamental.

### Trabajo futuro
* Evaluar la herramienta con estudiantes de fonética para medir si facilita el aprendizaje y el ahorro de tiempo.
* Añadir características que agilicen la documentación lingüística: búsqueda en varios audios, agrupamiento automático de tramos similares, visualización de formantes y frecuencia fundamental sobre el espectrograma, y exportación a otros formatos de anotación como ELAN.
* Probar otras medidas de similitud para comparar con la actual.

---

## 7. Código y datos

* **Repositorio de GitHub:** [https://github.com/Paixnidi29/Trabajo_final](https://github.com/Paixnidi29/Trabajo_final)
* **Artefacto publicado:** [https://brilliant-cactus-47a3a1.netlify.app/](https://brilliant-cactus-47a3a1.netlify.app/)

---

## 8. Demostración

> **Nota sobre las capturas:** Para mostrar las imágenes aquí en GitHub, súbelas a una carpeta (por ejemplo `img/`) dentro de este repositorio y reemplaza las rutas de abajo con el nombre de cada archivo.

1. **Audio cargado con oscilograma y espectrograma con escalas.**
   ![Audio cargado con oscilograma y espectrograma con escalas](img/01.png)

2. **Un tramo seleccionado.**
   ![Un tramo seleccionado](img/02.png)

3. **Resultados de la búsqueda sobre el espectrograma, con la lista y los porcentajes.**
   ![Resultados de la búsqueda sobre el espectrograma](img/03.png)
   ![Resultados de la búsqueda sobre el espectrograma](img/04.png)  

4. **Resultados fijados y filtro por porcentaje.**
   ![Resultados fijados y filtro por porcentaje](img/05.png)

5. **Capas de anotación con etiquetas.**
   ![Capas de anotación con etiquetas](img/06.png)

6. **Lista de recortes con casillas y exportación seleccionados desde la capa activa.**
   ![Lista de recortes con casillas](img/07.png)

7. **El TextGrid exportado abierto en Praat.**
   ![TextGrid exportado abierto en Praat](img/08.png)

---

## 9. Referencias

* Boersma, P., y Weenink, D. (s. f.). *Praat: doing phonetics by computer* [Programa informático]. [https://www.praat.org](https://www.praat.org)
* SIL International. (s. f.). *Phonology Assistant*. [https://software.sil.org/es/phonologyassistant/](https://software.sil.org/es/phonologyassistant/)
* SIL International. (s. f.). *Speech Analyzer*. [https://www.tools.bible/es/tools/speech-analyzer](https://www.tools.bible/es/tools/speech-analyzer)
* Wang, A. L.-C. (2003). An industrial-strength audio search algorithm. En *Proceedings of the 4th International Conference on Music Information Retrieval (ISMIR 2003)*.
* Max Planck Institute for Psycholinguistics. (s. f.). *ELAN* [Programa informático]. The Language Archive. [https://archive.mpi.nl/tla/elan](https://archive.mpi.nl/tla/elan)

---

## 10. Declaración de uso de herramientas de IA

El prototipo se desarrolló con el apoyo de Claude (Anthropic), que generó y refinó el código a partir de las indicaciones de la autoría. La definición del problema, las decisiones de diseño, las pruebas y el análisis de resultados son responsabilidad de la propietaria de este repositorio.
