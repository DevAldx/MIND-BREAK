# MIND//BREAK — Technical Design Document

**Versión:** 0.1 · Borrador técnico para aprobación  
**Fecha:** 31 de diciembre de 2026  
**Plataforma de referencia:** Minecraft Java Edition 26.4.1  
**Categoría objetivo:** Adventure (Realms)  
**Enfoque:** Vanilla First · Repositorio privado

## 1. Propósito y alcance

Este TDD traduce las decisiones narrativas de MIND//BREAK en una arquitectura implementable. Complementa el GDD 0.1 reconstruido y el protocolo AI_WORKFLOW.md. No sustituye esos documentos ni aprueba por sí mismo nuevas decisiones de diseño. El documento se preparó a partir de los acuerdos de conversación; aún debe contrastarse con los archivos reales del repositorio.

La aventura se desarrolla por **etapas narrativas**, no por regiones. Cada etapa puede alternar sucesos dentro de la mente de la chica elfa y en el mundo exterior. La primera explica cómo el equipo forma parte del rescate y consigue entrar en su mente. El método concreto de entrada y el número de etapas permanecen pendientes.

**Confirmado:** juego individual y cooperativo; protagonista, mejor amigo/a, mago y ajolote azul; poderes de protección, combate, rastreo y transmutación; habilidad oculta del protagonista; cinemática introductoria, puzzles, minijuegos, enemigos, confrontación con el reflejo corrompido y desenlace.
 
**Propuesta técnica:** máquinas de estado, una partida compartida por mundo, cuatro roles lógicos, persistencia mediante scoreboards y storage, y capacidad de incorporación de NPC. Los detalles no validados se marcan como propuesta o prueba pendiente.

## 2. Compatibilidad y herramientas

| Recurso | Referencia |
|---|---|
| Minecraft Java | 26.4.1, última revisión estable localizada el 31/12/2026 [1] |
| Datapack | Formato 129.0 publicado para 26.4 [2]; comprobar en 26.4.1 al cargar |
| Resource pack | Formato 104.0 publicado para 26.4 [2]; comprobar en 26.4.1 al cargar |
| Namespace | mindbreak |
| Ejecución | Cliente y servidor oficiales, sin modificaciones |
| Distribución | Mundo exportable con datapack y pack de recursos integrado, validado en Realms |

El código deberá emplear comandos, funciones, scoreboards, command storage, tags, predicates, loot tables, advancements, entidades, estructuras y efectos nativos. El resource pack puede incorporar texturas, modelos, fuentes y sonidos originales. Herramientas de edición o IA pueden utilizarse durante el desarrollo; no serán dependencias del mapa publicado.

En la metadata de los packs se proponen `min_format` y `max_format` con rangos exactos (p. ej., [129,0] en datapack y [104,0] en resource pack). Verificar la carga real antes de congelar estos valores; la sintaxis de metadata cambió en 1.21.9 [3]. No copiar ejemplos antiguos sin revisión.

Para cada actualización de Minecraft: respaldar mundo, probar packs en copia, revisar cambios de sintaxis y recursos, ejecutar regresión y solo entonces cambiar la versión objetivo. No usar snapshots para la distribución.

## 3. Organización del repositorio

Estructura propuesta; adaptar a carpetas existentes sin sobrescribir archivos.

```text
MIND-BREAK/
├── README.md
├── .gitignore
├── docs/
│   ├── GDD.md
│   ├── TDD.md
│   ├── AI_WORKFLOW.md
│   ├── CHANGELOG.md
│   └── decisions/
├── minecraft/
│   ├── world/
│   ├── datapack/
│   │   ├── pack.mcmeta
│   │   └── data/
│   │       ├── minecraft/tags/function/
│   │       │   ├── load.json
│   │       │   └── tick.json
│   │       └── mindbreak/
│   │           ├── function/
│   │           │   ├── core/
│   │           │   ├── story/
│   │           │   ├── party/
│   │           │   ├── npc/
│   │           │   ├── quest/
│   │           │   ├── energy/
│   │           │   ├── corruption/
│   │           │   ├── combat/
│   │           │   ├── puzzle/
│   │           │   ├── cinematic/
│   │           │   ├── save/
│   │           │   └── ui/
│   │           ├── predicate/
│   │           ├── advancement/
│   │           ├── loot_table/
│   │           ├── item_modifier/
│   │           └── structure/
│   └── resourcepack/
│       ├── pack.mcmeta
│       └── assets/mindbreak/
├── tests/
└── development/
    └── hermes/
```

