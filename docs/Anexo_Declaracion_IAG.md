# Anexo — Declaración de Uso de Inteligencia Artificial Generativa (IAG)

**Proyecto:** La Isla Perdida · **Equipo:** CtrlZ · Curso**:** BISOFT-38, Universidad CENFOTEC, Q03-2026

> Este anexo debe incluirse dentro del Manual de Usuario (`docs/`), como lo pide la consigna (sección 7, Política de Uso de IA Generativa).

## 1. Declaración

Este equipo sí utilizó herramientas de Inteligencia Artificial Generativa como apoyo durante el desarrollo del proyecto, conforme a la política permitida por la consigna. La IAG se usó como asistente: las decisiones de diseño, la integración del código al repositorio, la ejecución en emulador y dispositivo, y la revisión de lo generado fueron responsabilidad de los integrantes del equipo. El código generado con apoyo de IAG fue revisado, adaptado y probado por el integrante que lo usó, y las propuestas que no encajaron con la arquitectura del equipo se descartaron o se reemplazaron.

## 2. Herramientas utilizadas

| Herramienta | Proveedor | Cómo se usó | Periodo |
|---|---|---|---|
| Claude (modelos Claude Sonnet) | Anthropic | Conversación de asistencia y su función de código (Claude Code): revisar el proyecto, probar la lógica del juego y resolver errores. También se usó para generar la animación de introducción del estudio | Septiembre–noviembre de 2026 |
| Asistente de IA de Android Studio | JetBrains / Google | Usado para configuración de Gradle, motor de diálogo, sprites y escena de la balsa (ver sección 7) | Septiembre–noviembre de 2026 |
| Suno | Suno, Inc. | Generación de música: la música instrumental del menú y una canción con letra de créditos finales, ambas a partir de descripciones de estilo escritas por el equipo | Octubre- noviembre de 2026 |


## 3. Tareas puntuales apoyadas con IAG

**Depuración y resolución de errores (uso principal).** Con la función de código de Claude se revisó el proyecto y se probó la lógica del juego por separado (compilación y pruebas unitarias de las clases de lógica, sin interfaz) para detectar fallos antes de integrarlos. Con ello se resolvieron, entre otros:

- Errores de compilación del tipo unresolved reference en pantallas que usaban recursos (`Res.string…`);
- El error de recursos de Compose Unknown resource type: ‘sprites’ (una carpeta de primer nivel no válida en `composeResources`);
- Errores de `expect/actual` y conflictos de integración de ramas en `App.kt`.

**Apoyo de código en funcionalidades**

Se pidieron propuestas de código que el estudiante revisó, adaptó y probó en su máquina: la navegación entre pantallas, los modelos serializables narrativos (personaje, escena, línea de diálogo y opción), el registro de respuestas y los parámetros de dificultad con valores por defecto, la explicación de la afinidad al jugador, el rediseño de los botones como troncos y la integración de la música y los efectos de sonido (reproductores por plataforma). Varias de esas propuestas se superpusieron con el trabajo de otros integrantes y se descartaron o se sustituyeron por la versión del equipo al integrar. Por ejemplo, un borrador del guion de la Noche 1 generado como apoyo **no** se usó en la versión final, que fue escrita por otro integrante del equipo.

**Guía de control de versiones**

Explicaciones paso a paso de ramas, merge y pull request con GitHub Desktop, y cómo recuperar una rama dañada tras un merge con conflictos.

**Música**

Se usó Suno para generar dos piezas: Primero la música instrumental del menú principal (`island_sway.mp3`), sin voz ni letra, de ambiente tropical relajado con guitarra acústica, ukulele, marimba, piano y olas de fondo, pensada para repetirse en bucle; y una segunda canción con letra (balada pop indie romántica y tropical, 90 BPM) pensada como canción de créditos finales \[COMPLETAR: en qué parte del juego se usa\]. Los audios generados se agregaron como recursos del juego y se reproducen con los reproductores de música del proyecto.

**Animación de introducción**

Se usó Claude para generar una animación en estilo pixel *art* de 16 bits con el logo del estudio (“CONTROL Z”): un desarrollador escribe, aparece un error, presiona CTRL + Z y el error se revierte. La descripción original era de 30 segundos y se reestructuró a 10 segundos.

