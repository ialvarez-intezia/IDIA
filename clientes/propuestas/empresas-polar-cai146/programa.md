# Programa interno · Empresas Polar · Servicio de Habilidades (CAI-146)

> Documento interno (no se muestra al cliente). **Generado** por `scripts/generar-habilidades-compacto.py` desde `datos.json`: no editar a mano.
> Fuente del insumo: Transcripción de la reunión del 08/12/2026; sin ficha de levantamiento.

## 1. Resumen

- **12 entregables en 6 módulos**, **24 h** de trabajo, más seguimiento a 30, 60 y 90 días.
- Herramienta **Administración e integración de n8n**: 12 entregables, 24 h.
- Horas por fase: F1 8 h (4 sol.) · F2 8 h (4 sol.) · F3 8 h (4 sol.).

## 2. Líneas de trabajo y ruta

| Línea de trabajo | Herramienta | Áreas | Horas | Soluciones |
|---|---|---|---|---|
| n8n, 7 administradores | Administración e integración de n8n | Módulo 1 · Fundamentos de n8n, Módulo 2 · Flujos de muchos pasos, Módulo 3 · Google Workspace y Cloud, Módulo 4 · Integración con SAP, Módulo 5 · Administración y gobierno, Módulo 6 · Flujos finales y réplica | 24 | 12 |

Sin semanas ni sesiones en la propuesta: el calendario se acuerda en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12).

| Línea de trabajo | Bases (n8n y flujos de muchos pasos) | Unir (Google y SAP conectados) | Operar (administración y réplica) |
|---|---|---|---|
| n8n, 7 administradores | 8 h · 4 sol. | 8 h · 4 sol. | 8 h · 4 sol. |

- **Arranque**: Se confirman los 7 participantes, los flujos de práctica y los accesos a n8n.
- **Bases**: El equipo domina n8n y construye su primer flujo de muchos pasos.
- **Integración**: Flujos conectados a Google y a SAP, o su diseño documentado.
- **Cierre**: Flujos terminados y material listo para replicar; empieza la garantía.

## 3. Soluciones y horas (C = construcción, T = pruebas, A = adopción)

### Módulo 1 · Fundamentos de n8n · 2 entregables · 4 h · Administración e integración de n8n · línea A

Para qué (lo que ve el cliente): Entender cómo funciona n8n por dentro, desde la mirada de quien lo administra

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| M1-1 | Mapa de la plataforma n8n | Cómo se organiza n8n: flujos, nodos, ejecuciones, credenciales y entornos, y qué decide quien lo administra. | - | - | - | 2 | F1 |
| M1-2 | Lista de revisión de la instalación | Los puntos que el equipo revisa al instalar n8n en la organización, para llegar al despliegue con las decisiones tomadas. | - | - | - | 2 | F1 |

### Módulo 2 · Flujos de muchos pasos · 2 entregables · 4 h · Administración e integración de n8n · línea A

Para qué (lo que ve el cliente): Construir flujos con muchos pasos y que no fallen en silencio

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| M2-1 | Flujo de varios pasos con ramas | Se construye en vivo uno de los flujos que el equipo ya tiene identificado, con ramas, condiciones y flujos dentro de otros flujos. | - | - | - | 2 | F1 |
| M2-2 | Errores y reintentos del flujo | Cómo detectar un fallo, avisar a la persona indicada y reintentar sin duplicar datos. | - | - | - | 2 | F1 |

### Módulo 3 · Google Workspace y Cloud · 2 entregables · 4 h · Administración e integración de n8n · línea A

Para qué (lo que ve el cliente): Conectar n8n con las herramientas de Google que la empresa ya usa

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| M3-1 | Conexión segura con Workspace | Cómo se dan los accesos a Google Workspace (correo, hojas de cálculo y Drive) con los permisos mínimos y quién los administra. | - | - | - | 2 | F2 |
| M3-2 | Flujo con servicios de Google Cloud | Un flujo real que lee o escribe en Google Cloud, con la cuenta de servicio y los permisos que el equipo defina. | - | - | - | 2 | F2 |

### Módulo 4 · Integración con SAP · 2 entregables · 4 h · Administración e integración de n8n · línea A

Para qué (lo que ve el cliente): Llevar datos entre n8n y SAP, el sistema de gestión de la empresa, con cuidado

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| M4-1 | Opciones de conexión con SAP | Las formas de conectar n8n con SAP, cómo se autentica cada una y sus límites, según lo que el equipo de SAP habilite. | - | - | - | 2 | F2 |
| M4-2 | Flujo de prueba contra SAP | Un flujo de prueba con datos que la empresa autoriza; si el acceso aún no está listo, queda documentado el diseño para armarlo después. | - | - | - | 2 | F2 |

### Módulo 5 · Administración y gobierno · 2 entregables · 4 h · Administración e integración de n8n · línea A

Para qué (lo que ve el cliente): Mantener n8n ordenado, seguro y vigilado cuando lo usen más grupos

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| M5-1 | Usuarios, roles y credenciales | Quién puede crear, ver y ejecutar flujos, cómo se guardan las credenciales y cómo se revisan los accesos. | - | - | - | 2 | F3 |
| M5-2 | Respaldo, versiones y monitoreo | Cómo respaldar los flujos, llevar control de sus versiones y vigilar las ejecuciones para actuar a tiempo. | - | - | - | 2 | F3 |