El datapack fuente vive fuera de la copia del mundo de prueba. Se instala una copia en `<mundo>/datapacks/mindbreak/`. Validar una sola raíz de pack, sin carpetas extra. Probar el resource pack en el cliente y después empaquetarlo como `resources.zip` en la raíz del mundo, comprobando entrega y carga en el servidor objetivo. Las coordenadas y estructuras se versionan con identificadores propios. No sincronizar un mundo abierto; respaldar el binario de mundo en versiones cerradas y excluir logs, temporales, credenciales y copias innecesarias.

## 4. Arquitectura de ejecución

| Módulo | Responsabilidad | Depende de |
|---|---|---|
| core | Arranque, scheduler ligero, estado general y reconciliación | save |
| save | Esquema, persistencia, migraciones y checkpoints | almacenamiento vanilla |
| party | Participantes, identificadores y roles | core/save |
| npc | Aparición, posición y comportamiento de compañeros | party/story |
| story | Etapas, escenas y transiciones únicas | core/save |
| quest | Objetivos, requisitos y resultados | story |
| energy | Detección, conversión y saldo del ajolote | party/save |
| corruption | Estado de elementos afectados por energía maligna | story |
| combat | Encuentros, aparición controlada, fin y limpieza | story/party |
| puzzle | Estado de mecanismos, pistas y reinicio local | quest |
| cinematic | Secuencia, cámara, audio, recuperación de control | story/party |
| ui | Mensajes, HUD y feedback | estados de los módulos |

Cada módulo expone funciones pequeñas y con responsabilidad única. No modificar directamente el estado privado de otro módulo: solicitar la transición mediante su función pública. Las funciones reciben contexto de ejecución claramente documentado (servidor, jugador, entidad o posición). Evitar selectores sin filtros y dependencias circulares.

### 4.1 Entradas comunes

- `mindbreak:core/load`: inicialización idempotente y comprobación de versión de datos, nunca reinicio automático.
- `mindbreak:core/tick`: despachador único; comprueba primero el estado de partida y si hay participantes activos.
- `mindbreak:core/reconcile`: restablece invariantes al cargar y al detectar conexiones.
- `mindbreak:story/start`: inicia una partida solo desde el estado permitido.
- `mindbreak:story/advance`: transición validada; no accesible arbitrariamente al jugador.
- `mindbreak:save/checkpoint`: registra progreso alcanzado.
- `mindbreak:cinematic/cleanup`: salida segura de una cinemática incluso ante interrupciones.

Estos nombres son contratos propuestos, no funciones existentes. Los command blocks solo deben activar entradas específicas de funciones cuando convenga; evitar colocar la lógica central en cadenas físicas de bloques.

## 5. Estado y persistencia

Propuesta de máquina de estados global:

BOOTSTRAP → LOBBY → ACTIVE → COMPLETED

ACTIVE puede tener un subestado PLAYING, CINEMATIC, TRANSITION o WAITING. Los estados de error recuperables deben indicar el problema y devolver a un checkpoint seguro; jamás reiniciar todo sin confirmación.

Se propone una única sesión narrativa compartida por el mundo. No crear una partida paralela por cada jugador que se conecte.

| Dato | Almacenamiento previsto |
|---|---|
| Versión de esquema | storage mindbreak:state |
| Estado de partida y etapa | scoreboard global y/o storage, con una fuente canónica por campo |
| Escena, checkpoint y objetivos | storage y marcadores de finalización |
| Rol, estado de conexión y cooldown | scoreboards por jugador, reconciliados con el registro de roles |
| Registro persistente de roles | storage, con un identificador estable por jugador |
| Saldo de energía | una variable canónica, sincronizada con HUD |
| Progreso de puzzle y encuentros | storage / scoreboards según frecuencia |
| NPC, enemigos y cámara actuales | etiquetas y marcadores de entidades, reconstruibles desde el estado |

Ejemplos de objetivos cortos (propuesta): `mb.role`, `mb.online`, `mb.seen`, `mb.cd`, `mb.energy`, `mb.stage`. Las etiquetas tendrán prefijo `mb.`. Documentar cuáles datos son globales y cuáles pertenecen a jugadores; limitar nombres de objetivos a 16 caracteres.

Reglas de persistencia:
- Inicializar únicamente datos ausentes; `/reload` nunca borra roles, objetivos ni energía.
- Confirmar finalización de una acción una sola vez mediante una marca persistente. No duplicar recompensas al reconectar.
- Registrar transiciones de etapa y checkpoints antes de permitir avance adicional.
- Guardar datos mediante los mecanismos normales del mundo vanilla; no prometer escrituras a disco instantáneas desde funciones.
- Distinguir estado duradero de elementos temporales: reconstruir NPC y HUD; limpiar cámaras, enemigos antiguos y temporizadores inválidos.
- Una copia de seguridad manual del mundo es necesaria antes de migraciones o cambios de esquema.

