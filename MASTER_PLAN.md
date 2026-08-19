# Master Plan — Ecosistema personal de IA

> **Estado:** spec viva  
> **Versión:** 0.1  
> **Última actualización:** 2026-08-19  
> **Alcance actual:** definición conceptual y roadmap; no constituye todavía una selección de stack ni un diseño de implementación definitivo.

## 1. Propósito y autoridad del documento

Este documento es la referencia rectora del ecosistema. Registra la misión, la constitución, las decisiones aceptadas, las hipótesis, los riesgos, los criterios de aceptación y el roadmap.

Toda implementación deberá ser coherente con este documento. Si la práctica demuestra que una regla o decisión debe cambiar, primero se registra y justifica el cambio aquí o en el registro de decisiones asociado. El Master Plan es deliberadamente vivo: evoluciona con el sistema, pero nada crítico debe quedar implícito.

### Estados usados

- **Acordado:** principio o requisito aceptado.
- **Hipótesis:** propuesta razonable que debe validarse.
- **TBD:** decisión pendiente; no debe interpretarse como autorización para elegir una tecnología.
- **Fuera de alcance actual:** tema reconocido que se abordará más adelante.

## 2. Misión

Construir un ecosistema personal de inteligencia artificial modular, escalable y mantenible que centralice conocimiento, coordine agentes especializados y automatice procesos de distintos proyectos desde una interfaz única, sin depender de un modelo, proveedor o tecnología específica.

## 3. Objetivos

1. Reducir trabajo manual y repetitivo.
2. Conservar, organizar y volver utilizable el conocimiento acumulado durante años.
3. Coordinar proyectos y áreas diferentes sin mezclarlos ni acoplarlos innecesariamente.
4. Diseñar una base ordenada, limpia, precisa, eficiente y escalable antes de multiplicar automatizaciones.
5. Separar arquitectura, operación y evolución para poder reemplazar componentes sin rehacer el sistema.
6. Hacer visibles, explicables y auditables las decisiones y acciones importantes.
7. Construir de forma incremental, con entregables verificables y sin cargar desde el inicio todo el contexto histórico.
8. Evitar que el ecosistema se convierta en una colección de herramientas conectadas sin un diseño común.

## 4. Constitución del sistema

Estas reglas tienen prioridad sobre preferencias de herramientas o conveniencias de implementación.

### Artículo 1 — Arquitectura antes que herramientas

Ninguna herramienta, modelo o proveedor determina la arquitectura. Las tecnologías se seleccionan después de definir responsabilidades, contratos y criterios de aceptación.

### Artículo 2 — Una única fuente de verdad por dato

Cada tipo de dato debe tener una fuente canónica declarada. Las copias, índices, cachés o representaciones derivadas deben ser identificables como tales y sincronizarse mediante reglas explícitas.

### Artículo 3 — Bajo acoplamiento

Los componentes deben poder evolucionar o reemplazarse sin romper el conjunto. Los proyectos no se comunicarán mediante dependencias ocultas; compartirán datos o capacidades a través de interfaces y contratos explícitos.

### Artículo 4 — Responsabilidad única

Cada agente, subagente, herramienta y servicio debe tener una responsabilidad clara, límites definidos y un propietario lógico identificable.

### Artículo 5 — Orquestación coordinada

Los agentes no actúan de forma irrestricta. Un orquestador global deriva entre proyectos y cada proyecto coordina sus subagentes dentro de límites explícitos.

### Artículo 6 — Transparencia y explicabilidad

Toda decisión o acción relevante debe poder reconstruirse: qué se pidió, qué componente intervino, qué datos y herramientas usó, qué decidió y con qué resultado.

### Artículo 7 — Confirmación ante ambigüedad o riesgo

El sistema no debe completar con suposiciones peligrosas. Cuando la intención, el proyecto, la entidad o el impacto no sean suficientemente claros, debe pedir confirmación.

### Artículo 8 — Seguridad por defecto y permisos mínimos

Cada componente recibe únicamente los permisos y datos necesarios para su función. Las acciones sensibles o irreversibles requieren controles proporcionales a su impacto.

### Artículo 9 — Trazabilidad y auditoría

Las acciones importantes deben producir registros consultables y correlacionados, respetando a la vez los límites de privacidad y retención que se definan.

### Artículo 10 — Evolución continua

La arquitectura no es definitiva. Debe admitir iteraciones sin perder coherencia, historial ni capacidad de migración.

### Artículo 11 — Nada crítico queda implícito

