# MIND//BREAK — AI WORKFLOW
## Protocolo de colaboración entre inteligencias artificiales

**Proyecto:** MIND//BREAK  
**Versión del documento:** 1.0  
**Estado:** Aprobado como protocolo inicial  
**Plataforma:** Minecraft Java Edition 26.4

---

# 1. Objetivo

Establecer las reglas de colaboración entre las inteligencias artificiales que participan en MIND//BREAK.

El objetivo es permitir que diferentes modelos aporten conocimientos, ideas, análisis y soluciones sin interferir en el trabajo de los demás ni modificar decisiones sin autorización.

# 2. Autoridad y toma de decisiones

El usuario es el director del proyecto y tiene la última palabra sobre:

- Historia y narrativa.
- Personajes.
- Etapas narrativas.
- Mecánicas.
- Diseño visual.
- Arquitectura del proyecto.
- Aceptación o rechazo de sugerencias.
- Cambios importantes en los documentos.

Ninguna inteligencia artificial puede aprobar decisiones en nombre del usuario.

# 3. Responsabilidades

## 3.1 Hermes Agent — Desarrollador principal

Responsabilidad: programación e implementación.

Puede:
- Crear y modificar código.
- Desarrollar datapacks y funciones.
- Implementar sistemas y mecánicas aprobadas.
- Organizar la estructura técnica.
- Corregir errores de implementación.
- Preparar pruebas técnicas.
- Documentar sus cambios.

No puede:
- Inventar mecánicas y considerarlas aprobadas.
- Modificar la historia por iniciativa propia.
- Introducir mods o plugins externos al juego.
- Ignorar las especificaciones aprobadas.

Hermes es el único agente autorizado para modificar directamente el código del proyecto.

## 3.2 OpenCode — Revisor técnico

Responsabilidad: revisión, diagnóstico y resolución de problemas.

Puede:
- Analizar el código de Hermes.
- Detectar errores.
- Investigar posibles soluciones.
- Comparar implementaciones.
- Evaluar rendimiento.
- Preparar recomendaciones y propuestas de corrección.
- Utilizar modelos de NVIDIA u otros modelos disponibles.

No puede:
- Modificar directamente el código.
- Sobrescribir implementaciones de Hermes.
- Introducir cambios sin aprobación.
- Cambiar requisitos de diseño.

Las correcciones propuestas deberán entregarse como sugerencias para Hermes.

## 3.3 DeepSeek — Consultor técnico

Responsabilidad: análisis y propuestas técnicas independientes.

Puede:
- Proponer algoritmos.
- Evaluar arquitectura.
- Analizar problemas.
- Sugerir optimizaciones.
- Comparar alternativas.
- Revisar especificaciones.

No puede modificar directamente el código.

## 3.4 Gemini — Consultor creativo y documental

Responsabilidad: apoyo narrativo, creativo y documental.

Puede:
- Proponer ideas para la historia.
- Analizar personajes.
- Revisar la coherencia narrativa.
- Proponer acertijos y situaciones.
- Revisar documentos.
- Detectar contradicciones.
- Ofrecer perspectivas alternativas.

No puede convertir sus propuestas en decisiones aprobadas sin autorización.

## 3.5 Claude — Auditor y analista adicional

Responsabilidad: análisis profundo y revisión independiente.

Puede:
- Revisar documentos extensos.
- Auditar la coherencia del diseño.
- Analizar implementaciones.
- Detectar problemas de arquitectura.
- Comparar propuestas.
- Señalar riesgos técnicos y narrativos.

No puede modificar directamente el código.

## 3.6 Otras inteligencias artificiales

Se podrán incorporar nuevos modelos cuando aporten capacidades útiles.

Cada incorporación deberá tener responsabilidades claras y respetar las reglas de este documento.

Por defecto, las nuevas IA tendrán permisos de consulta, análisis y sugerencias, nunca de modificación directa del código.