## 6. Etapas narrativas, misiones y construcción

Cada etapa tendrá ID estable, escena inicial, condición de entrada, lista de objetivos, eventos, puntos de control, condición de salida y método de recuperación. El sistema no presupone cuántas etapas habrá ni que correspondan a dimensiones o biomas distintos.

Para cada etapa se crea una ficha técnica con:
- Secuencia narrativa aprobada y ubicación de sus escenas (exterior o mente).
- Coordenadas y límites de construcción, entradas/salidas seguras.
- NPC y roles necesarios.
- Desafíos, objetos e indicadores de objetivo.
- Eventos y consecuencias permanentes.
- Checkpoints y pruebas de finalización.

La etapa 1 incluye el incidente de la roca (aura negro-violeta y tono azul), el rescate y la entrada a la mente. No existe un libro o tomo. Los acontecimientos específicos de incorporación y el método de entrada se definirán en el GDD antes de construir el capítulo definitivo.

Podemos probar el controlador con escenas ficticias de laboratorio, sin incorporarlas como canon. Usar estructuras nativas, bloques de barrera/luz y comandos de colocación donde sea necesario. No construir grandes escenas fuera de los chunks que el jugador puede cargar de forma fiable.

## 7. Roles, NPC y multijugador

Roles lógicos: protagonista, mago, mejor amigo/a y ajolote. No confundir protagonista jugable con la chica elfa rescatada.

| Rol | Función aprobada | Implementación candidata |
|---|---|---|
| Protagonista | Acabar con la corrupción; habilidad oculta para debilitar al reflejo | Evento de historia que desbloquea una acción especial |
| Mago | Proteger al equipo | Habilidades defensivas, efectos o barreras temporales |
| Mejor amigo/a | Ataque a enemigos pequeños y otros encuentros | Arco, ataque cuerpo a cuerpo y comportamiento por rol |
| Ajolote | Buscar objetos y transmutar/almacenar energía después de entrar en la mente | Ajolote vanilla, partículas y registro de energía |

El mago es desconocido antes del incidente; el amigo/a ya conoce al protagonista. El ajolote no recibe sus poderes antes de entrar en la mente. Solo la chica conoce la habilidad oculta al principio.

**Modelo provisional a aprobar:** 1–4 participantes activos; protagonista obligatorio, roles auxiliares asignados aleatoriamente sin duplicados a los jugadores restantes, y NPC para las plazas vacantes. Con 5–11 conexiones, mostrar un mensaje y dirigir jugadores adicionales a un punto de espera seguro, sin bloquear la historia ni perder su estado. Es un diseño candidato, no el límite oficial de Realms ni una decisión narrativa definitiva.

- Mantener la asignación durante la sesión; no sortear al reconectar.
- Implementar NPC desde entidades vanilla (maniquíes, aldeanos, entidades de display o interacción y ajolote); comprobar qué movimiento, combate y representación pueden lograrse realmente sin mods.
- La IA compañera se simula mediante seguimiento y decisiones de funciones con frecuencia limitada. No prometer una IA de navegación compleja sin prototipo.
- Si un participante sale, la historia no debe bloquearse: evaluar sustitución por NPC, pausa segura o reasignación consensuada. Al volver, recuperar su rol sin duplicar el compañero.
- Si nadie está jugando, suspender tareas de escena; no depender de tiempo real ni de funciones ejecutándose mientras el Realm esté inactivo.
- No obligar al jugador a obtener permisos de operador.
- Queda pendiente elegir protagonista en cooperativo y definir cómo se representa al jugador con el rol de ajolote.

## 8. Combate, energía y puzzles

Los encuentros generan solo entidades identificadas por el mapa y por su instancia. Registrar enemigos vivos, condición de victoria y limpieza. Los zombis corruptos, silverfish cargados y entidades de energía serán variantes conceptuales implementadas con recursos vanilla, no mobs de mods. Su diseño definitivo permanece pendiente. La dificultad podrá escalar por número de participantes activos, cuando se definan y prueben los parámetros.

El ajolote recibe energía maligna, la transforma en positiva y la almacena. Una acción de interacción deberá comprobar rol, desbloqueo narrativo, objeto/objetivo válido y límites aprobados antes de cambiar el saldo; la misma fuente no podrá entregar energía dos veces. No fijar todavía capacidades, tasas ni usos no aprobados. Probar el flujo con valores de laboratorio explícitamente provisionales.