Todo comportamiento crítico que pueda declararse y verificarse debe expresarse mediante una spec, un contrato o un criterio de aceptación.

## 5. Método de trabajo: SDD y TDD aplicados al ecosistema

Se adopta la disciplina **spec-first**:

1. Definir el problema, el alcance y el comportamiento esperado.
2. Especificar entradas, salidas, límites, permisos y situaciones de error.
3. Escribir criterios de aceptación verificables antes de implementar.
4. Implementar la mínima capacidad que cumpla esos criterios.
5. Probarla con casos normales, ambiguos, fallidos y de seguridad.
6. Registrar evidencia y aprender de la operación.
7. Actualizar la spec antes o junto con cualquier cambio de comportamiento.

TDD no se limita al código. Sus equivalentes en este ecosistema incluyen pruebas de contratos entre componentes, escenarios de agente, evaluaciones de respuestas, simulaciones de herramientas, políticas de permisos y recorridos de extremo a extremo.

Cada agente o flujo deberá tener, como mínimo:

- propósito y responsabilidad;
- entradas y salidas;
- datos que puede consultar o modificar;
- herramientas, skills y MCPs autorizados;
- límites de autonomía y acciones que requieren aprobación;
- casos de ambigüedad y recuperación de errores;
- criterios de aceptación;
- trazas y métricas exigidas;
- responsable y proceso de evolución.

**TBD:** formato concreto de specs, framework de tests/evaluaciones, umbrales de aprobación y pipeline de validación.

## 6. Arquitectura conceptual

La siguiente arquitectura expresa responsabilidades y relaciones; no selecciona todavía productos.

### 6.1 Interfaz única

La experiencia deseada es interactuar en lenguaje natural sin tener que elegir manualmente un agente para cada solicitud. La interfaz concreta está pendiente.

El enrutamiento deberá considerar:

- intención del mensaje;
- contexto inmediato de la conversación;
- relaciones conocidas entre personas, entidades y proyectos;
- confirmación cuando haya más de una interpretación válida.

Debe ser visible qué agente o proyecto intervino y por qué.

**TBD:** canal o interfaz principal. Se mencionaron como posibilidades ChatGPT, Slack, Telegram y WhatsApp, sin decisión.

### 6.2 Orquestador global

Capa liviana responsable de:

- identificar el proyecto o dominio pertinente;
- pedir aclaraciones ante ambigüedad;
- derivar la solicitud al agente de proyecto;
- coordinar solicitudes entre proyectos mediante contratos explícitos;
- aplicar políticas globales de identidad, seguridad, trazabilidad y aprobación;
- evitar que los proyectos se acoplen directamente.

No debe absorber las responsabilidades internas de cada proyecto.

### 6.3 Agentes por proyecto

Cada proyecto tendrá un agente orquestador propio. Su función es comprender el contexto de ese proyecto, planificar tareas dentro de sus límites y coordinar subagentes especializados.

El primer dominio de trabajo será **Flow / organización de eventos**. Otros dominios mencionados —DAV/Deutscher Alpenverein, DJ, finanzas, desarrollo de software y otros— se reconocen como futuros, pero quedan fuera del alcance de implementación inicial.

**TBD:** límites exactos del agente de Flow, su primer caso de uso y su catálogo inicial de operaciones.

### 6.4 Subagentes

Los subagentes separan responsabilidades especializadas. Ejemplos conceptuales surgidos en la conversación: planificación, logística, equipamiento, calendario y comunicaciones. Estos ejemplos no constituyen todavía el diseño aprobado de Flow.

Cada subagente deberá:

- operar dentro de una spec;
- usar solo las herramientas y datos necesarios;
- devolver resultados estructurados al agente de proyecto;
- no coordinarse mediante dependencias ocultas;
- escalar ambigüedades o acciones sensibles.

**TBD:** inventario de subagentes de Flow y reglas de colaboración.

### 6.5 Herramientas, skills y MCPs

Las herramientas ejecutan capacidades concretas; las skills encapsulan procedimientos reutilizables; los MCPs ofrecen conectores estandarizados hacia sistemas externos. Su incorporación se decide por necesidad de la spec, no por disponibilidad o novedad.

Todo acceso deberá declarar:

- componente autorizado;
- operaciones permitidas;
- alcance de datos;
- credenciales o identidad utilizada;
- controles de aprobación;
- observabilidad y revocación.

Se mencionaron Gmail, GitHub, calendarios y mensajería como posibles integraciones, sin selección ni autorización de implementación.

