# 📊 Rúbrica de Evaluación - Semana 01

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## 🎯 Sistema de Evaluación SENA

La evaluación sigue el modelo pedagógico del SENA basado en **evidencias de aprendizaje**:

- **Evidencia de Conocimiento** 🧠: Comprensión de conceptos
- **Evidencia de Desempeño** 💪: Aplicación práctica
- **Evidencia de Producto** 📦: Entregables tangibles

**Criterio de aprobación**: Mínimo **70%** en cada evidencia

---

## 📋 Distribución de Calificación

| Evidencia           | Peso | Puntaje Máximo |
| ------------------- | ---- | -------------- |
| **Conocimiento** 🧠 | 30%  | 30 puntos      |
| **Desempeño** 💪    | 40%  | 40 puntos      |
| **Producto** 📦     | 30%  | 30 puntos      |
| **TOTAL**           | 100% | **100 puntos** |

---

## 🧠 Evidencia de Conocimiento (30 puntos)

### Evaluación Teórica

**Método**: Quiz + Discusiones en clase

| Criterio                                      | Excelente (9-10)                                     | Bueno (7-8)                                    | Suficiente (6-7)                     | Insuficiente (0-5)        |
| --------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------- | ------------------------------------ | ------------------------- |
| **Concepto de Arquitectura** (10pts)          | Define arquitectura vs diseño con ejemplos claros    | Diferencia arquitectura y diseño correctamente | Define arquitectura básicamente      | No diferencia conceptos   |
| **Metodologías** (10pts)                      | Explica Cascada y Ágil con ventajas/desventajas      | Identifica características de cada metodología | Conoce metodologías superficialmente | No distingue metodologías |
| **Relación Metodología-Arquitectura** (10pts) | Relaciona metodología con decisiones arquitectónicas | Identifica algunas influencias                 | Relación superficial                 | No identifica relación    |

### Instrumentos de Evaluación

1. **Quiz Online** (15 puntos)
   - 15 preguntas de opción múltiple
   - Duración: 20 minutos
   - Temas: Arquitectura, metodologías, casos reales

2. **Participación en Discusiones** (15 puntos)
   - Aportes en clase presencial
   - Calidad de preguntas
   - Debate metodologías

---

## 💪 Evidencia de Desempeño (40 puntos)

### Ejercicios Prácticos

| Práctica                                        | Puntaje | Criterios de Evaluación                                                                             |
| ----------------------------------------------- | ------- | --------------------------------------------------------------------------------------------------- |
| **Práctica 01: Análisis Casos Reales**          | 15 pts  | Identificación de problemas arquitectónicos, Propuestas fundamentadas, Aplicación de lecciones      |
| **Práctica 02: Comparación Metodologías**       | 15 pts  | Justificación de selección metodológica, Coherencia contexto-metodología, Identificación de riesgos |
| **Práctica 03: Código Monolito→Microservicios** | 10 pts  | Comprensión de código, Identificación de bounded contexts, Aplicación Strangler Fig Pattern         |

### Rúbrica Detallada - Práctica 01 (15 puntos)

| Criterio                        | Excelente (13-15)                                             | Bueno (10-12)                              | Suficiente (7-9)                   | Insuficiente (0-6)                              |
| ------------------------------- | ------------------------------------------------------------- | ------------------------------------------ | ---------------------------------- | ----------------------------------------------- |
| **Identificación de problemas** | Identifica 5+ problemas arquitectónicos con análisis profundo | Identifica 3-4 problemas con buen análisis | Identifica 2-3 problemas básicos   | Identifica < 2 problemas o análisis superficial |
| **Propuestas de solución**      | Soluciones viables y justificadas técnicamente                | Soluciones razonables con justificación    | Soluciones básicas sin profundidad | Soluciones no viables o sin justificar          |
| **Aplicación de lecciones**     | Conecta lecciones con su proyecto específicamente             | Identifica lecciones aplicables            | Lecciones genéricas                | No conecta con proyecto propio                  |

### Rúbrica Detallada - Práctica 02 (15 puntos)

| Criterio                         | Excelente (13-15)                                               | Bueno (10-12)                                     | Suficiente (7-9)                             | Insuficiente (0-6)                       |
| -------------------------------- | --------------------------------------------------------------- | ------------------------------------------------- | -------------------------------------------- | ---------------------------------------- |
| **Justificación metodológica**   | Justifica con múltiples criterios (equipo, cliente, requisitos) | Justifica con 2-3 criterios sólidos               | Justificación básica con 1 criterio          | No justifica o justificación incoherente |
| **Coherencia contexto-decisión** | Metodología perfectamente alineada con contexto                 | Metodología apropiada con algunas consideraciones | Metodología razonable pero mejorías posibles | Metodología inapropiada para contexto    |
| **Identificación de riesgos**    | Identifica 5+ riesgos con estrategias de mitigación             | Identifica 3-4 riesgos con mitigación             | Identifica 2-3 riesgos básicos               | < 2 riesgos o sin mitigación             |