La habilidad oculta debe permanecer inactiva antes de su revelación. Se implementará mediante condición de historia y una acción propia; únicamente debe afectar al enfrentamiento que la historia apruebe. No mezclar su lógica con la energía del ajolote.

Cada puzzle recibe un ID, sus entradas y salidas, condiciones verificables, estado propio, función de reinicio y ruta de recuperación. Probar tanto la variante individual con compañeros como la cooperativa. Los objetos esenciales no deben poder perderse permanentemente. Evitar mecánicas que dependan de dos jugadores si no existe alternativa en solitario.

## 9. Cinemáticas, diálogo e interfaz

Java vanilla no debe diseñarse suponiendo la API de cámaras de Bedrock. Probar secuencias mediante modo espectador cuando corresponda, entidades ancla, teleportación con rotación controlada, displays con interpolación, partículas, sonidos y texto. Si la cámara suave no resulta fiable, usar planos estáticos y cortes dirigidos. No se garantiza una cámara libre personalizada.

Cada escena tiene acción de entrada, lista temporal de planos/eventos, condición de fin y rutina de limpieza. El progreso temporal se mide en ticks activos; 20 ticks equivalen a un segundo nominal a 20 TPS, no a tiempo real garantizado. Al terminar o interrumpir, restaurar modo de juego, control, ubicación segura y elementos de HUD previstos. Un retraso de red o una desconexión nunca debe dejar al jugador atrapado en espectador.

La cinemática inicial presentará la aventura; el guion y el contenido exacto siguen pendientes. Propuesta: permitir saltar o repetir la intro sin repetir recompensas, con decisión grupal en cooperativo. Los diálogos y objetivos se gestionarán con componentes de texto y traducciones del pack donde sea útil.

Usar actionbar, títulos, bossbars y texto con moderación; ofrecer indicaciones visuales además de audio para acertijos y objetivos. No usar el color como única señal. Efectos luminosos y movimientos bruscos deben poder reducirse o evitarse cuando sea viable. Música y recursos audiovisuales deberán ser originales o autorizados.

## 10. Rendimiento, seguridad de partida y Realms

El loop rápido solo atiende acciones que lo necesitan; otros módulos se procesan por acontecimientos o intervalos (probar 5, 10 o 20 ticks). Limitar entidades, búsquedas de proximidad y chunks forzados; limpiar recursos temporales al finalizar cada escena. Evitar escaneos globales por tick y bucles recursivos. El perfilado se realizará con herramientas disponibles en desarrollo vanilla y comparación de tiempos/fluidez, sin prometer métricas de producción.

Requisitos de diseño derivados de Atlas [4]:
- Realms mantiene el juego actualizado y una distancia de visión de 10 chunks.
- El pack de recursos no puede superar 250 MB; propuesta interna de margen: objetivo de menos de 100 MB antes de optimizar.
- La aventura debe conservar su avance y gestionar conexiones/desconexiones razonablemente.
- El resultado debe ser apropiado para la clasificación de Minecraft, sin violencia gráfica ni recursos ajenos sin derechos.
- Eliminar herramientas de desarrollo que den ventajas a jugadores específicos; no usar nombres de cuenta privilegiados, puertas traseras ni paneles de depuración en producción.
- Verificar nombre público, paquete de distribución y requisitos completos de envío antes de presentar el mapa.

La categoría Adventure encaja con el objetivo de principio a fin. La publicación y los puntos para la capa dependen de una revisión externa; no hay aprobación automática por cumplir este documento.

## 11. Core v0.1 — primer hito implementable

**Objetivo:** construir un núcleo ejecutable, no una etapa narrativa completa.

Entregables:
1. Datapack mínimo con metadata, namespace y tags load/tick.
2. Estado persistente versionado, arranque idempotente y detección de sesión.
3. Máquina de estados con lobby de laboratorio y progreso de una escena de prueba.
4. Registro de participantes y roles lógicos; asignación automática definitiva solo después de aprobar la política de roles.
5. Checkpoint de laboratorio y reconciliación tras reconexión o recarga.
6. Documentación de instalación, comandos de prueba exclusivos de desarrollo y registro de cambios.
7. Resource pack mínimo solo si la prueba requiere recursos personalizados; no crear assets narrativos definitivos.

No implementar aún la historia final, combate del reflejo, diálogos completos, poderes definitivos, cinemática completa ni construcción de la cabaña. Usar placeholders inequívocos para todos los componentes aún pendientes y retirarlos de la versión publicable.