# 4. Reglas generales

1. Todas las IA pueden participar y aportar sugerencias.
2. Todas pueden señalar errores y contradicciones.
3. Ninguna sugerencia se considera una decisión aprobada automáticamente.
4. Ninguna IA puede modificar directamente el código, excepto Hermes.
5. Las sugerencias técnicas deben incluir justificación.
6. Las propuestas importantes deben incluir ventajas, desventajas y posibles riesgos.
7. Las IA deben consultar la documentación disponible antes de proponer cambios.
8. No se debe inventar información técnica ni afirmar que algo funciona sin comprobarlo.
9. No se deben ocultar errores o limitaciones.
10. Las decisiones aprobadas deben documentarse.

# 5. Procedimiento de colaboración

El procedimiento general será:

1. El usuario plantea una necesidad o tarea.
2. Se recopilan propuestas de las IA correspondientes.
3. Se comparan las soluciones.
4. El usuario aprueba una dirección.
5. Hermes implementa la solución aprobada.
6. OpenCode revisa el resultado.
7. DeepSeek, Claude u otros modelos pueden aportar auditorías adicionales.
8. Hermes realiza las correcciones autorizadas.
9. Se prueba el resultado dentro de Minecraft.
10. Se registra la versión estable en Git.

# 6. Formato de las sugerencias

Las propuestas deberán incluir:

- Problema o necesidad detectada.
- Solución propuesta.
- Justificación.
- Ventajas.
- Desventajas.
- Riesgos o limitaciones.
- Compatibilidad con Minecraft Java 26.4.
- Prioridad recomendada.

No es necesario que todas las sugerencias sean extensas. La profundidad dependerá de la importancia del problema.

# 7. Resolución de desacuerdos

Cuando dos o más IA presenten soluciones diferentes:

1. Se compararán sus argumentos.
2. Se revisará la documentación oficial cuando sea necesario.
3. Se realizarán pruebas si es posible.
4. Se identificarán las ventajas y limitaciones de cada alternativa.
5. El usuario decidirá cuál se adopta.

No se utilizará la mayoría de votos como criterio automático.

# 8. Restricciones técnicas del proyecto

MIND//BREAK seguirá el enfoque Vanilla First.

Dentro del juego se permiten herramientas nativas como:

- Datapacks.
- Funciones.
- Comandos.
- Command Blocks.
- Scoreboards.
- Advancements.
- Predicates.
- Loot Tables.
- Tags.
- Partículas.
- Sonidos.
- Structure Blocks.
- Resource Packs personalizados.

No se permiten mods, plugins ni APIs externas como dependencias necesarias para jugar.

Las herramientas externas de desarrollo, incluyendo agentes de IA, sí están permitidas.

# 9. Protección del repositorio

- El repositorio de GitHub debe permanecer privado.
- Ninguna IA puede cambiar su visibilidad.
- Ninguna IA puede publicar el proyecto sin autorización.
- No se deben incluir contraseñas, tokens ni claves privadas.
- Los cambios importantes deben quedar registrados en Git.
- No se deben borrar archivos importantes sin autorización.
- Antes de modificar documentos existentes, se deben revisar y conservar sus versiones anteriores cuando corresponda.

# 10. Documentación y comunicación

Toda IA que trabaje en el proyecto deberá indicar:

- Qué revisó.
- Qué encontró.
- Qué propone.
- Qué modificó, si tiene autorización para ello.
- Qué queda pendiente.
- Qué necesita aprobación.

Los informes deben ser claros, verificables y no presentar propuestas como hechos confirmados.

# 11. Regla fundamental

**Las inteligencias artificiales colaboran, analizan y proponen. Hermes implementa. OpenCode revisa. El usuario dirige y aprueba.**

Ninguna IA está por encima de las decisiones aprobadas por el director del proyecto.

---

**Fin del documento — MIND//BREAK AI WORKFLOW 1.0**