---

## 📦 Evidencia de Producto (30 puntos)

### Proyecto Integrador - Entrega Semana 01

| Componente                            | Puntaje | Criterios                                                                |
| ------------------------------------- | ------- | ------------------------------------------------------------------------ |
| **ADR-001 completo**                  | 12 pts  | Todas las secciones, Justificación técnica sólida, Decisiones coherentes |
| **Diagrama de Contexto**              | 6 pts   | Actores identificados, Sistemas externos claros, Relaciones definidas    |
| **Priorización Atributos de Calidad** | 6 pts   | Coherencia con proyecto, Justificación por atributo, Realismo            |
| **Plan de Evolución**                 | 6 pts   | 3 fases definidas, Evolución realista, Visión a largo plazo              |

### Rúbrica Detallada - ADR-001 (12 puntos)

| Sección                     | Excelente (10-12)                                                | Bueno (7-9)                              | Suficiente (5-6)                   | Insuficiente (0-4)          |
| --------------------------- | ---------------------------------------------------------------- | ---------------------------------------- | ---------------------------------- | --------------------------- |
| **Contexto**                | Contexto completo: problema, usuarios, requisitos, restricciones | Contexto con 3 de 4 elementos            | Contexto básico con 2 elementos    | Contexto incompleto         |
| **Decisión (Metodología)**  | Metodología justificada con 3+ criterios técnicos                | Metodología con 2 criterios              | Metodología con 1 criterio básico  | Metodología sin justificar  |
| **Decisión (Arquitectura)** | Arquitectura justificada y alineada con metodología              | Arquitectura razonable con justificación | Arquitectura básica                | Arquitectura sin justificar |
| **Decisión (Stack)**        | Stack justificado técnicamente (rendimiento, ecosistema, etc.)   | Stack con justificación básica           | Stack mencionado sin profundidad   | Stack sin justificar        |
| **Consecuencias**           | Identifica 3+ positivas y 3+ negativas realistas                 | Identifica 2-3 de cada                   | Identifica 1-2 consecuencias       | No identifica consecuencias |
| **Alternativas**            | 2+ alternativas con razones de descarte                          | 1 alternativa considerada                | Menciona alternativas sin analizar | No considera alternativas   |

### Rúbrica Detallada - Diagrama de Contexto (6 puntos)

| Criterio                 | Excelente (5-6)                                      | Bueno (4)                          | Suficiente (3)      | Insuficiente (0-2)                |
| ------------------------ | ---------------------------------------------------- | ---------------------------------- | ------------------- | --------------------------------- |
| **Actores**              | Todos los actores identificados con roles claros     | Actores principales identificados  | Actores básicos     | Actores incompletos o incorrectos |
| **Sistema principal**    | Sistema bien delimitado con responsabilidades claras | Sistema identificado correctamente | Sistema básico      | Sistema mal definido              |
| **Sistemas externos**    | Todos los externos con propósito claro               | Principales externos identificados | Algunos externos    | Externos faltantes o incorrectos  |
| **Calidad del diagrama** | Profesional, legible, usa notación C4                | Buena calidad y legibilidad        | Legible pero básico | Difícil de entender               |

### Rúbrica Detallada - Atributos de Calidad (6 puntos)

| Criterio          | Excelente (5-6)                                    | Bueno (4)                  | Suficiente (3)          | Insuficiente (0-2)         |
| ----------------- | -------------------------------------------------- | -------------------------- | ----------------------- | -------------------------- |
| **Priorización**  | Prioridades coherentes con tipo de proyecto        | Prioridades razonables     | Prioridades genéricas   | Prioridades incoherentes   |
| **Justificación** | Cada prioridad justificada con contexto específico | Justificaciones razonables | Justificaciones básicas | Sin justificar prioridades |

### Rúbrica Detallada - Plan de Evolución (6 puntos)

| Criterio                | Excelente (5-6)                                           | Bueno (4)           | Suficiente (3)    | Insuficiente (0-2)      |
| ----------------------- | --------------------------------------------------------- | ------------------- | ----------------- | ----------------------- |
| **Fase 1: MVP**         | MVP bien definido con alcance realista                    | MVP razonable       | MVP muy básico    | MVP poco claro          |
| **Fase 2: Crecimiento** | Mejoras técnicas concretas y justificadas                 | Mejoras razonables  | Mejoras genéricas | Mejoras poco claras     |
| **Fase 3: Escala**      | Evolución arquitectónica realista (microservicios, cloud) | Evolución razonable | Evolución básica  | Evolución poco realista |