### Módulo 6 · Flujos finales y réplica · 2 entregables · 4 h · Administración e integración de n8n · línea A

Para qué (lo que ve el cliente): Cerrar con los flujos del equipo funcionando y listos para enseñar a otros grupos

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| M6-1 | Flujos reales terminados | Los flujos de práctica quedan probados, documentados y listos para usar cuando n8n esté en la organización. | - | - | - | 2 | F3 |
| M6-2 | Kit para replicar a otros grupos | Guía y ejercicios para que el equipo forme a otros grupos y a quienes entren al departamento, sin repetir la formación. | - | - | - | 2 | F3 |

## 4. Fuera de alcance

- Formar a los usuarios avanzados de otras áreas: es un proyecto aparte, con su propia estrategia.
- Instalar n8n o cambiar licencias: la formación usa la plataforma que Empresas Polar instale.
- Construir los flujos de cada área: el equipo los construye con lo aprendido.

## 5. Supuestos a confirmar (antes del método)

- Insumo: transcripción de la reunión del 08/12/2026 (María Iribarren, Keiber Quintana, el equipo de tecnología y formación de Empresas Polar); sin ficha de levantamiento. Si algo contradice la transcripción, manda la transcripción (§4.23). Las etiquetas de hablante son poco fiables: las cifras (7 personas, 2 h diarias) se atribuyeron por contexto.
- Horas: **24 h como base**, decisión de Keiber (08/12/2026): sobre las 12 h que María mencionó como media de referencia de un proyecto de automatización. 6 módulos de 4 h con 2 entregables de 2 h cada uno. El cliente propuso unas 2 h por jornada; cómo se reparten las horas y las jornadas va al kickoff (§4.23), no al deck.
- Alcance técnico: administración de n8n e integraciones con SAP (el sistema de gestión), Google Cloud y Google Workspace, como lo pidió el cliente. Los flujos de práctica son los 3 a 5 que el equipo ya tiene (de muchos pasos); se traen al kickoff y Intezia lleva la propuesta de cada uno. Los módulos 3 y 4 dependen de los accesos y de la versión de SAP.
- Presencial en las instalaciones, como pidió el cliente; si n8n no está instalado a tiempo, Intezia dispone un acceso solo para la formación (ofrecido por María en la reunión).
- Material: presentaciones, cuaderno de práctica y ebook, en formato reutilizable en la plataforma de formación de la empresa; se ofreció en la reunión y se incluyó como entregable transversal. Las cápsulas de video no se prometen: confirmar con Ivana.
- Seguimiento 30-60-90 incluido por ser estándar de Habilidades y por lo dicho en la reunión; certificado de asistencia de INTEZIA, no universitario. Sin facilidad de pago (regla permanente). Impacto «operacion» es supuesto mío (equipo técnico, sin hablar de personas): confirmar con Ivana. Educación y sin alianza son supuestos míos.
- Fuera de esta propuesta: la formación de usuarios avanzados de otras áreas (100 a 200 personas, segundo proyecto que el cliente ve para más adelante) y el despliegue masivo en su plataforma de formación. No va en el deck: el arranque en la segunda semana de enero (Intezia vuelve el 11 de enero) ni las 2 h diarias.

## 6. Cómo trabajamos (slide 4)

**Por qué en este orden:** Primero lo básico de n8n, porque quien administra necesita entenderlo; luego las integraciones, que son el valor para la empresa; al final el gobierno y la replicación, para escalar con orden.

- **Entendemos**: Cómo funciona n8n y qué decide un administrador.
- **Construimos**: Flujos reales del equipo, con retos.
- **Integramos**: Google Cloud, Workspace y SAP.
- **Replicamos**: Material para formar a otros grupos.

- En la práctica, **Con flujos reales**: El equipo trae los flujos que ya tiene identificados; en el arranque se ordenan y se eligen los de práctica.
- En la práctica, **Presencial**: En las instalaciones de Empresas Polar; si algún integrante está en otra ciudad, se une en línea.
- En la práctica, **Sin esperar la instalación**: Si n8n aún no está instalado, Intezia dispone un acceso solo para la formación.
- Datos: En las prácticas con SAP y con Google no se usan datos reales sin autorización: se usan datos de prueba que Empresas Polar aprueba.
- Quién construye: Intezia guía y el equipo construye en vivo sus propios flujos, con retos prácticos en cada módulo.

**Logística:** modalidad: Presencial en las instalaciones de Empresas Polar; en línea para quien esté en otra ciudad. · participantes: Las 7 personas del equipo de tecnología que administrarán n8n. · ritmo: Según la disponibilidad de cada área, sin frenar su operación diaria. · arranque: El calendario y la organización se acuerdan en la reunión de arranque..

## 7. Retorno esperado (slide 6)

Modo **metodo**. La slide no cita estudios ni referencias de la web ni promete retorno.

Pasos del método: Flujos del equipo; Tiempo actual; Tiempo con n8n; Horas recuperadas al mes.

## 8. Impacto (cuadro de «Lo que se llevan», slide 5)

Enfoque decidido con Ivana: **operacion**. El impacto es de tiempo, calidad, servicio o ventas; no toca a las personas.

> n8n llega a la organización con un equipo preparado para administrarlo, integrarlo con SAP y Google, y replicarlo con orden en otros grupos.

## 9. Próximos pasos (slide 8)

Asesora comercial que ve el cliente: María Iribarren, Directora comercial · miribarren@intezia.com · +58 414 0570056.