**TBD:** catálogo inicial de integraciones, protocolos, productos y política de credenciales.

### 6.6 Capa de datos y conocimiento

La capa deberá distinguir, al menos conceptualmente:

- datos operativos estructurados;
- documentos y contenido no estructurado;
- conocimiento curado;
- memoria de conversación o de agentes;
- índices y representaciones derivadas;
- eventos, trazas y auditoría.

La base debe poder crecer con nuevos proyectos y evitar duplicidades no controladas. Antes de elegir una tecnología se definirá el modelo de datos, las entidades, las relaciones, las fuentes canónicas, las políticas de acceso y el ciclo de vida.

**TBD:** motor o motores de almacenamiento, esquema, búsqueda, estrategia de recuperación, sincronización, retención, respaldo, cifrado y residencia de datos.

## 7. Alcance de contexto por fases

### Decisión para fase 1

No se cargará masivamente todo el contexto histórico. La primera fase se concentra en la constitución, arquitectura, contratos, modelo mínimo y un caso de uso acotado. Esto reduce ruido, costo, riesgo de datos obsoletos y trabajo de migración antes de saber qué conocimiento es realmente útil.

La fase 1 podrá usar únicamente muestras mínimas y controladas necesarias para diseñar y probar el primer flujo.

### Fase 2: inventario y curación de conocimiento

Antes de importar se hará un inventario por fuente con:

- propietario;
- proyecto o dominio;
- formato y volumen;
- vigencia y calidad;
- sensibilidad;
- fuente canónica;
- frecuencia de cambio;
- utilidad prevista;
- método de acceso;
- reglas de retención y eliminación;
- estrategia de limpieza, deduplicación y validación.

Fuentes mencionadas que deben inventariarse, no importarse automáticamente:

- repositorios GitHub de Flow/organización de eventos y de otros proyectos;
- correo electrónico;
- contactos o comunicaciones recibidas desde móvil;
- datos y mensajes de WhatsApp u otros canales de mensajería;
- calendario;
- documentación histórica posiblemente desactualizada;
- información multilingüe en español e inglés;
- para el futuro dominio DAV: excursiones, traslados, logística, equipo, pasajeros, recorridos y datos de actividad/ruta procedentes de Garmin;
- información financiera asociada a la organización de eventos;
- bases de conocimiento como Obsidian, si existe material relevante.

**TBD:** fuentes concretas de Flow, prioridad, acceso legal/técnico, sensibilidad y procedimiento de ingesta.

## 8. Infraestructura y operación 24/7

El sistema debe poder operar de manera continua sin depender de que una laptop personal —en particular la MacBook de uso diario— permanezca encendida.

La infraestructura debe estar desacoplada del dispositivo de acceso. Los equipos personales serán clientes o entornos de desarrollo, no un requisito de disponibilidad productiva.

Se evaluaron conceptualmente una laptop Surface antigua dedicada y opciones en la nube, pero no se eligió ninguna. La arquitectura debe mantener abierta la migración entre alternativas de cómputo.

Requisitos previos a seleccionar infraestructura:

- disponibilidad objetivo y tolerancia a fallos;
- costo máximo y modelo de costos;
- requisitos de privacidad y residencia;
- copias de seguridad y recuperación;
- gestión de secretos;
- actualizaciones y mantenimiento;
- observabilidad y alertas;
- escalado;
- portabilidad y procedimiento de migración.

**TBD:** alojamiento, proveedor, regiones, contenedores o runtime, automatizador de flujos, base de datos, respaldo, monitoreo y objetivos SLO/SLA.

## 9. Portabilidad entre modelos y proveedores

La lógica de dominio, las specs, los datos y las políticas no deben quedar encerrados en un modelo o proveedor.

Las integraciones de modelos deberán quedar detrás de contratos internos estables. Las capacidades específicas de un proveedor deben identificarse y aislarse. El sistema deberá poder evaluar una alternativa con un conjunto común de pruebas antes de migrar.

La portabilidad incluye:

- modelos de IA;
- proveedores de cómputo;
- almacenamiento;
- automatización;
- conectores;
- interfaz de usuario.

**TBD:** contrato de abstracción de modelos, matriz de capacidades, formato de prompts/configuración, suite de evaluación y procedimiento de migración.

## 10. Seguridad, permisos y gobierno

Principios mínimos:

- denegar por defecto;
- separar identidades humanas y de servicio;
- conceder permisos por tarea y proyecto;
- no compartir credenciales entre agentes;
- registrar uso y cambios de permisos;
- permitir revocación rápida;
- clasificar datos por sensibilidad;
- exigir aprobación humana para acciones de impacto significativo hasta que exista evidencia suficiente para ampliar autonomía;
- evitar secretos y datos sensibles en prompts, logs o repositorios cuando no sean necesarios.

**TBD:** matriz de permisos, clasificación de datos, política de aprobaciones, gestión de secretos, respuesta a incidentes, retención y requisitos legales aplicables.

## 11. Trazabilidad y observabilidad

Cada ejecución relevante deberá poder correlacionar:

- solicitud original e identidad;
- proyecto, agente y subagentes involucrados;
- versión de spec, configuración y modelo;
- decisiones de enrutamiento;
- datos y herramientas consultados;
- aprobaciones;
- acciones externas;
- resultado, errores, reintentos y duración;
- costo, cuando aplique.

Los registros deberán ser útiles sin convertirse en una copia indiscriminada de datos sensibles.

**TBD:** esquema de eventos, identificadores de correlación, almacenamiento de trazas, métricas, dashboards, alertas, retención y anonimización.

## 12. Single source of truth y registro de decisiones

### 12.1 Fuente de verdad

Este repositorio es la fuente canónica del Master Plan y de las specs versionables del ecosistema. Cada dominio de datos deberá declarar por separado su fuente de verdad; no se asume que GitHub deba almacenar los datos operativos.

### 12.2 Registro de decisiones

Las decisiones arquitectónicas relevantes deberán documentarse con:

- identificador y fecha;
- estado: propuesta, aceptada, sustituida o rechazada;
- contexto;
- decisión;
- alternativas consideradas;
- consecuencias y riesgos;
- evidencia o criterios que permitirían revisarla.

**TBD:** ubicación y plantilla de ADRs. Hasta definirla, las decisiones conceptuales se registran en este documento.

## 13. Decisiones registradas

- **D-001 — Master Plan como spec viva:** aceptada.
- **D-002 — Arquitectura modular y portable, independiente de herramientas:** aceptada.
- **D-003 — Orquestador global, agentes por proyecto y subagentes especializados:** aceptada a nivel conceptual; implementación TBD.
- **D-004 — Flow/organización de eventos como primer dominio:** aceptada.
- **D-005 — No cargar contexto histórico masivo en fase 1:** aceptada.
- **D-006 — Infraestructura productiva 24/7 desacoplada de laptops personales:** aceptada como requisito; solución TBD.
- **D-007 — Aplicar SDD/TDD y criterios de aceptación antes de implementar:** aceptada.
- **D-008 — GitHub como fuente canónica del Master Plan versionado:** aceptada para documentación; no implica que sea la base de datos operativa.

## 14. Riesgos iniciales

### R-001 — Sobrediseño temprano

Diseñar para varios años puede retrasar el primer valor real. Mitigación: arquitectura conceptual estable, contratos mínimos y entregables verticales pequeños.

### R-002 — Acoplamiento a herramientas o proveedores

Elegir stack antes de specs puede condicionar el sistema. Mitigación: decisiones justificadas, adaptadores y pruebas de portabilidad.

### R-003 — Contexto obsoleto o masivo

Importar todo puede introducir errores, ruido, exposición y costo. Mitigación: inventario, curación y carga progresiva en fase 2.

### R-004 — Fuentes de verdad duplicadas

Sin propiedad clara, los datos divergen. Mitigación: declarar fuente canónica, sincronización y autoridad por entidad.

### R-005 — Autonomía excesiva

Agentes con permisos amplios pueden ejecutar acciones incorrectas. Mitigación: mínimo privilegio, aprobaciones, simulación y expansión gradual de autonomía.

### R-006 — Falta de trazabilidad

Sin evidencia no se pueden depurar ni auditar decisiones. Mitigación: trazas como requisito de aceptación desde el primer flujo.

### R-007 — Dependencia operativa de hardware personal

Una laptop apagada o dañada interrumpe el servicio. Mitigación: runtime desacoplado, backups y recuperación.

### R-008 — Costos y complejidad de operación

Una infraestructura grande desde el inicio puede consumir más esfuerzo del que ahorra. Mitigación: presupuestos, métricas y crecimiento condicionado por uso probado.

### R-009 — Privacidad y cumplimiento

Correo, mensajería, contactos, pasajeros y finanzas pueden contener datos sensibles. Mitigación: clasificación, minimización, acceso controlado y revisión legal cuando corresponda.