**Recomendaciones de recursos.** Sugerencias de bancos de sonido de uso libre para los efectos del juego.

## 4. Ejemplos de prompts

**Ejemplo 1: depuración**

> Prompt (adjuntando `StoryScreen.kt` y `strings.xml`): “Encontré un par de errores de unresolved reference en `StoryScreen.kt`, ¿sabes por qué? Salen en rojo `story_loading`, `story_error`, `action_next`, `dialog_exit_title`… pero sí están en el `strings.xml`.”

Resultado: la herramienta explicó que las referencias fallaban porque la generación de recursos de Compose estaba rota por una carpeta no válida, no por los textos. El equipo movió los sprites a `composeResources/drawable` y las referencias volvieron a resolverse.

**Ejemplo 2 — interfaz**

> Prompt: “Mi idea era un tronco y que las letras parecieran talladas con un cuchillo, ¿lo ves muy complicado? No creo que haya un *font* tan específico.”

Resultado: se propuso dibujar el tronco con código `Canvas` y lograr el efecto de talla en capas con el *font* pixel existente, sin un *font* especial. El estudiante pidió después cambios (letras más legibles y botones más grandes) y los probó en su dispositivo.

**Ejemplo 3 — música del menú (Suno)**

> Prompt (extracto): “Instrumental only, no vocals, no lyrics, no singing. A cozy tropical island soundtrack for the main menu of a 2D dating simulator adventure game. Relaxing, warm, dreamy and peaceful atmosphere. Gentle acoustic guitar melodies, soft ukulele strumming, mellow marimba, subtle tropical percussion, warm piano notes and soothing ocean wave ambience… Seamless looping game soundtrack, suitable for a main menu, not too dramatic or distracting.”

Resultado: la pista instrumental `island_sway.mp3`, que suena en el menú, los ajustes y los créditos.

**Ejemplo 3b — canción con letra (Suno)**

> Prompt (descripción de estilo): “Romantic indie pop, tropical soft pop, cinematic acoustic ballad, warm emotional vocals, gentle acoustic guitar, soft piano, subtle strings, ocean-inspired ambience, nostalgic but hopeful mood, memorable ending credits song, 90 BPM.” Junto con una letra dividida en intro, estrofas, pre-estribillo, estribillo, puente y final.

Resultado: una canción con voz generada por Suno. \[COMPLETAR: en qué parte del juego se usa.\]

**Ejemplo 4 — animación (Claude)**

> Prompt (extracto): “Create a 30-second animated pixel art intro for an indie video game development team called "CONTROL Z". 16-bit retro pixel art, inspired by classic SNES video games… Scene 1: a young pixel art developer types at a desk… Scene 2: a red error message appears… Scene 4: the character presses CTRL + Z and the error rewinds… Scene 5: pixel particles form the words "CONTROL Z".” Requisitos: mismo personaje y fondo en todo momento, cámara fija y estética pixel art auténtica. Se pidió después reestructurarla a 10 segundos.

## 5. Recursos de arte y audio

| Recurso | Origen / herramienta | Licencia o condiciones |
|---|---|---|
| Música instrumental del menú (island_sway.mp3) | Suno (IA generativa de música), ejemplo 3 | Se utilizo la licencia de pago. |
| Canción con letra (donde_termina_el_mar.mp3; confirmar que es la de créditos) | Suno, ejemplo 3b | Se utilizo la licencia de pago. |
| Animación de introducción del estudio (“CONTROL Z”, video/control_z_intro.mp4) | Claude (Anthropic), a partir del prompt del ejemplo 4 | Se utilizo la licencia de pago |


## 6. Resumen de uso por herramienta