## 12. Criterios de aceptación y pruebas

| ID | Prueba | Resultado requerido |
|---|---|---|
| C01 | Mundo vanilla 26.4.1 nuevo, instalar pack | El pack carga y aparece habilitado; sin errores de compilación atribuibles al proyecto |
| C02 | Ejecutar /reload varias veces | Los datos persistentes no se reinician ni duplican |
| C03 | Iniciar una partida de laboratorio | Transición única de lobby a partida; objetivos consistentes |
| C04 | Activar dos veces el final de una escena | Solo una transición; no duplica progreso ni recompensa |
| C05 | Salir y volver a entrar | Se conserva el estado personal y la sesión |
| C06 | Cerrar y abrir el mundo | Se conserva el checkpoint alcanzado |
| C07 | 1, 2, 3, 4 jugadores y conexión adicional | Sin duplicados ni bloqueos; política final probada cuando se apruebe |
| C08 | Jugador desconectado durante transición | Recupera modo de juego y aparece en lugar seguro |
| C09 | Error/ausencia de NPC o entidad temporal | Reconciliación sin duplicar entidades ni impedir progreso |
| C10 | Sin operador, probar comandos públicos | La partida funciona; acciones de depuración no quedan expuestas |
| C11 | Pack de recursos y mundo exportados | Se cargan en instalación limpia sin dependencias externas |
| C12 | Sesión prolongada de prueba | No crecen indefinidamente entidades o tareas programadas |

Las pruebas se registrarán con fecha, versión, pasos, resultado esperado, resultado real y evidencia. Separar validación estática de JSON/referencias de pruebas en Minecraft. Una revisión de IA o un JSON correcto no equivalen a haber ejecutado las pruebas del juego. En el Core v0.1, C08/C11 pueden quedar pendientes si aún no existe un prototipo de cámara/pack distribuible; documentarlo.

## 13. Secuencia de desarrollo

1. **Core:** arranque y persistencia (primer hito).
2. **Party/NPC:** roles, conexiones, sustituciones, representación.
3. **Cinematic:** prototipo de cámara, diálogos y recuperación.
4. **Vertical slice de etapa 1:** guion aprobado, cabaña, incidente y entrada.
5. **Mecánicas jugables:** puzzles, combate, transmutación y corrupción.
6. **Producción de etapas posteriores:** según GDD.
7. **Publicación:** pruebas en Realms, optimización, revisión de contenidos y exportación final.

Cada hito se entrega con un conjunto de cambios pequeño, pruebas y revisión. No obligar a publicar ni cambiar visibilidad del repositorio.

## 14. Colaboración y decisiones pendientes

Ajuste acordado verbalmente del flujo de colaboración: el usuario dirige y aprueba; ChatGPT puede diseñar e implementar código junto a Hermes; OpenCode revisa y sugiere correcciones; otras IA pueden aportar propuestas, sin editar el código directamente. Actualizar AI_WORKFLOW.md en el repositorio mediante un cambio explícito antes de comenzar cambios compartidos.

Pendientes de aprobación:
- Política de jugadores activos, selector de protagonista, comportamiento de conexiones y NPC sustitutos.
- Representación del rol ajolote en cooperativo.
- Método narrativo de entrada, guion de cinemáticas y cantidad de etapas.
- Habilidades, estadísticas, límites de energía, reintentos y dificultad.
- Procedimiento de checkpoints de combate y puzzles.
- Estructura y versión exactas de los archivos reales del repositorio.

Se puede comenzar el núcleo genérico tras verificar el repositorio y aprobar las convenciones necesarias; no es preciso esperar a que toda la historia esté escrita. Ningún placeholder se convertirá en canon sin aprobación.

## 15. Referencias oficiales

Consultadas el 31/12/2026. Las especificaciones del juego pueden cambiar.

1. Mojang. Minecraft Java Edition 26.4.1 (17/12/2026). https://www.minecraft.net/en-us/article/minecraft-java-edition-26-4-1
2. Mojang. Minecraft Java Edition 26.4. https://www.minecraft.net/en-us/article/minecraft-java-edition-26-4
3. Mojang. Minecraft Java Edition 1.21.9, cambios de metadata de packs. https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-9
4. Minecraft Atlas. Realms Map Guidelines (actualización 03/11/2026). https://atlas.minecraft.net/guidelines

---

**Estado de la revisión:** arquitectura propuesta. No se ha implementado ni probado el datapack; no se ha accedido al repositorio privado ni al mundo del usuario.