### R-010 — Ambigüedad entre proyectos o personas

El enrutamiento automático puede elegir el contexto equivocado. Mitigación: señales múltiples, decisión visible y confirmación ante duda.

## 15. Roadmap por fases

Las fases describen resultados, no fechas ni tecnologías.

### Fase 0 — Cimiento documental

**Entregables**

- Master Plan versionado.
- Misión y constitución.
- arquitectura conceptual;
- registro inicial de decisiones, riesgos y TBDs;
- proceso acordado para evolucionar la spec.

**Criterio de salida**

Las decisiones confirmadas y los pendientes están claramente separados y el documento puede guiar la siguiente fase.

### Fase 1 — Diseño verificable del primer dominio

**Entregables**

- alcance y primer caso de uso de Flow;
- mapa mínimo de actores, entidades y procesos;
- límites del orquestador global y del agente de Flow;
- spec del primer flujo/agente;
- criterios de aceptación y escenarios de prueba;
- modelo mínimo de datos y fuente de verdad por entidad;
- matriz mínima de permisos;
- diseño de trazabilidad;
- análisis y decisión de infraestructura 24/7;
- prueba técnica con datos sintéticos o muestras controladas, sin ingesta masiva.

**Criterio de salida**

Un recorrido vertical acotado puede demostrarse de extremo a extremo, con permisos, trazas y aceptación verificables.

### Fase 2 — Inventario, gobierno e incorporación progresiva de conocimiento

**Entregables**

- inventario de fuentes;
- clasificación, propiedad, vigencia y sensibilidad;
- plan de limpieza y deduplicación;
- conectores priorizados;
- pipeline de ingesta incremental y reversible;
- validaciones de calidad;
- política de retención y eliminación;
- incorporación limitada del contexto necesario para Flow.

**Criterio de salida**

El primer caso de uso opera con conocimiento real, curado y trazable, sin depender de una carga indiscriminada.

### Fase 3 — Operación controlada del primer agente de Flow

**Entregables**

- despliegue 24/7;
- interfaz inicial;
- agente de Flow y subagentes estrictamente necesarios;
- aprobaciones humanas;
- observabilidad, alertas, backups y recuperación;
- evaluación de calidad, costo y seguridad;
- manual operativo.

**Criterio de salida**

El sistema aporta valor real de forma estable, auditable y recuperable dentro de límites definidos.

### Fase 4 — Ampliación de Flow

**Entregables**

- nuevos flujos priorizados por impacto;
- ampliación controlada de fuentes y herramientas;
- regresión automatizada;
- optimización de costos y tiempos;
- revisión de autonomía basada en evidencia.

**Criterio de salida**

Flow cubre varios procesos sin degradar seguridad, mantenibilidad ni claridad de responsabilidades.

### Fase 5 — Reutilización en otros proyectos

**Entregables**

- plantilla de agente por proyecto;
- contratos reutilizables;
- onboarding de un segundo dominio;
- pruebas de aislamiento entre proyectos;
- evaluación real de portabilidad de modelo o proveedor.

**Criterio de salida**

Un segundo proyecto reutiliza la plataforma sin duplicar la arquitectura ni acoplarse a Flow.

### Fase 6 — Evolución continua

**Entregables recurrentes**

- revisiones de arquitectura, seguridad, costos y riesgos;
- actualización de specs y ADRs;
- evaluación de modelos/proveedores;
- mantenimiento del inventario de conocimiento;
- mejoras basadas en métricas y operación real.

## 16. Pendientes prioritarios

1. Definir el primer caso de uso concreto y valioso de Flow.
2. Mapear el proceso actual de ese caso de uso, actores, datos y puntos de dolor.
3. Identificar las fuentes reales de Flow y la fuente de verdad de cada entidad.
4. Definir límites de autonomía y acciones que requieren aprobación.
5. Escribir la primera spec y sus criterios de aceptación.
6. Comparar opciones de infraestructura 24/7 contra requisitos explícitos.
7. Decidir estructura y plantilla para ADRs y specs de agentes.

## 17. Criterio para aceptar cambios a este Master Plan

Un cambio debe:

- indicar qué problema resuelve;
- distinguir hechos, acuerdos, hipótesis y TBDs;
- no introducir una herramienta como decisión implícita;
- declarar consecuencias y riesgos;
- mantener o justificar una excepción a la constitución;
- incluir criterios de aceptación cuando altere comportamiento;
- quedar versionado y ser revisable.