| Herramienta | Tareas apoyadas | Ejemplo de prompt |
|---|---|---|
| Claude / Claude Code (Anthropic) | Depuración y resolución de errores, pruebas de la lógica, apoyo de código en navegación, modelos, dificultad, afinidad, botones y audio, guía de Git, documentación, animación de introducción, y en el equipo: reloj, inventario, finales, animaciones, flashbacks, clima y escena de tormenta | Ejemplos 1, 2 y 4 (sección 4) y filas 6 a 16 de la sección 7 |
| Suno | Música instrumental del menú y canción con letra | Ejemplos 3 y 3b (sección 4) |
| Asistente de IA de Android Studio | Configuración de Gradle, motor de diálogo, sprites por dirección y escena de la balsa | Filas 1 a 5 de la sección 7 |


## 7. Evidencia de uso de IAG del equipo

| # | Herramienta | Área | Prompt (lo que preguntamos) | Resultado técnico recibido | Qué hizo el equipo |
|---|---|---|---|---|---|
| 1 | IA de Android Studio | Configuración y Sync Gradle | Me da el error: “Your project path contains non-ASCII characters… Please move your project to a different directory or add ‘android.overridePathCheck=true’ to gradle.properties”. Arregla este problema. | Inclusión de la propiedad android.overridePathCheck=true en gradle.properties para omitir la verificación estricta de rutas con caracteres no-ASCII en Windows. | Agregamos la propiedad a gradle.properties, ejecutamos el Sync de Gradle y comprobamos que el proyecto sincronizó y compiló exitosamente. |
| 2 | IA de Android Studio | Motor Narrativo y Diálogo | Necesito ayuda para crear un motor de diálogo con efecto de escritura tipo máquina de escribir, avance por toques y manejo de escenas vacías sin crash. Componente reutilizable. | Creación del motor narrativo DialogueEngine (DialogueNode.Line, DialogueNode.Choice), controlador de estado StateFlow, acelerado de texto al tocar y el componente UI reutilizable DialogueEngineView. | Implementamos DialogueEngine.kt, la vista DialogueEngineView.kt y creamos la suite de pruebas unitarias DialogueEngineTest.kt validando avance de líneas y velocidad. |
| 3 | IA de Android Studio | Gráficos y Renderizado 2D | En WorldScreen debemos usar el sprite .4 de cada personaje y el protagonista debe cambiar según la dirección (1=izq, 2=frente, 3=atrás, 4=der). En IntroScreen usar .1. Subir el nombre de los NPC. | Mapeo de la dirección en WorldScreen.kt a prota_1.png (izquierda), prota_2.png (frente), prota_3.png (atrás) y prota_4.png (derecha); asignación de sprites .4 en el mapa y .1 en IntroScreen / QuestionRoundScreen. Elevación del texto del nombre a feetY - tile * 1.8f. | Implementamos el mapeo direccional del personaje principal y elevamos las etiquetas de nombres de los NPC para evitar superposiciones con sus cabezas. |
| 4 | IA de Android Studio | Renderizado Gráfico y Canvas | Haz que el barco se acerque al jugador al final en lugar de alejarlo. Dale efecto de curvatura de mar al fondo y cielo al amanecer estilo Club Penguin. | Rediseño del Canvas en HydroHopperScreen.kt con degradado de cielo al amanecer, sol naciente, línea de horizonte curva con cresta dorada (Path().quadraticTo), olas curvadas en perspectiva y barco navegando hacia abajo desde el horizonte. | Programamos los trazados curvos Bézier para las olas y el horizonte, ajustamos la escala dinámica del barco y verificamos el efecto visual de acercamiento. |
| 5 | IA de Android Studio | Arte y Balance de Juego | Agregué imágenes de Balsa, Aleta, Botella y Boya. Distribuye los personajes 2 adelante y 2 atrás. Haz la botella más pequeña. | Integración de balsa.png, aleta_tiburon.png, botella.png y boya.png en drawable/; distribución en la balsa con fila trasera (Lucas y Lila) y fila delantera (Prota y Valentina); escala reducida para la botella (sizeFactor = 0.55f, ancho 0.09f). | Copiamos las imágenes de la carpeta Arte/, ajustamos las posiciones relativas de los 4 personajes en drawPlayerRaft y redujimos la caja de colisión física de la botella. |
| 6 | Claude | Interfaz: reloj | ¿Cómo hago que el reloj del HUD se vea como el de Stardew Valley (esfera con sol y luna) y no como una aguja de medidor? | Reloj dibujado con Canvas/DrawScope: esfera con marco, sol y luna, y el ángulo calculado en DayClockMath.progress(night, remainingMs, dayLengthMs) a partir del tiempo restante del día. | Comparamos con la referencia de Stardew, descartamos la primera versión (parecía un medidor) y pedimos el cambio. |
| 7 | Claude | Interfaz: inventario | ¿Cómo muestro el dibujo de cada recurso (coco, carbón, madera) en la mochila en vez del nombre, y cómo conservo los pescados de la noche 1 en el mismo inventario? | ItemIcons.kt: drawItemIcon(item, topLeft, side) con pixel-art de rectángulos escalados por u = side/16. Los pescados pasan a la mochila con world.addToBag(ItemType.FISH, stats.fishCaught). | Probamos recogiendo recursos y pescando en la noche 1 hasta comprobar que los peces se guardaban. |
| 8 | Claude | Lógica del final | ¿Cómo diseño que el juego elija con quién se queda el jugador según la compatibilidad de toda la partida, sin que el jugador lo decida? | FinaleRules.decide(...): compatibilidad = afinidad guardada; desempate por puntaje del minijuego y luego por orden fijo; margen CLOSE_MARGIN para «final muy parejo»; pruebas unitarias en FinaleTest. | Elegimos que el final fuera sorpresa, lo probamos con distintas afinidades y ajustamos textos y umbrales. |
| 9 | Claude | Escena del final | ¿Cómo armo una escena en la cubierta del barco con atardecer, los 4 personajes y una revelación con suspenso? | FinaleScreen por fases (cubierta, atardecer, ruleta de corazones, revelación, postal, fin) con animación determinista desde un reloj de withFrameMillis, y EndingArt para la postal de cada personaje. | Probamos cada fase, cambiamos tiempos y textos y revisamos el resultado con cada personaje. |
| 10 | Claude | Depuración | ¿Por qué aparece Unresolved reference buildingTips en BuildTipsTest después del merge? | La resolución dejó un NightSummary.kt viejo. Se entregaron versiones fusionadas de NightSummary, NightSummaryScreen, SummaryStrings y App.kt con BuildStats y buildingTips. | Adjuntamos los archivos que pidieron, reemplazamos y comprobamos que compilara. |
| 11 | Claude | Animación | ¿Cómo hago transiciones entre pantallas, textos flotantes, retratos con expresiones y barras de afinidad animadas en Compose Multiplatform? | FadeHost (superposición negra con Animatable), FloatingPops, ExpressivePortrait con saltito y tinte por expresión, AffinityHeartsFx y drawAmbient (espuma, luciérnagas, humo), con pruebas. | Instalamos el paquete, probamos cada efecto y corregimos lo que no se veía bien. |
| 12 | Claude | Narrativa | ¿Cómo muestro la historia de cada NPC antes del accidente, antes de la ronda de preguntas, sin que moleste a quien ya la vio? | Sistema de flashbacks: FlashbackData.shouldPlay(characterId, nightOrder, answeredQuestionIds, seen), escenas dibujadas con Canvas en sepia y botón SALTAR. | Aprobamos los textos y creamos el accidente (una tormenta en un avión que termina en el muelle), sin cambiar ninguna escena. |
| 13 | Claude | Mecánica | ¿Cómo agrego un cuarto final (amistad) cuando ningún personaje llega a la compatibilidad mínima? | FinaleResult.friendship, ROMANCE_MIN = 65, FinaleRules.forced(...) y pruebas; la pantalla final omite la ruleta y muestra a los cuatro juntos. | Revisamos el umbral de 65 y probamos el final con distintas partidas. |
| 14 | Claude | Mecánica | ¿Cómo hago clima y NPC con vida (llovizna, viento, barrer, juntar leña) sin guardar estado y sin azar? | Weather.rain(timeMs) y Weather.wind(timeMs) como funciones puras con ciclo de 150 s, y actividades dibujadas en WorldLife.kt, con pruebas de que se repite igual cada ciclo. | Probamos en el mapa que la lluvia entrara y saliera con suavidad y que los NPC no estorbaran la interacción. |
| 15 | Claude | Apertura | ¿Cómo animo una escena de tormenta en un avión con relámpagos y caída, saltable? | StormScreen: línea de tiempo de ~16 s con lluvia diagonal, relámpagos con destellos fijos, sacudida y caída del avión, y narración letra por letra. | Probamos la escena completa y la saltamos con Esc. |
| 16 | Claude | Recursos gráficos | Hoja de sprites de aviones en pixel art: ¿cómo uso el avión de perfil en la escena del accidente? | Recorte del avión por el borde de transparencia (bbox del canal alfa), recurso avion_tormenta.png y dibujo con Painter rotado según la caída. | Generamos la hoja de sprites y pedimos integrarla en lugar de la silueta. |
| 17 | Claude | Control de versiones y depuración | Los archivos de la<br>carpeta del minijuego<br>minigame/build` no se subian a Git<br>aunque existian en el proyecto. ¿Por qué? | Se identificó que una regla de (gitignore) para carpetas build tambien ignoraba el paquete (build) dentro de src (donde vive el minijuego de la fogata), por lo que esos archivos no se versionaban. Se ajusto el (gitignore) para permitir los paquetes llamados build dentro de 'src'. | Detecto el error para poder ajustar el `gitignore, comprobamos en GitHub Desktop que los archivos aparecian y los subimos (commit «Corregir .gitignore y agregar minijuego de fogata »). |
| 18 | Claude | Pruebas del código | (Resumen) Probar el código del juego y encontrar errores antes de integrarlo: compilar y ejecutar pruebas de la lógica. | Se compiló la lógica pura por separado y se ejecutaron pruebas unitarias en el entorno de la herramienta. | Aplicamos las correcciones y ejecutamos las pruebas<br>del proyecto con Gradle en nuestra máquina<br>C:shared:jvmTest') para confirmar el resultado. |
| 19 | Suno | Música | Prompt: Instrumental only, no<br>vocals, no lyrics, no singing. A cozy<br>tropical island soundtrack for the<br>main menu of a 2D dating simulator adventure game. Relaxing, warm, dreamy and peaceful atmosphere.<br>Gentle acoustic guitar melodies, soft ukulele strumming, mellow marimba, subtle tropical percussion, warm piano notes and soothing ocean wave ambience. Seamless looping game soundtrack, suitable for a main menu, not too dramatic or distracting. | Pista instrumental island_sway.mp3', en bucle, sin voz ni letra. | La integramos como música del menú principal y en ajustes y comprobamos que el bucle sonara continuo. |
| 20 | Suno | Música | Resumido: Crear una cancion con el siguiente Estilo y lyricas que previamente se escrieron: Romantic indie pop, tropical soft pop, cinematic acoustic ballad, warm emotional vocals, dreamy atmosphere, gentle acoustic guitar, soft piano, subtle strings, delicate percussion, ocean-inspired ambience, heartfelt melodic chorus, nostalgic but hopeful mood, uplifting emotional climax, beautiful sunset feeling, polished soundtrack production, memorable ending credits song, 90 BPM. | Canción con voz en español (balada pop indie tropical, 90 BPM) a partir de la letra y el estilo indicados. | La agregamos como<br>recurso de audio del juego para que se escuche al final del juego mientras se ven los créditos. |
| 21 | Claude | Animación | Intro animada de 10 segundos en pixel art retro de 16 bits, estilo SNES, con fondo oscuro y acentos neón azules y morados, cámara fija y sin narración. Un desarrollador programa en su computadora hasta que aparece un error rojo con interferencia. El personaje se sorprende, sonríe con confianza y presiona CTRL + Z. Una onda de energía azul y morada rebobina el error hasta borrarlo. El personaje celebra, la escena se funde a negro y unas partículas forman el logo "Ctrl Z" en letra arcade con brillo. Lleva efectos de sonido retro: teclado, error, rebobinado y jingle de victoria. | Video MP4 de 10 s en 1080p con sonido (Ctrl_Z_intro_10s.mp4) | La incluimos como un recurso de video del juego para que se vea cuando se inicia el juego antes de ver el menú. |