---

## ✅ Checklist de Entrega

Antes de entregar, verifica:

### Evidencia de Conocimiento

- [ ] Quiz completado
- [ ] Participación en discusiones en clase

### Evidencia de Desempeño

- [ ] Práctica 01 completada con análisis
- [ ] Práctica 02 completada con justificaciones
- [ ] Práctica 03 código refactorizado

### Evidencia de Producto

- [ ] ADR-001 con todas las secciones
- [ ] Diagrama de contexto (SVG/PNG)
- [ ] Tabla de atributos de calidad
- [ ] Plan de evolución 3 fases
- [ ] README.md en carpeta del proyecto

---

## 📊 Ejemplos de Calificación

### Ejemplo 1: Estudiante Excelente (95 puntos - Aprobado)

| Evidencia    | Puntaje Obtenido | Puntaje Máximo |
| ------------ | ---------------- | -------------- |
| Conocimiento | 28/30            | 93%            |
| Desempeño    | 38/40            | 95%            |
| Producto     | 29/30            | 97%            |
| **TOTAL**    | **95/100**       | **95%**        |

**Retroalimentación**: Excelente comprensión de conceptos y aplicación práctica. ADR muy completo con justificaciones técnicas sólidas.

---

### Ejemplo 2: Estudiante Aprobado (72 puntos - Aprobado)

| Evidencia    | Puntaje Obtenido | Puntaje Máximo |
| ------------ | ---------------- | -------------- |
| Conocimiento | 21/30            | 70%            |
| Desempeño    | 29/40            | 72.5%          |
| Producto     | 22/30            | 73%            |
| **TOTAL**    | **72/100**       | **72%**        |

**Retroalimentación**: Comprensión básica adecuada. Mejora en justificaciones técnicas. ADR cumple requisitos mínimos.

---

### Ejemplo 3: Estudiante No Aprobado (60 puntos - Reprobado)

| Evidencia    | Puntaje Obtenido | Puntaje Máximo |
| ------------ | ---------------- | -------------- |
| Conocimiento | 15/30            | 50% ❌         |
| Desempeño    | 25/40            | 62.5% ❌       |
| Producto     | 20/30            | 67% ❌         |
| **TOTAL**    | **60/100**       | **60%**        |

**Retroalimentación**: Comprensión insuficiente de conceptos clave. ADR incompleto. Se requiere refuerzo en diferencia arquitectura vs diseño.

**Acción**: Plan de mejoramiento académico.

---

## 🔄 Plan de Mejoramiento

Si no alcanzas el 70% en alguna evidencia:

### Paso 1: Identificar Debilidades

- Revisa rúbricas específicas
- Identifica qué criterios no cumpliste

### Paso 2: Refuerzo Teórico

- Repasa material teórico
- Consulta videos de bc-channel-epti
- Lee recursos adicionales

### Paso 3: Práctica Adicional

- Realiza ejercicios de refuerzo (disponibles en plataforma)
- Solicita tutoría con instructor

### Paso 4: Reentrega

- Plazo: 1 semana después de recibir calificación
- Solo se mejoran evidencias con < 70%

---

## 📅 Cronograma de Evaluación

| Actividad                      | Fecha                        | Peso |
| ------------------------------ | ---------------------------- | ---- |
| **Quiz (Conocimiento)**        | Viernes de semana presencial | 15%  |
| **Participación en clase**     | Durante toda la semana       | 15%  |
| **Práctica 01**                | Martes EOD                   | 15%  |
| **Práctica 02**                | Miércoles EOD                | 15%  |
| **Práctica 03**                | Jueves EOD                   | 10%  |
| **Proyecto (ADR + Diagramas)** | Domingo 23:59                | 30%  |

**EOD** = End of Day (fin del día)

---

## 📧 Contacto y Dudas

**Dudas sobre evaluación**:

- Consulta en sesión presencial
- Email: instructor@sena.edu.co
- Foro del curso

**Solicitud de revisión de calificación**:

- Plazo: 3 días hábiles después de publicar calificación
- Formato: Email con evidencias de tu trabajo

---

**Bootcamp de Arquitectura de Software**
_SENA - Week 01 - Rúbrica de Evaluación_

_"La evaluación es una oportunidad para aprender, no solo una calificación."_
