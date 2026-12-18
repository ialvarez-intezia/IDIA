# Aprendizajes y evolución del sistema

> Changelog del sistema. Orden cronológico inverso. Cada entrada en 2–4 líneas.

## 2026-12-17 — [cliente:sapi] ALL-005 SAPI: Detección, Habilidades y Políticas en una sola propuesta, 250 personas, sin montos
`clientes/propuestas/sapi-all005/`: formato de Detección con `servicio_rotulo` «Servicio de Detección, Habilidades y Políticas» y `meta_servicio: deteccion` (combo de 3 servicios; el código ALL- lo asignó Keiber, como en ALL-004). 6 etapas: Arranque, Levantamiento (32 h = 4 h por área × 8 áreas supuestas), Priorización, Formación (Habilidades y Políticas en paralelo, siempre después de detectar), Seguimiento 30-60-90 y Informe Final. La medición del «después» vive en el seguimiento 30-60-90 de Habilidades; el «antes» se recoge en el levantamiento (lo declarado por líderes más lo que Intezia mide). Sin montos: `inversion.partes` con tres cajas vacías (Detección, Habilidades, Políticas) para María; sin pago (`omitir`).
**Decisiones de Keiber (17/12/2026):** código ALL-005, división Educación provisional, Gemini nombrado sin confirmarlo con el cliente («es lo que tiene el cliente»), formato de Políticas sin consultar a Ivana. **Trampas del generador:** con `partes` de 3 tarjetas cada detalle debe caber en una línea (≤ ~24 caracteres); con 6 etapas el título ≤ 12 caracteres (una etapa de 13 solo avisa); sin organigrama las áreas van en una sola tarjeta «Todas las áreas del SAPI» y `ruta_completa: []`.
**Pendientes:** organigrama real, confirmar las 250 personas, colchón de horas extra por varios grupos (lo cotiza María), impacto «operación» con Ivana, sanciones de EE. UU. sobre licencias de Gemini para un ente del Estado, transcripción de la reunión, asesora que ve el cliente (María por defecto).

## 2026-12-17 — [propuesta] Valeria Lossio CAI-161 (Flavia Martínez), Cerebro Digital individual de 12 h, Habilidades compacto v3, Borrador
`clientes/propuestas/valeria-lossio-cai161/`: creadora de contenido (Reels de Instagram y videos de YouTube) que llegó por su tío; Flavia pidió propuesta, horas totales y lo que se necesita de ella, sin Ficha ni transcripción. 12 h (supuesto mío, tope del Cerebro Digital estándar, por confirmar con Ivana): cerebro con levantamiento 3, guiones 2, calendario 2, edición de Reels 2, edición de YouTube 2, rutina propia 1. Educación y sin alianza (supuestos), sin pago, impacto `operacion`, contacto Flavia. El levantamiento va como primera parte del proyecto, no como reunión previa. Herramientas de edición: el deck no nombra ninguna ni promete edición completa; la propuesta interna (ffmpeg, subtítulos, HyperFrames y el editor que Valeria ya use) y la lista de insumos están en `brief.md`. Técnica: `portada.hechos[].num` ≤ 9 caracteres, y «sesiones» se bloquea también en «Levantamiento».

**Formato**: `## YYYY-MM-DD — [tipo] título` + qué cambió + por qué.

## 2026-12-17 — [cliente:colegio-santa-clara] ALL-004 Colegio Santa Clara: Detección + Habilidades, 30 h
`clientes/propuestas/colegio-santa-clara-all004/`: formato de Detección con el rótulo «Servicio de Detección y Habilidades» y una etapa de Habilidades antes del Informe Final (como La Nota DET-057), 8 láminas, sin facilidad de pago, impacto `operacion` (supuesto, pendiente de Ivana), asesora Verónica Rubio (`verubio@intezia.com`). Pedido de Keiber con la ficha y la transcripción del 14/12 (colegio privado, preescolar a quinto año, decisora única Ingrit Bustamante). Dos áreas (Administración; Académica) con 8 equipos en píldoras; **30 h por estimación mía**: 10 h de levantamiento, 2 h de nivelación y 18 h de Habilidades (seguimiento compartido de estudiantes con necesidades educativas especiales, 8 h; conciliación bancaria y reportes financieros, 10 h).
**El código:** Keiber asignó `ALL-004`, que en el sistema identifica planes integrales de los 4 servicios (§4.1b); este es un combo de 2 servicios, así que `meta.json` queda con servicio `deteccion`. **Presupuesto:** Ingrit dijo que el piso de Detección (2.300) es alto para este año; el deck no habla de precio y deja los valores vacíos para Ventas. No se nombran la cuenta compartida de ChatGPT que quitaron ni herramienta de IA; el sistema SAE se declara fuera de alcance para modificarlo y las decisiones sobre estudiantes quedan en los especialistas.
**Pendientes:** valor, 30 h y reparto, número real para la nivelación (25 a 27), cuántos estudiantes con necesidades especiales y dónde vive hoy ese seguimiento. PDF de 8 págs en Borrador; `INDEX` sin reindexar en el commit (lo hace Ivana junto con NocoDB y el codificador).

## 2026-12-18 — [cliente:tracker-gps] CAI-159: las horas del proyecto en la hoja de inversión (pedido de Verónica)
Verónica respondió al hilo que «la propuesta no estima cantidad de horas». En `tracker-gps-cai159/datos.json`, `inversion.duracion` y la tercera línea de `inversion.programa` dicen ahora «60 horas con el equipo» (token `{h_total}`), igual que CAI-158 y CAI-118: con `sin_horas_trabajo: true` el resto del deck sigue sin horas de trabajo y solo la hoja de inversión las muestra. Se corrigió además el correo de la asesora a `verubio@intezia.com`. PDF regenerado, `meta.json` en Borrador.

## 2026-12-17 — [correo] El correo de Verónica Rubio es verubio@intezia.com, no vrubio01
Keiber corrigió que el correo de la asesora comercial Verónica Rubio es **verubio@intezia.com**. `vrubio01@intezia.com` se arrastraba de propuesta en propuesta (≈67 `datos.json`) porque cada una copiaba los datos de la anterior. Las propuestas ya enviadas **no se tocan**; en toda propuesta nueva o regenerada, `proximos_pasos.asesora.correo` de Verónica es `verubio@intezia.com`. Quedó anotado en `plantillas/habilidades-compacto.md` (§6, Próximos pasos). CAI-159 se envió con el correo antiguo y no se regeneró.

## 2026-12-17 — [cliente:tracker-gps] CAI-159 Tracker GPS: agentes de IA por canal y criterio común para Mercadeo, 60 h
`clientes/propuestas/tracker-gps-cai159/`: Habilidades compacto v3, 9 slides, Educación y sin alianza (supuestos míos), impacto `operacion` (supuesto, pendiente de Ivana), asesora Verónica Rubio, **60 h** (reparto mío), sin nombrar herramienta de IA ni licencias. Pedido de Keiber a partir de la ficha del 15/12, la transcripción y el correo de Verónica. Mercadeo de una empresa de GPS, 90 % B2B; cuello de botella en generar contenido por canal; hoy una persona usa ChatGPT y otra Gemini.
**Estructura:** 5 áreas, 12 entregables: Criterio común y marca B2B 14 h, Redes 16 h, Email marketing 12 h, Pauta y resultados 12 h, Estándar del equipo 6 h; fases 14, 34 y 12 h. La conferencia de la convención de ventas (21 y 22 de enero) la gestiona Jean aparte y no entra. Sin nombrar herramienta: la cliente prefiere Claude y la empresa paga solo Copilot; «acordar la herramienta común» es el primer hito del arranque.
**Pendientes:** valor, enfoque de impacto con Ivana, reparto de las 60 h, plan de pago (va el estándar 50/50), tamaño real del equipo (la transcripción dice «22 personas en diseño», dudoso), herramienta y licencias. PDF de 9 págs, Borrador.

## 2026-11-24 — [cliente:dezuca] CAI-119: de 80 h a 16 h (aplicación con Codex 10 h + Cerebro Digital 6 h)
María escribió que había anticipado alrededor de 4.000 por un piloto parecido al de Médica Campestre (10 h de prototipo) y cuestionó las 80 h, las horas de sesión y si ChatGPT cumple las «pantallas». Ivana decidió construir una **aplicación sencilla con Codex** hecha en conjunto con el equipo (pantallas por puesto para personas no técnicas, acceso por usuario, avance en dos toques, línea de tiempo y dashboard) más el **Cerebro Digital de 6 h** (estándar): **16 h en 2 áreas y 2 fases** (aplicación 10 h: pedido 2, pantallas 5, línea de tiempo y dashboard 2, prueba 1; Cerebro 6 h: contexto y análisis financiero 4, informe semanal de ejemplo 2). Línea de tiempo y dashboard salen del mismo registro de marcas (pedido, puesto, hora). Inventario, productividad, presupuesto contra real, predicción y alertas quedan como «siguiente etapa» en fuera de alcance, sin horas. Se nombran Codex y ChatGPT por pedido de Ivana. Pendientes: confirmar Codex en el ChatGPT Business del cliente, dónde corre y quién mantiene la app, número de puestos, datos de existencias para el informe. Respaldo del `datos.json` de 80 h en el scratchpad de la sesión; PDF anterior archivado en `_pdf-anteriores/`. Lección: contrastar el rango de valor que Ventas ya anticipó contra las horas antes de proponer un alcance grande.

## 2026-11-24 — [cliente:dra-bethania] CAI-108: kick-off con la Opción A (en casa), 4 sesiones de 2 h
`clientes/propuestas/dra-bethania-cai108/kickoff.json` y `kickoff.html` (generador v2, `--aprobada`): la doctora eligió la **Opción A** (16 h: 6 con ella y 10 asíncronas de Intezia que ve en línea). Sesiones dadas por Ivana (2026): martes 1 de diciembre de 11:30 am a 1:30 pm (primera, levantamiento), miércoles 9 de 2 a 4 pm «para dar seguimiento», viernes 11 y lunes 14 de 2 a 4 pm. `horas_a_agendar` = 6 (solo las síncronas de la A: levantamiento 2 h y pruebas y adopción 4 h); la sesión del 9 va en un grupo extra «Seguimiento de la construcción» **sin horas**, para no pasar de 6 h; la construcción en casa (10 h) sale como etapa sin sesiones. Sesiones del 11 y el 14 asumidas como pruebas y adopción, por confirmar. Hay una sesión más que las 6 h de la propuesta (la del 9): confirmar que no cambia el valor. Checklist armado desde la propuesta (plan de ChatGPT y privacidad, transcripción y consentimiento, material de la doctora, acceso a los avances). Faltan fecha del kick-off, consultor y quién lo conduce; modalidad por elegir por sesión. No se probaron los botones en el navegador ni se creó `.ics`. Patrón: `grupos_extra` con `sesiones: 0` más `sesiones_propuestas` con fecha sirve para una sesión de seguimiento fuera de las horas.

## 2026-11-24 — [cliente:ocean-marine-service] CAI-096 OMS: kick-off de 25 sesiones de 2 h, modelo híbrido (pedido de Ivana)
`clientes/propuestas/ocean-marine-service-cai096/kickoff.json` y `kickoff.html` (generador v2 `scripts/generar-kickoff.py --aprobada`, estilo Brand Kit por defecto): 50 h a agendar en **25 sesiones de 2 h**, consultor David, modalidad dejada para elegir por sesión (Ivana: «híbrido, cuando puedan estar presentes lo harán y nos conectamos, si no igual seguimos avanzando»; la página solo admite Presencial u Online por sesión). Cinco sesiones con fecha (vie 4, lun 7, mar 8, mié 9 y jue 10 de diciembre de 2026: 2 a 4 pm, 2 a 4 pm, 2 a 4 pm, 9 a 11 am y 11 am a 1 pm; la primera es «Levantamiento de información») y las otras 20 **sin fecha**, para agendar en vivo. Dos grupos propios (`grupos_kickoff`): Levantamiento y construcción (13 sesiones, 26 h) y Testeo y adopción (12 sesiones, 24 h), porque 25 h y 25 h no caben en sesiones de 2 h; temas de las sesiones 2 a 25 armados por mí con los módulos de la propuesta, por confirmar con David. La propuesta tenía las opciones A y B; lo que arranca es un híbrido (no hay una opción híbrida en el deck): confirmar que no cambia el valor. Checklist técnico (usuario de solo lectura en Odoo, clave de API del modelo, requerimientos de muestra, conexión para quien no esté presente) armado desde las respuestas de OMS del 13/11. No se probaron en un navegador los botones «Agendar todo» y «Generar PDF»; no se creó ningún `.ics`. Pendientes: fecha y hora del kick-off, quién lo conduce, qué sesiones son presenciales, zona horaria de OMS.

## 2026-11-24 — [cliente:tealca] DET-069 Tealca: Detección modular en dos opciones (A y B), cada una con valor único
`clientes/propuestas/tealca-det069/`: Detección compacta, **9 slides** (dos hojas de inversión, una por opción con `inversion.etapas`), Educación y sin alianza (supuestos míos), sin pago, impacto `operacion`, María Iribarren como directora comercial. La gerencia corrigió el resumen: no son 3 áreas sino **2 áreas con 7 subáreas** (Servicio al Cliente: Formación, Post Venta, Servicio a Tiendas, Centro de Contacto; Mercadeo: Mercadeo, Comunicaciones, Inteligencia de Negocio) y pidió una propuesta **modular**. Decisión de Ivana: **Opción A** las 7 subáreas «por fases por departamento» (28 h de levantamiento a 4 h por departamento) y **Opción B** solo los 4 departamentos prioritarios (Formación, Inteligencia de Negocio, Post Venta y Mercadeo, 16 h); 2 h de nivelación en ambas; **valor único por opción, sin desglose por componente**. Las subáreas van como píldoras de «Departamentos que se pueden auditar» y las áreas como tarjetas; el orden de prioridad de la gerencia queda solo en `supuestos` (la plantilla de Detección no lleva áreas prioritarias). Truco del generador: la etapa de levantamiento exige `horas: true`, así que las dos cifras (28 h y 16 h) van en `deteccion.texto_horas`. «Inversión inteligente en licencias» recoge el tema que la gerencia quiso conversar. Sin nombrar personas ni herramientas (Google Workspace con Gemini y Claude solo en supuestos). Pendientes: valor de cada opción, personal para los grupos de nivelación, teléfono y correo de María.

## 2026-11-24 — [cliente:alphatec] CAI-121 Alphatec: propuesta base con mascota con vida y taller de IA, sin exponer metodología
`clientes/propuestas/alphatec-cai121/`: propuesta **base** para que Flavia presente en vivo y termine de levantar (el cliente mandó el requerimiento por escrito; no hay reunión ni Ficha). Habilidades compacto v3, 8 slides, Educación y sin alianza (supuestos míos), sin pago, impacto `operacion`, asesora Flavia Martínez. **8 h** de mascota (personalidad y temas 2, skills 3, prototipo 2, traspaso 1) y **2 h** de taller técnico para IT (prompting avanzado y contexto, seguridad y buen uso): 10 h (decisión de Ivana). Alphatec está en el mismo rubro que Intezia, así que el deck da alcance, fases y entregables y **no** expone cómo se hace por dentro: «Cómo trabajamos» queda genérico (4 pasos cortos, sin técnicas ni herramientas), y los detalles técnicos de la mascota (skills para que hable, salte y haga muecas) quedan solo en `programa.md`. Modelo del cliente (prototipo y luego transferencia) aceptado: la responsabilidad de Intezia termina en el traspaso, con la garantía de ajustes a 30, 60 y 90 días; mantener la mascota va en «Fuera de este alcance». Sin nombrar herramienta de IA (no se sabe qué usan). Pendientes: valor, número de personas del taller, herramientas de voz y movimiento, factibilidad con el equipo técnico, teléfono y correo de Flavia.

## 2026-11-24 — [cliente:grupo-cobeca] CAI-120 y DET-068 Grupo Cobeca: dos propuestas sobre Copilot y N8N
`clientes/propuestas/grupo-cobeca-cai120/` y `grupo-cobeca-det068/`: grupo de distribución farmacéutica (Maracaibo, 81 farmacias, 4 centros de distribución); contacto de la gerencia corporativa de tecnología, conocido por Keiber en el IA TechDay (no se nombra). Ambas en compacto v3, Educación y sin alianza (supuestos míos), sin pago, impacto `reenfoque`, María Iribarren como directora comercial. **CAI-120:** Habilidades de **8 h** (decisión de Ivana: «solo 4 sesiones»; el deck no cuenta sesiones, §4.23) para los 12 líderes y analistas de datos, en 4 módulos de 2 h (seguridad primero, prompting, Copilot, primer flujo en la consola de N8N); certificado y seguimiento 30-60-90 incluidos. **DET-068:** Detección con **20 h** de levantamiento (5 departamentos × 4 h: Centro de soporte y 4 subáreas de Capital humano, cada una por separado), 2 h de nivelación; sin prometer el agente de soporte. Se nombran Microsoft 365 con Copilot y la consola de N8N porque el cliente pidió apoyarse en lo que tiene (no se pre-recomienda otra herramienta ni se nombran Claude o Google); sin mencionar a la otra consultora ni el caso de nómina de otro cliente. Viáticos: texto en ambas («presencial en Maracaibo con viáticos aparte, o virtual»), sin monto. El pedido de hacerlo antes del 15 de diciembre (CAI-120) y de arrancar en enero o febrero (DET-068) no va en el deck: se avisa a Ventas. Pendientes: valor, participantes y grupos de nivelación (23 a 28 personas), certificado, correo y teléfono de María.

## 2026-11-24 — [cliente:dezuca] CAI-119 Dezuca: pantallas simples por puesto y Cerebro Digital sobre ChatGPT, 80 h
`clientes/propuestas/dezuca-cai119/`: Habilidades compacto v3, 8 slides, Educación y sin alianza (confirmado por Ivana), contacto María Iribarren como directora comercial, sin pago, impacto `operación`. Fábrica-marca de ropa deportiva con sublimación; el dueño ya usa ChatGPT Business, así que el deck **nombra ChatGPT** y no usa otra herramienta (Ivana lo pidió). Cinco áreas (órdenes y puestos 22 h, seguimiento y datos 28 h, inventario y compras 10 h, productividad y presupuesto 8 h, Cerebro Digital 12 h) en tres fases de 28, 28 y 24 h que coinciden con los tres hitos de pago que Ventas anticipó; los seis dolores van incluidos y productividad y presupuesto van al final porque dependen de los datos de los puestos. Aplicativo por puesto planteado como «pantalla simple de dos toques» (ver la orden y marcar el avance) en ChatGPT, sin sonar a software a la medida. Verificado: OpenAI anunció que retirará los GPT personalizados (migración a plugins o agentes del espacio de trabajo), por eso el deck no dice «GPT personalizado»; el conector de Google Drive en Business permite acciones de escritura (por verificar con el cliente). Horas de sesión, número de sesiones, fechas y consultor que pidió Ventas no van en el deck (§4.23). `entregables.compacto` false para que la slide 5 no quede vacía.

## 2026-11-24 — [cliente:instituto-medico-valera] CAI-115: solo el agente y los procesos, sin modernización de RPG (40 h)
`clientes/propuestas/instituto-medico-valera-cai115/`: Ivana pidió dejar «solo el desarrollo del agente» y no mencionar la migración a un lenguaje moderno ni la conexión con el sistema en RPG. Respuestas: se quita toda el área de Modernización del código RPG y **completa** el área de Datos para gerentes; quedan Procesos internos, Agente de pacientes y Políticas (sin horas). Horas: **40 h** (20 h por área de Habilidades; antes 80 h), fases de 8, 20 y 12 h. El deck ya no nombra RPG, AS400, modernización ni sistema de gestión; el titular pasó a «Agente propio, procesos con IA y gobernanza de IA en Instituto Médico Valera» (el PDF se renombró y el anterior se archivó en `_pdf-anteriores/`). Portada con 3 hechos, `columnas_por_carril` [2,1], `entregables.compacto` false; la slide 5 queda con espacio vacío por tener pocos entregables. Lección: ante un recorte ambiguo («todo menos X»), una respuesta puede contradecir otra (aquí «quitar completa» el área de datos y «60 h, 20 por área» no cuadraban): confirmar las horas contra las áreas que quedan.

## 2026-11-23 — [cliente:la-tienda-del-blumer] CAI-112: «mejoras» en Sistemas era muy amplio; se dice cómo Claude Code mejora y qué obtienen
`clientes/propuestas/la-tienda-del-blumer-cai112/`: Ivana dijo que «mejoras a sus sistemas y scripts» era demasiado general y que debe entenderse **cómo Claude Code mejora sus sistemas con IA y qué obtienen a cambio**. SI-1 se partió en tres entregables con el resultado en el nombre: mantenimiento ágil de sistemas y scripts con Claude Code (y documentado), tareas repetidas entre tiendas automatizadas con scripts, y cambios probados antes de tocar las bases en uso (cada uno con su «a cambio» en el detalle de `programa.md`). Salen de los dolores del Informe Final (soporte que interrumpe el desarrollo, conocimiento concentrado en una persona, cambios repetidos y bases en uso). Sistemas pasa a 9 entregables y 24 h (3, 3, 2, 3, 3, 3, 2, 2, 3; reparto mío, total 120 h sin cambio). Sin cifras de ahorro: son direcciones, no promesas. Lección: en un entregable de la lámina, el **nombre** debe llevar el resultado, porque el detalle no se imprime.

## 2026-11-23 — [cliente:la-tienda-del-blumer] CAI-112: Sistemas mejora sus sistemas y scripts usando Claude Code
`clientes/propuestas/la-tienda-del-blumer-cai112/`: Ivana pidió que, en el área de Sistemas, la mejora de «sus sistemas y scripts con IA» diga que se hace **usando Claude Code**. El entregable SI-1 pasó a «Mejoras a sus sistemas y scripts con IA, usando Claude Code»; el detalle explica que es la herramienta de IA que programa junto al equipo; el propósito del área y la celda de la fase 1 también lo nombran. 120 h sin cambios. Excepción pedida por ella a la regla de no nombrar herramienta de IA (como ya se hizo con MCP y los sistemas del cliente); Venezuela no es país soportado, no prometer VPN ni acceso. PDF regenerado y revisado, Borrador.

## 2026-11-23 — [cliente:luz-del-mar] CAI-117: Intezia construye, la agencia prueba y adopta
`clientes/propuestas/luz-del-mar-cai117/`: Ivana pidió decir que **Intezia construye los agentes y el equipo los prueba y adopta, sin participar en la construcción**. Se reescribieron portada, alcance, «Cómo trabajamos» (titular «Intezia construye, el equipo adopta.»; pasos: Intezia construye, el equipo prueba, adopta, medimos), retorno («Equipo que los usa»), impacto, participantes y próximos pasos. Entregables: «Pruebas del equipo con cargas reales», «Guía de uso de cada agente» (antes de mantenimiento) y «Capacitación de uso de los agentes» (antes «Introducción»); «horas con el equipo» pasa a «horas de proyecto». Sin cambio de horas (80 h). El equipo ya no queda a cargo de mantener los agentes: los ajustes los cubre la garantía 30-60-90. PDF de 8 págs, Borrador.

## 2026-11-23 — [cliente:la-tienda-del-blumer] CAI-112: la fase 1 dice sus procesos y los Cerebros Digitales vuelven como fase 4 (120 h)
`clientes/propuestas/la-tienda-del-blumer-cai112/`: Ivana pidió (1) que la fase 1 (Sistemas) diga qué procesos incluye, igual que las fases 2 y 3 (la celda de la ruta era genérica: ahora nombra desarrollo con IA, conexión a las réplicas, requerimientos y solución centralizada) y (2) volver a poner los **Cerebros Digitales sin protagonismo, como una fase 4**. Confirmó **+30 h** (cinco Cerebros de 6 h sobre las 90 h de las áreas, total **120 h**) y los **cinco del informe** (líder de Sistemas, soporte y desarrollo, RRHH, Compras y Dirección, por función y sin nombres). Quedan como una fila en el alcance, una columna en la ruta y en entregables, un hito y una línea en «valor inmediato»; el «fuera de alcance» pasa a «Cerebros para otras personas».
**Cambios en el generador** (`scripts/generar-habilidades-compacto.py`, opt-in, sin efecto en los demás decks): `por_fases` admite una **cuarta fase en columna** (`F4`; sin `por_fases` siguen siendo 3) y el área acepta `fuera_del_conteo: true` (sus horas y entregables suman, pero no cuenta en «N áreas»; así el contador dice 7 y no 8). Con 4 columnas se acortó la cabecera de la fase 2 a «Bodega, Compras y RRHH» y se quitaron los `<strong>` de las cabeceras de fase (4 resaltados por slide). Pendiente de confirmar con Ivana (§9): documentar `F4` y `fuera_del_conteo` en `plantillas/habilidades-compacto.md` §5.
**Pendientes:** nombre del Cerebro de «Dirección» (etiqueta mía), valor, reparto de las 90 h de las áreas. PDF de 8 págs, Borrador, índice regenerado.
**Segunda parte (mismo día):** Ivana pidió que el área de Sistemas diga **qué sistema se conecta por MCP, qué se mejora y qué proceso se mejora**. Sistemas pasa de 4 a 7 entregables (24 h: mejoras a sus sistemas y scripts 4, conexión a SQL Server 4, prueba con SRH 3, pruebas con Conetsoft, SPDV e Infotex 4, registro de solicitudes de soporte 3, requerimientos 3, solución centralizada 3), con los sistemas del Informe Final. **Excepción a la regla de no nombrar sistemas del cliente ni herramientas, pedida por Ivana para esta propuesta**: se nombran los sistemas y MCP (glosado en cada slide); sigue sin nombrarse Claude ni personas. Como el informe dice que la vía de acceso se decide con Sistemas, los entregables dicen «prueba» y el detalle ofrece exportaciones: no se promete conexión por MCP en todos.

## 2026-11-23 — [cliente:oftalmi] CAI-118 Oftalmi: agentes y flujos de IA para seis frentes del departamento de Mercadeo, 100 h
`clientes/propuestas/oftalmi-cai118/`: Habilidades compacto v3, 8 slides, Educación y sin alianza, sin pago, seguimiento 30-60-90, impacto `operacion`, asesora Verónica Rubio, **100 h**, **sin nombrar herramienta** (decisiones de Ivana; reparto mío). Laboratorio farmacéutico, primer contacto; el gerente de Mercadeo (impulsor de la IA) describió qué esperaba de cada persona de su equipo de 9; decide la gerente general y, según el monto, la junta directiva. Insumos: ficha del 20/11, resumen de Verónica y transcripción de 28 min.
**Estructura:** 6 áreas, 20 entregables, 3 fases (40, 36 y 24 h): Datos y dashboards 16 h (match diario de ventas y dashboards, Power BI, guía), Gerentes de Producto 24 h (agentes que interactúan, plan de marca, correos de campaña, reporte de unidades y competencia), Eventos y material 18 h, Contenido digital y redes 18 h (incluye marcas OTC y la estrategia aparte para marcas éticas), Capacitación y LMS 12 h y Investigación y plan de marca 12 h. Fases por volumen: datos y gerentes de producto primero.
**Decisiones:** sin nombres de personas ni de los sistemas del cliente (CRM, ERP, proveedor de datos de mercado, plataforma de proyectos); Power BI sí. Siglas del cliente (POP, LMS, OTC, KPI, BI) a `siglas_ok`. En productos éticos ningún material sale sin revisión de la persona responsable; no se afirma cumplimiento regulatorio. El «90 % de reducción» del LMS es declarado y quedó fuera (sin fuente documentada). Retorno en modo método. Fuera de alcance: Cerebro Digital de líderes ejecutivos (propuesta aparte), publicidad pagada y operar el sistema administrativo antiguo. Pago en bolívares a tasa BCV y agente de retención: lo define Ventas.
**Pendientes:** valor; reparto de las 100 h; si se agrega el caso del LMS con fuente; herramientas y licencias (arranque); propuesta del Cerebro Digital.

## 2026-11-23 — [cliente:luz-del-mar] CAI-117 Luz del Mar: tres agentes de IA conectados (valoración, tráfico y cotización), 80 h
`clientes/propuestas/luz-del-mar-cai117/`: Habilidades compacto v3, 8 slides, sin pago, seguimiento 30-60-90, impacto `operacion`, asesora Verónica Rubio, **80 h**, **sin nombrar herramienta**, sin facilidad de pago (decisiones de Ivana; reparto mío). Agencia de aduanas en Puerto Cabello (6 personas en documentación; Tráfico 1, Valoración 1, un valorador externo eventual y la dueña, que decide y ya confirmó asistencia). Insumos: ficha del 20/11, resumen de Verónica y transcripción de 50 min. División Educación y sin alianza: **supuesto mío, no se preguntó** (confirmar).
**Estructura:** 4 áreas, 14 entregables: Valoración 20 h (base de gacetas, agente de cálculo, pruebas), Tráfico 20 h (correo y carga, rastreo en las 10 navieras, estatus, cartas y documentos), Cotización 20 h (historial de pagos y permisos, agente, cotización revisada) y Conexión y traspaso 20 h (tres agentes en un flujo, alertas, guía de mantenimiento, introducción a los agentes). Fases por dependencia (Valoración, Tráfico, Cotización y conexión), no en el orden de la ficha. Retorno en modo método; la meta de «liberar 90 % del trabajo manual» es declarada por la dueña y va como meta, no como cifra (el modo método bloquea porcentajes en el retorno: se dijo «la mayor parte» y el 90 % queda solo en la portada, atribuido a la dueña).
**Decisiones:** la dueña pidió ver formas de pago y pago inicial; Ivana eligió omitirlas (Verónica habló de 30 % inicial y 2 o 3 cuotas). Sin nombres de personas, del valorador externo ni de empresas de mensajería. El rastreo en las 10 navieras se declara dependiente de cada portal. Fuera de alcance: Cerebro Digital de la dueña (propuesta aparte), página de estatus con usuario y clave y crear un software propio.
**Pendientes:** valor; confirmar división y alianza; reparto de las 80 h; si los portales de navieras permiten consulta automática; si la dueña quiere ver el pago; propuesta del Cerebro Digital.

## 2026-11-23 — [cliente:instituto-de-cirugia-integral] CAI-116 Instituto de Cirugía Integral: Habilidades de 40 h para el recorrido del paciente y la administración de una clínica micro
`clientes/propuestas/instituto-de-cirugia-integral-cai116/`: Habilidades compacto v3, 8 slides, Educación y sin alianza, sin pago, seguimiento 30-60-90, impacto `operacion`, asesora Verónica Rubio, sin nombrar herramienta de IA ni licencias (decisiones de Ivana; **40 h**, reparto mío). Clínica de cirugía plástica en Caracas, 10 a 12 personas, primer contacto; decisores la administradora y el cirujano (este aún no está en la conversación; presupuesto en evaluación). Insumos: ficha del 18/11, resumen de Verónica y transcripción en dos partes (la segunda truncada al final).
**Estructura:** 3 áreas, 11 entregables: Levantamiento e introducción 8 h (levantamiento breve y mapa de oportunidades, introducción a la IA con regla de datos del paciente: lo pidió Verónica a la clienta), Atención del paciente 20 h (datos, agenda y ficha, propuesta y presupuesto, instructivo preoperatorio y laboratorios, postoperatorio según la intervención) y Administración 12 h (pagos, correos por función, pedido de material quirúrgico, indicadores). Retorno en modo método (la clienta no dio tiempos; los 40 a 10 min de Verónica eran ilustrativos).
**Decisiones de redacción:** sin nombres de personas del cliente ni del software de citas ni de la empresa de mercadeo; `nombre_pie` «Cirugía Integral» y textos con «el Instituto» (el token `{cliente_corto}` queda mal tras «de»); `metodo.pasos` propios porque el por defecto habla del «equipo de tecnología» del cliente y la clínica no lo tiene; sin fechas ni «enero» (§4.23); el acuerdo de confidencialidad se menciona porque la clienta preguntó por la seguridad de los datos. Fuera de alcance: historias clínicas e imágenes, mercadeo y reemplazar el sistema de citas.
**Pendientes:** valor; reparto de las 40 h; herramienta de IA y licencias (arranque); si el sistema de citas se puede conectar; reunión con ambos decisores.

## 2026-11-23 — [cliente:la-tienda-del-blumer] CAI-112 rehecha con las 7 áreas auditadas, procesos y horas visibles, sin Cerebros Digitales
`clientes/propuestas/la-tienda-del-blumer-cai112/`: la clienta pidió ver reflejados los procesos de cada área y sus horas para poder verificar la propuesta contra el informe (referencia: DUSA CAI-035). Ivana: Habilidades para **todas** las áreas, **sin Cerebros Digitales** y las horas solo para las habilidades. Ahora son **7 áreas** (Sistemas, Bodega y Compras, RRHH, Contabilidad, Tesorería, Auditoría Interna y Cashea, Auditoría Externa), **23 entregables y 90 h** (24/12/12/12/10/10/10), en tres fases en el orden de la hoja de ruta del informe (24 h, 24 h y 42 h) con `por_fases: true`. Las 90 h se conservan por interpretación mía de «deja las horas solo para las habilidades»; el reparto también es mío.
**Corrección de Ivana (mismo día):** DUSA no muestra cuánto tarda cada proceso sino **las horas que ganan** al optimizarlo («auditamos, encontramos esto y si lo hacen quedarían con tanto»). Se quitaron las horas por proceso, fase y área; solo queda el total de 90 h «con el equipo» en la hoja de inversión. El retorno muestra por área las horas que se liberan según el Informe Final de la Detección (Tesorería 80 h al mes, Interna y Cashea 120, RRHH 60, Contabilidad 22, Externa 13, Compras 5 a 10; total ≈300 h al mes, escenario no medido, rotulado como estimación), con el ≈300 h también en la portada. Modo `metodo` con las cifras en los pasos (el modo `cifras` exige costo hora y horas actuales por área que el informe no trae). **Regla práctica:** cuando Ivana pide «reflejar horas» a la manera de DUSA, son horas ahorradas del cliente (de sus datos o del informe de Detección), nunca horas de trabajo de Intezia por proceso. **Pendientes:** confirmar el reparto de horas; Cerebros Digitales de los cinco responsables como propuesta aparte si Ivana lo pide; aplicación móvil para administradores (fuera de alcance); confirmar con el consultor los entregables de las dos auditorías.

## 2026-11-22 — [cliente:instituto-medico-valera] CAI-115 Instituto Médico Valera: Habilidades en IT (80 h) con Políticas de IA en paralelo, sin horas, cotizada por entregable
`clientes/propuestas/instituto-medico-valera-cai115/`: Habilidades compacto v3 con `servicio_rotulo` «Servicio de Habilidades y Políticas» y `meta_servicio: habilidades` (combo parcial de dos servicios), 8 slides, Educación y sin alianza (Ivana), sin pago, seguimiento 30-60-90, impacto `operacion`, sin marcas de IA, asesora Verónica Rubio. Insumo: Ficha (20/11), transcripción de Meet (42 min) y resumen de Ventas. Clínica en Valera, Trujillo; el presidente ejecutivo decide y escala a junta directiva; 4 personas en IT. Su cuello de botella: sistema de gestión en RPG sobre AS400 (más de 40 años) que conoce una sola persona, un agente de pacientes que opera un proveedor externo y licencias de IA dispersas.
**Estructura:** 4 áreas de Habilidades de 20 h (Ivana: 20 h por proceso = **80 h**): Modernización del código RPG, Procesos internos automatizados, Agente de atención a pacientes y Datos al alcance de los gerentes; más Gobernanza de IA (carril «Políticas de IA») con 5 entregables **sin horas**. Fases de Habilidades de 18, 38 y 24 h; reparto dentro de cada área mío. **Corrección de Ivana: «Políticas no tiene horas, no se cotiza así».** Mi primer borrador le puso 20 h (100 h en total): error de encuadre, Políticas se paga por entregable (`empresa/tipos-de-documento.md §0`).
**Cambio al generador (2026-11-22):** `scripts/generar-habilidades-compacto.py` rechazaba toda solución con 0 horas; ahora admite 0 h **solo en un área marcada `"sin_horas": true`** (clave nueva en el esquema del área; el error para el resto sigue igual). Se declara en la hoja de inversión con `inversion.partes` (Habilidades en IT y Políticas de IA, cada una con su caja de valor vacía y la suma en la caja base; precedente DET-016). **Pendiente de documentar en `plantillas/habilidades-compacto.md` §5** (se propone, no se escribió: §9 pide confirmar cambios a `plantillas/`). Prueba de aceptación: los ejemplos dusa, fundacion, curso y diplomado **ya fallaban antes** (usan `{n_f1}`, prohibido por la regla de conteos del 2026-10-20); charla y detección pasan; el script original de git da los mismos errores. La §12 de la spec está desactualizada.
**Otras decisiones:** el presidente pidió **no incluir logística ni viáticos**: el deck no los menciona. No se nombra a la persona que concentra el conocimiento ni al proveedor del agente; no se dice a qué lenguaje se migra (§4.11); no se promete acceso remoto a las bases (el cliente no lo permite). Cerebros Digitales de los gerentes quedan fuera. `entregables.compacto` y `columnas_por_carril: [3,1]`.
**Pendientes:** valor (la ficha dice cuotas por avance; la facilidad de pago solo si Ivana la pide); confirmar `inversion.partes` (regla: solo si Ivana lo pide); reparto de las 80 h; confirmar con Keiber el alcance de Políticas; factibilidad técnica de modernizar un módulo RPG y de la consulta segura; participantes y asistencia a la presentación.

## 2026-11-22 — [cliente:palmarini] CAI-114 Palmarini&Asociados: Habilidades de 80 h (20 h por área) para reclutamiento, contratos, cobros y seguimiento de asesoras
`clientes/propuestas/palmarini-asociados-cai114/`: Habilidades compacto v3, 8 slides, Educación y sin alianza (Ivana), sin pago, seguimiento 30-60-90, impacto `reenfoque`, **sin marcas de IA**, asesora Verónica Rubio. Insumo: Ficha (18/11) y transcripción de Meet (25 min). Consultora de RRHH y outsourcing (25 personas, matriz en Maracay, sucursal en Caracas), decisora única, rechazó una Detección («no quiero algo que me lleve mucho tiempo»), quiere piloto con cinco empresas. **80 h** (primero 60 h; Ivana pidió subir a 80 h y precisó «20 h a cada proceso») en 4 áreas de 20 h y 10 entregables: Reclutamiento y banco (agente que filtra CVs 8, banco de reclutados 8, lista corta 4), Contratos y firmas (8, 6, 6), Cobros a clientes nuevos (alerta 10, honorarios por cobrar 10), Seguimiento de asesoras (10, 10); fases de 20, 40 y 20 h (contratos y cobros comparten la fase 2); reparto dentro de cada área mío. Mi primer intento de subir a 80 h (28/22/10/20) no seguía la regla de Ivana: **cuando dice «sube a N h», preguntar o inferir si N es total o por área antes de repartir**. El orden sigue lo que ella dijo: reclutamiento y bases de datos primero, el resto después; el deck no dice «este año» ni «enero» (§4.23).
**Decisiones:** la frase «crecer sin sumar más personas a la nómina» no se usa (reenfoque, sin aval); no se nombran los clientes de la clienta (contratos de confidencialidad) sino «cinco empresas clientes»; no se promete la conexión con WhatsApp Business (ella no la ha logrado): se dice que lo que se conecta depende de cada plataforma y se verifica en el arranque. **La ficha trae tres campos copiados de la ficha de Cartonbar** (segundo contacto, semana de arranque y vacaciones de diciembre): no se usaron; pedir a Verónica que la corrija. **El `&` del cliente sale escapado (`&amp;`) en el nombre del PDF** que arma `generar-pdf.sh`: se renombró a mano (la portada y las páginas lo muestran bien).
**Pendientes:** valor (depende de honorarios, dijo la clienta); reparto de las 60 h; si se divide en dos partes (este año y enero, como habló Verónica); elegir las cinco empresas del piloto y qué permiten sus contratos; quién lleva cada área.

## 2026-11-22 — [cliente:mac-sal-marina] DET-066 MAC y Sal Marina: Detección de dos negocios en un solo deck, 24 h + 2 h; DET-065 ya era de Aduaneros JM
`clientes/propuestas/mac-sal-marina-det066/`: Detección compacto v3 (9 → 8 slides, sin pago), Educación y sin alianza, impacto `operacion`, asesora Verónica Rubio. Ivana pidió **DET-065**, pero ya es de Profesionales Aduaneros JM (Borrador): se usó **DET-066** por decisión de Ivana. Insumos: Ficha (20/11), transcripción de Meet (34 min) y resumen de Ventas; «MAG» se tomó como MAC. Dos negocios (restaurante Sal Marina, 6 administrativos; repuestos MAC, 4) con equipos separados, de cero en IA, 10 personas. Un solo deck con 3 áreas en cada negocio (Administración, Operaciones e inventario, Ventas y clientes) = 6 áreas × 4 h = **24 h** + **2 h** de Fundamentals en un solo grupo; Habilidades solo como siguiente etapa (ruta completa), sin cotizarlas.
**Decisiones de forma:** las áreas llevan el nombre del negocio como prefijo («Sal Marina · Administración»); con nombre doble («MAC y Sal Marina») los textos por defecto quedan con verbo singular, así que se redefinieron `logistica.arranque`, `metodo.quien_construye` y `retorno.etiqueta_metas`; la franja «Fuera de este alcance» se salva acortando el foco y el «Para qué» (no los puntos). Viáticos a Maracaibo: nota en la inversión («no incluidos, se acuerdan antes del arranque»), según lo que dijo Verónica en la reunión. Sin nombrar a la propietaria, a su hermana ni a quien refirió al cliente.
**Pendientes:** valor; si MAC lleva Ventas y clientes (la transcripción no cuenta un proceso de ventas en MAC; si no, 20 h y 5 áreas); responsables, participantes de la nivelación y logística; ventanas de disponibilidad; quién asume los viáticos; correo del cliente.

## 2026-11-22 — [cliente:cartonbar] CAI-113 Cartonbar: Habilidades para completar y conectar su plataforma propia, 80 h, solo plataformas del cliente
`clientes/propuestas/cartonbar-cai113/`: Habilidades compacto v3, 8 slides, Educación y sin alianza (Ivana), sin pago, seguimiento 30-60-90, impacto `operacion`, asesora Verónica Rubio. Insumo: Ficha de Levantamiento (18/11/2026), resumen de Ventas y transcripción (resumen). Cliente técnico (plataforma propia en la nube con 2 años de desarrollo, equipo de 6-7 personas, decisor único) que quiere terminar de integrarla y que el propietario y su hijo la mantengan solos. 80 h en 4 áreas (Ventas y facturación 24, Comunicaciones y CRM 24, Packaging a medida 26, Autonomía del equipo 6), 11 entregables, fases de 24, 34 y 22 h; reparto mío. Se nombran Shopify, Amazon y FreshBooks; **sin marcas de IA** ni licencias de IA (Ivana), sin nombrar Firestore ni a las personas («el propietario», «el enlace técnico»).
**Decisiones:** la ficha pide 2 a 3 sesiones por semana y resultado en un mes: nada de eso va (§4.23), el ritmo se dice «acelerado, según se acuerde». Redes sociales, canal interno y rediseño completo de la web quedan en «Fuera de este alcance» (riesgo de scope de la ficha). El generador bloquea «por definir» incluso en `supuestos` y `pendientes` (usar «sin definir»).
**Pendientes:** valor (presupuesto en evaluación, moneda y forma de pago sin definir), reparto de las 80 h, si redes y canal interno entran, qué permiten las conexiones de Shopify, Amazon y FreshBooks, asistencia de Daniel a la presentación.

## 2026-11-22 — [cliente:la-tienda-del-blumer] CAI-112 La Tienda del Blúmer: Habilidades tras la Detección DET-020, Sistemas más cinco Cerebros Digitales desglosados, 90 h
`clientes/propuestas/la-tienda-del-blumer-cai112/`: Habilidades compacto v3, 8 slides, Educación y sin alianza (Ivana), sin pago, seguimiento 30-60-90, impacto `operacion`, **sin nombrar herramienta de IA ni tarjeta de licencias**, asesora Verónica Rubio. Insumo: Informe Final y Resumen Ejecutivo de la DET-020 (21/11) más el planteamiento del consultor (desarrollo con IA en Sistemas, conexión a las réplicas de las bases, requerimientos por área, solución centralizada, prueba de la venta al asiento contable). Primero 60 h (Sistemas más los planes del informe, 14 entregables en 3 fases de 20 h); luego Ivana pidió **agregar los Cerebros Digitales «desglosando todo, con la importancia y cómo ayudaría»**: cinco (líder de Sistemas, soporte y desarrollo, RRHH, Compras, Dirección), 6 h c/u (grafo 3 h + asistente 3 h, horas mías por el estándar) = 90 h. Sin nombres de personas (se nombran por función).
**Decisiones de forma:** los Cerebros van en su propio carril («Cerebros Digitales», naranja) y frente, para que el contador no diga «10 áreas»; la importancia y la ayuda van en `para_que` (2 líneas, ~120 caracteres: «Importa porque… Ayuda a…»; la `composicion` costaba ~150 px en la lámina de alcance); el desglose va en `incluye` (3 puntos por grafo, 1 por asistente) con `entregables.compacto` y `columnas_por_carril: [2,2]` (con [1,3] la columna de Sistemas mide 515 px). Los `**` de `para_que` no se renderizan. «Mirrors» se dice «réplicas» (§4.4).
**Pendientes:** valor; horas de los Cerebros (no las dio Ivana); nombre del Cerebro de Dirección (cargo de la persona que impulsa el proyecto no consta); factibilidad de las réplicas y los conectores con el consultor; casos ya logrados de la Detección (no se usaron: el informe los rotula escenario).

## 2026-11-20 — [cliente:prodimic] Kickoff de DET-059 Prodimic con el calendario de Ivana
`clientes/propuestas/prodimic-det059/kickoff.json` y `kickoff.html` (pedido expreso de Ivana; sin `.ics`): kickoff lunes 23/11 a las 2:30 pm; Fundamentals de IA jueves 26/11 de 10 a 12; levantamiento 26/11 de 1 a 3, 30/11 de 10 a 12 y de 1 a 3, 2/12 de 2:30 a 4:30, 7/12 y 8/12 de 10 a 12 y de 1 a 3. Suman **16 de las 18 h de levantamiento**: quedan 2 h sin agendar (se suman en vivo; candidata, Ventas y Mercadeo · parte 2). Orden (Ivana): primero todas las partes 1 (26/11 tarde Compras Internacionales, 30/11 Almacén y Despacho y Administración, 2/12 Ventas y Mercadeo) y luego las partes 2 (7/12 Compras Internacionales y Almacén y Despacho, 8/12 Administración partes 2 y 3). Ventas y Mercadeo · parte 2 (2 h) queda por agendar. Checklist elegido por Ivana: lista de la nivelación y espacio y accesos. Consultor, líder y contacto de dudas, vacíos (en vivo). Presencial supuesto en todas las sesiones. La propuesta decía nivelación 25-26/11 y levantamiento hasta el 9/12: el calendario de Ivana lo reemplaza; la propuesta no se tocó.

## 2026-11-20 — [cliente:uny] CAI-111 UNY: dos Cerebros Digitales de 10 h para el Rector y el Vicerrector Académico, herramienta a elección y licencias como sugerencia
`clientes/propuestas/uny-cai111/`: Habilidades compacto v3, 8 slides, Educación y **alianza: no** (Ivana, aunque el brief dice que la UNY es aliada), sin pago, seguimiento 30-60-90, impacto `reenfoque`, contacto María Iribarren como directora comercial; fuente: brief de Ventas de la reunión del 20/11 con el Vicerrector Académico (sin ficha ni transcripción). 10 h por persona, 20 h (Ivana; el brief decía 8 o 10): núcleo personal 2, capas del rol como grafo 3, rutinas automáticas 3, documentación y migración 2. Nombres: Ivana pidió nombre completo y cargo (los dos hermanos se llaman Juan): excepción a «sin personas nombradas», por pedido expreso. Herramienta opcional (Claude o ChatGPT, a elección; el cerebro queda documentado y migrable), sin mención de acceso ni VPN. **Licencias:** Ivana aclaró que no van dentro del costo sino como sugerencia con valor de lista, como otras propuestas (tarjetas de `inversion.licencias`): Claude Pro verificado en claude.com/pricing el 20/11/2026 (USD 20 mensual, 17 por año); ChatGPT Plus (USD 20) sin confirmar en la página oficial, solo en fuentes secundarias. Portada con hechos de contenido, no de dolor (el brief no los trae). Técnica: nombre de bloque ≤38 caracteres; con un solo carril y 2 frentes las slides 2 y 3 no listan los entregables.

## 2026-11-20 — [cliente:rugen-los-motores] CAI-110 Rugen los Motores: Cerebro Digital de 12 h para contenido, prensa y marcas, sin hablar de conexiones
`clientes/propuestas/rugen-los-motores-cai110/`: Habilidades compacto v3, 8 slides, Educación y sin alianza (supuesto mío), sin pago, seguimiento 30-60-90, impacto `operacion`, contacto María Iribarren como directora comercial; fuente: ficha y resumen de Ventas (sin transcripción). 12 h (Ivana): cerebro 3, un video para cada plataforma 2, YouTube 2, contactos y prensa 2, mensajes directos y marcas 1, media kit 1, rutina propia 1. Ivana pidió no hablar de conexiones a herramientas: el deck dice solo que «buscamos la forma de integrar» Instagram, WhatsApp, correo y YouTube (sin conectores propios ni vías técnicas) y no nombra herramienta de IA. La edición de video queda como primera ruta a evaluar, sin comprometerla. Sin personas (ni la amistad con Astrid ni el piloto), valor ni condición especial en el deck; el rango de valor y las 2 cuotas los maneja Ventas. Técnica: `fases[].titulo` ≤ 6 caracteres con 3 fases; titular ≤ 82 caracteres con el código.

## 2026-11-20 — [cliente:aduaneros-jm] DET-065 Profesionales Aduaneros JM: Detección en 5 departamentos, 24 h, lenguaje simple y resumen para la familia
`clientes/propuestas/profesionales-aduaneros-jm-det065/`: Detección compacto, 8 slides, Educación y sin alianza (supuesto mío; los trajo el IA TechDay), sin pago, asesora Flavia Martínez; fuente: Ficha del 19/11 y resumen de Ivana (sin transcripción). Dos empresas familiares de comercio exterior; decide la familia. **Decisiones de Ivana:** **24 h = 20 h de levantamiento (4 h por cada uno de los 5 departamentos) + 4 h de nivelación** sencilla y con tareas reales; impacto **operación**; y **no inventar un cupo** para fijar la fecha: la razón real es la vigencia de 30 días y dejar listos responsables y agenda (Flavia pidió «reservar el cupo de enero»; no se afirma sin que Ivana lo confirme, y el deck no lleva fechas ni meses, §4.23). Tono: equipo sin experiencia y parte de la familia «de la vieja escuela»: lenguaje simple y sin jerga (IA expandida en la portada, «Mapa de Calor» explicado como «un cuadro que ordena lo que se puede mejorar», «entrevistas» por departamento), con el título de «Cómo trabajamos» y los pasos reescritos para 1 o 2 personas por departamento. Sector aduanero: el deck dice que la clasificación y la valoración las sigue decidiendo el profesional y que la IA solo apoya; no promete cero errores. Lo que más resonó, la capacidad instalada: tarjeta «Cómo mantenerlo» y práctica «Que el equipo lo sostenga» (se promete documentar cada mejora, no que puedan modificar el software propio, que es de la fase siguiente). Cinco áreas con los nombres del cliente, sin prioridad (el orden no se definió). **Resumen de una página** para que la dueña lo reenvíe a la familia: `DET-065 Resumen de una página.pdf` (fuente `resumen-una-pagina.html`, adaptado del de Peroca, se imprime con Chrome después del wrapper). Pendientes: personas en la nivelación («a consultar»), transcripción, presentación por Meet con toda la familia (por cuadrar), valor, contacto de Flavia.

## 2026-11-20 — [cliente:magnabyte] DET-064 Magnabyte: Detección en 2 áreas, 12 h, con página «El recorrido por escalones»
`clientes/propuestas/magnabyte-det064/`: Detección compacto, 9 slides (8 + «El recorrido»), Educación y sin alianza (supuesto mío), sin pago, asesora Flavia Martínez; fuente: Ficha del 19/11 y resumen de Ivana (sin transcripción). Decisor escéptico que quiere soluciones concretas y evaluables antes de invertir: tono sobrio, sin citas ni adjetivos grandilocuentes, «decidir por escalones». **Decisiones de Ivana:** **página del recorrido sin montos** (Detección, Habilidades, Políticas e Innovación: qué entrega, cuándo conviene y cotización «esta propuesta / opcional, aparte / aparte»; los rangos estimados los agrega Ventas en su mensaje, nunca en el repositorio); **8 h de levantamiento + 4 h de nivelación = 12 h** (4 h por líder, el tope que se le dijo, y nivelación en Claude Code, Cowork y Design); impacto **operación**; **Claude nombrado** porque el cliente lo eligió y rechazó Copilot, sin garantizar acceso y sin mencionar VPN (licencias y acceso los gestiona Magnabyte; Intezia no garantiza el acceso). **Tiempos que se le dijeron** (5 a 15 días, máximo 2 semanas y media, 1 o 2 sesiones por semana) **no van en el deck** (§4.23): solo «2 a 4 horas por líder» como horas; viven en supuestos y se llevan al kickoff si Ivana lo pide. Licencias: Flavia habló de 25 USD por asiento y de un plan de 100 USD; no se escriben precios en el deck. Antecedente: taller básico de IA hace más de un año (no se menciona; no es primer contacto); puerta lateral: entrenamiento para el súper usuario de Claude Code de su empresa en EE.UU., propuesta aparte. Técnica: la página usa `respuesta_solicitud` (tabla de 4 columnas, `despues_de: inversion`) y su CSS se copia al `overrides.css` desde Viva CAI-079. Pendientes: transcripción, rangos de cada escalón (Ventas), cuántas personas se suman a la nivelación, cómo contrata Magnabyte las licencias, contacto de Flavia.

## 2026-11-20 — [cliente:viaja-con-taty] DET-063 Viaja con Taty: levantamiento único de 4 h + práctica de 10 h = 14 h
`clientes/propuestas/viaja-con-taty-det063/`: compacto v3, 8 slides, combo «Servicio de Detección y Habilidades» con `por_fases` (levantamiento único como `proceso_base`, F1; práctica, F2), `meta_servicio` deteccion (código DET y combo parcial, §4.1a), Educación y sin alianza (supuesto mío), sin pago, asesora Flavia Martínez; fuente: Ficha del 18/11 y resumen de Ivana (sin transcripción). Agencia de viajes de 2 personas, sin procesos mapeados ni nada medido, que quiere producir su propio mercadeo por temporada y ordenar leads. **Decisiones de Ivana:** 4 h de levantamiento; las horas de Habilidades las fijé yo; impacto **operación**; **sin Fundamentals aparte** (se aprende construyendo, porque pidieron cuidar el valor). **Mis horas: 10 h de práctica** = cotización 2 h, contenido de mercadeo 3 h, análisis de la competencia 1 h, leads de redes y WhatsApp a una tabla 2 h, agente que analiza su web 2 h (referencia 8 a 12 h por área; 12 h daría más margen al contenido y video; con Fundamentals serían 16 h). Total **14 h**. Fuera: implementar un CRM (Intezia solo optimiza la captación de leads; primero una tabla), producir el contenido por ellas, medir el perfil de la web si no hay datos, licencias. Riesgo de alcance: el agente de la web depende de los datos que la página ya registre; se confirma en el levantamiento. Técnica: el validador bloquea «web» en impacto y retorno (hay que decir «su página») y «Semana Santa» exige `frases_ok`; «CRM» a `siglas_ok`. Pendientes: datos de la página, herramienta de IA (la clienta delegó la elección en Intezia), horas 10 frente a 12, transcripción, valor, contacto de Flavia, presentación por videollamada con las dos personas.

## 2026-11-20 — [cliente:doy-pack] CAI-109 Soluciones Doy Pack: Detección previa + Fundamentos + Construcción, 41 h, agente de Instagram con n8n y API de Meta
`clientes/propuestas/soluciones-doy-pack-cai109/`: compacto v3, 9 slides (8 + hoja de gobernanza), Educación y sin alianza (supuesto mío), sin pago, impacto reenfoque, asesora Flavia Martínez; fuente: Ficha del 19/11 y resumen de Ivana (sin transcripción). Estructura de CAI-032: combo con `servicio_rotulo` «Servicio de Detección y Habilidades», `meta_servicio` habilidades, `por_fases` y la Detección previa como `proceso_base` (reunión central 2 h + 2 h en Ventas y Mercadeo + 2 h en Administración y Almacén = 6 h), Fundamentos 2 h (el «paso cero») y construcción 33 h. **Decisiones de Ivana:** agente **conectado a Instagram**; primero 24 h (construcción 16 h) y luego **25 h solo para el agente «porque tiene que hacerse con n8n y la API de Meta»** (VEN-1 atiende y califica 8 h, VEN-2 flujo en n8n con la API de Meta 10 h, VEN-3 derivación y pruebas 7 h) más compras y cuentas por pagar 8 h: **total 41 h** (si las 25 h debían cubrir toda la construcción, serían 33 h). **Hoja de gobernanza de datos dentro de la propuesta** (no PDF aparte): lámina `respuesta_solicitud` «Gobernanza de datos» después de «Cómo trabajamos», con 4 tarjetas (qué no se sube, cómo se separa la información, qué se confirma antes de arrancar, reglas que reducen el riesgo) y la nota de que Intezia no ofrece ni garantiza formas de acceso (sin VPN, Claude no está soportado en Venezuela). Fuera (siguiente etapa): conexión directa al banco, conciliación, indicadores, flujo de caja e inventario, y reemplazar el sistema administrativo. Técnica: el CSS de `.s-rfp` no viene en el CSS base y hay que copiarlo al `overrides.css` del deck (de Viva CAI-079, «por canonizar»); si no, la lámina sale sin estilos; el eyebrow se midió igual que el contenido. Pendientes: viabilidad de n8n y la API de Meta (cuenta de Meta para empresas, permisos, alojamiento), número de analistas, si el flujo de caja pasa a la fase 2, herramienta de IA (se confirma en la Detección previa), valor, contacto de Flavia, transcripción, presentación con la persona que decide y firma.

## 2026-11-20 — [cliente:peroca] DET-062 Constructora Peroca: Detección en 7 áreas, 30 h, potenciar los dos agentes que ya tienen
`clientes/propuestas/constructora-peroca-det062/`: Detección compacto, 8 slides, Educación y sin alianza (supuesto mío), sin pago, asesora Flavia Martínez; fuente: Ficha del 19/11 y resumen de Ivana (sin transcripción). Decisiones de Ivana: **7 áreas** que mencionó el cliente (la ficha las dejaba «por confirmar»), **4 h por área + 2 h de Fundamentals = 30 h** (28 de levantamiento visibles, en global), impacto **operación**, y resumen de una página como PDF aparte (`DET-062 Resumen de una página.pdf`, fuente `resumen-una-pagina.html`, adaptado del de IOED y sin semanas ni sesiones; se imprime con Chrome después del wrapper). **Instrucción de Ivana a mitad de camino:** la recomendación de licencias se hace **al finalizar la Detección** (dicho en «Fuera de este alcance», en la etapa Informe Final y en la inversión); no se pre-recomienda Claude Team, no se habla de VPN ni se garantiza nada sobre cuentas (Claude no está soportado en Venezuela). Tono: «potenciar lo que ya tienen», no empezar de cero: dos agentes en Claude (presupuestos y avances de obra) que se **evalúan** dentro de la Detección (cómo funcionan, qué los limita, cómo robustecerlos); robustecerlos o reconstruirlos es Habilidades, sin cotizar ahora. Tensión: el cliente dijo que auditar las áreas sin automatizar «tiene que ser el primer paso» y Flavia le prometió **un solo logro inmediato por área**; la regla (§4.22) prohíbe áreas prioritarias y cifras de logros, así que el deck dice «las áreas que aún no están automatizadas» y «cuando el proceso o el área lo permite». Pendientes: Servicio (licencias para 15 personas y alcance de la evaluación de agentes), áreas y personas por área por confirmar, transcripción, valor, contacto de Flavia, presentación en vivo el lunes 23/11.

## 2026-11-20 — [cliente:vittoria] DET-061 pasa de 4 áreas a 2 (Ventas y Mercadeo), 12 h, un solo grupo de Fundamentals
Nueva conversación de Flavia con Vittoria: **2 áreas** (Administración y Almacén quedan fuera por ahora y se dice en «Fuera de este alcance»), levantamiento con los **líderes de las dos áreas** (ya no los 7 vendedores uno por uno), nivelación de **13 personas** (antes 40, probablemente un solo grupo; el número de grupos va al kickoff, no al deck), presencial en sus oficinas de El Paraíso. **Horas: 14 h = Fundamentals 2 h + levantamiento 12 h** (Ivana: «ponle 6 horas a cada área de levantamiento»; interno Ventas 6 h y Mercadeo 6 h; el deck muestra solo el total y ya no dice «más tiempo dedicado a Ventas», que dejó de ser cierto). Mi primera versión era 12 h (6 + 4); el estándar sería 8 + 2 = 10 h. Antes 32 h. Lo que más pesa son los resultados tangibles: la tarjeta de logros (sin cifra, «cuando el proceso o el área lo permite») nombra Ventas (evaluar el agente de Kommo) y Mercadeo (editar y distribuir contenido), y no promete optimizar todos los procesos mapeados (eso es Habilidades). **Instrucción de Ivana sobre el agente:** el alcance del agente dentro de Kommo, o el desarrollo de algo más, se define en el levantamiento y se valida con la plataforma (aclarado en «Cómo trabajamos» y «Fuera de este alcance»; el deck no puede decir «sesiones»). Kommo ahora se nombra porque el agente es el logro central; sigue sin afirmarse migración. Técnica: los textos por defecto de la slide 4 dicen «cada departamento» y «su mano derecha»: con levantamiento solo con líderes hay que redefinir `metodo.titulo`, `subtitulo` y `pasos`. Logros realistas por área, en `brief.md`. PDF de 8 páginas, Borrador; el anterior en `_pdf-anteriores/`.

## 2026-11-20 — [cliente:dra-bethania] CAI-108 pasa a dos opciones (A en casa, B en conjunto) de 16 h, en ChatGPT y con mercadeo
Ajuste pedido por Ivana con lo conversado con la doctora (viaja el 18/12 y quiere arrancar ya). **Dos opciones como en CAI-096:** A, Intezia levanta y construye (10 h asíncronas, la doctora ve avances en línea y recibe reportes) y 6 h con ella; B, la doctora construye con Intezia guiando (16 h con ella). Mismo total, una sola hoja de inversión con la nota de que el valor es el mismo. **Horas: subí de 12 a 16 h por opción** (decisión mía: entran levantamiento exhaustivo 2 h, resumen de consulta 1 h, grabación y transcripción 1 h y mercadeo 2 h); avisar a Ivana. Además: herramienta **ChatGPT** (plan y privacidad por confirmar en el levantamiento), el levantamiento es el primer paso de la ruta y la página 2 dice que los puntos nuevos se definen ahí, grabación y transcripción con Granola u otra herramienta (añadí el consentimiento del paciente), resumen de la consulta para el paciente como entregable y componente de mercadeo (contenido para redes, análisis de mercado y lo que surja sobre presencia digital). Sin fechas (§4.23): el viaje se menciona sin día. Técnica: el generador exige áreas por cada línea de trabajo (frente B sin áreas = error), así que cada opción lleva sus bloques (A en seis, B en uno) y dos carriles con `nombre_corto` ≤ ~16 (con «Opción B · En conjunto» el «16 h» de la ruta se salía 0,2 px). La slide 2 solo muestra el nombre y el `para_que` de cada bloque: lo nuevo hay que repartirlo en bloques para que se vea en el alcance. PDF de 8 páginas, Borrador; el anterior quedó en `_pdf-anteriores/`.

## 2026-11-19 — [cliente:tealca] Dashboard de Impacto CAP-038 (6 slides, un solo deck para los dos grupos)
`clientes/dashboards/tealca/`: 18 respuestas de Edu-Trace, índice 4.4 (competencia 4.3, retención medida 4.3, aplicabilidad 4.5, calidad 4.7), conocimiento 83 % con la clave deducida por contenido (1-B, 2-D, 3-A, por confirmar con Ivana), Edu-Pulse 4.5 en las seis sesiones, contacto María Iribarren. Sin «Resultados reales» (el formulario no trae «ya aplico» ni minutos antes y ahora), sin video, sin horas, cantidad de personas, cotización ni licencias. Radar agrupado a mano en `calculos.md`. El PDF `Dashboard de Impacto · Tealca.pdf` está verificado (sin desbordes ni datos personales).

## 2026-11-19 — [kickoff] G-MAX DET-048: calendario de 35 h en `kickoff.json`
Ivana dio el calendario en varias pasadas hasta cerrar así: Fundamentals jueves 26 y viernes 27/11 a las 10:00 (2 h cada uno) y levantamiento por subárea de martes a viernes, 9:00 a 13:00, desde el 1/12 hasta el 11/12 (antes del 14/12), con dos o más sesiones por día de áreas distintas. Totales por subárea: 2 h (Recursos Humanos, Tecnología, Farmacia-Almacén), 3 h (siete subáreas) y 4 h (Atención al Paciente) = 31 h. Lecciones: (1) dos sesiones de 3 h no caben en 4 h: se parten las áreas de 3 h en 2 h + 1 h y Atención al Paciente en 2 h + 2 h, y la hora suelta se completa con otra área el mismo día (8 días × 4 h ≥ 31 h); (2) **regla de Ivana para áreas partidas: el segundo bloque va a 1 o 2 días de agenda del primero** (martes y jueves, miércoles y viernes), para que se cierre lo conversado; la única excepción inevitable es Dirección Médica (viernes 4 y miércoles 9/12). Descartadas versiones a las 10:00 hasta el 23/12 y 9:00 a 13:00 hasta el 16/12. Checklist técnico: borrador mío. **Generador:** `generar-kickoff.py` acepta `etapas_kickoff` (reescribe el texto de una etapa solo en el kickoff) y `levantamiento_sub`. La propuesta DET-048 no se tocó: sus fechas quedaron desfasadas y priorización e Informe Final no tienen fecha.

## 2026-11-19 — [propuesta] Dra. Bethania CAI-108 (Flavia Martínez), Cerebro Digital de 12 h, Habilidades compacto v3, Borrador
Médica de fertilidad que pide implementación (diseñar, programar, integrar, dar soporte) en 6 áreas; insumo: su mensaje pegado, sin Ficha ni transcripción. Ivana eligió 3 áreas (documentos y materiales al paciente, historia clínica digital y base de datos, revisión clínica con IA) en **un solo Cerebro Digital**, impacto `reenfoque`, sin nombrar herramienta, y dijo «10-12 h, tú indícame»: puse 12 h (4 h por entregable, cerebro profundo). Lo que no cabe va en **«Para una siguiente etapa»** (`alcance.etiqueta_fuera`) más `ruta.siguiente_etapa`: citas y WhatsApp, estimaciones de probabilidad de embarazo, programación e integración con accesos y respaldo, Fertilab, soporte. Indicación posterior de Ivana: la conexión con sus herramientas se confirma en el arranque según sea posible, y la atención de pacientes y las citas se hacen en la etapa posterior. Ojo: el pedido es de implementación y Habilidades construye con la doctora; alinear con Flavia (puede ser Desarrollo). Sin siglas de procedimientos (FIV, ICSI), sin cumplimiento normativo afirmado.

## 2026-11-19 — [kickoff] Gregory Miralles CAI-093: kickoff con 2 Cerebros Digitales
Ivana pidió dejar solo 2 cerebros en el kickoff. Se editó solo `kickoff.json` (`grupos_kickoff` y `sesiones_propuestas` a c1 y c2, 10 sesiones, 20 h, participantes, fechas tentativas y dudas) y se regeneró con `generar-kickoff.py --aprobada --forzar`: el kickoff muestra el total desde `grupos_kickoff`, sin tocar `datos.json`. La propuesta CAI-093 sigue en 4 cerebros y 40 h: se dejó como duda en el kickoff, no se modificó sin pedido.

## 2026-11-18 — [propuesta] Ecofuel CAI-107 (Verónica Rubio), Habilidades compacto v3, Borrador; CAI-106 baja a 6 h
Ivana partió la propuesta de Ecofuel en dos: **CAI-106** queda en el Cerebro Digital estándar de 6 h (grafo 3 h + Project de Claude 3 h, como CAI-102; el entregable de procesos documentados de 4 h salió) y **CAI-107** pasa a Habilidades los 2 procesos de la ficha: órdenes de compra y conciliación con PDVSA, y facturación y reportes mensuales. Ivana: 8 h por proceso (16 h), impacto `reenfoque`, y luego pidió que incluya el desarrollo de habilidades de **las otras tres personas del equipo** (administración y finanzas) para que automaticen sus procesos: son los participantes; la dirección queda con el cerebro. Claude nombrado (la ficha pide «dominio de Claude»), con «Depende de las herramientas» como en CAI-105; sin n8n, sin personas ni otros clientes. Cada deck deja en «Fuera de este alcance» lo que es el otro proyecto, sin nombrar su código. Con 2 procesos de 2 entregables, la slide de entregables queda con hueco en el centro (el generador no lo reparte; pasa igual en CAI-106). Pendientes: quiénes son las tres personas, qué sistema usan para facturar, qué datos de PDVSA se cargan y si se suman conciliación bancaria o tesorería (+8 h por proceso).

## 2026-11-18 — [propuesta] Vittoria DET-061 (Flavia Martínez), Detección compacto, Borrador
Comercializadora de productos de baño y cocina (40 personas, Instagram como canal). Ficha del 17/11/2026 y resumen pegado por Ivana; sin transcripción. 4 áreas (Ventas, Mercadeo, Administración, Almacén, que pidieron mapeado) con 26 h de levantamiento en global (Ivana, tercer ajuste del mismo día: Ventas 14 h y 4 h cada una de las otras; antes 20 h y luego 22 h), Fundamentals de 6 h en 3 grupos (los líderes de área y 2 grupos de 20 para el resto), impacto `reenfoque`, sin pago. **Peso en Ventas** sin romper §4.22: «más tiempo dedicado a Ventas» en el foco, la etapa y la hoja de inversión (como Corimón con TI), sin horas ni entregables por área; los entregables que el pedido proponía para Ventas (mapa del proceso, mejora del agente, criterios del CRM) van como Mapa de Calor y como ejemplo de logro inmediato «cuando el proceso o el área lo permite». **Nivelación**: el cliente la pidió en dos versiones (líderes o las 40 personas), pero Ivana pidió una sola hoja de inversión con las dos juntas (6 h); se descartó `inversion.etapas`. **CRM con honestidad**: la renovación se decide antes de que termine el levantamiento; el deck lo dice en «Fuera de este alcance» sin citar mes ni plataforma, y que si el bot admite conectar una IA se valida y no se promete. La consultoría anterior del CRM no se menciona: se responde con la práctica «Que el equipo lo sostenga». Ojo: el validador de logros trata el artículo «un/una» como cifra en la tarjeta de logros inmediatos.

## 2026-11-18 — [propuesta] Ecofuel CAI-106 (Verónica Rubio), un Cerebro Digital de 10 h, Habilidades compacto v3, Borrador
Bróker de combustible de aviación (Caracas); la dueña lleva el 80 % de la operación y los procesos no están escritos. Ficha del 16/11/2026 y transcripción. Ivana pidió solo el Cerebro Digital y dejarlo en 10 h (no las 6 h de referencia): 3 entregables (procesos documentados 4 h, grafo 3 h, Project de Claude 3 h), Claude, impacto `reenfoque` (preguntado a Ivana; la ficha pide delegar y supervisar), seguimiento 30-60-90, sin pago. Lo demás que propone la transcripción (sesiones de 2 h por proceso, n8n, levantamiento, dashboard de ROI, «junta directiva» de agentes) queda fuera y se dice «automatizar procesos es otra etapa». No se nombran personas ni otros clientes (la experiencia con PDVSA que cita la transcripción no va). Con un solo cerebro el catálogo y la ruta quedan con aire; el «ritmo de trabajo» por defecto habla de «cada área» y hubo que reescribirlo.

## 2026-11-18 — [propuesta] El Palacio del Pan CAI-105 (Verónica Rubio), Habilidades compacto v3, Borrador
Respuesta de Habilidades al paquete que la panadería envió a los proveedores del sistema (Informe v14, Esquema v3, Datos base v10, Recetas v2; en `~/Downloads/2026-11 Información del sistema/`) y a lo ya sabido por DET-051. Ivana eligió 4 áreas × 12 h = 48 h: cierre de caja, cuentas por pagar (fase 1: los dos cuellos de botella del informe) y producción y costos, inventario y compras (fase 2); sin nombrar herramienta; impacto `operacion`. El cliente pide un sistema integral de 15 módulos que reemplace a Profit: el deck NO lo promete y lo dice en «Fuera de este alcance». Hechos de portada sacados del informe del propio cliente, sin citar la fuente. Ojo: los pasos por defecto de «Cómo trabajamos» mencionan un «equipo de tecnología» del cliente: reescribirlos cuando el cliente no lo tiene. Pendientes: valor frente al anclaje de DET-051, relación con DET-051 (Borrador), aclarar la expectativa de sistema completo con Juan Carlos, y quién sostiene las herramientas después.

## 2026-11-17 — [propuesta] Clínica Santiago de León CAI-103 y CAI-104 (Verónica Rubio), compacto v3, Borrador
Dos propuestas de Habilidades para la misma clínica de DET-056, desde un pedido pegado por Ivana (sin Ficha ni transcripción propias; organigrama citado pero no está en el repo). **CAI-103**: entrenamiento general en IA para 30 personas de distintas áreas, 20 h (tope del rango 10-20 h que pidió el cliente; Ivana eligió) = 5 módulos de 4 h con 10 entregables de 2 h, herramienta general sin proveedor. **CAI-104**: 10 Cerebros Digitales para gerentes, 6 h c/u = 60 h (tarifa de referencia), 2 entregables de 3 h (grafo + Project de Claude), Claude. Ambas: Educación y sin alianza (supuesto mío), impacto `operacion`, `omitir: pago`, seguimiento 30-60-90, `meta.json` vuelto a Borrador a mano tras el PDF (el wrapper lo pasa a Enviada). Con 10 áreas + 4 puntos de «fuera de alcance» la slide 2 de CAI-104 no cabía: `alcance.compacto`, sin `composicion` y un solo punto de fuera de alcance. Pendientes clave: grupos de CAI-103 (30 personas, ¿1 o 2 grupos?, duplica horas), identidad de los 10 gerentes (hoy «Gerente 1 a 10»), y acceso a Claude desde Venezuela, que esta clínica objetó en DET-056 (el deck no lo menciona ni promete VPN, regla de Ivana).

## 2026-11-17 — [regla] Facilidad de pago nunca por defecto: solo si Ivana la pide
Ivana, sobre Corimón DET-060: «quítale la facilidad de pago, no la pongas a menos que te lo diga y que te quede de aprendizaje». Hasta ahora la hoja de pago (`pago.facturacion` + plan de cuotas) se generaba por defecto en toda propuesta compacta salvo `omitir: ["pago"]` explícito. **Regla nueva: no incluir la hoja/plan de pago salvo que el usuario lo pida expresamente** — por defecto usar `"omitir": ["pago"]` en todo `datos.json` nuevo (Habilidades y Detección), y quitarla de cualquier propuesta ya generada que no la haya pedido. Corregido en Corimón DET-060 (quedó en 8 slides, sin hoja de pago) y de paso se arregló una inconsistencia en `inversion.duracion`: decía «58 horas en total» pero el desglose solo sumaba 56 (le faltaban las 2 h de arranque) — el texto ahora nombra las 3 partes (`{h_arranque}`, `{h_nivelacion}`, `{h_levantamiento}`) para que sumen el total declarado.

## 2026-11-17 — [propuesta] Corimón DET-060: Detección + Políticas, 12 áreas, Fundamentals sin TI
Combo bajo `deteccion` (mismo criterio que Andrómeda DET-016): 12 áreas con 51 líderes, 52 h de levantamiento (8 h TI + 4 h × 11 áreas, por el pedido explícito de más peso en TI), Fundamentals en 2 grupos de hasta 25 (25+21=46, excluyendo a TI por instrucción directa de Ivana, aunque la Ficha pedía nivelar a los 51). `inversion.partes`: Detección y Políticas. CSS nuevo en `overrides.css` para `.det-areas.many` (12 áreas en 3 columnas): el generador avisa de esa clase pero no trae su CSS, hay que escribirlo a mano para que el panel no choque con «Fuera de este alcance». Regla de cliente: la «columna vertebral» (arquitectura central) la recomienda Intezia, la construye el equipo de TI del cliente — explícito en `fuera_alcance` y en `metodo.quien_construye`; sin mencionar qué modelo la sustenta (pedido explícito del usuario). Brújula de herramienta sin favoritismos (cliente ya usa Copilot, Gemini y Claude en TI; un gerente defiende Copilot, otro pidió que no se «hiciera trampa»).

## 2026-11-17 — [regla] La hoja de cotización vuelve a decir la cantidad de horas de la propuesta
Ivana: «en la hoja de cotización de este proyecto y de todos de ahora en adelante debe decir la cantidad de horas de la propuesta» (CAI-102, 12 h: 6 y 6 por Clon Digital). Matiza `sin_horas_trabajo` (§4.23 punto 4, 2026-10-27): esa regla sigue vigente para la ruta, el método y el resto del deck (sin horas de trabajo de Intezia ni cantidad de consultores), pero `inversion.duracion`/`inversion.programa` sí deben decir el total de horas de la propuesta y cómo se reparte. Técnica: el generador solo bloquea la frase literal «horas de trabajo» (`RE_HORAS_TRABAJO`); escribir «12 horas en total, 6 para cada uno» (sin la palabra «trabajo») pasa sin error aunque `sin_horas_trabajo: true` siga activo. Aplicado a CAI-102; no retroactivo a CAI-101 (ya generada antes de esta instrucción) salvo que se pida.

## 2026-11-16 — [generador] Hoja por paquetes dentro de inversion.etapas (Unilynk CAI-100)
Ivana pidió 2 hojas de cotización: proyecto completo y una sola hoja con el valor de la Fase 1 y de la Fase 2. `inversion.etapas[i]` admite ahora `partes` + `hoja_paquetes` + `rotulo_parte` (la tarjeta dice «Fase 1» en vez de «Opción 1»); `agregar-campo-precio.py` reconoce «Valor por fase» y aplica el sufijo `_2` al cálculo del total (`PaqPrecio1_2`…). CSS `.s-price-paq` copiado de BNC al `overrides.css` de la propuesta (falta canonizarlo y documentarlo en `habilidades-compacto.md`, §8).

## 2026-11-16 — [propuesta] Unilynk CAI-100: 4 áreas en dos fases, tres hojas de inversión
`por_fases` con Fase 1 (Operaciones, Mercadeo y Ventas) y Fase 2 (Administración y Finanzas, RRHH), 40 h; `inversion.etapas` con tres hojas (proyecto completo con la página de Facilidad de pago, Fase 1 y Fase 2). Con `etapas` las licencias van en las notas de cada hoja, no en `licencias.tarjetas`. Con 13 entregables en 4 áreas el catálogo no cabe: nombres de una línea, 2 viñetas y `entregables.compacto`. El generador avisa de `por_fases` sin paso previo: es válido si se quiere mostrar las fases.

## 2026-11-16 — [propuesta] GSC Moda CAI-098 (Ventas y Atención, 20 h) y CAI-099 (Cerebro Digital, 8 h); CAI-089 en dos hojas
Dos propuestas de Habilidades en carpetas separadas (`gsc-moda-cai098/`, `gsc-moda-cai099/`), Claude, impacto `operacion`, sin pago ni partes, arranque «en enero» (único mes permitido por Ivana; el generador avisa ⚠). CAI-089: la hoja de dos recuadros pasó a `inversion.etapas` (dos hojas con valor, descuento y total propios). Trampas: (1) el rótulo de una hoja con «Opción N» hace que `agregar-campo-precio.py` la trate como hoja de partes y cree `PrecioParte*` en vez de `PrecioBase_2`: usar «Proyecto de 5 áreas»; (2) `ejemplos[].fuente` se imprime en el deck: no escribir notas internas; (3) el `overrides.css` heredado de otra propuesta agranda la letra de la slide 5 y rompe la holgura con menos entregables: copiar solo lo que aplica; (4) `pdf-habilidades-compacto.sh` deja `meta.json` en «Enviada»: devolver a «Borrador» a mano si aún no se envía.

## 2026-11-13 — [propuesta] CAI-096 OMS: una sola hoja de cotización
Ivana pidió dejar una sola hoja: se quitó `inversion.etapas`, la hoja resume las opciones A y B de 50 h con un único valor, y el deck baja de 9 a 8 páginas.

## 2026-11-13 — [propuesta] CAI-096 OMS: cada opción sube de 40 a 50 h
Ivana pidió «subirla a 50h» sin decir dónde van las 10 h extra por opción: se repartieron a partes iguales (+5 construcción, +5 pruebas y adopción) y se anotó como supuesto a confirmar.

## 2026-11-13 — [propuesta] CAI-096 OMS: viabilidad de Odoo confirmada por el cliente
OMS respondió: Odoo 18 en Odoo.sh con API externa (XML-RPC y JSON-RPC), usuario de solo lectura y clave de API de un modelo de IA habilitable. El deck pasó de «viabilidad según alojamiento» a afirmarlo; sin n8n ni modelo nombrados; queda pendiente la restricción de TI para plataformas de automatización (sin respuesta).

## 2026-11-13 — [propuesta] DET-059 Prodimic: calendario referencial, licencias sin Claude, Profit en positivo
Ivana pidió: calendario de una página (guía, no compromiso), estimado de licencias para 15 personas por cuenta del cliente sin basarlo en Claude, Profit en positivo (la IA se puede conectar, se evalúa con el consorcio que desarrolla ahí; los bancos no se prometen) y la página 2 con «no entregamos software a la medida; cada área construye con IA, guiada por Intezia». Generador: `calendario.filas` (fechas a mano, también en Detección; excepción a §4.23 pedida por ella; el verificador bloquea la palabra «semana», por eso «Desde el 23 nov»). El CSS `.s-cal` vive en el `overrides.css` del deck (pendiente de canonizar, igual que ESTEI). Licencias: ChatGPT Business USD 25/20 y Gemini en Workspace Standard USD 14, a valores de lista del 13/11/2026.

## 2026-11-13 — [regla] Logros inmediatos de Detección sin cifra + DET-058 sin facilidad de pago
Ivana: la propuesta no dice el total de logros inmediatos; dice que se realizan cuando el proceso o el área lo permite, y queda como regla para toda propuesta. Reemplaza el «al menos N (3)» de Keiber del 2026-10-08. Cambios: texto por defecto de la tarjeta de logros y del programa de inversión en el generador, ✗ si el deck dice «al menos tres», «N logros inmediatos» o un número en la tarjeta, `logros_minimos` queda como dato interno, ejemplo y plantilla de Detección, `deteccion-compacto.md` y CLAUDE.md §4.22. Las Detecciones ya entregadas no se tocan. DET-058: además se quitó la facilidad de pago (`omitir: ["pago"]`, 8 slides, sin campos de cuota).

## 2026-11-13 — [propuesta] Previasis DET-058: el agente pasa a 45 h (construcción, testeo y adopción)
Ivana pidió que se diga específicamente que el desarrollo del agente son 45 h e incluyen construcción, testeo y adopción (antes 20 h de construcción): total 65 h. Cambia la etapa «Agente», la hoja de inversión y la lista del programa; la cuota 2 sigue atada al Informe Final y al agente. Las 45 h son estimado a cerrar con Servicio.

## 2026-11-13 — [propuesta] Banco del Tesoro CAI-097: IA para directivos, 8 h presenciales, prácticas en Gemini
Compacto v3 de Habilidades en 4 módulos de 2 h (uso responsable, cómo sacarle provecho, estrategia y políticas, prácticas por área que dejan un mapa de problemas), sin pago ni seguimiento, impacto operación, contacto María Iribarren. Los datos internos del banco (plantilla, gerencias, Tecnología como cuello de botella) no van al deck; el ejemplo del presidente se reescribe como «una entidad bancaria». Se usó «el banco» en lugar de `{cliente_corto}` donde «Banco del Tesoro» sin artículo sonaba mal. División Educación y alianza = no tomadas por mí.

## 2026-11-12 — [propuesta] Prodimic DET-059: Detección en 4 áreas sobre Profit, sin prometer software ni conexión a bancos
Detección compacta (`prodimic-det059/`, Borrador, Educación, sin alianza, asesora Flavia, impacto operación según Ivana), desde la Ficha del 11/11 y el resumen de Flavia (sin transcripción). Importadora y distribuidora (65 empleados, sistema en Profit), 4 áreas: Compras Internacionales, Administración (cobranzas y finanzas), Almacén y Despacho, Ventas y Mercadeo; nivelación de hasta 15 personas; presencial en Maracay. **20 h mías:** levantamiento 18 (Administración 6, las demás 4) + nivelación 2. Una sola ruta: Habilidades solo como siguiente paso, **sin valor** (Flavia pide «rango estimado» pero no lo dio). **Expectativa de software:** el cliente creyó que hacíamos «un software completo»; el deck lo aclara en el alcance y en «Cómo trabajamos» (no se entrega software a la medida). Lo de Profit y las API de los bancos es expectativa suya: se evalúa en el levantamiento, no se promete (§4.11). El cliente pidió calendario con fechas y un documento de viáticos: el calendario no va (§4.23) y los viáticos se mencionan como documento aparte, aún por crear. El generador bloquea «precios» aunque sea de la mercancía del cliente: «montos». 

## 2026-11-12 — [propuesta] Previasis DET-058: Detección con agente de soporte dentro, sin precios ni fechas
Detección compacta (`previasis-det058/`, Borrador, Educación, sin alianza, asesora Flavia), desde la Ficha de Levantamiento del 11/11 y el resumen de Flavia (sin transcripción). Medicina prepagada regulada, 3 áreas (Suscripción, Administración con cobranzas, CxP, CxC y tesorería, y Siniestros), nivelación de 30-35 personas. **Una sola ruta:** el agente de soporte al afiliado va dentro de la Detección como entrega final (etapa «Agente»); Habilidades solo como siguiente paso en `ruta_completa`, **sin rango ni valor** (Ivana: «los precios ni fechas debes ponerlos»: quedaron fuera 4.500-8.000 REF, la fecha de la presentación y la de la migración). 40 h propuestas por mí (levantamiento 16, nivelación 4, agente 20). Impacto: operación. §4.11: no se afirma la migración de sistema del cliente ni se nombra Odoo; §4.22: sin herramienta nombrada (ni n8n), sin cita del «piso», sin criticar el agente del CRM. Pendientes de Servicio: sistema al que se conecta, horas del agente, licencias por usuario y tokens por volumen. El generador avisa de `portada.fuente` (las presentaciones no llevan fuentes, Ivana 29/10).

## 2026-11-12 — [propuesta] Ocean Marine Service CAI-096: agente de compras sobre Odoo, dos opciones de 40 h
Habilidades compacto v3 (`ocean-marine-service-cai096/`, Borrador, asesora Flavia, sin facilidad de pago): agente de IA que lee requerimientos por correo, consulta Odoo v18 en solo lectura, valida, cotiza y compara para aprobación de Stores (4 personas). Ivana pidió CAI-095 (ya de Médica Campestre): se usó **CAI-096**. Evolución en tres rondas: (1) una sola ruta en casa, 24 h ocultas + 16 h con el equipo; (2) Ivana: **40 h = 20 asíncronas sin el equipo + 20 síncronas**, mostradas (excepción a ocultar horas de Intezia); (3) Ivana: **«son 2 opciones y deben estar reflejadas»**: A) en casa (20 asíncronas + 20 síncronas) y B) construir con ellos 20 h + 20 h más para testear y adoptar. **Cómo se hizo:** dos frentes en la ruta (cada frente exige áreas con horas: la B lleva su propia área OPB; el levantamiento incluido de B se anota 2 h + 18 h porque el generador rechaza soluciones de 0 h y se muestra «Incluido» con `celdas_medida`), `inversion.etapas` con dos hojas («Opción A · En casa», «Opción B · En conjunto») y textos de alcance, método y ruta por opción. `{h_total}` suma 80: las horas van escritas a mano. Impacto: operación. Sin herramienta de IA nombrada; viabilidad del conector de Odoo para el levantamiento. El generador bloquea «precio» y «costo» aun en `incluye`.

## 2026-11-12 — [propuesta] Médica Campestre CAI-095: Clon Digital en parejas por cargo entre dos empresas
Habilidades compacto v3 (`medica-campestre-cai095/`, Borrador): 17 personas (8 de Médica Campestre y 9 de Proquimed) en 9 cargos, mismo modelo del CAP-075 sin fundamentos básicos. 8 + 9 deja **un cargo con una sola persona**: se dejó como un cargo más (9 × 8 h = 72 h; alternativa: tercero en otra pareja, 64 h). Mis supuestos: 8 h por cargo (kick-off de 2 h + 6 h en tres encuentros), cuotas 40/30/30 por hitos (kick-offs, mitad de Clones, cierre). Cronograma flexible sin fechas: kick-offs «antes del cierre de año de Intezia» y construcción «desde mediados de enero»; el aviso de mes calendario del generador queda aceptado (lo pidió Ivana). Se escribió «encuentros» (excepción a §4.23 pedida por ella). Sin cuadro de Impacto (enfoque sin preguntar). Edu-Pulse y Edu-Trace como entregables transversales, sin prometer mejora medida (§4.17). **Renombrado (Ivana, 12/11):** «kick-off por pareja» pasa a «levantamiento de información por pareja» en todo el deck; el título de la ruta quedó «Levantamiento este año, Clones según agenda.».

## 2026-11-11 — [propuesta] Laboratorios FC CAI-089: una sola propuesta con dos recuadros de valor
Ivana pidió una sola propuesta con una hoja de cotización que muestre el valor del proyecto completo (9 áreas, 90 h) y el de 5 áreas (Ventas, Compras, Despacho, Tecnología y Producción con maquiladores, 50 h; dijo «4» y listó 5). Se reutilizó la carpeta `laboratorios-fc-cai089a/` (código pasa a CAI-089; la B queda sin tocar) con `inversion.partes` + `sin_suma` (opciones alternativas). **Trampa:** `sin_suma` quita la caja base y sube Descuento y Total 98 px, pero ese CSS (`.s-price.sin-base`) no está en la plantilla ni en ningún overrides: sin él los campos del PDF quedan 98 px por encima de las cajas dibujadas y la hoja se ve con un hueco. Se escribió en el `overrides.css` de la propuesta (también sube la leyenda, vigencia, términos y garantía); por canonizar en la plantilla. El verificador no detecta ese desajuste: revisar la hoja 7 en imagen y los rects con pypdf.

## 2026-11-11 — [propuesta] Simple TV CAI-045: TI en tres grupos y presentación por grupo
Neliana (vía Ivana): IT son 29 (no 17) y tiene dos gerencias con trabajo distinto. TI pasa de 2 a 3 grupos de 12 h (Infraestructura IT, Aplicaciones, Ingeniería: centro de transmisión): 36 h, total 69 h (antes 57). Corporativo A y B igual. **Grupo de reserva sin valor extra** (si Ingeniería entra completa): solo en supuestos y pendientes, no en el deck ni en las horas (Ivana: «sin decir que está»). Se presenta por grupo, sin totales de personas (se quitó «70» y «28 = 17 + 11») y con `sin_horas_trabajo`; «horas de sesión» lo bloquea §4.23, se usó «horas con el equipo». Requirió `--actualizar-css` (CSS v3.0 → v3.1); sin cuadro de Impacto (enfoque sin preguntar). Hoja de temarios actualizada y reimpresa; el roadmap aparte no se tocó.

## 2026-11-11 — [propuesta] Juan Van Heel CAI-091: un solo valor y un solo programa
Ivana pidió quitar el valor por parte y que el proyecto no se lea como módulos separables. Se retiraron `inversion.partes` y «Suma de ambos módulos»; la hoja dice «Valor del proyecto» con una opción nueva del generador, `inversion.etiqueta_valor` (rótulo de la caja base cuando no hay partes; por documentar en `plantillas/habilidades-compacto.md` §5, pendiente de confirmación). El vocabulario pasa de «módulos» a «pasos», «Segundo nivel» a «Trabajo por función» y se quitan las frases de «proyección ajustable». Lección: un «segundo nivel» suena a opcional; nombrarlo por lo que hace.

## 2026-11-11 — [kickoff] Superfina CAI-092: brief de kick-off desde el «Diseño de servicio»
Ivana pidió el brief con el documento de diseño del servicio del consultor (S1 a S6, compromisos, riesgos). Se generó con `generar-kickoff.py --aprobada` y un `kickoff.json` nuevo: checklist de 8 puntos de los compromisos del cliente, 4 sesiones propuestas sin fecha (con fecha vacía el generador las deja en 0 h confirmadas) y los riesgos solo en `dudas` internas. Al pasar el documento al lado del cliente se quitó «VPN estable» (quedó «red estable»), a FASTO y los nombres de personas. Con `estilo_css` hay que apuntar a un archivo que exista en la carpeta del cliente: omitirlo usa el estilo por defecto.

## 2026-11-10 — [propuesta] Gregory Miralles CAI-093: sin los nombres de quién tendrá cada cerebro
Ivana pidió no mencionar los nombres de las personas dueñas de cada cerebro. Los 4 entregables pasan a «Cerebro Digital 1» a «Cerebro Digital 4»; los nombres quedan solo en los documentos internos. En una propuesta por persona, nombrar a los participantes en el deck no es la norma: ponerles número y dejar los nombres en `brief.md`.

## 2026-11-10 — [propuesta] Gregory Miralles CAI-093: arranque de 30 min y tarjetas de medidas
Ivana vio la lámina 2 «acumulada»: la opción `alcance.destacados` (tarjetas «Lo que se mide») necesita su CSS `.scope-facts` en el `overrides.css` del deck, que aún no está en la plantilla; sin él las tarjetas salen como lista sin estilo. Se copió de Fiat con el modo compacto (cuatro filas con composición). La reunión de arranque aparte pasa de 1 h a 30 min en toda la propuesta.

## 2026-11-10 — [propuesta] Gregory Miralles CAI-093: cuatro Cerebros Digitales con Claude
Propuesta nueva con solo el contexto de la reunión (sin ficha ni transcripción), contacto María Iribarren como directora comercial. 4 Cerebros Digitales de 10 h (40 h), uno por persona, con núcleo personal y capas por compañía; una página «Metodología por sesiones» (`respuesta_solicitud`, CSS `.rfp-*` copiado de Superfina) detalla qué construye y aprende cada persona y qué queda instalado en cada una de las 5 sesiones. Sesiones y el mes de diciembre quedan como excepción a §4.23 por pedido explícito. El generador bloquea «un consultor» (cuenta de consultores) y cada variante de «sesión» sin `frases_ok`. Con 4 áreas de 3 entregables, las `incluye` desbordan «Lo que recibe»: se quitaron.

## 2026-11-10 — [propuesta] La Nota DET-057: hoja extra «Habilidades en detalle»
Ivana pidió nombrar los procesos exactos de Habilidades y el cómo (levantar, construir, testear y adoptar). Se agregó una página con `respuesta_solicitud` (después de la ruta): cuatro tarjetas de pasos en fila y una tabla de los cinco procesos con su área y 8 h. Para que quepan las dos cosas en una página se añadió al `overrides.css` un modo `.rfp-grid.n4` de cuatro columnas (por canonizar con el resto del CSS `.rfp-*`). Las 6 h no se reparten por paso en el deck.

## 2026-11-10 — [propuesta] La Nota DET-057: Habilidades de 5 procesos y cuadros de valor por servicio
Ivana aprobó la sugerencia: Habilidades pasa de 8 h a 40 h con los 5 procesos de la sección «Tareas reales» de la ficha (8 h cada uno: 2 de levantamiento y 6 de construcción, testeo y adopción) y Detección baja a 16 h (Recursos Humanos y Administración y Finanzas a 2 h, con 4 h de reserva interna). Hoja única con dos cuadros de valor, Detección y Habilidades (`inversion.partes`). Si un combo tiene Habilidades con procesos conocidos, el levantamiento de esas áreas en Detección se reduce para no duplicarlo. El programa de la hoja debe caber en 6 líneas del PDF.

## 2026-11-10 — [propuesta] Inmobiliaria Farro DET-053: cuadros de valor Etapa 1 y Etapa 2
Ivana pidió, a la izquierda de la hoja única, cuadros que representen el valor de cada etapa: se usó `inversion.partes` (pedido expreso, ver la regla de no ponerlo por iniciativa) con las etiquetas «Valor por etapa» y «Suma de las etapas». Nueve campos en el PDF; montos vacíos.

## 2026-11-10 — [propuesta] Inmobiliaria Farro DET-053: una sola hoja que muestra las dos etapas
Ivana corrigió el ajuste anterior: una sola hoja de cotización (42 h) cuyo programa lista la Etapa 1 (18 h) y la Etapa 2 (24 h). Se retiró `inversion.etapas`; PDF de 8 páginas y 7 campos. Las etapas siguen visibles en la ruta, el alcance y próximos pasos.

## 2026-11-10 — [propuesta] Inmobiliaria Farro DET-053: dos etapas con una hoja de cotización cada una
Ivana pidió dividirla en Etapa 1 y Etapa 2 por un tema de costos que no va en el deck. Corte propuesto: Etapa 1 = Fundamentos (2 h) + 2 áreas a elegir en el arranque (18 h); Etapa 2 = las otras 3 áreas (24 h); total 42 h sin cambio, con `inversion.etapas` y sin «opcional» ni «se cotiza aparte». La Etapa 1 deja logros en uso, a diferencia de cortar por levantamiento y construcción. Al regenerar hubo que usar `--actualizar-css` (CSS v3.0 a v3.1); el generador se niega a escribir sin él y el error no lleva ✗, así que filtrar la salida por ✗ lo oculta.

## 2026-11-10 — [propuesta] Clínica Santiago de León DET-056: una sola hoja de cotización
Ivana pidió una hoja única con todo el proyecto (64 h de levantamiento en 16 gerencias + 2 h de nivelación) en vez de dos opciones. Se retiró `inversion.etapas` y la 2.ª hoja desapareció (PDF de 10 páginas). La página «Dos formas de avanzar» se reformuló como «El proyecto completo, en dos fases» para no contradecir la hoja única; queda por confirmar si se conserva.

## 2026-11-09 — [propuesta] Fiat CAI-081: ChatGPT junto a Claude como herramienta predilecta
Ivana pidió nombrar también ChatGPT. Se cambió en portada (titular «Claude y ChatGPT en cada gerencia…»), alcance, método, retorno, inversión y contenido programático; la solución reutilizable se dice «solución» (en Claude una skill, en ChatGPT un GPT personalizado). El valor de lista de ChatGPT no se verificó: la tarjeta de licencias lo remite al proveedor (máx. 2 tarjetas). El PDF cambió de nombre; alcance, horas y valor no cambian.

## 2026-11-09 — [propuesta] Fiat CAI-081: sección «Contenido programático» (4 páginas)
El cliente pidió el contenido de los módulos sin cambiar alcance, horas ni valor. Se usó la opción `respuesta_solicitud` (eyebrow «Contenido programático», `despues_de: entregables`): nivelación de 8 h (6 + 2 de levantamiento) en tabla con duraciones, cómo se construye cada entregable de 4 h, un ejemplo posible por gerencia y Mercadeo con LinkedIn; el deck pasó de 8 a 12 páginas. El CSS `.rfp-*` sigue por canonizar: se copió de `superfina-cai092/overrides.css` más un ajuste de tamaños para tabla y tres tarjetas. Se regeneró con `--actualizar-css`, así que la hoja de inversión ahora lleva REF y la leyenda de pago. Se pidió «acceso seguro desde Venezuela»: el bloque dice «licencias, acceso y datos», sin Venezuela ni VPN.

## 2026-11-09 — [propuesta] La Nota DET-057: Detección y Habilidades en cinco áreas
Propuesta nueva desde la ficha y la transcripción de la reunión con Manuel Balza (la transcripción llega cortada). Detección compacta con el rótulo «Servicio de Detección y Habilidades» (como Andrómeda y Cinex con Políticas): 5 áreas (Recursos Humanos, Administración y Finanzas, Operaciones, Calidad, Distribuidora y Logística) a 4 h = 20 h, 2 h de nivelación y, por pedido de Ivana, 8 h de Habilidades (4 con Recursos Humanos y 4 con Administración y Finanzas) como sexta etapa antes del Informe Final. Mercadeo fuera, impacto «operación», sin facilidad de pago, REF y recuadro rojo; PDF de 8 páginas en Borrador. No se nombran el fraude ni los demás clientes que Verónica citó en la reunión. Pendientes: si las 4 h son por área, personas en Fundamentals (crítico para cotizar), cargos de Manuel y Pedro.

## 2026-11-09 — [propuesta] Superfina CAI-092: compra automatizada sobre Estelar y Vilches
Propuesta nueva desde la especificación de Ivana y la tabla de 42 h (26 de construcción en línea, 8 de testeo y 8 de adopción presenciales). Seis entregables en dos partes del proceso (Conexiones: TI, Estelar, Vilches; Proceso de compra: proyecto del comprador y manual, tareas programadas, Skills) con construcción, testeo y adopción por entregable (el reparto entre piezas es mío, los totales de Ivana). Su texto nombraba a Fasto, otro cliente: se aplicó la regla y Ivana eligió no nombrarlo («otras empresas del grupo»); también quedó fuera Polar. Ivana pidió dejar «VPN estable» como requisito del cliente: va sin riesgo ni promesa de acceso. Requisitos y hoja de ruta posterior sin valor en dos páginas `respuesta_solicitud` tras el retorno. En «precio» el generador bloqueó la frase «sin precio»: «sin valor». El `overrides.css` copiado de Mercosur trajo tarjetas de entregables grandes que desbordaron con el cuadro de Impacto: se quitaron.

## 2026-11-09 — [propuesta] Juan Van Heel CAI-091: nivelación en Gemini modular
Propuesta nueva con la ficha de Flavia y sus notas. El cliente pide dos proyectos por separado; esta es la nivelación en Gemini para unas 21 personas de varias áreas (en vivo, presencial en Caracas y en línea, sin videos grabados). Ivana eligió 12 h (base común 4 h + segundo nivel por función 8 h), enfoque de impacto «operación», valor por módulo (`inversion.partes`) y educación sin alianza. Segunda propuesta con el cuadro de Impacto grande, REF y leyenda de pago desde el origen. El generador bloqueó «sesión» («en sesión») en tres láminas: se dijo «en vivo». El agente de WhatsApp queda como propuesta aparte.

## 2026-11-09 — [propuesta] Clínica Santiago de León DET-056: se suma la Gerencia de Mercadeo
Ivana avisó que a la DET-056 le faltaba Mercadeo. Se sumó como la gerencia 16 en la segunda fase: levantamiento global 60 → 64 h, segunda fase 24 → 28 h (7 gerencias), primera fase intacta (36 h), proyecto completo 64 h; la primera fase queda en 56 % de las horas. Con 16 áreas la lámina de alcance se pasaba 14,6 px: celdas de área más bajas en el `overrides.css`. Al regenerar con el generador nuevo, el REF y la leyenda salieron sin posición porque el CSS congelado de la propuesta era el anterior: se subió el CSS a v3.1 para que el generador exija `--actualizar-css` con cualquier propuesta antigua (guardia ya probada con una copia de Mercosur). DET-056 quedó con el cuadro de REF y la leyenda de pago, sin cuadro de Impacto (aviso del generador: no se le preguntó el enfoque).

## 2026-11-09 — [propuesta] Inmobiliaria Farro DET-053 pasa de Detección a Habilidades con levantamiento
Ivana pidió, por ser una empresa muy pequeña (4 a 5 personas), proponer Habilidades con levantamiento de información en lugar de la Detección estándar: levantamiento de 2 h y construcción de logros por área; al ver 50 h dijo que era mucho y fijó levantamiento 2 h, fundamentos 2 h y construcción 6 h. Se leyó como 2 h de levantamiento y 6 h de construcción por cada una de las 5 áreas más 2 h de Fundamentos una sola vez (42 h). Patrón: el levantamiento como solución de 2 h por área (fase 2) y los logros construidos, testeados y adoptados en la fase 3, tomado de Mercosur CAI-049 y Columna Activa CAI-084. Se conservó el código DET-053 y `meta.json` pasó a habilidades. Primera propuesta con el cuadro de Impacto (enfoque «reenfoque», que Ivana eligió) y REF con la leyenda de pago. Tres fases en la ruta exigen no usar `fases[].medida` (la cabecera no cabe).

## 2026-11-09 — [sistema] Cuadro «Impacto» en «Lo que se llevan», REF y leyenda de pago en la inversión
Pedido de Ventas (comentario sobre el requerimiento de Canguro, pasado por Ivana): estandarizar en toda propuesta (a) un cuadro explícito de **Impacto** en la lámina de entregables, para que el cliente vea que compra un resultado operativo y no solo metodología o documentos, y (b) el signo **REF** y la leyenda «Pago en Divisas o Bolívares a Tasa BCV del Euro» bajo el precio, para evitar malentendidos en la cobranza. Ivana respondió: el enfoque del impacto (reenfoque de tareas, menos posiciones u otro) **se le pregunta en cada propuesta** porque a veces el impacto no es la nómina; REF en las tres cifras; **solo propuestas nuevas** (los Borradores actuales no se regeneran).
Hecho: `entregables.impacto {texto, enfoque, titulo?}` (franja bajo el titular, Habilidades y Detección; bloquea cifras, estudios, compromiso y lenguaje de personas según el enfoque; `posiciones` exige `retorno.posiciones` + aval; avisa si falta; `programa.md` lo registra) · REF en la hoja estándar (signos fijos, «−REF» en el descuento, leyenda bajo el total), en la de paquetes y en la de desglose (etiquetas y tooltips en REF), con `inversion.sin_ref` para apagarlo · CSS canónico, plantillas anotadas y ejemplos (DUSA con `compacto`, G-MAX) actualizados · documentado en CLAUDE.md §3, §4.21 y §10, `habilidades-compacto.md` (§4a punto 10, §6, claves opcionales, historial v3.1), `deteccion-compacto.md` y `politicas-comerciales.md`. También documentadas `inversion.etapas`, `validez_dias`/`validez_hasta` y el límite de 16 áreas de Detección.
**Ajuste del mismo día (Ivana, tras ver el ejemplo):** el Impacto era muy pequeño y debía tener protagonismo; el pago debía verse en rojo. Ahora el cuadro es grande (amarillo pleno, texto negro 16 px; baja solo a franja delgada si el catálogo no deja espacio; en Detección siempre grande con tarjetas más bajas) y la leyenda de pago va en un recuadro rojo bajo el total (la validez, los términos y la garantía bajan para dejarle sitio; en paquetes y desglose es una píldora roja). Propuesta de ejemplo: `clientes/propuestas/ejemplo-impacto-ref/` (Borrador, ficticia).
Pendiente: `datos.ejemplo-dusa.json` ya fallaba antes (tokens `{n_f1}` contra la regla de no contar entregables del 20/10); la facilidad de pago no lleva REF todavía (no se pidió).

## 2026-11-06 — [propuesta] Clínica Santiago de León: DET-056 y DET-056B unificadas, con dos opciones en la cotización
Ivana pidió no presentar dos propuestas para un mismo diagnóstico y mostrar en la misma cotización el proyecto completo y una primera fase. Se usó `inversion.etapas` (dos hojas alternativas) también en Detección, que la spec dice no soportar: funcionó. Cambios de generador: límite de áreas de Detección de 14 a 16. Proyecto completo 60 h (15 gerencias) y primera fase 36 h (foco administrativo): 60 %, no la mitad, por respetar el foco de la ficha. Una página de decisión («Dos formas de avanzar») acompaña a las hojas. Pendiente documentar en `plantillas/deteccion-compacto.md` (requiere confirmar, es estructural).

## 2026-11-06 — [propuesta] Columna Activa CAI-084 llevada a 16 h
Ivana pidió bajar de 24 h a 16 h y se le propusieron dos opciones; eligió la A: se mantienen las dos líneas (YouTube y academia) recortando cada una (revisión del canal integrada al mapa, edición 4 h, mapa 2 h, módulos 2 h). Al recortar hay que revisar los textos que mencionaban lo quitado (fases, hitos, área de fundamentos, entregables transversales) y los avisos de repetición del generador.

## 2026-11-06 — [propuesta] Clínica Santiago de León DET-056B: solo el foco administrativo
Propuesta B pedida por Ivana con únicamente el foco administrativo recomendado en la ficha (9 áreas, 36 h + 2 h de nivelación), como puerta de entrada defendible ante la Junta. Al ser una instrucción expresa de Ivana, aquí sí se usó el foco de la ficha como estructura (en la DET-056 quedó solo como guía, §4.22). `ruta_completa` admite como máximo 3 tarjetas: «ampliar a las demás gerencias» va en «fuera de alcance». Código con letra (DET-056B): el generador avisa de formato inusual pero funciona.

## 2026-11-06 — [propuesta] Clínica Santiago de León DET-056: gana la matriz con gobernanza por escrito
Detección transversal (14 gerencias, 56 h + 2 h de nivelación; sin pago) para entrar en la matriz de comparación del cliente sin que Intezia esté presente. La diferencia frente a los especialistas en adiestramiento (diagnóstico con gobernanza) va en una página propia «Gobernanza de IA» (opción `respuesta_solicitud`, con el CSS de otra propuesta), sin nombrar competidores ni proveedores y sin prometer acceso a herramientas desde Venezuela; la restricción se atiende evaluando cada herramienta por su disponibilidad y términos de servicio. Con 14 áreas se quitaron las píldoras de direcciones para que la lámina de alcance cupiera (CSS `.det-areas.many` copiado de Simple TV). Alerta: ya existía la DET-027 de la misma clínica.

## 2026-11-06 — [propuesta] Columna Activa CAI-084: YouTube y academia de fisioterapia
Ivana pidió una propuesta más llamativa: Intezia ayuda a editar los dos primeros videos (que son también los dos primeros módulos), a crear miniaturas, etiquetas y posicionamiento, y enseña a generar con IA una academia con los videos ya grabados, con horas, resultado tangible final y el tiempo estimado para completarla. 24 h en tres áreas (fundamentos, YouTube, academia); herramienta sin nombrar; los textos de la web quedan para una etapa siguiente. Decir «Intezia ayuda a editar» en lugar de «el consultor» (sin conteo de consultores, §4.23).

## 2026-11-06 — [propuesta] Pago Directo DET-054 ajustada: Tecnología fuera de la auditoría
Ivana: Tecnología no se audita (no es área central y son los más avanzados); se suma al final para ver el informe, tener contexto, conectarlo con la estrategia y dejarlo documentado. La Detección queda en Finanzas y Operaciones (2 áreas a 4 h = 8 h de levantamiento global + 2 h de nivelación), sin facilidad de pago. Por defecto el generador no sincroniza supuestos y pendientes en el `brief.md`: se reescribieron a mano.

## 2026-11-06 — [propuesta] CrediYA DET-055 y CAI-090 (familia Yacoub): dos carpetas, una cuenta
Detección compacta en 3 áreas para que el CEO la presente a su junta (12 h de levantamiento en global y 2 h de nivelación; el porqué de arrancar por Detección va en el alcance y en «Para qué»), y Habilidades personal de 8 h para hasta 3 personas de la familia con Claude. Antecedente del CEO (CAP-048, 100 % de retención y 5/5 con 2 participantes) no se cita por n=2. Para dos jornadas de 4 h se usó «jornadas» (excepción a §4.23); el CSS de `destacados` y de tarjetas grandes de entregables viene de otros `overrides.css`.

## 2026-11-06 — [propuesta] Mercosur CAI-049 rehecha como fase 1 (y opción `validez_hasta` del generador)
La clienta retoma en 2027: fase 1 con Operaciones (4) y Cumplimiento (9), mapeo inicial de 2 h y construcción de 8 h con Copilot por equipo (20 h), más una página «Fases siguientes» sin montos (página genérica `respuesta_solicitud`). Fechas pedidas por Ivana: arranque tentativo hasta mediados de febrero de 2027. Generador: nueva clave `inversion.validez_hasta` («31 de enero de 2027») que cambia la vigencia de 30 días por una fecha; por documentar en `plantillas/habilidades-compacto.md` (pendiente de confirmar, es estructural). CSS de las páginas rfp copiado al `overrides.css` (por canonizar).

## 2026-11-06 — [propuesta] Pago Directo DET-054: Detección que parte de lo ya construido
Detección compacta v3 (Educación, sin alianza, asesora María Iribarren) sin ficha ni transcripción, solo el resumen de la reunión: Finanzas, Operaciones y Tecnología (3 áreas a 4 h = 12 h) y 2 h de nivelación propuestas por mí. Cliente con Quorum, Motor Quorum, Claude conectado y Wisi: el deck lo reconoce en píldoras, sustituye «Licencias» por «Plan común» en el retorno y «inversión en licencias» por «Retorno medible por proceso». Pendientes: pago, modalidad, personas por área, transcripción.

## 2026-11-05 — [preferencia] No nombrar otros clientes en las propuestas sin permiso (Ivana)
Desde la CAI-086 (Fasto pasó a «con un cliente», sin ciudad): ninguna propuesta nombra a otro cliente de Intezia salvo que Ivana lo pida. Si un nombre ayudaría, se le recuerda la regla y se le pide permiso antes. Aplica a los textos de cara al cliente; `brief.md` y `programa.md` internos pueden llevarlo.

## 2026-11-05 — [propuesta] Laboratorios FC CAI-089A y CAI-089B: dos alcances para que el cliente elija
Habilidades compacto v3 (base: Decamino CAI-051) con ficha de Verónica y transcripción: el cliente pidió Detección y Ivana decidió Habilidades con levantamiento de 2 h y 8 h de ejecución por área. A: 9 áreas (90 h); B: 4 procesos clave (40 h). Sin pago, sin herramienta nombrada, sin promesa de acceso a Claude desde Venezuela. Pendientes: códigos A/B, respuesta verificada sobre las restricciones, valores y vigencia.

## 2026-11-05 — [generador] Lámina opcional «Impacto» (gráfico de personas y horas), Canguro CAI-086
Ivana pidió un gráfico en vez de texto, «así sea una hoja más». El generador (`generar-habilidades-compacto.py`) tiene ahora la slide opcional `impacto` (después de Retorno; solo existe con `datos.json → impacto`; no en Detección): íconos de personas y barra de horas, «hoy» frente a «con el proceso», 2-3 mensajes y una nota que **debe** decir «ilustración» (el verificador la exige) porque sin datos del cliente son proporciones de ejemplo. CSS `s-imp` en el `overrides.css` de la propuesta (por canonizar, como `s-chg`). Ojo: el detector de holguras no mide esta slide; revisar a ojo la nota contra el pie. Pendiente: documentarla en `plantillas/habilidades-compacto.md` (pedir confirmación, es estructural).

## 2026-11-05 — [propuesta] Canguro CAI-086: posiciones en el retorno (pedido de Gonzalo vía Verónica)
Gonzalo pidió ver de forma visual el impacto del recorte de personal y operar con menos personas. Se usó `retorno.posiciones: true` con `aval_posiciones` (Gonzalo, 05/11/2026, mensaje de la asesora) y modo método, sin cifras de dotación, escalas ni valor de la hora, que no se tienen. La lámina de retorno muestra «Hoy / Con el proceso / Crecer con menos personas» y el tablero RE-1 mide horas, posiciones y venta. Redacción «posiciones que se reducen o no hace falta cubrir», nunca «recorte» ni «despidos». Pendiente: reconfirmar el aval por escrito y decidir si los 5 participantes leen el documento.

## 2026-11-05 — [propuesta] Canguro CAI-086: del reparto por áreas al proceso que se construye
Ivana pidió no hablar de áreas sino del proceso que se construye y cómo, según lo que se levante. El `datos.json` pasó de Logística / Datos y Pricing / Compras a un solo proceso de surtido y repatriación en tres partes (`vocabulario.area` «parte del proceso»): levantamiento y clasificación, surtido y repatriación, retorno. Horas y fases sin cambio (40 h; 16 + 24). El levantamiento aparece como lo que define el diseño final (alcance, método, ruta, hitos). Trampa: un área llamada «Base del proceso» dispara el bloqueo «proceso base» del generador.

## 2026-11-05 — [propuesta] Inmobiliaria Farro DET-053: Detección de 5 áreas para una máster de franquicia
Detección compacta v3 (base: Grupo MDT DET-043) con ficha y transcripción de Verónica Rubio (04/11/2026): 5 áreas (Administración, Gerencia, Publicidad y marketing, Gestión y Legal), 4 personas en oficina, 20 h de levantamiento más 2 h de nivelación (regla de 4 h por área), sin plan de pago (`omitir: ["pago"]`), contadora freelance fuera como posible ampliación. La propuesta deja claro que se evalúa cómo conectar la IA con OVI (su plataforma propia: MLS, CRM y sistema administrativo) con su programador, sin modificarla. Sin competidor ni caso de Mi Inmueble en el deck. Urgente: Verónica la envía el viernes 06/11 y se reúnen ese día; el competidor ya puso un monto.

## 2026-11-05 — [propuesta] Optimedical CAI-088: Cerebro Digital de 8 h para una socia-operadora
Habilidades compacto v3 con ficha de Verónica Rubio y transcripción (03/11/2026). Un Cerebro Digital con Claude y Obsidian para Marling Duc (5 personas en el equipo), 8 h dadas por Ivana (reparto mío: base 1, grafo 2, cotización con envío y seguimiento 2, catálogo de cristales 2, interfaz del equipo y mantenimiento 1), seguimiento 30-60-90, sin facilidad de pago aunque la cliente preguntó por cuotas. Base: Benjamín Simo CAI-070 (`overrides.css` copiado y ajustado para la slide 5). Quedan fuera y como tareas a explorar el ingreso administrativo y los recordatorios que corren solos. Antes de enviar: aprobación de la CCO (valor dicho de 2.300 REF frente a un piso de 2.500); nada de eso va en el deck.

## 2026-11-05 — [propuesta] Colegio Los Arcos CAI-087: formación docente de 6 h por docente
Habilidades compacto v3 para 50 docentes (grupos de hasta 25), contacto María Iribarren (directora comercial), Educación, sin alianza, sin herramienta nombrada, sin pago, con certificado: 4 módulos (tiempo del docente 2 h, material visual y dinámico 1 h, evaluar y enseñar con IA 2 h, Educación 2030 1 h), seguimiento 30-60-90 y retorno por método (encuesta breve de inicio). Duración elegida por mí (6 h frente a las 8 h del programa 2026, que no se concretó por el valor). Hecho de portada de 2024 con fuente en el banco de casos. Receta: taller con `vocabulario` módulo/entregable y `sin_horas_trabajo`. Ajuste del mismo día (Ivana): total visible de 12 h (6 por grupo, 2 grupos de 25) y contenido rediseñado en actividades que el docente construye (asistente propio, cuaderno de fuentes, tutor con preguntas guía, plan de adopción), pensadas para Gemini sin nombrarlo; no se copia el temario del programa 2026.

## 2026-11-05 — [propuesta] Canguro CAI-086 ajustada con la transcripción: 40 h, 5 personas, construir-testear-adoptar
Con la transcripción de la reunión (manda sobre las notas, §4.23): Fasto se nombra (Keiber lo contó al cliente), «Gemini» sale (Canguro ya usa Claude, Gemini, Kiro; la herramienta se define en el levantamiento), «50 personas» se retira (ambiguo), aparece la «imagen» de surtido por tienda o grupo, el siguiente paso es mapear las demás áreas (no Políticas) y el manual cubre de la compra al centro de distribución y la tienda. Ivana pidió después: 5 personas de Canguro y construir el producto, así que las horas suben de 32 a 40 con C/T/A por solución (21/9/10) y «Cómo trabajamos» pasa a Levantamos, Construimos, Testeamos y Adoptamos (metodología de Habilidades). «10 de 1000» se leyó como «10 de cada 1.000» (≈190 de 19.000): por confirmar.

## 2026-11-05 — [propuesta] Canguro CAI-086: cadena de suministro (repatriación y surtido)
Habilidades compacto v3 para Canguro (Verónica Rubio, Educación, sin alianza, sin pago): 5 soluciones en Logística, Datos y Pricing y Compras (manual y flujo ideal, clasificación de tiendas por metraje y venta, surtido de productos clave, repatriación sugerida, tablero de retorno), 32 h con el equipo (reparto mío, «propón tú»), en el entorno Google del cliente (BigQuery, Apps Script, Gemini). Sin ficha ni transcripción en el repositorio: el insumo fueron las notas de la reunión. Fasto se cita sin nombre; «10 de ~1.000 productos» frente a ~19.000 activos por confirmar. Sin IA TechDay ni plazos de aprobación en el deck.

## 2026-11-04 — [propuesta + generador] Viva CAI-079: valor «Incluido», descuento a 60 días y pago 50/50
Hoja de inversión: el acompañamiento 30-60-90 muestra «Incluido» sin monto (nueva clave `valor` en `inversion.desglose.filas`: texto fijo en lugar del campo editable y fuera del subtotal; CSS `.dsg-incl` en el overrides de Viva, por canonizar); el descuento vale 60 días (`descuento_validez_dias`) y la nota dice que solo aplica al programa completo; pago 50 % al arrancar y 50 % a mitad de la Fase I, en bolívares a la tasa del BCV. El tiempo promedio de adopción (4.7) no existe en el repositorio: pendiente de datos de Ivana.

## 2026-11-04 — [cliente:medica-campestre] Dashboard de Impacto CAP-075 (6 slides, Edu-Trace de 2 respuestas)
`clientes/dashboards/medica-campestre/` (clon del deck de Fasto): índice 5.0 (4.98), conocimiento 3 de 3 con la clave 1-B, 2-C, 3-D confirmada por Ivana, Edu-Pulse 4.9, 5, 4.9, 5, 4.9, contacto María Iribarren (directora comercial). Sin slide de «Resultados reales» (el formulario no trae «ya aplico» ni minutos antes y ahora), sin cantidad de personas, horas del servicio, cotización ni licencias, y todo rotulado como referencial (piloto de grupo reducido). Pendiente: el programa tuvo 6 sesiones y se dictaron 5 promedios. Cálculos en `calculos.md`.

## 2026-11-04 — [propuesta] DUSA CAI-059A: etapa piloto de 42 h con horas visibles
Etapa de la CAI-059 (opción 3 del piloto + instalación de dos agentes ya construidos): 3 soluciones nuevas, 2 agentes instalados, 4 áreas, 42 h, medición antes y después, garantía 30-60-90, sin pago. Ivana pidió horas por solución (construcción/testeo/adopción) y por etapa (2 en línea, 27 y 13 presenciales): se usó `sin_horas_trabajo: true` con la medida de cada fase escrita a mano y las horas por solución en el texto de las celdas de la ruta (el generador calcula 38 h y 4 h y no permite más de 3 frentes). Lectura propia: las 2 h de preparación salen de las 29 h de construcción y testeo. Ivana pidió 3 o 4 páginas: el compacto tiene 8 láminas. Código y «30 bases» sin área por confirmar.

## 2026-11-04 — [propuesta + generador] Simple TV DET-052: Detección y Políticas en 14 áreas
Propuesta de Detección y Políticas en un solo PDF (formato de Detección, `servicio_rotulo`, como Andrómeda DET-016): 14 áreas de ALL-002, 56 h de levantamiento (4 h por área, sin nivelación), revisión de la política vigente en la reunión de arranque, ruta Detección y Políticas, Habilidades (módulo de ética) e Innovación, y cifras de otras Detecciones sin nombrar empresas en el retorno (240 a 24 min, 8 a 2 h, 2 a 1 h, 78 procesos en 11 áreas, 436 h estimadas). Generador: `deteccion.areas` sube de 8 a 14 (clase `.det-areas.many` si hay más de 8; CSS de 3 columnas en el `overrides.css` de la propuesta, por canonizar; falta actualizar `plantillas/deteccion-compacto.md`, que dice 1 a 8). Dos cajas de valor (Detección y Políticas) y suma.

## 2026-11-04 — [propuesta] Proimca CAI-083: hoja de inversión desglosada por área
Ivana pidió desglosar el valor de Habilidades por área para que la empresa evalúe arrancar con las 4 áreas o con 2. Se reusó `inversion.desglose` (Viva CAI-079): 4 filas (área, qué se construye, herramientas, horas 12/8/8/8, valor USD editable) y totales calculados. Trampas: el CSS de `.s-dsg` depende de la base de `.s-rfp` (sin ella el eyebrow se sale del margen) y las columnas se ajustan en `overrides.css` según el texto de cada tabla. Por canonizar junto con el resto de `.s-dsg`.

## 2026-11-04 — [propuesta] G-MAX DET-048: levantamiento por subárea (31 h) y nivelación en 2 grupos
A pedido de Ivana (propuesta de María) el levantamiento pasa de 2 h por persona (72 h) a un levantamiento por subárea con todo su equipo: 2 h para las de 1 o 2 personas, 3 h para las de 3 o 4 y 4 h para Atención al Paciente = 31 h en global (el reparto es interno, §4.22). La nivelación se ve en la ruta y en la inversión como 2 grupos de 2 h (corporativo de 25 y asistencial de 11). Arranque: «semana del 9 de noviembre, a confirmar con la dirección». «Con cada líder y su mano derecha» pasa a «con todo el equipo de cada subárea» y «Capacitación práctica» a «Construcción práctica». Ivana escribió DET-049, pero el texto era de la DET-048 (la DET-049 es OCAATVE).

## 2026-11-04 — [propuesta + generador] CAI-079 Viva: tabla de inversión con campos libres y ajustes de la solicitud
Ivana pasó 8 ajustes para la respuesta a la solicitud de Viva. Contenido: Fasto primero en referencias, cifras de adopción sin nombres, cronograma en semanas (excepción a §4.23 pedida por el cliente, con `frases_ok`), resumen con +200 empresas, desde 2022 y OpenAI Select Partner, sugerencias con impacto en la inversión, «instalar la capacidad» en vez de «formar» y retorno sin «dinero». Generador: nueva opción `inversion.desglose` (hoja con tabla de fase, concepto, área, horas y valor en blanco, con subtotal, descuento, total antes de impuestos, IVA y total con impuestos) y tokens `[[CAMPO:Nombre|Ayuda]]` en las páginas de respuesta. Los espacios en blanco (`.campo-libre`) se miden en Chrome (`scripts/medir-campos-libres.js`) y `scripts/agregar-campos-libres.py` los vuelve campos editables del PDF, con subtotal y totales calculados; `pdf-habilidades-compacto.sh` lo corre solo. También se corrigió el aviso de frases repetidas, que comparaba una página consigo misma cuando había varias del mismo tipo. El CSS de la tabla vive en el `overrides.css` de la propuesta (por canonizar) y la spec `plantillas/habilidades-compacto.md` aún no documenta las dos opciones.

## 2026-11-03 — [kickoff] El estilo del kick-off de Robin Agency pasa a ser el de todos
Ivana pidió usar en el kick-off de Génica (CAI-044) los colores del de Robin Agency y hacerlo así de ahora en adelante. La hoja (Brand Kit v2.1: pantalla clara, barra y portada negras, amarillo #FFD300, Poppins) se copió a `plantillas/kickoff-canonico/kickoff-estilo.css` y `scripts/generar-kickoff.py` la usa por defecto cuando `kickoff.json` no trae `estilo_css`; `"estilo_css": "ninguno"` deja la plantilla oscura anterior. Los kick-offs ya generados no se tocan salvo que se regeneren.

## 2026-11-03 — [propuesta] CAI-084 Columna Activa: solo textos para la web
Ivana pidió quitar los videos y el diseño: se van las áreas VD (guiones y edición de video) y DS (diseño) y queda Fundamentos + revisión del contenido + textos para la web = 12 h (antes 24 h). Cambia el título, la portada (2 hechos en vez de 4) y se quitan los clips de entrevistas y el canal de YouTube. Los guiones iban en el área de video: se quitaron con ella.

## 2026-11-03 — [propuesta] Meru CAI-085: 4 Cerebros Digitales, 22 h (2 grupales + 20 en paralelo)
Compacto v3 (`meru-cai085/`): un encuentro grupal de 2 h y encuentros paralelos de 5 h por cerebro; un área «Encuentro grupal» más 4 «Cerebro Digital N», con `vocabulario.area` = «bloque de trabajo» para que la lámina 2 no cuente «5 Cerebros». Sin nombrar a quién corresponde cada cerebro, sin pago, sin ficha ni transcripción, María como directora comercial. Evitar «sesión» (§4.23): «encuentros».

## 2026-11-03 — [propuesta] DET-051 El Palacio del Pan reducida a 3 áreas
Ivana pidió dejar solo Gerencia general, Administración y Compras y recepción: 3 áreas × 4 h = 12 h de levantamiento + 2 h de nivelación (antes 6 áreas, 24 h). Los logros de ejemplo pasan a cierre diario de caja y proyección de compras (la conciliación y el cierre mensual eran de Contabilidad y RRHH, ahora fuera). El valor puede bajar frente al anclaje «de 2.300 en adelante»: pendiente con Verónica.
**Tipos**: `[arquitectura]` `[regla]` `[catálogo]` `[precio]` `[plantilla]` `[scripts]` `[cliente:<slug>]` `[preferencia]` `[bug]`.

---

## 2026-11-03 — [cliente:columna-activa-cai084] CAI-084 Columna Activa: Habilidades de contenido (sin ficha)
Propuesta (`columna-activa-cai084/`) para la Dra. María Astrid Armas Maes desde la revisión directa de columnaactiva.com y su YouTube (sin ficha ni transcripción), enfocada por Ivana en textos para la web, guiones, edición de video y diseño; la atención al paciente quedó fuera. 24 h con el equipo, 10 entregables en 4 áreas, sin pago, sin nombrar herramienta, asesora Verónica por confirmar. Lección: el resumen de WebFetch erró varios hechos (dijo que la Dra. no aparece, que no hay formulario ni testimonios); se corrigió leyendo el HTML con curl. `meta.json` en Borrador.

## 2026-11-03 — [cliente:palacio-del-pan-det051] DET-051 El Palacio del Pan: Detección compacta en 6 áreas
Nueva propuesta (`palacio-del-pan-det051/`) desde la ficha y una transcripción incompleta (hasta el minuto 55 de 89): seis áreas de la lista «área priorizada», 24 h de levantamiento + 2 h de Fundamentos de IA, presencial, asesora Verónica, 8 slides sin facilidad de pago (por confirmar). El deck responde la objeción de adopción sin 30-60-90 (es de Habilidades) y deja explícito que Intezia no vende un sistema administrativo ni reemplaza Profit. El validador bloqueó «precio» (frases_ok) y «semana» en los datos del cliente. `meta.json` en Borrador.

## 2026-11-03 — [cliente:proimca-cai083] CAI-083 Proimca: Habilidades compacta en 4 áreas
Nueva propuesta (`proimca-cai083/`) desde la ficha y la transcripción de Verónica del 02/11: Administración y contabilidad (con talento humano), CDC, Mercadeo y Planificación técnica; 10 soluciones, 36 h con el equipo, dos fases por dependencia de datos, seguimiento 30-60-90, virtual, sin facilidad de pago (criterio de Ivana en OCAATVE y Suri; por confirmar). Herramienta supuesta: Gemini en Google Workspace. Damaris descartó Detección: va directo a Habilidades y Políticas e Innovación quedan como siguiente paso. `meta.json` en Borrador.

## 2026-11-03 — [cliente:suri-import-det050] DET-050 Suri Import: Detección compacta en 7 áreas
Nueva propuesta (`suri-import-det050/`) desde la ficha y la transcripción de Verónica del 02/11: siete áreas como las nombra el cliente, 28 h de levantamiento + 2 h de Fundamentos de IA (15 a 20 personas), modalidad mixta, asesora Verónica, 8 slides, sin facilidad de pago (Ivana). Con 7 áreas la slide 2 quedó a 1,7 px del pie: se resolvió con 3 píldoras de «qué miramos» en vez de 5. Reunión de presentación el miércoles 04/11 a las 2:00 p. m. `meta.json` en Borrador.

## 2026-11-03 — [cliente:ocaatve-det049] DET-049 OCAATVE: Detección compacta en 4 áreas
Nueva propuesta (`ocaatve-det049/`) desde la ficha y la transcripción de Verónica del 02/11: Legal, Administrativa contable, Tesorería y Gerencia operacional; 16 h de levantamiento + 2 h de Fundamentos de IA (unas 17 personas), presencial en Caracas, sin facilidad de pago (8 slides, `omitir: ["pago"]`). Asesora Verónica Rubio (se indicó María y Ivana lo corrigió). El NDA que exige Eduardo Calcaño va en «Cómo trabajamos» y en el primer paso. Pendiente confirmar división, alianza y si los 5-6 subgrupos de finanzas cuentan como áreas. `meta.json` en Borrador (el wrapper lo deja en Enviada).

## 2026-11-02 — [cliente:gimnasio-balance] Kick-off de Balance actualizado con la tabla de Ivana
Sesiones de Reels y Mercado por semana (9 y 16 de noviembre), cierre hacia el 20, Premium con fecha; se regeneró `kickoff.html` y se sacó «Kickoff Gimnasio Balance.pdf» (cliente, 1 página) con Chrome headless sobre `#pdf-cliente`. Límite: el generador no muestra «semana del 9» en la columna de fecha.

## 2026-11-02 — [cliente:futve-cai053] Kick-off de la CAI-053 FUTVE
Kick-off v2 generado (`kickoff.html`, estilo Brand Kit v2.1 vía `kickoff-estilo.css` copiado de DET-033, `sin_checklist`): tres sesiones presenciales de 2 h (Base, Grafo, Uso) con la Presidencia, **sin fechas** (Ivana no las dio), seguimiento 30-60-90 como etapa 5 sin agendar. Líder e Ivana como contacto de dudas copiados de DET-033, por confirmar.

## 2026-11-02 — [cliente:g-max-det048] DET-048 G-MAX: 36 personas, 72 h y calendario con fechas
Nueva propuesta de Detección para G-MAX (`g-max-det048/`, la DET-024 no se toca) a partir del correo de María Iribarren con la lista definitiva de 36 personas (incluidas las asistenciales). Compacto de Detección, 8 slides, Educación, sin alianza, sin facilidad de pago, Fundamentos de IA de regalo y reunión de arranque de 30 min sin cargo (Ivana; María decía 1 h). **72 h de levantamiento = 2 h por persona** (Operaciones 36, Tecnología 12, RR. HH. 2, Dirección Médica 22; reparto interno). 4 áreas (RR. HH. como cuarta; María escribió «4 áreas» pero su lista muestra 3 encabezados y Tecnología (6) suma 7 con RR. HH.). **Calendario con fechas por etapa** (excepción a §4.23 pedida por Ivana): arranque 9/11, nivelación 10-13/11, levantamiento 16/11-4/12, priorización 7-11/12 e Informe Final hasta el 15/12; las intermedias son mías. Expectativa de la contacta («la capacitación correspondiente a sus áreas») aclarada: Detección = levantamiento, logros y fundamentos; construcción práctica = Habilidades. Etiqueta de contacto «directora comercial». Pendiente: confirmar 72 h, fechas intermedias y regalo de Fundamentos.

## 2026-11-03 — [cliente:zoom-cai082] CAI-082 Zoom: construcción de un servidor MCP junto al equipo de TI (compacto v3, 8 slides)
Pedido de Ivana con el plan piloto de monitoreo v2 y los correos de María con Zoom; tras mi pregunta de alcance (cancelada) dijo «solo coloca la parte del MCP». Es la sección 07 del plan: prueba de concepto en pruebas con tres consultas (tarifas, tracking, estatus) y una creación de guías (solo en pruebas, confirmación previa, sin duplicados), bot de prueba (Grok Bot, sin nombrarlo como tal en el deck) y documentación para que TI agregue servicios; 40 h (reparto mío: diseño 6, consultas 14, creación 8, bot 4, documentación 5, traspaso 3). Defaults míos por confirmar: Educación, sin alianza, sin pago. Sin piloto de monitoreo, Collectio ni 2027 en el deck; sin semanas ni fechas. Marca Brand Kit v2.1 como INN-006 (override + sed del amarillo en el CSS copiado). El generador pidió retorno (criterio de Ventas): modo método. Por confirmar: si las 40 h son horas junto a TI o internas de Intezia (el plan las llama esfuerzo estimado).

## 2026-11-03 — [cliente:meru] CAP-056 Meru rehecha al compacto v3 (de 16 a 8 slides)
Pedido de Ivana: llevar CAP-056 al formato nuevo. Deck canónico (enviado el 12/06/2026) archivado en `_anterior-16-slides/`; `datos.json` nuevo con la receta de capacitación por etapas: 6 módulos / 12 h, dos entregables de 1 h por módulo, 3 fases (Fundamentos, Casos reales, Autonomía), sin sesiones ni semanas. El diseño curricular sigue en `programa-curricular.md`. **Sin VPN, Venezuela ni riesgo de acceso** (regla de Ivana): el programa vendido incluía «Acceso estable con VPN» y recursos de VPN; el módulo I queda como entorno técnico. Se añadió seguimiento 30-60-90, retorno en modo método y hoja de inversión sin pago; se quitaron Impacto con estudios y Equipo facilitador; contacto María Iribarren como directora comercial. `meta.json` en «En corrección». Por confirmar: que el cliente no espera la VPN, si se reenvía a Meru, división y alianza.
Segundo pedido de Ivana (mismo día): actualizar el contenido a lo vigente, **«las 6 sesiones deben tener Fundamentals y hacer uso de Skills, Projects, Artifacts y conectores»**. Se reordenaron los 6 módulos: I y II Claude Fundamentals (entorno, modelos, prompts, Projects y Artifacts), III Skills, IV conectores, V cobranza y conciliación y VI reportes y plan de adopción, aplicando todo a las tareas reales. El deck sigue sin mostrar sesiones (§4.23): el detalle por sesión (6 de 2 h) vive en `programa-curricular.md`, reescrito sin VPN. Por confirmar qué conectores se muestran y si Cowork o Code entran.

## 2026-11-03 — [cliente:fiat-cai081] CAI-081 Fiat: nivelación de la alta gerencia y un entregable por gerente (compacto v3, 8 slides)
Red automotriz de 21 concesionarios, primer contacto; asesora Flavia Martínez. Ivana confirmó Educación, sin alianza, 28 h y sin pago. Nivelación estratégica en Claude 6 h (demo avanzada en vivo y bloque de licencias y acceso) + levantamiento de la tarea de cada gerente 2 h + cinco entregables de 4 h (Administración, Comercial, Mercadeo con LinkedIn, Tecnología, Recursos Humanos). La propuesta aborda a toda la gerencia, no un proyecto de LinkedIn (objeción del director general, que no va al deck). **Flavia pidió VPN corporativa desde Venezuela en el bloque de acceso; por la regla de Ivana no se menciona**: dice «cómo se accede según las condiciones del proveedor». Alcance de 6 líneas exigió compactar el CSS de `.scope-facts` en `overrides.css` (por canonizar). Por confirmar: número de gerentes, VPN, modalidad.

## 2026-11-03 — [cliente:rodienca-cai080] CAI-080 Rodienca: Habilidades de 18 h con Claude Team (compacto v3, 8 slides)
Pyme familiar de rodamientos y carretillas (3 personas); asesora Flavia Martínez. Ivana confirmó Educación, sin alianza, 18 h y sin pago. Levantamiento 4 h + nivelación en Claude 2 h + 12 h de construcción en tres procesos (cotizaciones y atención por WhatsApp y correo, reporte de ventas cada 15 días, ideas de contenido y correos), seguimiento 30-60-90 con tablero. Licencias: Claude Team por persona (USD 25 al mes, mínimo 2 puestos, 02/11/2026; con tres, USD 75) y Gemini opcional sin precio. Sin cita de la directora ni nombres; el caso de 10 a. m. a 4 p. m. va como «6 h». El mensaje de Flavia llegó cortado tras «Dos datos que hay que dejar claros»: falta el segundo. Por confirmar: país de la cliente (Claude y Venezuela) y modalidad.

## 2026-11-03 — [cliente:fasto-cai077] CAI-077 Fasto: hoja propia de Detección (9 slides)
Ivana pidió una hoja de Detección (con el Mapa de Calor y lo demás) para que se distinga de Habilidades. Se reutilizó `respuesta_solicitud` (eyebrow «Detección») con una página de 4 tarjetas: seis áreas a 4 h, logros inmediatos, Mapa de Calor e Informe Final, inversión inteligente en licencias, y una nota de que cada parte tiene su valor. Nueva clave opcional del generador `respuesta_solicitud.despues_de` (aquí `"alcance"`): ubica las páginas adicionales tras esa slide; sin ella siguen antes de la inversión. CSS `.s-rfp` copiado de Viva a `overrides.css` (por canonizar). Respaldo del generador en el scratchpad.

## 2026-11-03 — [cliente:fasto-cai077] CAI-077 Fasto: Detección en seis áreas, Habilidades intactas
Ivana dio las áreas de la Detección (Recepción, Mercadeo, Administración, Contabilidad, Cuentas por pagar y RRHH; «contabilidad» venía repetida y se tomó como una sola, supuesto mío). Quedan 6 entregables de 4 h (24 h) dentro de una línea «Detección en seis áreas», Habilidades igual (40 h), total 64 h con el equipo. Slide 5 con los beneficios de la Detección (Mapa de Calor, Informe Final y hoja de ruta, inversión inteligente en licencias, logros inmediatos) más los de Habilidades. Hoja de cotización con dos partes («Habilidades» 40 h y «Detección en seis áreas» 24 h), cada una con su caja de valor, más el total. Se eliminan las 8 h de relleno. Por confirmar: la duplicación de contabilidad y los logros inmediatos.

## 2026-11-03 — [cliente:fasto-cai077] CAI-077 Fasto: «Detección por área, 4 h por área»
Ivana pidió cambiar «levantamiento de información de las demás áreas» por «Detección por área, 4 h por área» y dejar en la hoja de cotización un recuadro para el precio. Se renombró el bloque y la solución (el levantamiento de la oficina de costo de Habilidades no cambia) y la Parte 2 de la hoja pasó a «Detección por área · 4 h por área · 8 h», con su caja de valor para Ventas. Las 8 h siguen suponiendo dos áreas (supuesto mío). PDF nuevo: «CAI-077 Habilidades en Inventario y Costos y Detección en las demás áreas de Fasto.pdf»; el anterior quedó en `_pdf-anteriores/`.

## 2026-11-03 — [cliente:supermercados-viva-cai079] CAI-079 Viva: respuesta a una solicitud de propuesta (RFP)
Viva Supercentro pidió Claude Team para 10 gerentes (Fase 0 de configuración con 2 licencias, Fase I de gerentes, Fase II de 15 personas sujeta a medición), respondiendo la sección 4 en su orden. Compacto de Habilidades de 15 slides, Educación, sin alianza, Flavia, **52 h** (4 + 2 + 4 + 42), Fase II sin cotizar, 60 días de validez, hoja de inversión estándar (el valor por parte se quitó a pedido de Ivana, 3.ª pasada); sin facilidad de pago ni la frase «no hemos trabajado con SAP» (Ivana, 03/11/2026, 2.ª pasada: 14 slides). **Generador:** nuevas opciones `respuesta_solicitud.paginas[]` (hasta 6 páginas «Respuesta a la solicitud», tarjetas numeradas o tabla de 4 columnas, entre el retorno y la inversión; CSS `.s-rfp` en el `overrides.css` del deck, por canonizar) e `inversion.validez_dias`; respaldo del generador en el scratchpad. **No se escribió** la frase pedida por Ivana de que el acceso por VPN no tiene problema y que la información oficial es «no oficial»: la política de regiones de Anthropic (03/11/2026) no lista a Venezuela y excluye el uso por personas en la región y por entidades con sede en ella. SSO sí está en Team (ayuda oficial). Pendiente: consulta a Viva hoy, referencias autorizadas, perfil de facilitadores, horas y pago.

## 2026-11-02 — [cliente:gallicol-det047] DET-047 Gallicol: Detección en las 8 áreas administrativas
Avícola de huevo para retail (Bogotá, ~160 personas, 14 administrativas); Ficha de Verónica Rubio + dos transcripciones; la directora de operaciones es el filtro y presenta al comité sin nosotros. Compacto de Detección, 8 slides, Educación, sin alianza, **sin facilidad de pago**. Ella pidió dos valores (virtual y presencial) y la variante de viáticos por cuenta del cliente: Ivana decidió **una sola propuesta con modalidad a acordar**. 32 h de levantamiento en global + 2 h de nivelación internas; arranque de 30 min. **Licencias:** tarjetas de Claude Team y ChatGPT Business (USD 25 o 20 por año, mínimo 2, al 02/11/2026), diciendo que la herramienta y la cantidad se proponen al final de la Detección; sin Copilot, sin descuento de OpenAI y sin nombrar el sistema de gestión (SIGO). Pendiente: horas, los dos escenarios de valor con Ventas, teléfono de Verónica.

## 2026-11-02 — [cliente:confiaca-det046] DET-046 Confiaca: Detección en las 8 líneas de negocio
Consultora empresarial de Maracaibo (17 personas directas, 224 clientes que no se mencionan); Ficha de Verónica Rubio + transcripción cortada hacia el minuto 58. Plantilla compacta de Detección, 8 slides, Educación, sin alianza, presencial en Maracaibo, **sin facilidad de pago** (`omitir` pago). 8 áreas con el nombre del cliente, 32 h de levantamiento en global (+1 h de arranque y 2 h de nivelación internas), al menos 3 logros inmediatos. Lo que el presidente priorizó (contable, fiscal y auditoría; recepción y carga de lo que envían los clientes) va en `supuestos` y como candidato de logro, no como frente. Sin MODA del SENIAT, aliados regionales ni reventa en el deck. El texto por defecto de «Quién construye» decía «el área de tecnología del cliente»: se cambió porque Confiaca no tiene esa área. Pendiente: confirmar horas con Verónica, teléfono de Verónica.

## 2026-11-02 — [cliente:blu-foods-det045] DET-045 Distribuidora Blu Foods: combo Detección y Habilidades
Distribuidora de quesos y embutidos en Oriente (Profit solo en Puerto La Cruz); Ficha de Flavia Martínez + su contexto, sin transcripción. Compacto v3 de 8 slides, Educación, sin alianza, **sin facilidad de pago** (`omitir: ["pago"]`), rótulo «Servicio de Detección y Habilidades», `servicio` deteccion. **24 h con el equipo**: Fundamentos con ética y gobernanza 2, levantamiento de Ventas 2 y de Cobranza 2, consultas comerciales 6, conciliación de la cobranza 6, conexión de Profit 6; arranque y seguimiento 30-60-90 aparte. Conexión de Profit «según la estructura de su base; si no, exportes» (pedido de Ivana). Licencias Claude Team estándar a valor de lista (USD 25/20, 6 puestos USD 150 al mes, al 02/11/2026). Sin fechas ni meses; sin nombrar personas, Odoo ni la IA al banco (sí se aclara que no se conecta). Pendiente: reparto de horas, teléfono de Flavia, ejemplo de consulta para la presentación.

## 2026-11-02 — [cliente:la-campirana-cai078] CAI-078 La Campirana: Cerebro Digital con Claude, catálogo y fidelización
Distribuidora de consumo masivo; contacto la directora comercial María Iribarren. Compacto v3 en Educación, sin alianza: **14 h con el equipo** (Fundamentos y armado del cerebro 2 + datos y rutina diaria 2 + catálogo web 5 + contenido y fidelización 3 + autonomía 2, subida de 1 a 2 h a pedido de Ivana), kick-off técnico de 30 min, charla de obsequio de 2 h y seguimiento de 1,5 h **fuera de las horas**. Con Claude y licencias a valor de lista (USD 25/20 al 02/11/2026), sin MCP, hoja estándar más 3 cuotas por hitos (40/40/20 propuestos). El generador bloquea una solución de 0 h: el obsequio va como viñeta de CE-1. «Precios» es concepto del cliente: `frases_ok`. Pendiente: Ivana dijo también «déjalo en 15,5», que no cuadra con las exclusiones (da 14).

## 2026-10-29 — [cliente:rg7-cai076] CAI-076 RG7 Corp: Habilidades pequeña con levantamiento previo
Franquiciado de hamburguesas en Barquisimeto, 6 personas, administración propia (Ficha de Flavia Martínez + su texto; sin transcripción). Compacto v3 de 16 h con el equipo: Fundamentos de IA 2 h, levantamiento 2 h, **arqueo de caja y cierre diario 6 h**, **inventario, consumo por receta y compras 6 h** (Ivana: «deja los dolores más fuertes y haz una propuesta más pequeña»). Nómina, proveedores, cuentas por pagar y análisis de ventas quedan como «Siguiente paso · Más procesos», junto con llevarlo a otras sedes de la marca (sin cotizar, sin nombrar a los dueños). Se nombra ChatGPT (ya la usan) abierta a recomendación; el deck dice «sistema de ventas» sin nombrar Setu Technology; no se desarrolla un sistema nuevo ni se toca el servidor central. Modalidad y participantes: «se acuerdan en la reunión de arranque» (el generador bloquea «por definir»). Trampa: «fin de semana» lo bloquea la regla de semanas; se escribió «de viernes a domingo». Educación, sin alianza, sin pago, 30-60-90. Borrador; entrega pedida para el viernes 31/10.

## 2026-10-30 — [preferencia] Ninguna presentación lleva fuentes (Ivana)
Ivana: «no pueden salir fuentes en ninguna presentación». Para las propuestas nuevas no se pone `portada.fuente` (la línea «Fuente: datos declarados por…» de la portada); el origen de una cifra se dice dentro del texto («según los datos de Estelar») y el documento fuente vive en `origen` y `fuente_insumo` de `datos.json`. **Las propuestas ya hechas no se modifican** (Ivana, 30/10/2026: «no modifiques nada, solo tenlo en cuenta para todas las demás»): RG7, MoreFit, Earthpacker y las dos de Diktherion conservan la línea hasta que ella pida otra cosa. Pendiente por decidir si el generador debe avisar o bloquear (no se tocó).

## 2026-10-30 — [cliente:fasto-cai077] CAI-077 Fasto rehecha como combo Habilidades y Detección
Corrección de Ivana: la propuesta incluye, además de Habilidades para Inventario y Costos, el **levantamiento de información de las demás áreas de Fasto** (ya no es siguiente paso), y «tiene que reflejar que es habilidades». Portada «Servicio de Habilidades y Detección» (`servicio_rotulo`), `meta_servicio: habilidades`, título «Habilidades en Inventario y Costos y levantamiento de las demás áreas de Fasto». Nueva área «Demás áreas de Fasto» (LV-1, 8 h, supuesto mío: 4 h por área y dos áreas; Ivana pidió decir «demás áreas» y no respondió cuáles ni cuántas) → **48 h** (40 h de Habilidades + 8 h de levantamiento; F1 12 h, F2 36 h). Hoja por partes: «Habilidades» 40 h y «Levantamiento» 8 h. Siguiente paso: Habilidades en las demás áreas según el levantamiento, escritura en Estelar y acompañamiento. Versión anterior de 40 h en `_pdf-anteriores/`. Trampa: con 4 líneas la slide 2 desbordaba; se acortaron `para_que`, destacados y fuera de alcance.

## 2026-10-30 — [cliente:fasto-cai077] CAI-077 Fasto: Inventario y Costos sobre la conexión con Estelar
Continuación del servicio de Habilidades para Compras (CAP-104; implementación del 5 al 23/10 con un agente conectado a Estelar en tres tiendas). Compacto v3 de 40 h con el equipo: levantamiento de la oficina de costo 4 h; recepción asistida con lectura de facturas 12 h (proyecto nuevo, Inventario y Costos); cuatro herramientas sobre la conexión actual de 6 h (alertas de fallas y stock mínimo, sugerido de distribución por sede, panel de cobertura y vencimientos, conteos priorizados y mermas). Sin Fundamentos ni levantamiento de Inventario (ya hecho el 22/10). **Hoja por partes** (pedido de Ivana): «Costos y recepción» 16 h e «Inventario» 24 h, más «Proyecto completo». Los demás subproyectos de Costos (Verónica habló de ocho), la carga de mínimos y máximos, la Detección de las demás áreas y el acompañamiento van como siguiente paso sin cotizar. Requisito: Fasto habilita la carga de datos en Estelar. Cifras de portada del cliente con su origen en el texto, sin línea de fuente. Educación, sin alianza, sin pago, 30-60-90. Borrador.

## 2026-10-30 — [cliente:robin-agency-cai064] Kick-off de Robin Agency (CAI-064)
Estructura de Ivana: 7 sesiones presenciales de 2 h en las oficinas de Robin, de 9:00 a 11:00, el 23 y 24 de noviembre, 30 de noviembre, 1, 7, 8 y 14 de diciembre (mi lectura de los meses). Sesión 1 levantamiento de casos (fase Arranque, 2 h); 2 y 3 Fundamentos de Gemini Enterprise; 4 a 6 construcción de los Gems en vivo; 7 protocolo de uso común y plan personal a 30 días (fase Gemini, 12 h): 14 h = 100 % de las horas a agendar. Hasta 4 Gems (3 de Talento Humano y 1 de Asuntos Corporativos). Seguimiento: tres encuentros de 30 minutos a 30, 60 y 90 días (no se agendan). Participan el equipo de Talento Humano y una persona de Asuntos Corporativos. Modelo nuevo: estilo Brand Kit v2.1 (`estilo_css`) y sin checklist técnico (`sin_checklist`, mi decisión por lo dicho para FUTVE; Ivana no dio checklist). Opciones nuevas de `generar-kickoff.py`: `seguimiento_texto` y la bienvenida y el paso «Kick-off» sin «marcamos lo técnico» cuando no hay checklist. Kick-off sin fecha, sin líder asignado; `cierre_medicion` por defecto (Edu-Trace).

## 2026-10-29 — [cliente:futve-det033] Kick-off de FUTVE: 5 sesiones de quick wins
Ivana: después del levantamiento vienen las sesiones de quick wins; poner 5 sin fecha. Opción nueva de `generar-kickoff.py`: `kickoff.json → grupos_extra` (`id`, `titulo`, `sesiones`, `duracion`, `despues_de`, `sub`, `chips`); el grupo nace con N sesiones «Por agendar», por defecto `sin_horas` (no cuenta para la barra del 50 %). FUTVE: grupo `qw` «Quick wins», 5 sesiones de 2 h (duración mía, por confirmar), presenciales, entre el levantamiento y el Informe Final. No suman a las 26 h de la propuesta; duda interna anotada.

## 2026-10-29 — [cliente:futve-det033] Kick-off de FUTVE al modelo nuevo: sin validaciones técnicas, fechas y estilo
Ivana: llevar el kick-off de FUTVE al modelo nuevo (como el de ESTEI), **quitar las validaciones técnicas** (el checklist) y poner fechas: 6, 9, 12, 16, 19 y 23 de noviembre, de 10:00 a 12:00, presencial. Los seis levantamientos toman esas fechas en el orden de la propuesta (mío), con 2 h cada uno; nivelación e Informe Final siguen sin fecha. **Mecanismos nuevos de `generar-kickoff.py`** (sin tocar la plantilla): `kickoff.json → sin_checklist: true` (oculta la sección, el enlace, la tarjeta de portada, el bloque de acuerdos y las tablas de los dos PDF; la bienvenida dice solo «la ruta del servicio y el calendario») y `estilo_css` (Brand Kit v2.1, `kickoff-estilo.css` copiado del de ESTEI). Duda interna anotada: el levantamiento es de 4 h por área en la propuesta y las sesiones de 10:00 a 12:00 cubren 2 h.

## 2026-10-29 — [cliente:estei-ceo-clon-digital] Kick-off de ESTEI: sesiones presenciales, fechas nuevas y estilo Brand Kit v2.1
Ivana: sesiones presenciales; el 5 y el 9 de noviembre se quedan y el resto pasa a 25 y 26 de noviembre, 2-3-4 de diciembre y 9-10-11 de diciembre (10 sesiones de 2 h, 9:00 a 11:00; CEO 4, Tecnología 3, Finanzas 3). `kickoff.json`: `modalidad: Presencial` y lugar por confirmar en las dudas. Estilo nuevo tomado de https://cod-recursos.pages.dev/ (Brand Kit v2.1: Poppins, #FFD300, #0A0A0A, #E58423, fondo humo, barra y portada negras, títulos con borde amarillo, píldoras). **Mecanismo:** `generar-kickoff.py` acepta `kickoff.json → estilo_css` (archivo en la carpeta del cliente, inyectado al final del `<head>`), sin tocar la plantilla compartida; aquí `kickoff-estilo.css` (pantalla y PDF para el cliente). Plantilla y otros kickoffs siguen con la marca anterior; canonizar el estilo requiere confirmar (archivo estructural).

## 2026-10-29 — [cliente:earthpacker-cai074] CAI-074: hoja de inversión por partes
Ivana: desglosar la cotización para que el cliente decida entre el proyecto completo o empezar por su prioridad. `inversion.partes` con dos cajas. Reparto final de Ivana («mínimo 8 h» para el agente, el resto a la otra parte; lectura mía: la parte del agente = 8 h): «Equipo, captación y video» = Fundamentos 2 h + levantamiento 2 h + captación 3 h + video 3 h = 10 h; «Agente de IA» = levantamiento 2 h + agente de WhatsApp con reglas 6 h = 8 h. Las soluciones pasan a CO-1 3 h, CO-2 6 h, CO-3 3 h (antes 4 h cada una) (el levantamiento de 4 h se reparte 2 + 2, división mía; en el resto del deck sigue siendo uno solo de 4 h); caja de la derecha «Proyecto completo». Programa con horas por parte y nota de que se puede elegir una parte. Reparto mío, por confirmar. Campos PrecioParte1/2 vacíos; con una sola parte elegida, ventas escribe el total a mano. Borrador.

## 2026-10-29 — [cliente:diktherion] CAI-073: hoja de inversión reducida a dos paquetes
Ivana: que la hoja refleje solo la cotización de un cerebro individual y la de cuatro cerebros en conjunto, sin detallar 1, 2, 3 y 4. `inversion.partes` pasa de 4 a 2 (`hoja_paquetes`, «1 cerebro individual» 6 h y «4 cerebros en conjunto» 24 h); Duración y Programa dicen «1 cerebro individual o los 4 en conjunto». Campos PaqPrecio/PaqDescuento/PaqTotal 1 y 2 vacíos. Los paquetes de 2 y 3 no se ofrecen. Borrador.

## 2026-10-29 — [cliente:farmacia-casana-cai066] CAI-066: hoja de inversión por partes
Pedido de ventas vía Ivana: que el cliente vea el valor de transformar la operativa de Ventas y Marketing, el de solo implementar el agente de IA y el del proyecto completo, en la misma hoja. `inversion.partes` con dos cajas («Ventas y Marketing» = VE-1 + MK-1 + MK-2, 10 h; «Agente de IA» = VE-2 + VE-3 + VE-4, 10 h) y `etiqueta_suma: «Proyecto completo»`; el Programa dice las horas de cada parte y las notas, que se puede elegir una parte. Campos PrecioParte1/2 vacíos; si el cliente elige una sola parte, ventas escribe el total a mano. Reparto mío (dónde cae VE-1), por confirmar. Borrador.

## 2026-10-29 — [cliente:morefit-cai075] CAI-075 MoreFit: Habilidades con levantamiento previo, sin ERP
Pyme de alimentos saludables, 9 a 10 personas, 100 % manual y sin IA (Ficha y transcripción completas del 28/10). Compacto v3 de 18 h con el equipo: Fundamentos de IA 2 h, levantamiento de las **cinco áreas** 4 h (Marketing fuera, es tercerizado) y construcción 12 h: **pedidos del canal al detalle (WhatsApp a la tienda en línea), facturación y administración, inventario**: los tres procesos principales de la ficha (Ivana, 29/10; antes había cambiado los pedidos por las órdenes de compra de aliados, y la última instrucción manda). PDF: «CAI-075 Pedidos, facturación e inventario con IA en el equipo de MoreFit». **Sin ERP**: dicho en alcance, método e inversión (la directora pidió «un sistema administrativo»). Sin herramienta nombrada; recetas, gramajes y base de aliados no se cargan. Educación, sin alianza, sin pago, seguimiento 30-60-90. `meta.json` Borrador.

## 2026-10-29 — [cliente:earthpacker-cai074] CAI-074 Earthpacker: Habilidades con levantamiento previo
Startup de turismo sostenible y voluntariado de 4 personas (Ficha y transcripción del 28/10, cortada en 52:53 de 62). Compacto v3 de 18 h con el equipo: Fundamentos de IA con Claude 2 h, levantamiento de las 4 áreas 4 h (ve si los 4 procesos engranan entre sí; Ivana: **nada de evaluar sistemas externos**, por eso no se menciona Fina Partner) y construcción 12 h (captación y registro de anfitriones, agente de atención por WhatsApp, edición de video con IA). Reglas del agente **definidas antes de construir y validadas con el equipo**; lo desarrolla el programador de la empresa. Se nombra solo Claude; el resto es «herramientas de automatización». Sin lanzamiento ni fechas en el deck. Educación, sin alianza, sin pago, seguimiento 30-60-90. Borrador.

## 2026-10-29 — [cliente:diktherion] CAI-072 y CAI-073 para Diktherion (firma jurídica)
Dos propuestas independientes, Educación, sin alianza, asesora Verónica Rubio, sin facilidad de pago. CAI-072: Habilidades de 20 h con el equipo de 8 abogados (Claude 2 h, levantamiento previo de las siete especialidades 6 h, construcción 12 h: documentación de causas, seguimiento con tablero para socios, investigación y redacción jurídica con criterio común). CAI-073: Cerebros Digitales de 6 h por socio en Claude y Obsidian, con **hoja de cotización por paquetes de 1, 2, 3 y 4 cerebros** (patrón de TA-039, solo para esta propuesta por indicación de Ivana, no es estándar). Gotcha: `inversion.hoja_paquetes` solo se detecta si `etiqueta_partes` contiene «Valor por paquete» (`agregar-campo-precio.py → paquetes_cantidad`); con otra etiqueta cae a campos `PrecioParte` y la slide sale rota. Tramo final de la transcripción sin ver (Ivana: nada relevante).

## 2026-10-29 — [cliente:farmacia-casana-cai066] CAI-066 reenfocada en un agente de ventas por WhatsApp
Ivana: enfoque = construcción conjunta de un agente conversacional de ventas por WhatsApp (lo desarrolla la persona de TI del cliente; Intezia guía, prueba y acompaña, no desarrolla); no se implementa el CRM (se recomienda Go High Level); fuera los costos de herramientas (tokens, mensajería de Meta, licencias del CRM); guardrails de récipe y automedicación. Se rehízo `datos.json` (Ventas: levantamiento 2 h, reglas del agente 2 h, agente 6 h, pruebas y adopción 2 h; Marketing igual; 20 h) y el PDF nuevo; el anterior quedó en `_pdf-anteriores/`. Reemplaza el «no se promete un agente por WhatsApp» del 27/10. Meta vuelve a Borrador.

## 2026-10-28 — [cliente:gimnasio-balance] Kick-off de Gimnasio Balance sin propuesta en el repositorio
Brief de Kick-off armado desde una tabla de 8 sesiones (8 h) y requisitos dados por Ivana, con `kickoff-datos.json` mínimo. Sin código, alianza sí (oculta), sin seguimiento. Cambios al generador: `kickoff.json → horas_por_fase` (el generador de propuestas solo admite horas enteras y aquí hay medias horas) y código vacío ya no deja «·» suelto en la cabecera. La palabra «precio» está prohibida en el kick-off: se escribió «valor del plan».

## 2026-10-28 — [cliente:estei-ceo-clon-digital] Kick-off de CAI-058 reducido a 20 h y 10 sesiones
Ivana: 8 h con el CEO y 6 h con cada uno de los otros dos directores (Tecnología y Finanzas), 10 sesiones de 2 h. Se regeneró `kickoff.html` con `kickoff-datos.json` (CEO: clon de 3 sesiones + 1 skill a elegir en el kick-off; CTO y CFO: clon de 3 sesiones) y las 10 primeras fechas de las 17 cargadas (5 a 30 de nov., 9-11, editables). La propuesta y su PDF siguen intactos. Supuestos míos: segundo director = Finanzas (antes se había dicho CCO de Ventas) y directores sin skill dentro de las 6 h.

## 2026-10-28 — [plantilla] Brief de Kick-off: modalidad por sesión (Presencial u Online)

Cada sesión del calendario del kickoff v2 lleva ahora un selector de modalidad (Presencial u Online); sale en la tabla del PDF del cliente y del brief para Ventas («Por acordar» si queda vacía) y en el `LOCATION` del `.ics`. `kickoff.json → modalidad` fija la de todas las sesiones propuestas y cada una puede traer la suya; vacío = se elige en vivo. Los títulos largos se ven completos al pasar el cursor.

## 2026-10-28 — [plantilla] Brief de Kick-off: sin fechas de seguimiento y contacto de dudas aparte

Por instrucción de Ivana, en todos los kickoffs del formato v2: el seguimiento (30-60-90) se menciona en la ruta («No se agendan hoy») pero ya no aparece como grupo de check-ins con fecha en el calendario (`generar-kickoff.py`). Nuevo `contacto_dudas` en `kickoff.json`: el contacto comercial sigue siendo el de la propuesta (Jean en ESTEI) y las dudas y preguntas van a quien se indique (Ivana, líder de proyecto), en una tarjeta aparte y en el cierre. Kickoffs ya generados: se actualizan al regenerarlos.

## 2026-10-28 — [cliente:estei-ceo-clon-digital] Kick-off de la CAI-058 con alcance de 3 cerebros (CEO, CTO y CCO)

Ivana pidió el kick-off con solo tres cerebros digitales; la propuesta (CEO + 4 directores, 50 h) no se tocó. Como `generar-kickoff.py` lee las horas y las áreas de `datos.json`, se creó `kickoff-datos.json` (copia sin Finanzas ni Marketing) y se generó con `--datos`: 34 h, 17 sesiones de 2 h propuestas con el contenido que describe la propuesta. Kick-off el vie 30/10 a las 10:00, lo lleva Ivana; arranque el mié 4/11 de 11 a 13; sesiones terminadas antes del 15/12. Checklist: licencia de Claude (equipo o individual) y accesos a las herramientas. Los títulos de sesión viven en un campo de texto de ~65 caracteres.

## 2026-10-28 — [cliente:agn-consultores-cai071] CAI-071 Habilidades comerciales para AGN, sobre la base de la DET-040

Habilidades de 18 h con el equipo (2 h Fundamentos, 4 h levantamiento comercial, 12 h de construcción en tres líneas: captación, propuestas y seguimiento, tablero de metas), sin pago, sin número de personas ni herramienta de IA (el levantamiento las sugiere), asesora Verónica. Sin insumos nuevos: las tres líneas de construcción son propuesta de Intezia, por confirmar. Recomendación dada a Ivana: nivelación y levantamiento cortos antes de construir porque se quiere resultado de corto plazo. `.scope-facts` copiado de CAI-067 (bloque base + ajuste fino) para que el alcance con tres filas no quede vacío.

## 2026-10-28 — [cliente:g-max] DET-024 versión corta: 3 áreas, 12 h de levantamiento y 2 h de nivelación
Por el correo de María (Patricia aún no cierra el número de personas), la Detección de G-MAX pasa a 3 áreas (Operaciones, Tecnología y Recursos Humanos, sin lo asistencial), estimado de 14 h (12 de levantamiento y 2 de nivelación de regalo) y reunión de arranque de 1 h sin cargo donde se definen las personas por área. Mismo formato; la versión anterior se archivó en `_anterior-4-areas-20h/`. «Sin costo» se escribe «sin cargo» por la regla de lenguaje del generador.

## 2026-10-28 — [cliente:benjamin-simo-cai070] Cerebro Digital con 5 sesiones, Claude Team para gerentes
Benjamín Simo (Flavia): un Cerebro Digital del dueño para el cierre de ventas, las cuentas por pagar y por cobrar y el mercadeo del restaurante nuevo, con 5 sesiones de 2 h (10 h) pedidas por Ivana (excepción a §4.23, frases en `frases_ok`). Gerentes y supervisores por Claude Team, con mínimo de puestos y valor de lista verificados el 28/10/2026 en la tarjeta de licencias. El deck aclara qué hace el cerebro solo y deja la Fase 2 de Flavia como etapa siguiente sin cotizar. División, duración por sesión y cantidad de gerentes por confirmar.

## 2026-10-28 — [cliente:bnc-emprendedores][scripts] TA-039: hoja de cotización por opciones (boceto de Ivana)
Ivana pidió, solo para este proyecto, una hoja con Duración y Programa arriba, Notas, y tres columnas de opción con Valor, Descuento (válido por 15 días) y Total, más Importante al final (adjuntó un boceto). Nueva opción `inversion.hoja_paquetes` en el generador, campos `Paq*` en `agregar-campo-precio.py` (Total autocalculado por opción) y chequeos propios en el verificador; el CSS está en el overrides de TA-039. No se canoniza ni se ofrece a otras propuestas salvo que Ivana lo pida.

## 2026-10-28 — [cliente:bnc-emprendedores][scripts] TA-039: sin fila de total de opción y con levantamiento previo de 1 h
Ivana pidió quitar el renglón «Total del paquete elegido» de la hoja de cotización y las celdas «Sin entregas en esta fase» de la ruta, y agregar un levantamiento previo de 1 h (no es el kick-off) para validar el contenido. `inversion.sin_suma` ahora omite esa fila: Descuento y Total suben 98 px (CSS `.s-price.sin-base` en el overrides de TA-039; rects en `agregar-campo-precio.py`). La ruta pasa a una fila con tres etapas. Por canonizar el CSS en `habilidades-compacto.css` y documentar la opción (proponer, §8).

## 2026-10-28 — [cliente:bnc-emprendedores][scripts] TA-039 con paquetes de 4, 8 y 16 cápsulas y cortesía; `inversion.sin_suma`
Ivana pidió paquetes de 4, 8 y 16 cápsulas, sin taller y con un webinar online o charla presencial de cortesía de 2 h (formato a elección del BNC). Como los paquetes son opciones y no partes, se añadió `inversion.sin_suma` al generador y a `agregar-campo-precio.py`: tarjetas «Opción N», total escrito por ventas y sin suma automática. Se corrigió además la detección de las tarjetas cuando su nombre empieza con un número. Falta documentarlo en `plantillas/habilidades-compacto.md` (proponer, §8).

## 2026-10-28 — [cliente:especialidades-dollder-cai069] Habilidades para la Gerencia de Ventas, 12 h
Dollder (Flavia; ficha sin reunión): dashboards, KPIs de ventas y reporte automatizado desde el Excel de Profit, aparte del proyecto de Gabriel y Carolina. Ventas como base con Compras e inventario como ampliación opcional, valor ajustable por participantes, y expectativa aclarada en el deck: se construye con su equipo, no se entrega un sistema hecho ni hay conexión directa con Profit. Herramienta de dashboards sin nombrar. División y número de participantes por confirmar.

## 2026-10-28 — [cliente:bnc-emprendedores] TA-039 pasa a un paquete de 4 cápsulas (1 h de video)
Ivana pidió ofrecerla por paquetes de 4 cápsulas de 15 min. Un solo paquete a elección del BNC (una área o una de cada área), taller aparte de 2 h, sin lotes ni totales de 24 cápsulas o 9 h, y hoja de inversión con valor del paquete y del taller (`inversion.partes`) más el total. Se preguntó antes de tocar nada; las respuestas fijaron el alcance.

## 2026-10-27 — [cliente:paola-burigo-cai068] Habilidades para una persona, 8 h uno a uno
Paola Burigo (Flavia; sin ficha ni transcripción): artista plástica que parte de cero. Estructura de Intezia: cinco temas (2+1+2+2+1 h) con lo práctico primero y ejemplos concretos de uso para una artista (Ivana la vio genérica en la primera versión), en lenguaje de «tú» y sin anunciar sesiones. Sin hotel, sin herramienta nombrada, sin prometer ingresos ni arte con IA, sin pago. Código, división, quién paga y modalidad por confirmar.

## 2026-10-27 — [cliente:orionis-det044] Detección base DET-044 para presentar en vivo
Orionis (Flavia): 4 áreas, 16 h de levantamiento + 2 h de Fundamentos, sin ficha ni transcripción (solo el contexto de la asesora). Se arma por áreas y con una segunda fase abierta (`foco`, `ruta_completa`, nota de inversión), cuidado de la información por Fraudes y camino de la Detección a la implementación. Código, división, modalidad y pago por confirmar; se ajusta tras la reunión presencial.

## 2026-10-27 — [cliente:clinicas-caracas-cai067] CAI-067 Habilidades del Hospital de Clínicas Caracas
Habilidades para el equipo comercial (9 personas) con estructura de Casana: Fundamentos de IA (2 módulos de 2 h) + levantamiento y construcción en atención y seguimiento de leads, campañas por correo segmentadas y mejoras de la web (12 h) = 16 h con el equipo, sin pago. Fuera de alcance: CRM, respuesta automática y envío masivo, licencias y cambios en la web. Datos de pacientes con pautas básicas; Políticas solo como siguiente paso opcional. Vocabulario `area` = «línea de trabajo» para que el panel diga «4 líneas de trabajo».

---

## 2026-10-27 — [cliente:farmacia-casana-cai066] CAI-066 Habilidades de Farmacia Casana (cuidando lo que se promete)
Primera Habilidades tras la regla de «sin horas de trabajo ni consultores». Estructura de Aqua Vista (levantamiento + construcción, seguimiento 30-60-90, sin pago) en 2 áreas y 20 h. Fuera de alcance explícito: instalar un CRM, el envío automático por WhatsApp, licencias y mensajería, y las cifras de resultado de la clienta (se miden y no se garantizan). La IA propone y una persona envía. Lámina de alcance con la opción `.scope-facts` del generador (medidas de servicio de la clienta) y su CSS copiado al `overrides.css` de la carpeta.

---

## 2026-10-27 — [cliente:dusa-operaciones-det042] Ajuste solo de esta propuesta (no es regla general)
Ivana pidió, expresamente solo para la DET-042: sin logros inmediatos en el deck y levantamiento de 2 h de información + 2 h en campo por área (24 h en 6 áreas). Se reescribieron título, portada, alcance, método, entregables y hoja de inversión en `datos.json`; el generador no cambió. Las demás Detecciones siguen con logros inmediatos y horas en global.

---

## 2026-10-27 — [cliente:grupo-mdt-det043] DET-043 Detección de Grupo MDT
Ficha + transcripción de Verónica Rubio. Compacto de Detección con `sin_horas_trabajo`, 5 áreas como las nombra la clienta, 20 h de levantamiento (4 h por área) y 2 h de Fundamentos de IA en un solo grupo de 18, presencial, sobre el entorno Google (sin Claude ni VPN), sin fuente en la portada, con «nivel de cada equipo» en el Informe Final y `retorno.destino` reescrito (el por defecto promete «automatización» y «sin sumar personal»). Código, división y pago por confirmar.

---

## 2026-10-27 — [cliente:dusa-operaciones-det042] DET-042 Detección de Operaciones de DUSA
Primera Detección tras la regla de «sin horas de trabajo ni consultores»: compacto con `sin_horas_trabajo: true`, 6 áreas por igual (María pidió 3 principales y espacios para otras 3; se resolvió con las 6 en 18 h, por confirmar), charlas de fundamentos «por grupos de áreas» sin número de charlas ni de consultores, levantamiento en planta, fuera de alcance el acceso a JD Edwards, «mejorar» y nunca «automatizar» (Wilmer). Trampa: el `retorno.destino` por defecto de Detección dice «Crecer en automatización» y «sin sumar personal»; se reescribe siempre.

---

## 2026-10-27 — [regla] Kickoff, brief y .ics solo cuando Ivana lo pide
Ivana se quejó de recibir un `.ics` con cada propuesta. Revisado: ningún script del flujo de propuestas (generador compacto, `pdf-habilidades-compacto.sh`, `generar-pdf.sh`, builder de Zoom) crea `.ics` ni llama a `generar-kickoff.py`; no hay `.ics` en el repo ni en su carpeta personal de los últimos 10 días. El `.ics` solo sale del botón «Agendar todo» del `kickoff.html`. Se escribió la regla en CLAUDE.md §12 y en memoria: el kickoff, su PDF y el `.ics` solo se hacen a pedido.

---

## 2026-10-27 — [regla] Ninguna propuesta muestra horas de trabajo ni cantidad de consultores (Ivana)
Pedido con INN-006 de Zoom y válido «para todas de ahora en adelante»: fuera «104 horas de trabajo», «total de 132 h», «preparación 8 h…» y «2 facilitadores por encuentro». Sí van las horas de encuentro con el cliente (52 h), la duración del taller y las horas de contenido. Las horas internas quedan en `programa.md`/`brief.md`. Generador: `sin_horas_trabajo: true` (ya en `datos.plantilla.json`) apaga los textos automáticos con horas (nota de la ruta, duración y programa de la hoja de inversión) y bloquea «horas de trabajo»; «N facilitadores/consultores» se bloquea siempre; sin la opción solo avisa. Escrito en CLAUDE.md §4.23 punto 4 y §4.21. Pendiente: Detección muestra horas globales de levantamiento; y los `datos.ejemplo-*.json` siguen con horas de trabajo.

---

## 2026-10-27 — [cliente:bnc-emprendedores] TA-039 sin minutos ni horas de video; «9 horas»; cápsulas por área en la lámina 3
Ivana corrigió lo anterior: el deck no menciona minutos ni horas de video por cápsula ni horas de trabajo. Dice «propuesta de 9 horas de contenido» (alcance e inversión), la cantidad de cápsulas por área y lote vive en la lámina 3 (Lote 1: 9, Lote 2: 8, Lote 3: 7) y el taller conserva sus 2 a 3 h. Alcance sin conteos por área. 9 h = tope interno (hasta 6 h de video + hasta 3 h del taller).

## 2026-10-27 — [cliente:bnc-emprendedores] TA-039 cuenta horas de video, no horas de trabajo
Ivana: la propuesta se cuenta por horas de video (cápsulas de 13 a 15 min, 24 en total = de 5 h 12 min a 6 h) más el taller asíncrono (2 a 3 h), sin mencionar las horas de trabajo de Intezia (antes 8 h por cápsula, 210 h). Total mostrado: de 7 h 12 min a 9 h. Generador: opción `sin_horas_trabajo: true` (con `fases[].medida`, `frentes[].medida`/`medida_meta`/`celdas_medida`) que sustituye las horas de la ruta por texto propio y silencia el aviso de total de horas en la hoja de inversión. Supuesto por confirmar: el taller trae contenido propio (por eso suma).

---

## 2026-10-27 — [scripts] Brief de Kick-off v2 para Detección y Habilidades (lineamientos de Keiber del 26/10)
Nuevo generador `scripts/generar-kickoff.py` + plantilla `plantillas/kickoff-canonico/kickoff-v2.template.html` + `kickoff.plantilla.json`. Lee el `datos.json` de la propuesta compacta (mismo cálculo de horas) y el `kickoff.json` propio del kick-off; escribe un `kickoff.html` autocontenido. Un solo documento: brief de 1 página para Ventas (48 h antes), pantalla de la llamada de 30 min (bienvenida, ruta, checklist técnico, calendario con barra hacia el 50 % y 60 %, cierre) y PDF para el cliente. Sesiones definidas en vivo; el checklist **lo define el usuario por propuesta** (el generador no corre sin él) y exige `--aprobada` para escribir en la carpeta del cliente. Probado con AMV, BNC y DUSA en `--salida` (sin crear kickoff en ninguna carpeta de cliente). **Pendiente de confirmación:** actualizar `plantillas/brief-kickoff.md` (ruta de Detección y flujo vigentes).

## 2026-10-27 — [regla] La hoja de cotización muestra el total de horas del proyecto (Ivana)
Pedido con AMV DET-019: la portada no lleva línea de fuente y la hoja de cotización de **toda** propuesta refleja el total de horas (14 h = 12 de levantamiento + 2 de nivelación). En Detección los textos por defecto de `inversion.duracion` y `inversion.programa` pasan de `{h_levantamiento}` a `{h_total}`; un texto propio sin el total dispara un aviso del generador. Pendiente de confirmar: actualizar `plantillas/deteccion-compacto.md` (decía que solo se muestran las horas de levantamiento).

## 2026-10-27 — [cliente:amv-tecnologia] DET-019 rehecha en el compacto de Detección tras la reunión con los socios
Pedido como «DET-016», que es Andrómeda; el contenido era de AMV (DET-019). Deck de 12 slides archivado en `_anterior-12-slides/` y la recomendación de licencias en `_complementarios/` (el script del PDF mueve todo PDF de la raíz). Tres áreas con las palabras del cliente y Servicio Técnico condensado en Logística; 12 h de levantamiento + 2 h de Fundamentals (solo se muestran las 12); sin calendario, sin Valencia, sin facilidad de pago, licencias solo «se recomiendan durante el proceso», ruta Detección y Habilidades, ejemplos de otras empresas (240 a 24 min, 8 a 2 h, 2 a 1 h) como referencia sin nombrarlas en la caja de valor inmediato. «Precios de importación» va en `frases_ok` (palabra del cliente). `meta.json` quedó en Enviada con la fecha original (el wrapper respeta lo manual): si aún no se envía la nueva versión, ponerlo a mano en «En corrección».

## 2026-10-27 — [cliente:zoom-inn006] INN-006 con 26 encuentros: 21 más 5 de recuperación
El equipo señaló que la propuesta mostraba 21 encuentros sin el rango extra para quienes no asistan. `opcion_final()` ahora calcula 26 encuentros (510/25 = 21 grupos más 5 grupos extra por si acaso, texto del equipo: «cotizar 26 grupos de hasta 25 personas… 52 horas de sesión»): 52 h de encuentro, 132 h de trabajo, 12 antes de diciembre, 9 en enero y febrero y 5 de recuperación hasta el 10 de febrero. El calendario, la ruta, la inversión y las cuotas se recalculan solos; la fila de recuperación se ve en el calendario con su propio nombre.

## 2026-10-27 — [cliente:bnc-emprendedores] TA-039 Crece con BNC: producción de contenido en el compacto, con partes y sin conteo de cápsulas
Primera propuesta de **producción de contenido** (cápsulas en video con guía descargable + taller online asíncrono) con el compacto v3: cada cápsula es una solución de 8 h, el taller es un bloque propio (`vocabulario.area` «bloque» para que no diga «7 áreas»), los lotes son las fases, `seguimiento.tipo: ninguno` + `sin_garantia`, `omitir: ["pago"]` e `inversion.partes` (cápsulas cortas y taller online) por indicación expresa de Ivana. Reglas aplicadas: sin conteo de cápsulas en las láminas, sin fechas ni calendario, sin nombres, sin herramientas salvo la edición de video con Claude, «taller online asíncrono» y nunca «curso» (CU- exige acreditación con un aliado). Anexo del webinar y alianza de marca van en `ruta.siguiente_etapa` y en el brief. Los temas de las 24 cápsulas son propuesta de Intezia, por confirmar con el BNC. Ivana pidió después quitar de la propuesta la fuente de la portada, el texto bajo el taller, la nota de la ruta y el bloque del webinar y la alianza de marca (siguen solo en el brief). Para ocultar la nota de la ruta se añadió una opción al generador: `ruta.nota: ""` (cadena vacía) la oculta; sin la clave sigue el texto por defecto; los seis ejemplos generan idéntico. **Pendiente de documentar en `plantillas/habilidades-compacto.md` §5 (confirmar antes de tocar `plantillas/`).**

## 2026-10-26 — [plantilla] Todo dashboard se entrega en el formato del ejemplo (7 slides) más un video con el kit de Zía
Decisión del usuario: el dashboard de `encuestas-v2/dashboard-ejemplo/` (Edu-Pulse + Edu-Trace, 7 slides) **reemplaza** al deck de 10 slides de `apb-group/` y deja sin efecto el «deck de 11 slides» de la entrada de abajo; cada dashboard sale además con un video vertical de unos 20 s hecho con el kit de Zía. Cambios: `plantillas/dashboard-edutrace.md` (§2b fuentes, §3b índice 1-5, §5 con las 7 slides, §5.3 formato anterior, §7), `plantillas/generar-dashboard.md` (§0, §3, §4 con la receta de Chrome, §6), `CLAUDE.md` (§11, §5 y §7), `.gitignore` (voz e intermedios del video) y dos piezas nuevas: `plantillas/video-dashboard.md` (guion, reglas de marca, flujo y checklist) y `plantillas/kit-zia/` (copia de la skill `zia-videos`, 6 MB, con el manual de Zía v1.1). Reglas del manual que condicionan el video: Zía solo en video animado e Instagram, nunca dentro del PDF; voz de narrador (la de Zía solo en videos internos); sin «capacitar», «formar», «curso» ni «taller»; el uso para clientes lo aprueba Jean. Pendiente: (1) procesador de datos de Edu-Pulse + Edu-Trace v0.2, hoy inexistente (el ejemplo se armó a mano con datos simulados; `edutrace-procesar.py` y `generar-dashboard.sh` siguen siendo del formato anterior); (2) aprobación de Jean para enviar videos a clientes; (3) la slide 04 para Detección, Políticas e Innovación (la conducta en el ejercicio es de Habilidades); (4) el contenido de la carpeta de Drive «Kit de Zía para directores» no pudo revisarse (el conector la devolvió vacía): la copia sale de la skill instalada; (5) el repositorio es público: el kit (marca y personaje de Zía, aún sin registro legal) y `apb-group/` quedan expuestos si se hace push.

## 2026-10-26 — [plantilla] Dashboard de Impacto: la portada dice qué evalúan Edu-Pulse y Edu-Trace y el deck cierra con la recomendación de Intezia
Corrección de dirección sobre el dashboard de ejemplo (`encuestas-v2/dashboard-ejemplo/`, ahora 7 slides): la portada lleva un bloque con lo que evalúa cada instrumento (Edu-Pulse: progreso del grupo en cada sesión; Edu-Trace: conocimiento medido, uso real y tiempo ahorrado declarados, experiencia) y una slide final «Recomendación de Intezia» con 3 pasos en orden, apoyados en los próximos pasos y sin cifras nuevas. Se llevó a `plantillas/dashboard-edutrace.md` (§5, §5.1 y §5.2): el deck pasa de 10 a 11 slides, con la recomendación antes del Cierre; grafía «Edu-Pulse» y «Edu-Trace» con guion. No retroactivo: `apb-group/` y los dashboards entregados no se tocan. Con confirmación del usuario se corrigió también «10 slides» en `CLAUDE.md §11` (paso 4) y en `plantillas/generar-dashboard.md §3`: el piloto `apb-group/` tiene 10; el deck nuevo, 11.

## 2026-10-26 — [cliente:simple-tv-cai045] Roadmap visual de 2 páginas para el comité de Simple TV (Brand Kit v2.1)
`simple-tv-cai045/roadmap/` (builder `_construir.py`, PDF «CAI-045 Roadmap Simple TV.pdf»): pág. 1 escenario A (una sesión semanal por grupo, IT lun, Corp. A mar, Ing. mié, Corp. B jue, 3 a 6 p. m.), pág. 2 escenario B (dos por semana; IT e Ingeniería comparten sesiones porque 20 sesiones no caben en las 17 franjas lun-jue) y cuadro de horas. Nomenclatura de Keiber (kick-off único, alineación con líderes, webinar), cargos sin nombres, sin estados, sin fases futuras. 6 alineaciones de 1 h (la propuesta tiene 12 h de levantamiento: desfase por resolver). No es propuesta: sin `meta.json`, excepción a §4.23 pedida por el cliente.

## 2026-10-27 — [cliente:bnc-emprendedores] TA-039: horas de contenido frente a horas de trabajo
El BNC objetó las 210 horas (lo máximo que han hecho son cursos de 2 a 3 h). Ivana pidió reflejar las horas de CONTENIDO ofrecido y, después, que el deck diga cuántas cápsulas hay por área y el tiempo de trabajo. Ahora cada área lleva «N cápsulas · N h de trabajo» (campo `composicion`) y sus minutos de video (de 2 a 3 h en total; taller de 2 a 3 h); las horas de trabajo (210) se muestran rotuladas como trabajo de Intezia en la ruta y la inversión. Excepción puntual a la regla del 20/10/2026 de no mostrar conteos de entregables (pedido expreso de Ivana). `meta.json` sigue en Borrador.

## 2026-10-27 — [cliente:zoom-inn006] INN-006 final: un solo bootcamp para las 510 personas
Tras los mensajes del equipo (las opciones B y C solo cubrían 121 personas y Emma pidió los 510; si Zoom arma los grupos el número de encuentros crece) e Ivana sin el total por área, se decidió **una sola propuesta INN-006**, bootcamp para las 510 personas y mencionando las áreas del servicio. Carpeta `zoom-inn006/` (10 láminas, PDF «INN-006 Gems a Skills en bootcamps para 510 personas de Zoom»), generada por `opcion_final()` en `zoom-inn006-a/_construir-opciones.py`. Cláusula del sistema (por confirmar con María): se cotizan 21 encuentros de hasta 25 personas y los adicionales por grupos más chicos se cotizan aparte. INN-006-A/B/C y la unión A-B-C siguen en sus carpetas sin archivar; si aparece el total por área, se puede volver a ofrecer la opción por áreas.

## 2026-10-26 — [cliente:zoom-inn006-union-abc] INN-006 en una sola propuesta con las tres alternativas
Carpeta `zoom-inn006-union-abc/` (código INN-006 sin sufijo, 21 láminas): láminas comunes una vez (portada, qué está cambiando, cómo trabajamos, retorno, próximos pasos), una lámina comparativa nueva y, por opción, alcance, ruta y calendario más su hoja de inversión y su facilidad de pago (3 + 3). Personas por opción (A 510; B y C 121). Se arma con `_unir.py` a partir de las láminas generadas de `zoom-inn006-a/-b/-c` (no pasa por el generador) y `_pdf.sh` hace el PDF; los campos AcroForm salen por la detección multi-instancia (`PrecioBase_2`, `PagoCuota1_3`…). Las tres carpetas separadas siguen siendo la fuente: cualquier cambio de números se hace en `_construir-opciones.py`, luego `_unir.py` y `_pdf.sh`.

## 2026-10-26 — [cliente:zoom-inn006] Sin fuentes y sin espacios en blanco (INN-006-A/B/C)
Ivana pidió quitar de las tres todas las fuentes (portada y «Qué está cambiando») y llenar los vacíos. La fuente de `cambios` pasó a ser opcional en el generador; nuevo bloque opcional `alcance.destacados` (tarjetas «Por qué un bootcamp», solo en A, que tenía el hueco grande en la slide 3). Letra y espacios mayores en alcance, ruta, calendario (B y C), método, retorno, pago, próximos pasos y cambios, todo en el CSS del builder. Pendiente: la hoja de inversión y la de pago tienen geometría fija de AcroForm y conservan algo de espacio libre.

## 2026-10-26 — [cliente:zoom-inn006] Tres propuestas de Innovación para Zoom (INN-006-A, B y C) con el Brand Kit v2.1
Bajo un solo código INN-006 con sufijo: A Bootcamp (510 personas, 21 encuentros de 2 h, 42 h), B Por área (8 encuentros, 16 h, con los totales por área de Ivana: Operaciones 40, Comercial 27, Gestión Humana 17, Tecnología 18, Zoom Miami 11, Legal 8 = 121) y C Híbrido (B + 1 bootcamp abierto, supuesto de ausencia del 15 %, 9 encuentros, 18 h). Solo Gems a Skills (sin Claude). Arranque el 2 de noviembre, hasta 3 por semana, grueso antes de diciembre y margen en enero y febrero. Las fechas de Google se confirmaron en la ayuda oficial para administradores (consulta del 26/10/2026), con las dos noticias de la prensa. Cambios al generador: slide opcional `cambios` («Qué está cambiando y cómo les afecta») y código con sufijo (`INN-006-A`). Marca: Brand Kit v2.1 aplicado por `overrides.css` (amarillo #FFD300, negro #0A0A0A, Poppins en `_base/fonts/`); falta canonizarlo en `empresa/marca-visual.md` y las plantillas. Builder: `clientes/propuestas/zoom-inn006-a/_construir-opciones.py` (fuente de los números). Pendiente: 510 frente a 121, horas internas y facilitadores (estimación mía), requisitos de TI con David.

## 2026-10-23 — [cliente:patologia-mamaria-cai065] CAI-065 Unidad de Patología Mamaria (La Floresta), Habilidades sin herramienta
Propuesta nueva de Habilidades puro desde la Ficha y la transcripción del 22/10/2026: 12 h (levantamiento 2, historia clínica 4, imágenes 2, datos y documentos 2, citas 2), kick-off de hasta 1 h aparte, herramienta sin nombrar (Caracas: Claude sin soporte), lo construido presentado como «a evaluar» en el levantamiento, repositorio único como algo que se evalúa y queda fuera, datos solo con lo que la unidad autorice, sin facilidad de pago. Gotcha: el título por defecto de la slide 2 sale «Entregables en N bloques de X»; se fijó `alcance.titulo`. Ajuste posterior (Ivana): las imágenes se validan en el levantamiento antes de prometer cualquier uso con IA; el bloque de imágenes queda condicionado a esa validación.

## 2026-10-23 — [cliente:cc-det041] DET-041 C&C, Detección compacta en 4 áreas
Propuesta nueva de Detección desde la Ficha de Levantamiento (Verónica Rubio, 22/10/2026), sin transcripción: 4 áreas como las nombra la ficha, 18 h de levantamiento en global y 2 h de nivelación (Ivana pidió 18 h; el lineamiento daba 16), modalidad mixta, sin facilidad de pago, ruta completa por defecto. Los tres quick wins de la ficha van como logros posibles, a evaluar en el levantamiento, y la conexión con el sistema centralizado se revisa antes de prometerla. Bug menor: `generar-pdf.sh` nombró el PDF con «C&amp;C» (toma el titular del HTML); se renombró a mano a «C&C».

## 2026-10-23 — [cliente:robin-agency-cai064] CAI-064 Gemini Enterprise para Talento Humano y Asuntos Corporativos
Propuesta nueva de Habilidades sin Ficha ni transcripción (mensaje de Flavia Martínez y respuestas de Ivana): kick-off de hasta 1 h, levantamiento 2 h, Fundamentos 2 h, casos prácticos 8 h y protocolo 2 h (15 h, 6 personas; corregido el mismo día: el kick-off va aparte y no suma, 14 h), un Gem por caso, sin valores de licencias, sin pago, con seguimiento 30-60-90. Herramienta Gemini Enterprise (Finanzas la eligió en lugar de Claude): el deck solo la nombra. La nota de Gems a skills (Workspace empresarial, desde marzo de 2027) se verificó en las ayudas de Google; «no antes del 1 de marzo» y los Gems quedan como borradores que su creador activa.

## 2026-10-23 — [cliente:mente-inquieta-cai062] Detección reemplazada por Innovación a 6 meses
Ivana pidió dejar Habilidades (Mercadeo 8 h) y cambiar el paneo de Detección por Innovación durante 6 meses con 4 h al mes (24 h): 32 h, una sola solución «Innovación continua» en F2, partes de la hoja «Habilidades» e «Innovación», rótulo «Servicio de Habilidades e Innovación» y `meta.json` en `habilidades`. Archivo de la versión previa en `_pdf-anteriores/` (PDF y `datos-14h-habilidades-y-deteccion.json`). Revisado el PDF; el wrapper lo estampó Enviada y se devolvió a Borrador.

## 2026-10-22 — [cliente:mente-inquieta-cai062] Hoja de cotización con dos casillas, Detección y Habilidades
Ivana pidió en la hoja de cotización de la CAI-062 dos recuadros a la izquierda para el valor de Detección y el de Habilidades. Se usó `inversion.partes` (2 partes sin `detalle`, como la CAI-032); la caja de la derecha pasa a «Suma de las partes». PDF regenerado y revisado; `meta.json` devuelto a Borrador (el wrapper lo había estampado como Enviada).

## 2026-10-22 — [cliente:cod-salud-visual-cai057] Kickoff CAI-057 reorganizado en 9 sesiones con calendario
Ivana pidió un PDF nuevo del kickoff: 4 sesiones con fecha (Fundamentos de Claude, Herramientas del día a día, Skills y Proyectos de Claude; 29/10, 4, 6 y 11/11, de 9 a 11) y 5 sesiones de la web sin fecha, con un segundo kick-off para alinear y acordar sus fechas. 9 sesiones de 2 h = 18 h; los dos kick-offs van aparte. Se quitó el seguimiento 30-60-90 de ese brief (decisión mía, por confirmar). `kickoff.html` regenerado; versión de 12 sesiones archivada en `_pdf-anteriores/`.

## 2026-10-22 — [cliente:decovenezia-cai063] CAI-063 Decovenezia (Cerebro Digital del gerente)
Propuesta nueva con ficha y transcripción (Verónica Rubio, 20/10/2026), tomando como base Maenca CAI-052: un Cerebro Digital de 10 h (Ivana lo subió de 8 a 10 h; Base y Grafo de 2 h y dos de Uso de 3 h): Claude explicado, lista de precios y criterio de descuento en Obsidian, Skill del presupuesto formal, Skill de visitas y órdenes), Educación sin alianza, pago 50/50 y seguimiento 30-60-90, Claude nombrado sin VPN. El nombre se escribe «Decovenezia» por instrucción de Ivana (la ficha dice «Decovenesia»). Sin Detección ni vendedores (van como «Etapa siguiente»); órdenes de producción y facturación siguen manuales por obligación fiscal. Con un solo cerebro la slide 5 pide letra propia en `overrides.css`; sin ella queda en letra pequeña y con mucho vacío. `meta.json` en Borrador.


## 2026-10-22 — [cliente:mente-inquieta-cai062] CAI-062 Mente Inquieta (Habilidades + paneo de Detección)
Propuesta nueva con ficha y transcripción (Verónica Rubio, 19/10/2026). Ivana pidió el CAI-059, que ya es de DUSA: se usó CAI-062 por su elección. Educación sin alianza; Mercadeo en vivo (8 h, 4 bloques de 2 h) y paneo de 3 áreas (Sistemas, Supervisión y legal, Propuestas federales) de 2 h cada una, 14 h; seguimiento 30-60-90, sin facilidad de pago. Combo con `servicio_rotulo` y `meta_servicio: deteccion`; carril neutro «Sus herramientas actuales» (sin Claude ni VPN, equipo entre Venezuela y Puerto Rico). Retorno con `destino` y `gancho` propios porque los por defecto hablan de dinero por área. `meta.json` en Borrador.


## 2026-10-22 — [cliente:agn-consultores-det040] DET-040 AGN Consultores (Detección compacta v3)
Propuesta nueva para AGN Consultores (despacho de auditores y contadores, 3 socios, 10 a 12 personas, sin IA hoy), asesora Verónica Rubio. Educación, sin alianza, 5 áreas (auditoría interna, auditoría final, administración, contaduría, impuestos) con 20 h de levantamiento en global y 2 h de nivelación, sin facilidad de pago (8 slides). Solo hay ficha, sin transcripción. El objetivo de la ficha («el socio que logre más ventas») quedó fuera del deck y en `pendientes`; la ficha dice «2h» de calendario por área y el lineamiento es 4 h. `meta.json` en Borrador. Trampa del generador: «por definir» (con espacio) en `supuestos` o `pendientes` se lee como POR_DEFINIR y bloquea.


## 2026-10-21 — [cliente:cod-salud-visual-cai057] Brief de Kickoff de COD con PDF de sesiones, horas y logros
Ivana pidió un PDF para el kick-off de COD que diga cuántas sesiones y horas se dedican a cada cosa y qué logran. Confirmó que la CAI-057 está aprobada y aprobó mi reparto: **12 sesiones y 18 h** (kick-off 1 h; Claude con el contexto 2 h; información de la web 2 h; construcción de la web 6 h en 3 sesiones de 2 h; herramientas del día a día 4 h en 2 de 2 h; cambio a la web 1 h; 3 revisiones de seguimiento de unos 40 minutos, 2 h en total). Se hizo `kickoff.html` clonando el canónico (§12) con la ruta de Habilidades, sesiones numeradas de forma corrida (1 a 9, más 3 check-ins), casillas de fecha vacías, tabla «cuánto se dedica a cada cosa y qué logran» y el reparto interno de las sesiones 4 a 8 propuesto por el sistema. Cambios sobre el canónico solo en este archivo: duración por sesión (`data-h`, el `.ics` usa esa duración), «Qué logran» por sesión, y `#pdf` en la URL arma la vista de impresión sin clic. **Hallazgo:** en el canónico los `.hint` internos no llevan `no-print` y salen en el PDF; aquí se ocultan con `.interno,.hint,.callout,.sect-note` en `@media print` (por corregir en el canónico, requiere confirmación). El PDF se imprime con Chrome headless (`--print-to-pdf` sobre `kickoff.html#pdf`) y queda en la carpeta como «CAI-057 Kickoff COD Salud Visual.pdf»: sacarlo antes de correr el wrapper de la propuesta. **Corrección de Ivana (misma fecha):** el kick-off no cuenta dentro de las horas, así que la sesión 9 (cambio a la web) pasó de 1 h a **2 h**: 11 sesiones de trabajo suman 18 h (2+2+6+4+2+2) y el kick-off de 1 h va aparte. **Ojo:** la propuesta CAI-057 sigue diciendo que el kick-off (arranque y diagnóstico, 1 h) cuenta dentro de las 18 h; si el criterio es que va aparte, hay que alinear la propuesta (por ejemplo, quitar la hora de arranque de las 18 y dar la hora a autonomía).

---

## 2026-10-21 — [cliente:aqua-vista-cai055] CAI-055 cotizada por proyecto: cuatro hojas de inversión y el analista de mercado unido al Consejo
Tras la reunión del 21/10/2026 el cliente pidió «cotizar los proyectos por separado para entender la inversión de cada uno», y Flavia propuso unir el agente de mercado con el consejo ejecutivo (ambos skills sencillas, con datos ya listos). Ivana respondió a las preguntas: 4 proyectos con unificación, **11 h de construcción** conservadas, **cuatro hojas de inversión**, sin facilidad de pago. Atención 10 h, Mercadeo 9 h (se le quita el analista de 3 h), Recursos Humanos 8 h y «Consejo y analista de mercado» 13 h (levantamiento conjunto de 2 h, analista 3 h y consejo 8 h); total 40 h. **Generador:** `inversion.etapas` admite ahora de 2 a 4 hojas (nueva slide `inversion4`, campos `PrecioBase_4`); sin `inversion.licencias` (no convive con etapas), así que el valor de lista de Claude Team (USD 25 mensual o 20 anual por puesto, mínimo 2, con USD 20 de créditos por puesto) va en las notas de cada hoja, sin fecha por el aviso del verificador. Cambia la decisión del 16/10 de «hoja única sin partes»: ahora la pide el cliente. `meta.json` sigue en «Enviada» del 16/10. Pendiente: valores de los cuatro, confirmar que «agente de mercado» es el analista de tarifas y si existe la skill del consejo. **Cambio de la asesora (misma fecha):** se descartó la unificación: el analista de mercado vuelve a Mercadeo y redes («hablan el mismo idioma» y se construye el departamento de mercadeo completo) y el Consejo Ejecutivo queda solo. Quedan cuatro hojas con **Atención 10 h, Mercadeo 12 h, Recursos Humanos 8 h y Consejo Ejecutivo 10 h** (40 h); las notas de licencias y lo demás de la cotización por proyecto siguen.

---

## 2026-10-21 — [cliente:diego] CAP-109 Diego rehecha en compacto v3: Claude como tutor universitario por materia (8 h)
Tras la reunión con la madre del participante (hijo, estudia Comunicación Social): un encuentro de 1 h por semana, test de nivel al inicio (ya hizo un introductorio de Claude) y Claude como tutor por materia, con el ejemplo de tomar el feedback de una práctica y armar un plan de refuerzo. Se identificó la CAP-109 de «Diego» (la otra CAP-109 es Good Latam, sin relación). El deck canónico de 17 slides y 12 h («De cero a experto en Claude») se archivó en `_anterior-17-slides/` y se rehízo en la v3 sin preguntar el formato (§4.21.6): **8 h** (elegidas por Ivana; reparto mío: test de nivel 1 h, un tutor por materia 3 h, refuerzo con el feedback 2 h, seguimiento 2 h), hoja de inversión sin pago, sin garantía ni seguimiento 30-60-90, contacto Flavia Martínez, alianza no. «Un encuentro de 1 h por semana» va como tasa (el generador permite «por semana», no «fines de semana»: se dice «sábados ni domingos») y se evita «sesión». No van la nota de la práctica (12), ni la madre ni la profesora. Código CAP-109 conservado; `meta.json` sigue «Enviada» del 19/08. Pendientes: valor, fecha (arranca ya o al terminar Mercadeo), modalidad, facilitador y nombre completo.

---

## 2026-10-20 — [cliente:dusa-cai059] Facilidad de pago en dos páginas: por eje y los dos ejes juntos (opciones nuevas `pago.grupos` y `pago2`)
Ivana pidió que DUSA vea las tres opciones: página 1, plan por eje (3 cuotas de 30, 40 y 30 % para cada eje, en una fila de 6 tarjetas con el rótulo de cada eje encima); página 2, plan completo de los dos ejes (las 5 cuotas de la CAI-035: 30, 25, 25, 10 y 10 %). Sin montos: campos vacíos (PDF: `PagoCuota1..6` y `PagoCuota1_2..5_2`). Sustituye las 4 cuotas de 25 % por eje y vuelve a mostrar los porcentajes (los dio ella). **Generador:** nueva `pago.grupos` (rótulo y n por grupo, numeración de cuotas por grupo, % de cada grupo suma 100) y nueva sección `pago2` (2.ª slide de pago, solo con `pago`); `validar_semantica` valida cada página; `programa.md` lista las dos. **`agregar-campo-precio.py`:** `plan_pago_fields` ahora cuenta las tarjetas «Cuota N» de la página, no el N mayor (con 1, 2, 3 repetido daba 3 campos). CSS de los rótulos `.pay-group` en el `overrides.css` de DUSA (por canonizar). Efecto de la regla de no conteos: se reescribieron las duraciones de las hojas y «Fase 1: soluciones prioritarias adoptadas». Ojo: el hito «19 soluciones prioritarias adoptadas» es literal de Ivana (de la CAI-035) y sí lleva cantidad; confirmar si debe quedar. Aviso benigno: la comprobación de repeticiones entre slides compara las dos páginas de pago por la misma clase `s-pay`. **Corrección de Ivana (misma fecha):** «tenías que transformar también la hoja de cotización»: las hojas de inversión pasaron de 2 a **3 opciones** (opción 1 eje de Finanzas y Comercial, 173 h; opción 2 eje de RRHH, 327 h; opción 3 los dos ejes juntos, 500 h más cerebros de cortesía de 72 h), cada una con valor, descuento y total vacíos (`PrecioBase`, `_2`, `_3`); las páginas de pago corresponden a ellas (la 1.ª a las opciones 1 y 2, la 2.ª a la 3). PDF de 12 páginas. Lección: al cambiar el plan de pago, revisar también la hoja de cotización que lo antecede.

---

## 2026-10-20 — [cliente:idea-ia-para-gerentes] CAI-061 IDEA: réplica de la CAI-060 de Ridery, sin alianza ni hoja de cotización
Ivana pidió «usando esta misma base» replicar «IA para Gerentes con gobernabilidad de datos» para IDEA. Se clonó el `datos.json` de Ridery cambiando cliente y código (CAI-061, elegido por Ivana), `alianza: false` y `sin_hoja_cotizacion: true` (7 slides, sin inversión ni pago); contacto Carolain Fernandez; se copió el `overrides.css` de Ridery (letra de la slide 5). Sin datos de IDEA, el deck es genérico (nada de dolores ni procesos del cliente). Pendientes: correo de Carolain, datos de IDEA, validar el módulo 2 y cómo se comunica el valor.

---

## 2026-10-20 — [scripts] Ninguna lámina lleva la cantidad de entregables (por defecto en el generador compacto)
Ivana: «quita la cantidad de entregables de todas las láminas, no debes colocarlas para ninguna propuesta de ahora en adelante». `generar-habilidades-compacto.py` (respaldo previo en el scratchpad de la sesión) ahora no imprime «N entregables» en alcance (píldoras, cabecera del panel: solo áreas o módulos), ruta (cabeceras y celdas pasan a horas), entregables (barras de carril o fase y subtítulo por defecto), inversión (duración y programa por defecto). Nueva clave raíz `conteo_entregables: true` para decks viejos que lo necesiten; sin ella, los tokens `{n_total}`, `{n_total_txt}`, `{n_entregables_txt}`, `{n_sol*}`, `{n_f#}`, `{n_frente_*}`, `{n_carril_*}`, `{n_area_*}` dan ✗. Aplicado primero a CAI-060 Ridery. **Efecto colateral:** los 4 ejemplos de `plantillas/` con esos tokens (curso, diplomado, dusa, fundación) ya no generan y los decks con `datos.json` que los usan fallarán al regenerar hasta reescribirlos o declarar `conteo_entregables: true`. Pendiente de confirmación (toca `plantillas/` y `CLAUDE.md`): ajustar los ejemplos, la spec y §4.21.

---

## 2026-10-20 — [cliente:ridery-ia-para-la-gerencia] CAI-060 Ridery: «IA para la Gerencia», 8 h en 4 módulos, alianza por canje
Ivana pegó el brief de un programa de Habilidades de 8 h en 4 módulos de 2 h para 5 gerentes (ampliable a 15), en lugar de los 5 clones individuales, con alianza por canje de beneficios y Fase 2 opcional de clones. Código **CAI-060** (el brief decía CAP; desde 30/08 son CAI-; no confundir con CAP-060, «Crea tu Clon Digital»), contacto Carolain Fernandez (elegido por Ivana). Compacto v3, 8 slides, `alianza: true`, 8 entregables de 1 h (2 por módulo, reparto mío), una línea de trabajo, fases «Base» y «Casos», sin pago, sin seguimiento ni garantía (`seguimiento.tipo: ninguno` con `retorno.metas` propias). **Reexpresado del brief:** «4 sesiones» → «4 módulos de 2 h» (§4.23), «Workbook digital» → «cuaderno de trabajo digital», sin «Acreditación ABR» (§4.10a); Fase 2 solo como `ruta.siguiente_etapa` (sin precios, sin precio de aliado ni CAP-060); valores de lista, canje, horas internas y aprobación de la CCO quedan solo en `supuestos`/`pendientes`. Con 8 entregables el deck queda con aire: se escaló la tipografía de la slide 5 en `overrides.css` (la de la slide 2 se probó y se quitó porque partía los nombres de módulo). **Trampa:** `pdf-habilidades-compacto.sh` se colgó una vez en la verificación (Chrome); se mató el proceso y se relanzó en segundo plano con registro. Estado Borrador. **2.ª ronda (20/10/2026):** Ivana pidió quitar todo lo del clon y lo de Claude, y orientarlo a la gerencia y la **gobernabilidad de datos** sin nombrar herramienta. Se retiraron el asistente (Project), el plano del clon, la Fase 2 y toda mención de Claude; el módulo 2 pasó a «Gobernabilidad de datos» (mapa de datos y reglas de uso con IA, contenido propuesto por el sistema) y el 4 cierra con kit de comunicación y biblioteca de instrucciones. Título nuevo: «IA para la Gerencia con gobernabilidad de datos en 5 gerentes de Ridery»; la herramienta es «la que tenga Ridery». PDF anterior en `_pdf-anteriores/`. **3.ª ronda (20/10/2026):** Ivana pidió no hablar de número de personas ni segmentar por cantidad (se quitaron «5 gerentes» y «ampliable hasta 15 líderes»; la participación se confirma en el arranque) y renombrar a **«IA para Gerentes»**. PDF vigente: «CAI-060 IA para Gerentes con gobernabilidad de datos en Ridery.pdf».

---

## 2026-10-20 — [cliente:universal-de-seguros] DET-030 ajustada a 40 h máximo y 12 semanas, en su plantilla v2
Pedido del cliente: «máximo 40 h y amplíen el tiempo de entrega». Se editó `datos.json` (Detección 2 h por área, 8 h; Habilidades 8 h por área, 32 h; 12 semanas: Detección 1-2, Reporte Final 3-4, Soluciones 5-12 con una área cada dos semanas) y se regeneró el PDF sin código nuevo, con los textos por slide que dio Ivana. **Trampa:** el deck es v2 (con semanas) y el generador actual pide v3, que bloquea semanas y sesiones (§4.23); Ivana pidió las semanas expresamente, así que se regeneró con el generador v2 de git (`a546b6b`, con la comprobación del CSS apuntando al CSS congelado del deck, archivo temporal ya borrado) y no se migró a v3. El wrapper `pdf-habilidades-compacto.sh` no sirve para este deck (llama al generador v3): se corrió a mano `generar-pdf.sh` + `customize-acroforms.py` + `customize-habilidades-compacto.py`. `meta.json` se queda en Enviada (08/10). PDF anterior en `_pdf-anteriores/`. Supuestos míos: las 8 h por área en dos sesiones de 4 h (solo en `detalle`, no visible) y cada hito sin sesión de kick-off. Pendiente: enviar la nueva versión al cliente.

---

## 2026-10-20 — [cliente:dusa-cai059] CAI-059 DUSA: propuesta nueva sobre la base de la CAI-035, en dos ejes aprobables y con cerebros de cortesía
Ivana pidió una propuesta nueva con base en la CAI-035 (44 soluciones en 10 áreas, 500 h; `datos.ejemplo-dusa.json`) con **presupuesto por área agrupado en dos bloques aprobables** (Eje de Finanzas y Comercial: Contabilidad y CxP, Tesorería, CxC, Finanzas, Comercial Centro-Sur; Eje de RRHH: Base de empleados, Nómina, Servicio Médico, Gestión Contable RRHH, Gestión de Gente, Beneficios), vigencia sin el arranque del 19/10 y **Cerebros para 12 directores acotados en horas, de cortesía, con los asientos de Claude pagados por DUSA**. Respuestas: **72 h** (6 h por director, un solo entregable «12 cerebros», fase 3, mío), sin valor, **dos hojas de inversión** (`inversion.etapas`, una por eje, con las horas de cada área; la tarjeta de licencias no convive con etapas: va en notas) y **facilidad de pago por eje: 4 cuotas** (la mitad al aprobar y la mitad al cerrar cada eje, propuesta mía; los % no se muestran con `.ps-pct` oculto), código CAI-059, asesora María Iribarren, directora comercial. Frentes rehechos: A Finanzas y Comercial (Copilot), B RRHH (Claude Team) y C cerebros. 572 h en total (173 + 327 + 72); `alcance.titulo` fijo («44 soluciones en 10 áreas, más 12 cerebros») y totales por panel ocultos porque contar los cerebros como un área daba «11 áreas» y «28 soluciones». Aval de posiciones de la CAI-035 (Wilmer, 05/10) hay que reconfirmarlo. No hay una caja de valor por cada una de las 11 áreas (solo por eje). Carpeta `clientes/propuestas/dusa-cai059/`; CAI-035 no se tocó.

## 2026-10-20 — [cliente:puro-lomo-bajo-mercadeo] CAP-101 Puro Lomo: rehecha en compacto v3 con el enfoque de tres procesos (14 h)
Ivana pidió ajustar la CAP-101 (ya **aprobada**, camino 1) al formato nuevo y «cambiar el enfoque» hacia tres procesos que queden formalmente automatizados: contenidos (mapa del mes siguiente a mitad de mes; brief y diseño de campañas salen de aquí), asistente del departamento y seguimiento y gestión de proyectos (quién espera por quién; Trello abandonado). Respuestas: **14 h** (reparto mío 6/3/5), sale la fase 3 (clon digital) porque lo reemplaza el asistente, contacto Flavia Martínez, propuesta completa nueva sin mencionar kick-off ni las 2 sesiones ya dadas. Deck anterior (17 slides canónico, con `styles.css`, `programa.md`, `acroforms.json` y copia del brief) en `_anterior-17-slides/`; PDF anterior en `_pdf-anteriores/`; `brief.md` conserva su historial y recibe una sección nueva (no tiene bloque auto). Sin seguimiento ni garantía ni pago (la aprobada no los tenía); `meta.json` sigue «Aprobada». **`kickoff.html` no se tocó y conserva la ruta anterior.** El brief dice «Adriana» y el texto de Ivana «Andreina»: sin confirmar (no va al deck).
**2.ª ronda (mismo día):** Ivana pidió conservar las horas del clon digital: «sumar esas 6 horas restantes que correspondían al clon digital a los otros procesos, al asistente y al seguimiento». Total **20 h** (el brief no traía horas para el clon: «sin horas impuestas»). Reparto de esas 6 h (3 y 3, mío): contenidos 6 h, asistente 6 h, seguimiento 8 h (tablero 5 h + rutina 3 h). El clon sigue sin aparecer como proceso.

## 2026-10-20 — [cliente:estei-ceo-clon-digital] CAI-058 ESTEI: clon digital y skills del CEO + 4 directores (50 h), con facilidad de pago aparte
Ivana pegó el contexto (3 fases: CEO con IA y clon, 6 skills del CEO, extensión a 4 directores) y pidió la hoja de facilidad de pago aparte de la cotización. Habilidades compacto v3, 9 slides: clon 6 h, cada skill 2 h, cada director clon 6 h + skill 2 h = 50 h (fases 6 + 12 + 32); instalación de Claude y carga de contexto dentro de las 6 h del clon (supuesto mío). Pago en 3 cuotas por hito (40/30/30, propuesta mía aceptada), montos vacíos. **Contacto de la última slide = Jean Iovino, CEO de Intezia** (jean@intezia.com, +58 424 1911819; etiqueta «¿Dudas? Escribe al CEO de Intezia»), no una asesora. `por_fases` se descartó (la spec lo reserva para cuando hay un paso previo). Pendiente para ventas: moneda de facturación (aviso del generador) y montos. Carpeta `clientes/propuestas/estei-ceo-clon-digital/`; la `estei/` del CAP-044 no se tocó. Memoria: `estei-cuenta-y-propuestas`.
**2.ª ronda (mismo día):** Ivana pidió quitar la cantidad de entregables de las páginas 2, 3 y 5 y el % de las cuotas de la 8. Hecho con `alcance.sin_conteo_por_fila`, subtítulos propios (entregables, pago, duración de la inversión) y `overrides.css` (conteos ocultos; en la ruta queda solo la hora de cada celda; barra de la slide 5 solo «Claude»; `.ps-pct` con `visibility:hidden`, porque con `display:none` el verificador de holguras da un ✗ falso). Los `pct` siguen en `datos.json` (deben sumar 100) pero no se ven. También se quitó «15 entregables» de la Duración de la página 7 por coherencia.
**3.ª ronda (mismo día):** Ivana pidió agregar un calendario: arranque el lunes 26 de octubre, por las mañanas, dos veces por semana, 2 h cada sesión. **Excepción a §4.23 (Keiber: sin semanas, sesiones ni fechas)** pedida expresamente por ella: se redactó con las palabras que admite el generador («encuentros», «por semana» como tasa; la fecha solo da un ⚠) y se puso en la ruta (subtítulo e hito Arranque), el ritmo y el arranque de «Cómo trabajamos» y los próximos pasos 1 y 3. Sin fechas de cierre ni cuántos encuentros por fase. Pendiente: qué días de la semana y confirmar con Keiber que se queda.
**4.ª ronda (mismo día):** Ivana aclaró que no quería una frase sino **un calendario de fechas pautadas que abarque el total de horas** (referencia: bloque «Calendario de inicio» de los decks canónicos) y fijó **lunes y miércoles por la mañana**. Se agregó al generador la **opción `calendario`** (slide propia «Calendario», 2.ª en importancia tras la ruta): `inicio`, `dias`, `hora`, `horas_por_encuentro`, `omitir_fechas`, `titulo`, `subtitulo`, `etiqueta`, `intro`, `encuentro`. Las filas **se calculan**: un encuentro por cada `horas_por_encuentro` de cada entregable, en el orden del programa; falla si una solución no es múltiplo. Solo esa slide queda exenta de las reglas de fechas y «semana»/«sesión» (en el deck se escribe «encuentro»); el generador avisa siempre de que es una excepción a §4.23. CAI-058: 25 encuentros, lunes 26 oct a lunes 18 ene, 9-11 (horario mío). CSS de la slide en el `overrides.css` del deck (falta canonizarlo en `plantillas/`, requiere confirmación); la spec `habilidades-compacto.md` tampoco se tocó. Comprobado: los 6 `datos.ejemplo-*.json` y los decks de Hidrocaven y Fivenca validan igual.
**5.ª ronda (mismo día):** Ivana corrigió: el proyecto dura **máximo 2 meses**, así que «2 sesiones por semana, lunes, miércoles y viernes» se leyó como **encuentros de 2 h los tres días** (con 2 por semana, 50 h = 25 encuentros tomaban 12-13 semanas). `calendario.dias` = lun, mie, vie: 25 encuentros del lunes 26 de octubre al **lunes 21 de diciembre** (antes del 18 de enero). Interpretación por confirmar con ella.

## 2026-10-20 — [cliente:hidrocaven-innovacion] INN-005 Hidrocaven: Innovación en compacto v3 desde la ficha de post-servicio
Ivana pidió una propuesta de Innovación para profundizar en Claude con los 4 formados del CAP-074 (14 h, INN-005; temas: proyecto compartido para la fase 2 del hospital y herramientas con datos persistentes). Se hizo en la plantilla compacta v3 (`servicio_rotulo`, `meta_servicio: innovacion`, como INN-003/004 de Zoom), no clonando `zoom-innovacion/`, 8 slides con hoja de inversión y sin facilidad de pago. Los hechos de la portada y los casos logrados salen de la ficha (15 días a 3-4 días; medio día a 10 min). El reparto de las 14 h (5 + 9) es de IDIA, por confirmar. «a qué precio» (concepto de compras del cliente) va en `frases_ok`. PDF generado y `meta.json` devuelto a «Borrador». Carpeta `clientes/propuestas/hidrocaven-innovacion/`; la `hidrocaven/` del CAP-074 no se tocó.
**2.ª ronda (mismo día):** Ivana reorientó el deck a «llevar al equipo al siguiente nivel con Claude» porque no se conoce el alcance de los proyectos que mencionan: ahora son 4 bloques (Proyectos de Claude 3 h, Artifacts 3 h, Claude Design 3 h, Claude Code 5 h; reparto de IDIA), 7 slides, `omitir: ["pago","entregables"]`, y lo del post-servicio queda solo como ejemplo (`composicion` de cada bloque, casos logrados y hechos de portada). Versión anterior en `_pdf-anteriores/`.
**3.ª ronda (mismo día):** Ivana pidió no mencionar ejemplos ni nada del post-servicio y hablar solo de Claude. Se quitaron casos logrados, ejemplos por bloque y los hechos de portada del cliente (ahora de contenido: 4 herramientas, 14 h guiadas, equipo); se mantienen los 4 bloques de Claude. Comprobado con `pdftotext`: 0 menciones al hospital, viáticos, portal, andamios ni a la ficha.
**4.ª ronda (mismo día):** «quítale Claude Design, déjalo en dashboard» (el 3.er tema pasa a **Dashboards**) y «es una consultoría de 14 h, no lo segmentes»: sin fases, conteos ni entregables a la vista, 7 slides. El generador exige 2 o 3 fases, así que los datos guardan dos (todo en F1, F2 vacía) y `overrides.css` fusiona la ruta en una sola caja: la cabecera de F2 se superpone oculta (`visibility:hidden`, mismo grid-cell) porque con `display:none` o fuera de pantalla el verificador de holguras da un ✗ falso; la celda vacía de F2 sí se oculta con `display:none`. Horas por tema (3, 3, 3 y 5) solo internas en `programa.md`.
**5.ª ronda (mismo día):** contacto de la última slide = **María Iribarren, directora comercial** (miribarren@intezia.com, +58 414 0570056; etiqueta «¿Dudas? Escribe a tu directora comercial»), en lugar de Isabella Palazzone.

## 2026-10-19 — [cliente:banco-plaza-copilot-producto] CAI-026 sin el nombre de la persona: solo «el área de Producto»
Ivana pidió quitar el nombre de la persona del cliente de toda la propuesta y referirse al área de Producto. Reescritos `index.html`, `acroforms.json`, `programa.md`, `brief.md`, `meta.json`, `overrides.css` y el script propio `customize-banco-plaza-copilot-producto.py` (Cierre); PDF regenerado con el trío (generar-pdf → customize-acroforms → script propio); 0 coincidencias en PDF y campos. Sigue siendo un deck canónico antiguo con sesiones y semanas (no se tocó). Memoria: `banco-plaza-cai026-area-de-producto-sin-nombre`.

## 2026-10-19 — [cliente:la-tienda-del-blumer-cai054] CAI-054 reducida a 6 h: jornada de entrevista (4 h) + inducción (2 h)
Ivana: «solo 4 h de servicio para la entrevista y 2 h de inducción, total 6 h». Se quitó el agente de filtro de CV (6 h) y la formación 1 a 1 de 8 h pasó a inducción de 2 h; la jornada queda única (sin número variable). Sin el agente, el cliente preselecciona y llega con su lista. Retorno reescrito en modo método (tiempo de selección y de adopción del elegido). Versión de 18 h en `_pdf-anteriores/`. Pendiente confirmar con Ivana que el agente sale del todo. Memoria: `la-tienda-del-blumer-cuenta-y-propuestas`.

## 2026-10-19 — [preferencia] María Iribarren es directora comercial (no asesora) en toda propuesta desde hoy; INN-004: Fundamentals para áreas priorizadas
Ivana: María es **directora comercial**; aplica a INN-003, INN-004 y a todas las propuestas en adelante, solo para ella. En el `datos.json` se pone `proximos_pasos.asesora.cargo = "Directora comercial"` y `etiqueta_contacto = "¿Dudas? Escribe a tu directora comercial"` (el generador usa «asesora comercial» por defecto). Las propuestas ya entregadas no se tocan. Además, en INN-004 los Claude Fundamentals (8 a 10 h por área) son para áreas priorizadas, no necesariamente las seis ya trabajadas (que solo son las de la migración de Gems a Skills): el deck los llama «área priorizada» sin decir más. Memorias: `maria-iribarren-directora-comercial`, `zoom-cuenta-y-propuestas`.

## 2026-10-19 — [cliente:zoom] INN-003 e INN-004: primero Gems a Skills y después Claude Fundamentals (4.ª ronda)
Ivana corrigió el orden en ambas: **primero se migran los Gems a Skills (2 h) y luego se hace Claude Fundamentals (8 a 10 h por área)**; en la ronda anterior yo había puesto Claude primero por lectura propia. Reordenados fases, filas del alcance, hitos, pasos de «Cómo trabajamos», hechos y titulares; nada más cambió. Códigos siguen por confirmar (INN-003 bootcamp, INN-004 por seis áreas). Memoria: `zoom-cuenta-y-propuestas`.

## 2026-10-19 — [cliente:zoom] INN-003 (bootcamp) e INN-004 (por seis áreas): Claude Fundamentals de 8 a 10 h + Gems a Skills (3.ª ronda)
Ivana reorganizó las dos: ambas llevan **Claude Fundamentals de 8 a 10 h por área** (Claude Cowork, Artifacts, Projects y Code; antes Claude iba aparte y sin horas) y la **migración de Gems a Skills** de 2 h. INN-003 = bootcamp de hasta 25 personas (áreas priorizadas sin nombrar); INN-004 = las seis áreas ya trabajadas, 2 h por área. Códigos intercambiados respecto a la ronda anterior (Ivana se contradijo entre la opción elegida y su texto libre; se siguió el texto; por confirmar). Rango de horas: se escribe «de 8 a 10 h» en los textos y se calcula con 8 h, ocultando con CSS los totales calculados. Se **revirtió** la excepción de 0 h en el generador (ya no hacía falta). Sin entregables ni «sesión»/«curso». Memoria: `zoom-cuenta-y-propuestas`.

## 2026-10-19 — [cliente:zoom] INN-003 (por área priorizada) e INN-004 (bootcamp): Claude aparte y sin horas, migración de Gems a Skills de 2 h
Ivana, dos rondas. Claude va **totalmente aparte y sin horas** y su temario no es solo Skills: Skills, Projects, Artifacts, tareas programadas y más (verificado en support.claude.com). Lo que lleva horas es la migración de los Gems a Skills: 2 h por área priorizada (INN-003, áreas sin nombrar) o 2 h por bootcamp de hasta 25 personas (INN-004, que nombra los seis departamentos ya trabajados). Sin entregables ni cuentas porque no se sabe cuántos Gems hicieron después de las formaciones: los armados con Intezia y los creados después se migran (§4.11: Claude «se suma»). Mecánica: `omitir: ["entregables"]`, `sin_conteo_por_fila`, CSS de deck, y **excepción nueva en el generador**: un `proceso_base` en F0 puede tener 0 h (Claude aparte); el resto sigue exigiendo ≥ 1 h (probado con los seis ejemplos). «Sesión» sigue bloqueada (§4.23). Pendiente documentar la excepción en `plantillas/habilidades-compacto.md` (confirmar con Ivana). Versión de 12 departamentos en `_anterior-12-departamentos/`. Memoria: `zoom-cuenta-y-propuestas`.

## 2026-10-19 — [preferencia] Sin la palabra «curso» en ninguna propuesta: son «Fundamentals de IA»
Ivana corrigió DET-039: las 2 h de nivelación dicen «Fundamentals de IA» (en línea), no «curso», y la regla vale para toda propuesta. «Curso» sugiere un programa largo y desdibuja lo acotado de la oferta; queda solo para el producto de catálogo que lo sea (CU-, Diplomados). «Sesión» sigue bloqueada (§4.23), así que se usa «Fundamentals» o «jornada». DET-039 rehecha (portada, etapas, entregables, logística, inversión, próximos pasos). No se tocaron propuestas ya enviadas; el generador y las plantillas no se cambiaron (pendiente de confirmar con Ivana si se agrega aviso al generador). Memoria: `no-usar-la-palabra-curso-en-propuestas`.

## 2026-10-19 — [cliente:cinex-det039] DET-039 Cinex / Grupo Evenpro: Detección en 7 áreas, curso en línea y Políticas
Ficha de Flavia (19/10, sin transcripción) y contexto: alcance de grupo, no solo Cinex; el comité rechazó antes un plan masivo y tiene lector jurídico. Respuestas de Ivana: Educación sin alianza, **28 h de levantamiento (4 h × 7 áreas, con Auditoría) + 2 h de curso de fundamentos en línea** para 15-20 líderes, nombre «Cinex / Grupo Evenpro», sin facilidad de pago. Compacto de Detección con `servicio_rotulo` «Detección y Políticas» (como Andrómeda DET-016, pero sin `inversion.partes`: solo con indicación expresa). **Políticas** como entregable final, sin horas: manual, matriz de riesgos y marco de gobernanza, «listos para la revisión de la dirección y su asesoría jurídica», con «concepto legal» fuera de alcance. **Habilidades solo como ruta**, sin cotizar. Se cambió el destino por defecto del retorno («sin sumar personal») por tratarse de un comité con Talento Humano. Con 7 áreas no se usan píldoras (desbordan la slide 2). DET-035 (Mercadeo) queda absorbida en la práctica: no se tocó. Detalle en `cinex-det039/datos.json` (supuestos y pendientes).

## 2026-10-19 — [cliente:zoom] PDF «Casos de éxito de Zoom» (5 páginas A4) a partir del one-pager de seguimiento a 30 días de TI
Pedido de Ivana: un PDF con los casos de éxito de Zoom que reflejara el one-pager de post-servicio de TI (CAP-077, sesión del 16/10) y sumara lo relevante sin inventar. Vive en `clientes/casos-de-exito-zoom/` (`index.html` + `styles.css` + `Casos de Exito - Zoom.pdf`). Estructura: resumen con cifras y tabla de las 6 áreas; Tecnología en 2 páginas (cierre Edu-Trace + seguimiento a 30 días, tal cual el one-pager); las otras 5 áreas con lo construido y lo medido; y «Lo que sigue». Todo sale de los 6 `resultados.json` y del one-pager; recalculado desde las fuentes: retención ponderada 89 % (222 de 249 respuestas), horas ahorradas 8 / 15 / 29 / 31 (el Banco de Casos dice 16 y 28 en las bandas de 4 a 7 y de 1 a 3 h: no cuadra con los `resultados.json`), reportes como cuello de botella 37 de 83 (el Banco dice ~35). Se corrigió el matiz del reporte del 25/09: en Tecnología solo 1 de 16 pidió Claude (Node.js lo pidieron 5). Sin nombres de personas del cliente (el one-pager nombra a un líder de equipo: se generalizó a «equipo»). Fases del proyecto (Fundamentals, Especialización por Áreas, Arquitectura de Automatización, ~500 personas) tomadas del Banco de Casos, sin verificar con otra fuente. Tipografía: Graphit no está embebida, se usó Poppins. Pendiente: confirmar si el PDF va a Zoom o a prospectos (si es para prospectos, decidir si se anonimiza como el caso del Cerebro Digital).

## 2026-10-16 — [cliente:cod-salud-visual-cai057] CAI-057 COD: +2 h de información de la web (18 h) y contenido de la web fuera del kick-off
Pedido de Ivana: «agregar 2 h para levantar la información para crear la web y quitar esa parte de los entregables de la página 2». Se leyó así: el kick-off (ARR-1) ya no acuerda «el contenido de la web» y esa parte pasa a un entregable propio de 2 h, **WEB-1 «Información de la web reunida y ordenada»** (fase de arranque), dentro del bloque Página web (la construcción pasa a WEB-2). Así la slide 2 sigue con 5 filas (Página web: 2 entregables) y el total queda en 7 entregables, 18 h (F1 5 h, F2 13 h). Se limpió la misma idea en la ruta (hito «Listo para construir»), el valor inmediato y los próximos pasos para que el deck no se contradiga. Pendiente: María debe confirmar que su estructura de 16 h pasa a 18 h. Después Ivana pidió quitar de la slide 2 los chips «N entregables» de cada fila (`alcance.sin_conteo_por_fila: true`, opción que ya existía) y el total «N entregables · N bloques» de la cabecera del panel (no hay opción en el generador: se ocultó con `.s-scope .scope-total{display:none}` en el `overrides.css` de este deck). Las slides 3 y 5 siguen mostrando conteos.

## 2026-10-16 — [cliente:cod-salud-visual-cai057] CAI-057 COD Salud Visual: web nueva construida en vivo, herramientas del día a día y autonomía, con Claude (16 h)
Minuta de la reunión + contexto de la asesora María Iribarren (sin Ficha ni transcripción). Respuestas de Ivana: mantener CAI-057 (CAI-056 no está en el repo), María Iribarren como asesora, **la web se construye desde cero y se sube a otro dominio o alojamiento (no al Squarespace actual)**, la herramienta de citas se evalúa o se cambia por otra que se adecue, y se incluyen las licencias. Compacto v3, 9 slides, **16 h exactas** (1 + 2 + 6 + 4 + 3), **facilidad de pago en 3 cuotas por hitos (40/40/20, sin confirmar)**, seguimiento 30-60-90. Decisiones mías: una sola propuesta (la minuta pedía opciones; la plantilla no las soporta), seguimiento de 1,5 h a 2 h por las horas enteras, herramientas del día a día como un solo entregable con tres ejemplos elegidos en el arranque, sin nombrar Squarespace, el agendador, Valery ni HKA, y datos de pacientes con datos de ejemplo y sin historias clínicas. **Aprendizaje:** cuando la asesora pide «confirmen el camino técnico para no prometer algo que no podamos cumplir», investigar los hechos (Squarespace es un CMS que no admite sitios HTML completos; el dominio se apunta con DNS; Acuity se incrusta en otros sitios) y proponer al usuario un deck que prometa el **resultado** y deje el camino técnico para el arranque, en vez de decidirlo por el equipo técnico. Lecciones técnicas: (1) `ruta.titulo` pasa a 2 líneas con más de ~48 caracteres; (2) con 1 línea de trabajo y 3 filas de áreas, `frentes[].nombre` admite ~30 caracteres; (3) el campo `pago.facturacion` ninguna propuesta lo usa: la política de moneda e impuestos sigue pendiente; (4) `vocabulario.area` «bloque» sirve para un proyecto por etapas. Pendientes: división/alianza, puestos de Claude Team (3 o 4), CRM a citar, alojamiento y citas con el equipo técnico, porcentajes de las cuotas, transcripción.

## 2026-10-16 — [cliente:supermercados-viva-det038] DET-038 Supermercados Viva: Detección solo de los 9 gerentes (Propuesta 3)
Tercera propuesta independiente para Viva (las otras: DET-036, solo Tecnología; DET-037, siete áreas). Ivana: código DET-038, **9 gerentes sin nombres ni áreas** («coloca solo 9 gerentes»), **9 h de levantamiento y 2 h de Fundamentos de IA** en un bloque, sin pago, la **ficha de la Propuesta 2 como referencia** (no hay ficha propia ni transcripción) y el mismo temario de Fundamentos que el resto de áreas de la DET-037. Compacto de Detección v3, 8 slides. De la ficha 2 sale la lectura «líderes de área que luego repliquen al resto»: Habilidades = cada gerente lleva skills a su equipo, con el acompañamiento de Intezia. Alcance en una sola tarjeta «Los 9 gerentes»; sin procesos de un área concreta ni mención a que hay gerentes que dicen «nada que automatizar» (son los lectores). Lección técnica: el título de la slide 2 (`alcance.titulo`) pasa a 2 líneas con más de ~49 caracteres; «Auditamos 9 gerentes y dejamos logros inmediatos.» cabe. Aprendizaje: con varias propuestas independientes del mismo cliente, cada una mantiene sus números (12, 25 y 9 personas) y ninguna menciona a las otras; el solapamiento (los gerentes ya están en las 25 de la DET-037) se avisa a Ivana, no al cliente. Pendientes: lista de cargos de los 9 gerentes, ficha y transcripción propias, validar el temario con quien imparta.

## 2026-10-16 — [cliente:aqua-vista-cai055] CAI-055 Aqua Vista: 4 áreas de agentes de IA sobre Claude (atención por WhatsApp, mercadeo, reclutamiento y Consejo Ejecutivo)
Ficha de Flavia Martínez (15/10) + contexto de la reunión; cliente venezolano de posadas, 2 personas construyen. Respuestas de Ivana: Educación, asesora Flavia, **regla general de horas (40 h: Atención 10, Mercadeo 12, RRHH 8, Consejo 10)**, **hoja de cotización única sin financiamiento ni `inversion.partes`** (el cliente había pedido «plan total con valor para decidir si van por partes»), Claude Team estándar en el licenciamiento, sin casos ya logrados (se omite Hotel Eurobuilding), sin nombrar a Jean, Innovación solo como «siguiente paso» sin cotizar, evaluar ni comprometer, presencial. Compacto v3, 8 slides, 7 campos, seguimiento 30-60-90. Cada área = 2 h de levantamiento previo + construcción (reparto interno decidido por mí). **Datos verificados en support.claude.com (16/10/2026):** Team exige mínimo 2 puestos, estándar USD 25 mensual o USD 20 anual (incluye Claude Code), premium USD 125 o USD 100, y cada puesto trae créditos de API (USD 20 estándar, USD 100 premium, tope USD 500, vencen cada mes); la «cifra de 20 a 50 USD» de Flavia no cuadraba. Las tarjetas de licencias llevan valor de lista con fecha. Sin integraciones comprometidas: no se validó con Meta qué se conecta desde Venezuela; sin mencionar el acceso a Claude desde Venezuela (criterio Simple TV/Go Pharma). **Lecciones técnicas:** (1) `inversion.notas` admite 6 líneas en la caja de la hoja de cotización: con la tarjeta de licencias, 3 notas deben caber en 2 líneas cada una (~100 caracteres) o el verificador marca ✗; (2) «costo» dispara aviso aun para el gasto del propio cliente: «gasto de operar» lo evita; (3) `timeout` no existe en macOS: no envolver el wrapper del PDF con él (sale 127 sin correr). Pendientes: división/alianza, transcripción, skill de Jean, plataforma de pago actual de Instagram, sede presencial, validar WhatsApp Business e Instagram con Meta.

## 2026-10-16 — [cliente:supermercados-viva-det037] DET-037 Supermercados Viva: Detección de 7 áreas con Tecnología (Propuesta 2 de 2) + correcciones a la DET-036
Segunda ficha de Flavia (con las 7 áreas y las 25 personas). Instrucciones de Ivana: código **DET-037**; **28 h de levantamiento** (4 h × 7 áreas) y **4 h de nivelación partida: 2 h para Tecnología y 2 h para el resto**; sin pago; temario = Fundamentos de IA para todos (básico) + el temario técnico de Tecnología ya definido; los números de cada propuesta no se mezclan. Compacto de Detección v3, 8 slides. Decisiones mías: lectura del temario (resto = 2 h de fundamentos; Tecnología = 2 h con fundamentos y bloque técnico), tarjetas «Nivelación del resto de áreas» y «Nivelación de Tecnología» en lugar de «Alcance y calendario», «Mapa de Calor por área» para hacer visible el valor área por área, y sin citar a los gerentes que dicen «nada que automatizar» (leerán la propuesta). **Lección técnica:** con 7 áreas la tarjeta «Qué auditamos» crece y la franja «Fuera de este alcance» queda a 1,7 px del pie (mínimo 8, el verificador la bloquea): se quitan las píldoras opcionales de `departamentos` y el foco con los procesos concretos basta; con 6 o más áreas, no llevarlas. **Correcciones de Ivana a ambas propuestas:** (1) sin cantidad de sucursales (la ficha 2 dice «instalando su 7ª sucursal», así que «7 sucursales» no era exacto); (2) Intezia no desarrolla las skills, **acompaña al equipo a realizarlas** (Habilidades: «formar al equipo en skills, o que Intezia lo acompañe a realizarlas»). Aprendizaje: un dato de una ficha puede desmentir una frase ya entregada de otra ficha del mismo cliente: contrastar fichas hermanas antes de citar cifras. Pendiente: confirmar la lectura de la nivelación de Tecnología y si las 6 personas de Tecnología (ficha 2) son parte de las 12 (ficha 1).

## 2026-10-16 — [cliente:supermercados-viva-det036] DET-036 Supermercados Viva: Detección solo de Tecnología (Propuesta 1 de 2)
Ficha de Flavia Martínez (13/10) + resumen de la reunión; Rebeca Di Luca (gerencia de Tecnología) pidió dos propuestas independientes: esta cubre solo Tecnología (12 personas), la otra varias áreas con Tecnología (25). Instrucciones de Ivana: **8 h de levantamiento y 2 h de nivelación con el temario visible y técnico («no tan base»)**, licencias evaluadas durante el servicio partiendo de Claude con la recomendación final en el Informe Final, SAP sin prometer integraciones, agentes y WhatsApp explícitos, sin facilidad de pago. Compacto de Detección v3, 8 slides. **Código:** Ivana pidió DET-035 (ya es de Cinex); no respondió a la pregunta y se usó DET-036 (por confirmar). Decisiones mías: el temario (agentes y skills, Claude Code, uso seguro de datos) lo redacté desde la ficha y va en la tarjeta «Equipo nivelado» de la slide 5 (la slide 3 no cabe más de ~110 caracteres por etapa); la gerencia aparece por cargo y sin pronombre; el dueño, los otros dos proveedores y el presupuesto «en evaluación» no van al deck. Dato verificado en support.claude.com (16/10/2026): desde enero de 2026 el puesto estándar de Claude Team incluye Claude Code, con menos límite de uso que el premium: en el deck solo se habla de «tipo de puesto» a evaluar, sin precios. Aprendizaje: cuando el cliente pide ver el temario de la nivelación, mostrarlo en el entregable y no en la ruta; y ante respuestas de Ivana que no mapean 1 a 1 a las preguntas, ejecutar todas las lecturas plausibles y decir cuál se tomó. Pendientes: transcripción, lista de departamentos y personas que la gerencia ya envió, validar el temario con quien imparta la nivelación.

## 2026-10-16 — [cliente:la-tienda-del-blumer-cai054] CAI-054: contacto de la última slide cambia a Verónica Rubio
Ivana: «coloca como contacto a Verónica». Pasó de Keiber Quintana (Director de Productos y Servicios) a **Verónica Rubio, Asesora comercial** (verubio@intezia.com, +58 422 3355505; corregido el 2026-12-17: antes decía vrubio01, que no es su correo), así que se quitó `etiqueta_contacto` y vuelve la etiqueta por defecto «Escribe a tu asesora comercial». PDF regenerado; el wrapper lo pasó a «Enviada».

## 2026-10-15 — [cliente:la-tienda-del-blumer-cai054] CAI-054 La Tienda del Blumer: selección de un perfil de Sistemas con IA (agente de filtro de CV, jornada de entrevista y formación 1 a 1)
Pedido de Ivana con el contenido en tres piezas y **Keiber Quintana (Director de Productos y Servicios, +58 424 1793974) como contacto** de la última slide: (1) un agente que filtre los CV, «en cotización, tipo un cuadro del agente»; (2) jornada de entrevista presencial con los preseleccionados y una prueba de habilidades técnicas y de IA, jornadas de 4 h y número según los preseleccionados; (3) con el candidato ideal ya elegido, 8 h de formación 1 a 1 para fortalecer sus habilidades técnicas en IA y que adopte los procesos y capacidades instalados en el proyecto en curso. Respuestas de Ivana: agente de **6 h**, cargo **Sistemas con enfoque en IA** (la visión de ruta de la DET-020), correo `kquintana@intezia.com` (no estaba registrado; sigue el patrón de los demás), **tres cuadros** de valor (Agente de CV, Jornadas, Formación 1 a 1). Compacto v3 de Habilidades en 8 slides (sin facilidad de pago), 10 campos (7 + 3 partes), 18 h con una sola jornada: como el número de jornadas es variable, el cálculo toma una y lo dicen la nota de la ruta y la inversión («cada una suma 4 h»). Decisiones mías por confirmar: división Educación y alianza «no» (de la DET-020), servicio Habilidades (por el código CAI), sin seguimiento ni garantía 30-60-90 (`seguimiento.tipo: ninguno`, `inversion.sin_garantia`; no se pidieron), herramienta de IA sin nombrar (el carril se llama «Selección de talento con IA»; Blumer usa Google Workspace), y que la decisión de contratar y publicar la vacante son del cliente (fuera de alcance). Sin Ficha ni transcripción para este proyecto: la portada usa hechos de contenido (1 agente, 4 h, 8 h), no hechos del cliente. Lecciones técnicas: (1) con 3 entregables la slide de alcance y la de entregables quedan con un hueco grande; el `overrides.css` agranda letra y aire de `.s-scope.roomy` y `.s-deliv.roomy` (no está en el canónico); (2) con 3 partes el nombre de la tarjeta cabe en una línea hasta ~19 caracteres: «Jornadas de entrevista» envolvía y chocaba con el detalle; (3) la etiqueta fija «Escribe a tu asesora comercial» no cuadra con un director: se usa `proximos_pasos.etiqueta_contacto` («Escribe a tu contacto en Intezia»); (4) `pdf-habilidades-compacto.sh` se colgó dos veces (primero en el verificador y luego en `generar-pdf.sh`, con Chrome headless): `kill -9` de todo el árbol y relanzar en segundo plano con log. Quedó en «Borrador» (el wrapper había estampado «Enviada»). **Corrección posterior (Ivana: «quita lo de valor por parte de la hoja de cotización, eso solo lo colocas cuando yo te lo indico»):** se quitó `inversion.partes`; la hoja es la estándar (7 campos, «Propuesta + inversión», descuento y total vacíos). Regla nueva: **el «valor por parte» no se pone por iniciativa propia, ni siquiera cuando el contenido parece pedir un cuadro por componente: solo cuando Ivana lo indica expresamente.** Su frase «colócalo en cotización, tipo un cuadro del agente» no bastó: ella la entendió distinto de como yo la leí. Ante una petición ambigua sobre la hoja de cotización, preguntar o usar la hoja estándar. Las lecciones (2) sobre el nombre de la tarjeta de parte siguen valiendo cuando sí se pidan.

## 2026-10-15 — [cliente:cinex-det035] Cinex DET-035: Detección de un solo equipo (Mercadeo, 7 personas) con segunda fase de Habilidades a partir de los resultados
Pedido de Ivana con la Ficha de Levantamiento de Flavia (sin transcripción): «propuesta para Cinex bajo el DET-034, la asesora es Flavia». **DET-034 ya era de Grupo Leti**: se preguntó y Ivana eligió DET-035 (siguiente libre). Respuestas: 8 h de levantamiento + 2 h de nivelación (opciones 4, 8 o 12 h), sin facilidad de pago (8 slides). A mitad de la sesión Ivana pidió reflejar que **luego entra una 2.ª fase de Habilidades estructurada con los resultados, con datos reales y no con intuición, según sus necesidades**: va en la ruta completa («Después · Habilidades», ≤ 90 caracteres) y, con redacciones distintas para no repetir, en la etapa y el entregable del Informe Final, el gancho del retorno y las notas de la inversión; no se nombran Políticas (la ficha no las menciona). Con un solo departamento y sin organigrama, las píldoras de `deteccion.departamentos` se reutilizan como «Qué miramos en cada proceso» (como en Grupo Leti); `ruta.subtitulo`, `metodo.pasos` y `practica` se reescriben porque los de Detección hablan de áreas, líderes y mano derecha. Cinex tiene licencias de Google, Claude y Copilot y espera la recomendación: el deck las nombra como dato del cliente y deja la recomendación al Informe Final. Lección técnica: `verificar-habilidades-compacto.js` puede quedarse colgado en un Chrome headless; se cierra con `kill` del proceso `node` y su Chrome y se repite. **Ajuste posterior (Ivana: «no vi reflejado las 2h de nivelación»):** la spec de Detección deja arranque y nivelación como horas internas y muestra solo el levantamiento, así que la primera versión no decía las 2 h. Se muestran con el token `{h_nivelacion}` en el texto de la etapa de nivelación (solo una etapa puede llevar `horas: true`, la del levantamiento), en el entregable «Equipo nivelado en IA» y en la duración y el programa de la inversión; si el mismo texto va en dos slides, el generador avisa de frases repetidas. Desviación deliberada de `plantillas/deteccion-compacto.md` §2 (la regla de Keiber era no repartir horas por área, no ocultar la nivelación): conviene que Ivana decida si pasa a ser norma. Quedó «Enviada» (15/10); división Educación y alianza «no» inferidas, por confirmar.

## 2026-10-15 — [cliente:fivenca-cerebros-digitales] CAI-039 Fivenca: tres hojas de cotización (1, 3 y 5 Cerebros Digitales) y paso del compacto v1 al v3
Pedido de Ivana: «ajustar la CAI-039 colocando 3 hojas de cotización para hacerlo para 1 clon, 3 clones y los 5». Se usó `inversion.etapas` con 3 hojas, pero como **opciones alternativas** y no como etapas: cada hoja (`Propuesta Económica`, `_2`, `_3`) lleva su rótulo «Opción N · …», su duración, su programa (8, 24 y 40 h, siempre 8 h por cerebro), su descuento y su total, y una nota dice que se elige una sola. «Clon» se leyó como Cerebro Digital. El deck enviado el 06/10 era un compacto **v1** (6 slides, semanas y sesiones) que el generador ya no produce, así que se rehízo en v3 (10 slides, 17 campos: 3 × 5 más Entregables y Acreditacion) y lo anterior quedó en `_anterior-6-slides/`: sin semanas ni sesiones (4 semanas y 4 sesiones de 2 h pasan al kickoff), con «Cómo trabajamos» y «Próximos pasos» con María Iribarren, sin facilidad de pago (`omitir: ["pago"]`) y retorno «a los 90 días del cierre». Lecciones: el título de una hoja de más de ~30 caracteres choca con el rótulo («Propuesta Económica · Opción N …») y `verificar-habilidades-compacto.js` no lo detecta, hay que mirar el PDF; las duraciones y la garantía de las hojas deben redactarse distintas o el generador avisa de frases repetidas (la garantía por defecto dice «habilidad»: definir `garantia_texto`); `carriles[].nombre_corto` largo desborda la tarjeta de la ruta. Quedó en «En corrección» (ya se había enviado el 06/10); sin facilidad de pago ni valores.

## 2026-10-15 — [cliente:zoom-innovacion-skills] Zoom INN-003: la formación de Gems a Skills pasa al formato compacto v3, como servicio de Innovación
Pedido de Ivana: «adaptar esta presentación al formato nuevo», con **12 departamentos**. Primero lo hice como Habilidades (CAI-054); Ivana (la propuesta «quedó bella») corrigió: **es un servicio de Innovación, se retira todo lo que diga Habilidades y el código es INN-003**. Con las claves opcionales `servicio_rotulo: "Servicio de Innovación"`, `meta_servicio: "innovacion"` y `meta_tipo` el generador compacto sirve para Innovación sin tocar su código (la spec §1 decía que no cubría Innovación: esa línea y CLAUDE.md §4.1a siguen sin actualizarse, falta que Ivana lo confirme). Los 12 departamentos: las 6 áreas de Gestión Humana, Tecnología, Operaciones, Zoom Miami, Legal y Comercial dividido en Ventas y Mercadeo (antes eran 14, con Ventas en tres equipos). Se rehizo desde cero en `datos.json` v3 (7 slides, `sin_hoja_cotizacion`, `seguimiento.tipo: ninguno`, `vocabulario.area` «departamento»); el deck canónico de 10 slides quedó en `_anterior-10-slides/` y se borró su script `customize-zoom-innovacion-skills.py` (el compacto trae el suyo). `meta.json` queda `servicio: innovacion` y código INN-003. Decisiones de diseño: (1) la plantilla exige 2 o 3 fases en columna, así que las 2 h por departamento se reparten en dos entregables de 1 h (armar la Skill y probarla y compartirla) y las líneas de trabajo son Gestión Humana, Comercial y Otros equipos; (2) la plantilla no tiene slide de opciones, así que los tres alcances (comité de 14, puestos clave de unas 120, toda la organización) van en un hecho de la portada, el subtítulo del alcance, la logística y la nota de la ruta, sin repetir la frase (el generador avisa de 9 palabras repetidas); (3) cada Skill toma su foco de la propuesta previa del equipo; (4) se pierde el Impacto con estudios (el compacto no lo lleva) y el retorno va en modo método. Lección: `entregables.compacto` con 24 entregables deja un hueco grande, mejor `columnas_por_carril: [3]`; y el wrapper del PDF vuelve a estampar «Enviada», se devolvió a «Borrador». Al pasar de CAI-054 a INN-003 el PDF cambia de nombre y el anterior queda en `_pdf-anteriores/`.

## 2026-10-15 — [cliente:zoom-innovacion-skills] INN-003 Zoom (versión anterior, ya sustituida por CAI-054): Innovación puntual de Gems a Skills, 2 h por departamento, sin hoja de cotización
Pedido de Ivana a partir del mensaje de la asesora (Anaís pidió formación en innovación con tiempo, costo y personas; Ricardo: paso a paso y presupuesto limitado): presentar tres alcances (comité de 14, puestos clave de unas 120, grupo amplio) y mencionar todos los equipos con propuesta de Zoom. Respuestas: tiempo = **2 h por departamento, puntual, no mensual** («pasar de Gems a Skills»); sin duración del ciclo; sin hoja de cotización ni mención de la tarifa por volumen; incluir IT aunque CAP-077 sigue en Borrador. Clon de `zoom-innovacion/` (INN-001) en 10 slides: se quitaron las dos hojas de precio y el roadmap cíclico (↻ pasa a ★), se agregó la slide de Departamentos (14, en 3 columnas, `.s-teams` en `overrides.css`) y bandas bajo Alcance y Departamentos. Innovación no usa la plantilla compacta (la spec §1 la excluye), así que va en el deck canónico; ahí se aplicó §4.23 (sin semanas ni sesiones). Script propio `customize-zoom-innovacion-skills.py` (cierre y Beneficios v3). Sin precio, `agregar-campo-precio.py` omite los marcadores sin fallar y quedan 12 campos (8 + 4 de cierre). Por confirmar: la lectura de los alcances con las 2 horas, la asesora, el código INN-003, dónde se crean las Skills y que Zoom ya conozca las formaciones (todas están en «Enviada», IT en Borrador). Quedó en «Borrador».

## 2026-10-15 — [cliente:ministerio-ia-ta037] TA-037 y TA-038, versión 2: cliente Hidrocarburos, sin ley ni política, sin entregables y sin networking
Pedido de Ivana, cuatro cambios en las dos propuestas: (1) quitar lo que dice «sin ley» o desprestigia al gobierno o habla de política; (2) el cliente es «Hidrocarburos», no «Ministerio de IA»; (3) «quita lo de entregables, omite esa información»; (4) quitar «Networking entre participantes e instituciones» (no se garantiza). Respuestas de Ivana a mis preguntas (opción recomendada): cliente **«Hidrocarburos» tal cual** (el pie y donde decía «el ministerio» dicen «Hidrocarburos»; la carpeta conserva el slug `ministerio-ia-ta03x`) y **entregables fuera en todo el deck**. **Cómo se hizo:** `omitir: ["proximos","entregables"]` + borrar la sección `entregables` de `datos.json`, y `vocabulario.solucion` pasa a «tema/temas» (TA-037, un tema por módulo) y «apartado/apartados» (TA-038, «una guía con doce apartados»); al omitir solo la slide, la palabra seguía saliendo en los chips de cada módulo, en los conteos de la ruta y en el título de alcance. Efecto: **5 slides en vez de 6** y **PDF sin campos editables** (sin entregables ni hoja de inversión), y el wrapper del PDF lo maneja bien. **Ley y política:** TA-037, el hecho «Sin ley» → «Marco: legal y ético…» y se quitó «Proyecto de ley en curso»; TA-038, «Sin marco legal específico» → «Base: normativa y ética de referencia», se quitó «no una ley ni un reglamento», el punto «Una ley o un reglamento… proyecto de ley» del fuera de alcance, «Insumo para la ley… Asamblea Nacional» (ahora «Referencia: lineamientos que las instituciones del sector consultan y actualizan», apoyado en las revisiones periódicas de la guía) y «Vacío normativo». **Networking:** solo estaba en la TA-037 (hito de cierre y la nota de la ruta); el hito pasa a «Cierre del programa con los casos de uso diseñados» (redacción mía a partir del laboratorio). Lo omitido (material digital, plantilla de riesgos, certificado de la universidad; documento editable, plantillas, resumen ejecutivo) queda en los supuestos como referencia para el kickoff. Sigue en el deck la tarjeta «Aliados» («se suman aliados en la universidad» y «suma aliados»): promesa parecida al networking que no se pidió quitar. Ambas siguen en «Enviada» (14/10).

## 2026-10-15 — [cliente:futve-det033] DET-033 FUTVE, versión 2: de cuatro a seis áreas y Talento Humano que aún no existe
Pedido de Ivana con la lista de áreas de la propuesta: Presidencia, Dirección General, Dirección corporativa, Dirección comercial, Talento humano y Finanzas, y la nota «Talento humano no existe pero quieren poder separar los procesos y armar unas automatizaciones para tener esa área sin necesidad de que una persona esté allí». Antes eran 4 áreas (Finanzas, Presidencia, Comunicaciones y Marketing, Talento Humano). Respuestas de Ivana a mis preguntas (todas la opción recomendada): **4 h por área = 24 h de levantamiento** (antes 16 h; total interno 26 h con las 2 h de nivelación); **Comunicaciones y Marketing sale** y con él las menciones a redes y estrategia de contenido (hecho «Falta» de la portada y ejemplo del retorno); **Talento Humano: se separan y mapean sus procesos y la automatización queda como candidata** (a logro inmediato o a Habilidades), no se promete una por área porque la regla de Keiber (§4.22) lo impide; se levanta con quien lleve hoy esos procesos, a confirmar en el arranque. Dónde se dice en el deck: el foco de la slide 2 («En Talento Humano, que aún no existe como área, separa sus procesos para poder automatizarlos»). Las áreas son cadenas simples en el esquema (`deteccion.areas`), sin nota por área, y por eso la aclaración va en `deteccion.foco`; el texto de participantes de la logística se pasó de la caja (máx. ~100 caracteres) y se dejó como estaba. Los nombres se escriben en título (Dirección Corporativa, Dirección Comercial). `meta.json` sigue en «Enviada» (14/10): el wrapper respeta el estado manual. Pendiente: si el cliente ya recibió la versión del 14/10 (esta la reemplaza) y quiénes son el líder y la mano derecha de cada área. El PDF anterior está en `_pdf-anteriores/`. Gotcha de entorno: `rm -f "$VAR"/*.png` lo bloquea el chequeo de seguridad; usar ruta literal o carpeta nueva.

## 2026-10-15 — [cliente:genica-cai044] CAI-044 Génica, versión 2: la Etapa 2 pasa de 20 procesos a 10 casos de negocio
Pedido de Ivana con un mensaje (de la cuenta, sobre lo que explicó Mauricio): «únicamente tocaría modificar la etapa 2: en vez de 20 procesos, 10 casos de negocio»; las horas bajan («no serán 120, sino menos»), a criterio nuestro; y en esta segunda versión hay que decir **«casos de negocio» y no «procesos»** (en nuestro idioma, áreas a abordar), con foco en **Tecnología, Finanzas y Talento** como áreas propietarias. No encontré en el repositorio lo que explicó Mauricio. Respuestas de Ivana a mis preguntas (todas la opción recomendada): **6 h por caso** (10 x 6 = 60 h; total **76 h** = 16 h + 60 h), **una lista de 10 casos con las tres áreas nombradas** (no hay reparto por área, así que no se inventó) y **Etapa 1 sin cambios** (40 a 60 pioneros, 2 grupos, 16 h), salvo quitar «de los 20 procesos». Qué cambió: entregables CIE-01 a CIE-10 «Caso de negocio N optimizado con Copilot» (12 entregables en total), el área «Los 10 casos de negocio», titulares y textos de ruta, método, retorno, seguimiento, hoja de inversión de la Etapa 2 (60 h) y cuota 3 («con 5 de los 10 casos de negocio ya optimizados»). El único «proceso» que queda es la definición del nivel 3 del propio cliente. Gotchas: (1) el subtítulo por defecto de «Cómo trabajamos» dice «cada proceso»: hay que fijar `metodo.subtitulo`; (2) con 10 y no 20, varios textos pasaron del máximo de su caja y se acortaron (el generador avisa); (3) `pdf-habilidades-compacto.sh` estampa «Enviada» y la fecha: se devolvió a mano a **Borrador** (estado anterior, pasa por revisión interna) y se reindexó. Pendiente de servicio: que 6 h bastan para un caso de negocio, que puede ser más amplio que un proceso, y cuántos casos tiene cada área. Los PDF anteriores quedan en `_pdf-anteriores/`.

## 2026-10-14 — [cliente:grupo-leti-det034] DET-034 Grupo Leti: Detección técnica acotada a los casos de uso, no por áreas
Pedido de Ivana con el resumen de Flavia Martínez (sin Ficha ni transcripción): Detección técnica para el responsable técnico de Grupo Leti (Microsoft y SAP; su equipo no crece y las áreas le piden ayuda). Respuestas: Educación, sin alianza, **12 h de levantamiento** en global (opción elegida entre 8, 12 y 16), y la unidad se nombra solo «Grupo Leti» (sin nombre de gerencia). Luego: «solo es una propuesta de Detección, lo demás omítelo» → sin ruta completa (`ruta_completa: []`), sin Políticas, Habilidades ni Innovación, sin «la etapa que sigue» en las notas de inversión; sin facilidad de pago (`omitir: ["pago"]`, criterio ya habitual); 8 slides. **Cómo se adaptó el formato a «una sola unidad»:** un solo «área» a auditar («Casos de uso de Grupo Leti»), sin nivelación (su equipo ya usa Copilot y prompts), etapas Arranque · Levantamiento · Clasificación · Priorización · Informe Final, entregables propios (casos clasificados en tres vías: Copilot, automatización o desarrollo; arquitectura sugerida; Mapa de Calor; logros inmediatos) y método sin «líder y mano derecha» (con «Revisión humana» como práctica). Las píldoras de `departamentos` se reutilizaron como «Qué miramos en cada caso» para no dejar vacía la tarjeta (en `programa.md` salen rotuladas «Departamentos»). `overrides.css` agranda las tarjetas de la slide 3, que sin ruta completa quedaba con media lámina vacía. **Fuera de alcance** (propuesta de redacción de Intezia por confirmar con el equipo técnico): licencias, cambios en SAP, y que los logros no incluyen integraciones con SAP ni orquestación compleja. No se nombran n8n, Copilot Studio, skills de Claude ni el caso de La Mundial; «Copilot» sí, porque es la plataforma del cliente. `meta.json` en «Enviada» (14/10); el `tipo` se corrigió a mano porque el generador lo escribía con «nivelación».
**Segunda ronda (mismo día), contexto de Flavia tras hablar con el equipo:** (1) **Qué construye Intezia:** agentes en Copilot Studio, skills de Claude y asistentes sobre los documentos del cliente (RAG) con las integraciones que requieran y siempre con asesoría; n8n lo construye el equipo del cliente («somos partners, formamos y acompañamos, no asumimos la construcción»); fuera: integraciones con SAP y orquestación compleja de agentes, **a la espera de la lectura de David**. En el deck: los logros inmediatos dicen «agentes en Copilot Studio y asistentes sobre sus documentos» (RAG sin sigla, §4.12); «Quién construye» aclara que las automatizaciones las construye el equipo del cliente con la arquitectura sugerida por Intezia; el fuera de alcance deja de decir «desarrollos a la medida» y dice que SAP y la orquestación no se construyen como logros y el Informe Final los dimensiona. **No se nombran** n8n ni las skills de Claude (las políticas vigentes del cliente obligan a usar solo Copilot) y la «formación y acompañamiento» queda fuera por ser de la etapa de construcción. (2) **Mapear las políticas de IA vigentes** (el cliente ya las tiene): entra como píldora «Políticas de IA vigentes» (slide 2, ahora 7 píldoras), dentro de la tarjeta «Informe Final y hoja de ruta» (el máximo son 6 entregables) y en el Programa de la inversión; el deck **no menciona la propuesta de Políticas** (Ivana: solo Detección). (3) **Bug de proceso:** el generador reescribe `meta.json → tipo` con «nivelación» en cada regeneración; la salida limpia es la clave `meta_tipo` en `datos.json` (ya puesta). Texto de `datos.json` más corto en el Programa (la línea de 71 caracteres dejaba «caso.» huérfano en el campo).
**Tercera ronda, pedido de Ivana:** «quita la palabra desarrollo de toda la propuesta y puedes mencionar a n8n». (1) La tercera vía pasa de «desarrollo» a **«construcción a la medida»** (en frases: «se construye a la medida», «qué construir primero»); se quitó también «desarrollar» y el supuesto/brief ya no citan la palabra. Ocho apariciones en el deck (portada, slide 2, ruta, entregables, retorno y su banda final). El texto de la etapa Clasificación pasó a «se asigna a la vía que necesita» porque el nombre más largo hacía repetir 9 palabras entre portada y ruta (aviso del generador). (2) **n8n se nombra una sola vez**, en «Quién construye» (slide 4): «Las automatizaciones, con n8n, las construye el equipo de Grupo Leti, con la arquitectura sugerida por Intezia». No se dijo que Intezia es partner de n8n ni que forma y acompaña (decisión mía, a confirmar): es de la etapa de construcción. Las skills de Claude siguen sin nombrarse. Sin `desarrollo` en PDF, campos, HTML, `programa.md` ni `datos.json`.
**Cuarta ronda, pedido de Ivana:** «nosotros no construimos, quita también esa parte de construcción a la medida, nada de construir» y, a mitad del turno, «no lo nombres, deja Copilot o automatización». (1) **Dos vías** en todo el deck: «Copilot o automatización» (portada «dos vías», slide 2, ruta, entregables, retorno y banda final); la tercera vía no se nombra. (2) **Nada de construir:** se quitó «Quién construye» (slide 4: sin esa caja, «Por qué en este orden» ocupa todo el ancho), el paso «Construimos» pasó a «Mejoramos», «cómo construirlo» pasó a «la solución recomendada» y «qué construir primero» a «por dónde empezar» o «qué atender primero». n8n se quitó también (su única mención era la frase de quién construye). El PDF no contiene «constru», «a la medida», «desarrollo» ni «n8n». (3) **Logros inmediatos:** siguen porque son regla de la Detección (≥ 3, §4.22; el generador no permite 0), pero redactados sin construir: «mejoras en uso desde el primer día, identificadas con el equipo en el levantamiento». **Decisión mía por confirmar con Ivana**: si tampoco van, hay que cambiar el generador. (4) **Generador:** `metodo.quien_construye` puede ir vacío para omitir esa caja (una línea en `chequear_tipos`, junto a la excepción de `nombre_pie`); sin la clave, el valor por defecto la vuelve a poner. Los seis ejemplos de la prueba de aceptación generan sin errores y con las holguras en verde. La spec (`plantillas/deteccion-compacto.md`) no se tocó: falta documentar la opción.
**Quinta ronda, pedido de Ivana:** «no mencionaste n8n y quiero que lo agregues». En la ronda anterior había quitado n8n por mi cuenta (su única mención era la frase de quién construye) y se lo dije, pero ella lo quería: **n8n se nombra junto a «automatización»**, no en una frase de quién construye. Dos sitios: slide 2 («qué se automatiza con n8n») y slide 5 (tarjeta «Casos clasificados»). La portada sigue en «Copilot o automatización». No se dice que Intezia sea partner de n8n ni que forme o acompañe (Flavia lo llama «nuestra mejor carta»: si se quiere, se añade). Lección: cuando el usuario dice «puedes mencionar X», es una instrucción de incluirlo, no una opción que se pueda descartar si la frase donde iba desaparece; ubicarlo en otro sitio.

## 2026-10-14 — [cliente:ministerio-ia-ta037] TA-037 y TA-038 Ministerio de IA: dos talleres del sector público, sin tiempo ni inversión
Pedido de Ivana con un documento de trabajo de Intezia (PDF de 9 páginas, «Propuestas de IA responsable para el sector público»): «usa todo, solo omite la parte del tiempo y la económica». **TA-037** = Propuesta 1, programa universitario de IA responsable y modelos locales (5 módulos: marco legal y ético, modelos locales, datos y soberanía, casos sectoriales y laboratorio; 5 entregables con `incluye`). **TA-038** = Propuesta 2, guía de gobierno de IA y datos (12 apartados del documento en 4 bloques, proceso de elaboración como ruta en 3 fases). Respuestas de Ivana a las preguntas bloqueantes: ambas **talleres** (Habilidades compacto, aunque la guía por contenido sería Políticas, cuyo formato sigue pendiente), Educación, sin alianza, y la **asesora la dirá después**. Sin Ficha ni transcripción: la portada usa hechos que el propio documento declara (sin ley específica, 3 niveles de datos, proveedores externos), con la fuente dicha como «no son mediciones del ministerio». **Cómo se omitió el tiempo:** el generador exige horas enteras ≥ 1 por entregable, así que se pusieron **marcadores de 1 h** y `overrides.css` oculta los únicos 4 sitios donde se ven (`.rg-front-meta` y `.rg-h i`); anotado en `supuestos` y en el brief. Si se repite el pedido, lo limpio es una opción `sin_horas` en el generador (no se hizo: tocaba un script de 3.700 líneas y la prueba de aceptación de los seis ejemplos). **Cómo se omitió lo económico:** `sin_hoja_cotizacion: true` (6 slides, solo 2 campos en el PDF). **Sin asesora:** `omitir: ["proximos"]` (el generador exige `proximos_pasos.asesora`); al conocerla, agregarla, quitar el omitir y regenerar. `meta.json` vuelve a «Borrador» porque el deck no es enviable sin la última slide. **Decisiones de redacción:** `seguimiento.tipo: "ninguno"` y `retorno.metas` propios con los indicadores de éxito del documento; en la TA-038 el vocabulario «entregable» se mantiene (la slide 5 lo fija), y la guía lo explica como «uno por cada apartado»; el reparto de apartados por fase (1-3 base, 4-10 borrador, 11-12 cierre) es propuesta de Intezia porque el documento solo da las fases; se quitaron afirmaciones que el documento no hace («con las mismas preguntas», «no se cargan datos sensibles»). **No va al deck:** las duraciones (sesiones de 2 h, medio día o día completo, 10 semanas), la estructura de inversión por rubros, el «orden recomendado» (primero la guía) y las preguntas de la siguiente reunión: quedan en el brief. Las dos propuestas sí se mencionan entre sí (el programa registra casos como insumo de la guía y la guía vincula la formación con el programa), porque el documento mismo las conecta.
**Segunda ronda (mismo día), pedido de Ivana:** (1) «sesiones de 2 h y solamente eso, nada de cantidades de sesiones»: excepción a §4.23, que bloquea la palabra «sesiones». Se resolvió por la salida que ya existía, `frases_ok: ["sesiones de 2 h"]` en el `datos.json` (el generador quita esas frases antes de revisar el calendario), y se **ajustó `scripts/verificar-propuesta.sh` para que su revisión §4.23 también respete `frases_ok`** (antes bloqueaba el PDF aunque el generador lo aceptara; sin `frases_ok` el comportamiento no cambia). Solo se dice la duración de cada sesión: nunca cantidad, agenda ni fechas. (2) «Esto es para hidrocarburos, colócalo en el título y adapta el contenido»: título «… en hidrocarburos» (TA-037; con «en el sector hidrocarburos» el titular medía 85 caracteres y el máximo con el código es 83) y «… para el sector hidrocarburos» (TA-038); en la TA-037 los casos sectoriales se adaptan (sísmica, emisiones y atención ciudadana se conservan; drones y sensores agrícolas pasan a «drones y sensores en instalaciones», adaptación de Intezia por confirmar), «participantes por sector» pasa a «por institución» y los participantes son funcionarios del ministerio y de empresas públicas de hidrocarburos; en la TA-038 cambian el alcance, la introducción y los indicadores, y los 12 apartados no. (3) «No tiene asesora, omite ese campo»: la slide de próximos pasos queda omitida de forma definitiva y los PDF quedan en «Enviada» (ya no hay pendiente que impida el envío). Sin Ficha ni transcripción, el cliente sigue siendo el Ministerio de Inteligencia Artificial y Eficiencia Productiva: si el destinatario es otro, solo cambia el nombre.

## 2026-10-14 — [cliente:futve-cai053] CAI-053 FUTVE: Cerebro Digital de 6 h para la Presidencia en compacto v3
Ivana pidió el Cerebro Digital de 6 h («ya tienes el contexto»: la Ficha y la transcripción de la DET-033), asesora Verónica Rubio. 1 cerebro, 3 entregables de 2 h (Base, Grafo y Uso), sin facilidad de pago; estructura de la CAI-046 (3 bloques de 1 entregable) con `incluye` y letra mayor en la slide 5 vía `overrides.css`. El presidente ya tiene un cerebro propio en Claude Code con Obsidian, así que el primer entregable ordena lo que ya funciona (propósito, memoria, criterio, línea base) en vez de enseñar Claude desde cero, y el deck no dice «desde cero». Se nombra Claude Code solo para su cerebro actual. Licencia: la cuenta de la Presidencia, sin valor de lista. Ninguna de las dos propuestas (DET-033 y CAI-053) menciona a la otra. `meta.json` en «Enviada» 14/10.

## 2026-10-14 — [cliente:futve-det033] DET-033 FUTVE: Detección de 18 h en 4 áreas, plantilla compacta v3
Ivana pidió la propuesta con la ficha y la transcripción de la reunión del 13/10 (Verónica Rubio). 4 áreas como las nombra el cliente (Finanzas, Presidencia, Comunicaciones y Marketing, Talento Humano) x 4 h = 16 h de levantamiento (lo único visible) + 2 h de nivelación para los 6 a 8 jefes de área en un grupo; arranque aparte, al menos 3 logros inmediatos, sin facilidad de pago, Habilidades como segunda fase y sin Políticas. El foco del levantamiento es el camino de la información hacia las decisiones de la dirección, no un frente prioritario (el interés del cliente guía, no estructura). Quedan fuera del deck: nombres, el cerebro personal del presidente, el servicio previo y el reto de llenar los estadios. Para el nombre sin artículo: `nombre_pie` con «la FUTVE» dejaba el pie en minúscula, por eso se escribe «FUTVE». La transcripción llegó cortada a los ~53 de 59 min. `meta.json` en «Enviada» 14/10.

## 2026-10-14 — [cliente:maenca-cai052] CAI-052 Maenca: 2 Cerebros Digitales de 8 h en compacto v3
Ivana pidió la propuesta con la ficha (13/10) y la transcripción de la reunión: 2 Cerebros Digitales con 8 h cada uno (16 h; la referencia de 6 h no aplica «en este caso»), asesora Verónica Rubio. 4 entregables de 2 h por cerebro (Base, Grafo y dos de Uso, con una segunda Skill ligada a los procesos de la ficha); un cerebro por rol (solución y presupuesto; precios unitarios y cómputos), sin nombres de personas. Sin facilidad de pago. Con solo 2 áreas la slide 5 quedaba medio vacía: se usaron las viñetas `incluye` y se subió la letra en `overrides.css` (el modo `roomy` no se activa con `incluye`). Por confirmar: dónde corre el cerebro (Claude Code o Projects), quién contrata la cuenta de Claude, la validación del segundo socio. `meta.json` en «Enviada» 14/10.

## 2026-10-14 — [cliente:decamino-market-cai051] CAI-051: hoja de inversión sin división por etapas y sin logros inmediatos
Instrucción de Ivana: «en la hoja de cotización quita la división por etapas, ya que no es así» y «quita los logros inmediatos: solo vamos a abordar los procesos mencionados y descritos». Cambios en `datos.json`: se retira `inversion.partes` (y `etiqueta_suma`): queda una sola caja de valor (PrecioBase, Descuento, PrecioTotal; el PDF pasa de 9 a 7 campos); la duración ya no dice «en 2 fases» y el programa no separa levantamiento y construcción. Los entregables de levantamiento pasan a «Levantamiento de X» (sin «y logro inmediato») y sus viñetas salen del propio proceso descrito en la ficha; fuera «logro inmediato» de portada, método, ruta, fases y valor inmediato. Las horas no cambian (36 h). Por qué: el levantamiento no abre procesos nuevos ni se cobra por etapas; el cliente describió tres procesos y solo esos se abordan.

## 2026-10-13 — [cliente:decamino-market-cai051] CAI-051 pasa a Habilidades puro: «detección» = levantamiento de información, y todas las áreas a 8 h de construcción (36 h)
Instrucción de Ivana: «donde diga detección será tomado como levantamiento de información, ya que es un servicio de Habilidades y solo eso; no puede decir detección en ningún lado» y «estandariza todas a 8 h de construcción». Cambios: `servicio_rotulo` retirado (eyebrow «Servicio de Habilidades»), `meta_servicio: habilidades` (antes `deteccion`), carril «Habilidades», fase «Levantamiento» (4 h por área, 12 h) y fase «Uso» (8 h por área, 24 h): **36 h** en total, 12 h por área (dentro de la pauta de Habilidades de 8 a 12 h). Entregables «Levantamiento y logro inmediato de X» (antes «Diagnóstico…»). Se retiraron los productos del otro servicio (Mapa de Calor, Reporte Final, hoja de ruta): su función («qué se construye en cada área y qué herramienta de IA se recomienda») pasa al hito «Prioridades», resultado del levantamiento; **decisión del sistema por confirmar con Ivana**. `inversion.partes` se conserva como dos cajas, «Levantamiento» (12 h) y «Construcción» (24 h). Titular de portada «Soluciones de IA en compras, costos e inventario de Decamino Market» (con «Levantamiento y…» el nombre del PDF se cortaba a 82 caracteres). PDF regenerado y revisado página por página, 9 campos, sin «Detección» en deck, PDF, programa ni acroforms. El PDF anterior (32 h, con el nombre del otro servicio) queda en `_pdf-anteriores/`. Regla reusable en memoria: `habilidades-puro-sin-nombrar-deteccion`.

## 2026-10-13 — [cliente:decamino-market-cai051] CAI-051 Decamino Market: combo Detección + Habilidades de 3 áreas, 10 h por área (30 h), en compacto v3
Pedido de Ivana con Ficha de Verónica Rubio (12/10), resumen de la reunión de Meet y material del cliente (orden de compra, hoja de costos, pedido #2459): «2 sesiones de levantamiento por área más las de construcción, 10 h por área, o avísame si necesita algo más». La ficha define **una sola área** («Compras, inventario y costeo») y dos procesos, así que se preguntó (conteo y lectura de las horas, como pide `lineamientos-horas-deteccion-habilidades`): Ivana eligió **3 áreas** (precios de proveedores, costos por orden, inventario diario) y **10 h en total por área** = 4 h de Detección + 6 h de construcción: 12 + 18 = **30 h**. Se hizo como DET-023: formato de Habilidades v3 con `servicio_rotulo`, `meta_servicio: deteccion` (código CAI- por decisión de Ivana), dos fases (Mapa y Uso), por área «diagnóstico y logro inmediato» (4 h) y «solución construida y en uso» (6 h), `inversion.partes` (Detección 12 h y Habilidades 18 h), sin facilidad de pago. Herramienta de IA sin nombrar (la ficha: «esperan la recomendación»; la da el Reporte Final); sin Fundamentals (la regla suma 2 h: se avisó); `incluye` en los 6 entregables para que la slide 5 no quede vacía. Gotchas del generador: «precio» se bloquea aunque sea el nombre de lo que se automatiza (`frases_ok` con frases exactas: «Precios de proveedores», «listas de precios», «mejor precio»); «facturas» en los próximos pasos choca con §4.15; con 2 fases la ruta pide celdas solo F1 y F2. Contexto interno que no va al deck (brief.md): la salida del único empleado que conocía el proceso, presupuesto ajustado, temporada alta y que el pedido #2459 trae datos personales de un cliente final. **Ajuste del mismo día:** Ivana subió **Costos por orden a 8 h de construcción** (el proceso con más piezas, como se le había señalado): 12 h de Detección + 20 de Habilidades = **32 h** (Costos por orden 12 h; las otras dos, 10 h cada una). El sistema había dicho «34 h» por error al proponerlo (eran 2 h sobre 30): con Fundamentals serían 34 h. Los textos de horas por área pasaron a «de 6 a 8 h» y la casilla de Habilidades a 20 h.

## 2026-10-13 — [cliente:banco-activo-cerebros-digitales] CAI-027 Banco Activo: del canónico de 14 slides a la plantilla v3, con 9 Cerebros Digitales (54 h)
Pedido de Ivana: «ajustar la CAI-027 al nuevo formato y ahora son 9 cerebros digitales». Rehecha en el compacto v3 de Habilidades (8 slides, `omitir: ["pago"]`): **9 Cerebros Digitales de 6 h = 54 h** (antes 5 × 6 h = 30 h), 3 entregables de 2 h por persona que reexpresan los 3 módulos de la versión enviada (propósito y prompts base · Project, grafo en Obsidian y Skill · cerebro conectado y proceso automatizado), 27 entregables, fases Base/Grafo/Uso. El deck anterior quedó en `_anterior-14-slides/` (con su PDF y `customize-banco-activo-cerebros-digitales.py`, retirado de `scripts/`). Cambios que el formato impone: sin calendario con fechas (kick-off del 08/10 y 15 sesiones), sin slide de Impacto (se fue la referencia anónima del sector financiero) y sin certificado de participación. **Se conservó el obsequio** («el Cerebro Digital de la Presidencia va por cuenta de Intezia») como tercera nota de la inversión; la hoja nueva trae fija la etiqueta «Descuento» y el aviso «Descuento válido por 15 días» que la versión enviada había quitado. Sin mencionar el acceso a Claude desde Venezuela (criterio de Ivana, Simple TV y Go Pharma). Gotchas del generador con 9 áreas de una sola herramienta: `alcance.compacto: true` (con 9 filas excedía ~25 px) y `carriles[].nombre_corto` «Claude» (con «Claude y Obsidian» el conteo «27 entregables» se salía de la tarjeta de la ruta, −37 px). Por confirmar: si el obsequio sigue con 9, quiénes son los 9 (el lead dice «líderes», la logística aún «línea directiva»), si va el certificado, los 3 datos de portada contra la Ficha (no está en el repo), valores y facilidad de pago.

## 2026-10-13 — [cliente:simple-tv-cai045] CAI-045: las 4 casillas de valor pasan a Webinar, TI, Corporativo (resto de áreas) y Claude
Ivana redefinió las 4 casillas de `inversion.partes` (antes: Webinar, Levantamiento, Dos temarios de Copilot y Claude, elegidas por el sistema el mismo día): **Webinar · TI · Corporativo (resto de áreas) · Claude**. Detalles de cada tarjeta: «Toda la organización», «28 personas», «42 personas», «10 directivos» (sin horas: el levantamiento de 12 h, una hora por cada una de las 12 áreas, no tiene casilla y queda incluido en el valor de TI —IT e Ingeniería— y de Corporativo —las otras 10 áreas—; con horas por casilla sumarían 45 h y no 57 h, lo que confundiría con la Duración). El nombre de la tercera va «Corporativo, resto de áreas» (con paréntesis en dos líneas partía a tres). Holguras y verificador en verde; PDF de 8 páginas con `PrecioParte1..4`; `CAI-045 Temarios.pdf` apartado y devuelto idéntico; `meta.json` en Borrador. Sin cambios en scripts. **Por confirmar con Ivana o ventas:** cómo se reparte el valor del levantamiento entre TI y Corporativo. Sigue sin resolver el pedido de segmentar el grupo corporativo de 42 personas.

## 2026-10-13 — [cliente:andromeda] DET-016 Andrómeda: Fundamentals en 4 grupos (8 h), sin Ekiipago/Neoplata, Conectium y Spinmovil como 2 líneas: 40 h
Mensaje del equipo de servicio pegado por Ivana: Fundamentals en 4 grupos (Tecnología + Publicidad + Transformación Digital; Finanzas; Legal + Talento Humano; línea de negocio Conectium y Spinmovil), 8 h; «sacas la otra línea de negocio y estas las separas en 2»; «quedaría 8 horas de fundamentos, 36 de detección». El texto era ambiguo y **el día tuvo cuatro versiones**: (1) 8 h + 32 h = 40 h, (2) 8 h + 36 h = 44 h con Conectium y Spinmovil separadas (confirmado dos veces por Ivana tras dos preguntas, una con la respuesta cortada), (3) la misma 44 h con **una sola línea de negocio** («es solo 1 línea de negocio» + «corrige lo que dice 2 líneas de negocio por toda la propuesta»), y (4) **la final, dicha por Ivana: seis áreas + dos líneas de negocio (Conectium una, Spinmovil otra), 8 h de Fundamentals + 4 h por cada una de las 6 áreas + 4 h por cada línea = 40 h en total (32 h de levantamiento)**. Salen Ekiipago y Neoplata. Para la versión final se rearmó el `datos.json` desde el original (sin arrastrar las reescrituras al singular de la versión 3): `deteccion.areas` en 8, `horas: {levantamiento 32, nivelacion 8}`, etapa Nivelación («8 horas de Fundamentals en 4 grupos: 3 de áreas y 1 de las líneas de negocio»), foco, Programa, `meta_tipo`, origen, supuestos y pendientes; el título de portada y el nombre del PDF vuelven a «en 6 áreas y 2 líneas». La composición de los 4 grupos solo queda en `supuestos` (y por tanto en `programa.md`) y en el brief, no en el deck (§4.23: los grupos se acuerdan en el kickoff); el deck sí muestra las horas de Fundamentals (a pedido del usuario, la plantilla las deja internas) y el número de grupos. Sin cambios en el generador. Holguras y verificador en verde; PDF de 8 páginas; `meta.json` sigue en «Enviada» (2026-09-20; el wrapper respeta lo manual). **Ajuste final del mismo día:** Ivana pidió quitar «dentro de las 2 líneas de negocio» («míralo como si fuesen áreas aparte») y luego aclaró «son las 6 áreas más 2 líneas de negocio, así es que debe reflejarse»: se **quitó solo el texto de foco** del alcance (`deteccion.foco`, que decía que las 6 áreas se auditan dentro de las líneas) y el hecho de portada pasó a «…en las áreas transversales ni en las líneas de negocio»; el resto sigue como «6 áreas y 2 líneas». Un intento intermedio de hablar solo de «8 áreas» (título, PDF y textos sin la palabra «línea») se descartó al leer la aclaración: ante dos mensajes seguidos que parecen contradecirse, esperar el segundo antes de reescribir en bloque. **Lección:** ante un mensaje con totales que no cuadran con el desglose, el desglose por unidad (4 h por área y por línea) era la pista correcta; las 36 h del mensaje eran el total viejo (4 h + 32 h). **Pendiente:** recalcular el valor de Detección con 40 h y confirmar con la asesora el foco de Conectium y Spinmovil y los asistentes de cada grupo.

## 2026-10-13 — [cliente:go-pharma-cai050] CAI-050: sin subtítulo en «Cómo trabajamos» y sin hoja de facilidad de pago
Ivana pidió (1) retirar de la página 3 la frase «El equipo participa en cada construcción; en lo financiero, la IA propone y una persona aprueba» y (2) quitar la hoja de plan de pago. (1) Era el `metodo.subtitulo`: como el generador rechaza cadenas vacías y, sin la clave, pone el subtítulo estándar («Trabajamos junto a quien ejecuta cada proceso…»), se añadió la clave opcional **`metodo.sin_subtitulo: true`** (no pinta el `<p class="sub">`); el aire que dejaba el subtítulo lo da `overrides.css` del deck (`.s-method:not(:has(.sub)) h2 { margin-bottom: 24px }`). La salida de los decks con subtítulo no cambia. (2) `omitir: ["pago"]` y se borró el bloque `pago` de `datos.json` (el plan 30/25/25/20 queda documentado en `supuestos` y `brief.md` por si ventas lo retoma): 10 slides, sin campos `PagoCuota1..4`; desaparece el aviso de `pago.facturacion`. «La IA propone y la persona aprueba» sigue solo en el detalle de dos entregables (COM-4 y ADM-2), no en la página 3. Holguras y verificador en verde; `meta.json` devuelto a Borrador. **Pendiente:** documentar `sin_subtitulo` en `plantillas/habilidades-compacto.md` §5 (estructural, confirmar).

## 2026-10-13 — [cliente:simple-tv-cai045] CAI-045 Simple TV: 4 casillas de valor por componente en la hoja de cotización
Ivana: «agregando a la hoja de cotizacion 4 casillas para darle valor a cada componente del lado izquierdo como lo hemos venido haciendo». Se volvió a `inversion.partes` (el recuadro de valor que ella misma quitó el 09/10 cuando eran 3), ahora con **4 casillas**: Webinar de lanzamiento (2 h), Levantamiento de información (12 h), Dos temarios de Copilot (40 h: TI 24 + corporativo 16) y Claude para directivos (3 h); cada hora cae en una sola casilla (suma 57 h). El pedido no nombraba las 4: se partió «Habilidades con Copilot» en levantamiento y temarios (alternativa no usada: casillas TI y corporativo por separado, sin casilla de levantamiento); **confirmar con Ivana**. **Cambios en scripts:** `generar-habilidades-compacto.py` admite de **2 a 4** partes (con 4: nombre en 2 líneas de ~14 caracteres y detalle de 1 línea de ≤ ~20; el aviso lo dice) y los tokens aceptan **sumas de áreas**: `{h_area_ti+corp}` = `{h_area_ti}` + `{h_area_corp}` (también frentes o fases con el mismo prefijo); `agregar-campo-precio.py` reconoce 4 partes (`PrecioParte1..4`, sin cambio de geometría: ancho de tarjeta = (480 − 12·(k−1))/k). **CSS:** el modo de 4 tarjetas (nombre 11 px, detalle 9,5 px, relleno 8 px) vive en el `overrides.css` de la CAI-045 con `:has(> .parte-card:nth-child(4))`, **no** en el canónico: promoverlo a `plantillas/habilidades-compacto-canonico/habilidades-compacto.css` y documentar «2 a 4 partes» y la suma de tokens en `plantillas/habilidades-compacto.md` §5 requiere confirmación (archivos estructurales). Etiquetas: «Valor por componente» y «Suma de los componentes» (sin número, porque el Alcance dice «tres componentes»). La línea del Programa se alineó con las casillas (levantamiento 12 h y dos temarios 40 h, no «52 h»). Holguras y verificador en verde, PDF de 8 páginas con `PrecioParte1..4`, `PrecioBase` (suma), `Descuento`, `PrecioTotal`, `Programa`, `Notas`. `CAI-045 Temarios.pdf` se apartó antes del wrapper y volvió idéntico (`cmp`); `meta.json` se devolvió a Borrador. **Sigue sin resolver** el pedido de segmentar el grupo corporativo de 42 personas (ya son 2 grupos de hasta 25: 16 h).

## 2026-10-13 — [cliente:go-pharma-cai050] CAI-050 Go Pharma: una hoja de cotización por etapa, sin chips de entregables y sin el riesgo de bloqueo de Claude en Venezuela
Correcciones de Ivana sobre la CAI-050 (3 etapas, 64 h, 11 slides ahora): (1) **slide 2**: se quitaron los chips amarillos «N entregables» de cada fila con `alcance.sin_conteo_por_fila: true` (el conteo del encabezado, «18 entregables · 6 bloques», se mantiene; mismo criterio que la CAI-045); (2) **slide 3**: se quitó el punto «Riesgo de bloqueo» (Venezuela sin soporte oficial de Claude, cuentas bloqueables, respaldo en Gemini) y también las frases que lo aludían («para que un bloqueo de cuenta tenga un efecto acotado», «nadie depende de una sola cuenta»): **eso no se dice en el deck**; sigue como nota interna en `brief.md` y `supuestos` (sin prometer VPN); (3) **hojas de cotización**: una por etapa, cada una con sus áreas y sus horas (Etapa 1: charla 2 h; Etapa 2: Comercialización 24 h, Operaciones 14 h, Administración 12 h = 50 h, con garantía; Etapa 3: dos clones de 6 h = 12 h, con garantía), en lugar del recuadro de valor por etapa en una sola hoja. **Cambio en el generador** (`scripts/generar-habilidades-compacto.py`): `inversion.etapas` admite 2 **o 3** hojas (nueva clave de slide `inversion3`, campos `PrecioBase_3`, `Descuento_3`, `PrecioTotal_3`, `Programa_3`, `Notas_3`; `agregar-campo-precio.py` ya soportaba N hojas) y hay tokens nuevos por área `{n_area_<id>}` y `{h_area_<id>}` (id en minúsculas) para que cada hoja diga las horas de sus áreas sin escribirlas a mano. Regresión: los 6 ejemplos y la CAI-044 (2 hojas) generan igual, holguras en verde. **Pendientes:** documentar las dos novedades en `plantillas/habilidades-compacto.md` §5 y en CLAUDE.md §4.21 (archivos estructurales, requieren confirmación); la facilidad de pago sigue siendo una sola (4 cuotas 30/25/25/20 sobre la suma): si cada etapa se aprueba por separado, revisar si las cuotas deben ir por etapa u omitirse. `meta.json` se dejó en Borrador (el wrapper del PDF lo había pasado a Enviada).

## 2026-10-13 — [cliente:andromeda] DET-016 Andrómeda rehecha en la plantilla compacta de Detección (8 slides, 36 h)
Tras la ampliación de abajo, el usuario pidió «hazla en el formato nuevo»: el combo Detección + Políticas se rehízo con `datos.json` (`formato: deteccion`, `servicio_rotulo` «Servicio de Detección y Políticas», sin facilidad de pago). Las 6 áreas transversales y las 2 líneas de negocio van como 8 áreas a auditar; horas en global (4 h de Fundamentals a la vista por pedido del usuario, aunque la plantilla las deja internas: se muestran con `{h_nivelacion}` en la etapa de nivelación y con `{h_total}` en la Duración; 32 h de levantamiento; 36 h en total); Políticas como etapa 5 de 6, entregable «Marco de gobernanza de IA» y segunda caja de valor (`inversion.partes`). Gotchas: la plantilla no tiene formato propio para Políticas ni ruta de varios servicios (la ruta completa solo dice «Ahora», porque Habilidades quedó fuera); `inversion.partes[].detalle` debe caber en una línea (~35 caracteres) o la holgura falla por -0,5 px; con 6 etapas los títulos de 13 caracteres caben aunque el generador avise. El deck de 12 slides y su `customize-andromeda.py` (retirado de `scripts/`) quedaron en `_anterior-12-slides/`. Sin transcripción: la fuente es la ficha y las notas de la asesora.

## 2026-10-13 — [cliente:andromeda] DET-016 Andrómeda: +10 h de Detección (2 Fundamentals de 2 h + 8 sesiones de 4 h = 36 h; antes 26 h)
El usuario pidió +2 h de Fundamentals para las 2 líneas de negocio (Conectium/Spinmovil y Ekiipago/Neoplata) y +4 h de Detección por cada línea (+10 h). Antes las líneas solo acotaban el universo de las 6 áreas; ahora tienen sesiones propias. Se modificó el deck canónico de 12 slides (el pedido fue modificar, no rehacer: sigue sin pasar a la plantilla de §4.22) sin slide nueva: la 6 cubre las 2 Fundamentals y la 7 las 8 sesiones de 4 h. Hubo que acortar las slides 3, 5 y 8 por desborde. Se actualizaron `acroforms.json`, `customize-andromeda.py` (cierre), `programa.md` (seguía en 3 áreas y 14 h) y se archivó el PDF enviado en `_pdf-anteriores/`. El contenido de las sesiones de línea es propuesta del sistema (misma estructura de 4 h); el valor de la Fase 1 queda por recalcular (campos vacíos para ventas). `meta.json` sigue en Enviada (2026-09-20).

## 2026-10-13 — [cliente:go-pharma-cai050] CAI-050 Go Pharma: 3 etapas con valor propio (charla 2 h, Comercialización y otras áreas 50 h, 2 clones digitales 12 h), 64 h, con facilidad de pago
Go Pharma no aprobó el monto global anterior por flujo de caja y quien aprueba el presupuesto no estuvo en la reunión, así que María pidió una propuesta por etapas que muestre el valor por sí sola. Compacto v3 con `por_fases` (Etapa 1, 2 y 3; la 2 destacada), un solo carril «Claude y Google Workspace» y combo Detección + Habilidades (`servicio_rotulo`, `meta_servicio: deteccion`, como CAI-032). **Valor por etapa con `inversion.partes` (3 cajas + suma)**: `inversion.etapas` solo soporta 2 hojas, así que el descuento y el total son uno solo; si se quiere descuento por etapa hay que extender el generador a 3 hojas. **Horas propuestas por el sistema** (María no las dio): 2 h de charla; Etapa 2 = 4 h de levantamiento por área + 8 a 12 h de Habilidades (Comercialización 24 h con el CRM GoHighLevel, Operaciones y Atención al cliente 14 h, Administración y Finanzas 12 h); Etapa 3 = 6 h por Cerebro Digital × 2. Los clones se llaman «Clon digital 1» y «Clon digital 2» (sin nombres del cliente, como CAI-039). **Riesgo de bloqueo de cuentas en Venezuela dicho de frente** a pedido de María, sin VPN: Venezuela no tiene soporte oficial de Claude (verificado el 13/10/2026), se empieza con pocos perfiles, la información vive en el Drive del cliente y el respaldo es Gemini en Workspace (por confirmar que su plan lo incluye). **Retorno en modo método:** la minuta solo trae frecuencias, no tiempos, así que no se calculan horas liberadas por mes (no se inventan); con los tiempos del cliente se pasa a `cifras`. Facilidad de pago en 4 cuotas atadas a las etapas (30/25/25/20, provisional), a diferencia de Mercosur. Ajustes de forma: `nombre_corto` del carril en «Claude» (con 3 fases «Claude y Workspace» desbordaba la tarjeta de la ruta por 51 px), ítems del seguimiento de 1 a 3 palabras, `alcance.compacto` con 6 filas, y detalle de la parte de ≤ ~22 caracteres. PDF de 9 páginas y 14 campos (valores vacíos); el hook lo marcó «Enviada» y se devolvió a mano a Borrador. Pendiente: valores y plan de pago (ventas), horas por área (María), tiempos del cliente para el retorno, plan de Workspace con Gemini, cargos de los dos decisores y fecha y lugar de la charla (el cliente busca el viernes 16/10/2026).

## 2026-10-13 — [cliente:mercosur-cai049] CAI-049 Mercosur: nivelación en Copilot en 5 grupos por área, 8 h por grupo (40 h), sin facilidad de pago
Casa de bolsa digital de 50 personas en 8 unidades; María (asesora) pidió una nivelación con un recuadro de valor, sin Detección. Compacto v3 de Habilidades con 1 carril (Microsoft 365 Copilot), 5 grupos como áreas (`vocabulario.area` «grupo») y 3 entregables por grupo: IA sin miedo y uso seguro de datos (2 h), práctica con Copilot (4 h, con 3 o 4 prácticas sugeridas en `incluye`) y proyecto final de cada participante (2 h). Fases «Bases», «Taller» y «Cierre» (con 3 fases y una sola línea de trabajo, «Práctica» desbordaba la cabecera de la ruta por 2,4 px; el límite es ~6 caracteres). **Decisiones del usuario:** composición de los grupos según María (la minuta traía otra: Cumplimiento solo y «Clientes personales» con Operaciones y Negocios); 8 h para todos (María decía 6 a 8); Microsoft 365 Copilot; **sin facilidad de pago** (`omitir: ["pago"]`); sin nómina de RRHH (la minuta pedía incluirla), sin borrador de políticas, sin fecha de la reunión ni de nada, sin los incidentes con pasantes. **Máximo 12 personas por grupo:** si un grupo es mayor se añaden horas; el deck lo dice en el alcance, la logística y la nota de la inversión. «Sesiones de 2 h» y el horario de 5 a 7 pm quedan en `programa.md` y en el kickoff (§4.23). La slide de entregables quedó mejor con `columnas_por_carril: [2]` y sin viñetas repetidas bajo «IA sin miedo» (cinco veces lo mismo). PDF de 8 páginas y 7 campos (monto vacío); el hook lo marcó «Enviada» y se devolvió a mano a Borrador porque ventas aún debe llenar el valor. Pendiente: personas por grupo (Atención al cliente podría superar las 12), equipo externo de Tecnología, horario y computadoras, y si el seguimiento 30-60-90 va como garantía (se dejó la estándar).

## 2026-10-13 — [cliente:genica-cai044] Ajustes finales de María: Etapa 1 de 16 h, 20 entregables en la Etapa 2, plan de pago en 3 cuotas por hitos
Mensaje de María (trasladado por Ivana, punto 4 para el deck; los valores, las hojas, los montos de las cuotas y el documento de valor para la directiva los hace ella). **Horas:** Etapa 1 = 16 h, leído como (2 h de clasificación + 6 h de Fundamentos) x 2 grupos (la única lectura que da 16); Etapa 2 = 120 h con máximo de 6 h por proceso; total 136 h (antes 8 + 120 = 128). Ya no se dice «grupos de hasta 25»: son dos grupos. **Los 20 procesos pasan a ser 20 entregables** (`CIE-01` a `CIE-20`, «Proceso N optimizado con Copilot», 6 h cada uno) en vez de 1: el alcance vuelve a mostrar el conteo por fila (se quitó `sin_conteo_por_fila`) y la columna de la Etapa 2 en Entregables cabe con 20 filas de una línea. **Fundamentos** dice qué aprenden: Copilot en Outlook, Excel, Teams y Word, aplicado a sus tareas reales. **Seguimiento a 30, 60 y 90 días** se explica como medición del uso real y el tiempo recuperado (ruta, Cómo trabajamos, entregables, retorno y hoja de la Etapa 2; la columna Garantía quedó en «Mide uso real y tiempo recuperado» porque más largo desbordaba la cabecera). **Facilidad de pago vuelve** (se quitó `omitir: ["pago"]`): 3 cuotas atadas a resultados (al firmar; al cerrar la Etapa 1 con los pioneros clasificados y nivelados; a mitad de la Etapa 2) con los montos vacíos. «A mitad de las sesiones» se redactó como «con 10 de los 20 procesos ya optimizados» por el §4.23. **Los porcentajes 50/25/25 son provisionales** (los del plan retirado el 11/10: María no dio los suyos). No se construyó la página de valor de lista del proyecto completo con el descuento por cierre (válido 15 días): es parte de lo que hace María y el generador solo dibuja dos hojas por etapa. 15 campos en el PDF (5 + 5 por hoja, 3 cuotas, Entregables y Acreditacion). El hook de `generar-pdf` marca la propuesta «Enviada»: se devolvió a mano a Borrador.

## 2026-10-11 — [cliente:genica-cai044] [scripts] CAI-044 pasa a dos etapas con valores separados (nivelación y clasificación; optimización opcional), sin cuotas
Ajuste de Ivana: la prioridad de Génica es nivelar y clasificar a sus pioneros (nivel 1, 2 o 3) en el uso de la IA con gobernanza, ética y seguridad de datos en Copilot; los 20 procesos son el paso siguiente y la mayoría de los más de 90 mapeados ya los resolvió o los resuelve tecnología, así que el alcance y el valor quedaban por encima de lo que necesitan aprobar. **Etapa 1** (el foco): clasificación (2 h) y nivelación de 40 a 60 pioneros (6 h) = 8 h. **Etapa 2, opcional**: optimizar y automatizar los 20 procesos, 6 h por proceso = 120 h; se contrata junto con la 1 o después. Alcance, ruta y entregables van por etapa (`por_fases` con dos fases; las dos áreas de la Etapa 1 dejan de ser «paso previo»). Cada etapa tiene su hoja de inversión con valor, descuento y total (campos con sufijo `_2` en la segunda), sin facilidad de pago (se borró el plan 50/25/25) y la garantía 30-60-90 solo en la Etapa 2 (es la que genera la línea base y el uso medible). Titular nuevo: «IA con criterio: pioneros nivelados y listos para liderar en Génica». **Cambio de scripts:** `inversion.etapas` (2 hojas de inversión, nueva slide `inversion2`), `alcance.sin_conteo_por_fila` también en el agrupado por fase, y validaciones de `Programa_2`/`Notas_2`; regresión: 30 `datos.json` regenerables salen idénticos con el generador anterior y el nuevo. Pendiente de confirmar con Ivana: que el descuento va por etapa (no una línea sobre la suma, que sería `inversion.partes`), que la garantía va solo en la Etapa 2, la revisión de los 20 requerimientos dentro de las 6 h por proceso y hasta dónde llega la automatización en Copilot; documentar `inversion.etapas` en `plantillas/habilidades-compacto.md` §5 (hoy sin documentar, requiere su visto bueno).

## 2026-10-09 — [cliente:somos-corpos-cai048] [scripts] CAI-048 rehecha como «Fundamentos de IA con Claude, de cero a experto», sin cargos ni slide de entregables
Segunda ronda de Ivana sobre la CAI-048: quitar lo de vicepresidentes (el documento dice «dos personas» y «cada persona»), enfocarlo en fundamentos de IA con Claude «de 0 a experto», quitar lo de entregables y un título menos literal. Resultado: 4 niveles de 2 módulos (los 5 módulos de la Fase 1 de la CAP-045), 16 h (8 h por persona), fases Base/Crear/Experto, 7 slides y 5 campos; titular «De cero a experto con Claude: la IA como aliada de su trabajo en Somos Corpos». «De 0 a experto» sustituye su indicación anterior de no decir «desde cero». **Cambio de scripts:** `omitir: ["entregables"]` en `generar-habilidades-compacto.py` y `customize-habilidades-compacto.py` (el generador exigía esa slide porque `agregar-campo-precio.py` ubica las cajas por la palabra «Entregables»); sin la slide no se crean las cajas Entregables/Acreditacion y el customizer lo lee de `datos.json`. Regresión: los 30 `datos.json` regenerables (seis ejemplos y propuestas) salen idénticos con el generador anterior y el nuevo. Con la slide omitida los módulos no se nombran en el deck: lo que se logra va en `areas[].para_que` («Al cerrar: …», ≤ 150 caracteres) y los módulos en `composicion`. **Pendiente de confirmar con Ivana:** que «quitar lo de entregables» era quitar la slide completa, y documentar la opción en `plantillas/habilidades-compacto.md` §5 y CLAUDE.md §4.21 (hoy dicen que es núcleo).

## 2026-10-09 — [cliente:somos-corpos-cai048] CAI-048 Somos Corpos: Fundamentos de Claude personalizados para dos vicepresidentes, a la medida y sin nombres
Pedido de Ivana (asesora Flavia Martínez), sin Ficha ni grabación, solo con el resumen de la llamada de la Gerencia de Tecnología y la **CAP-045 Fase 1** (16 líderes) como base. Propuesta nueva en compacto v3: **dos vicepresidentes, trabajo individual, 8 h cada uno = 16 h** (decisión de Ivana; la Fase 1 fue de 6 h por grupo), 4 entregables (Claude funcionando en su trabajo, su proyecto, una skill o un artefacto según su carga, y la guía con el uso seguro), cada uno con «Al cerrar: …» explícito y ejemplos concretos en `incluye`; seguimiento 30-60-90, sin facilidad de pago, sin certificado, retorno en modo método. El clon digital queda **fuera de alcance y como siguiente paso** (`fuera_alcance` y `ruta.siguiente_etapa`, apoyado en la Fase 2 de la CAP-045). **Decisiones de Ivana:** sin nombres de nadie; lenguaje delicado; **no mencionar licencias ni cuentas de Claude** (hay que confirmar quién las paga antes de arrancar); **no citar los resultados de la Fase 1** (el dashboard tiene retención medida del 100 %), solo apoyarse en su contenido y vocabulario («el mismo lenguaje»). **Lenguaje delicado, cómo se aplicó:** el deck no dice la edad, el perfil tecnológico, «principiantes», «desde cero» ni «no quedarse atrás», ni que ellos lo hayan pedido (lección de la CAI-045); cada término nuevo se explica (proyecto = espacio donde Claude recuerda su contexto; skill = instrucción reutilizable; artefacto = herramienta o tablero visual). **Hallazgos:** (1) el generador bloquea «semana» incluso en «su semana de trabajo» (el cliente no habla de calendario): se reescribió como «su trabajo» o «su día a día»; las tasas («a la semana», «por semana», «cada semana») sí pasan; (2) sin dolores dichos por el cliente, la portada usa tres **puntos de partida** (16 líderes ya trabajan con Claude, 1 a 1, algo propio al cerrar) y la fuente dice solo «conversación comercial»; (3) para un documento que leerán personas mayores, la letra de la slide 5 no puede quedar en el tamaño por defecto: `overrides.css` la sube a 16 px, y se activó `alcance.sin_conteo_por_fila` desde el inicio; (4) el nombre del pedido es «Somos Corpos» y el de la base «Grupo Corpos»: se usó el del pedido. **Pendientes:** confirmar el nombre y el código, que todo sea individual (la asesora decía «o al menos la primera»), valor/descuento/total y facturación, quién tramita las cuentas, modalidad y calendario, y revisar el lenguaje con la asesora antes de enviarlo.

## 2026-10-09 — [cliente:sociedad-anticancerosa-clinica] DET-023 llevada a la plantilla v3 (sin semanas ni sesiones), como combo en el formato de Habilidades
Pedido de Ivana: «llevar la DET-023 al nuevo formato». Era un combo Detección + Habilidades en v2 (2 áreas en 4 subáreas, 50 h, `inversion.partes`). Como la parte de Habilidades no tiene soluciones conocidas (las prioriza la Detección), se aplicó la pregunta de `CLAUDE.md` §4.22 punto 4 y **Ivana eligió mantener el combo en el formato de Habilidades v3** (no el de Detección: el cliente es una ONG que pidió el total combinado y el formato de Detección no cotiza por partes). Alcance, 50 h (Detección 18 h + Habilidades 32 h), cajas de valor por parte y ausencia de facilidad de pago **no cambian**. Pasos: `python3 scripts/migrar-datos-v3.py sociedad-anticancerosa-clinica` (deja `datos.json.v2.<sello>.bak` en la carpeta), reescritura a mano de 28 textos con «sesión» o «semana» (los detalles internos de cada solución, `metodo`, `ruta`, `logistica`, `entregables.valor_inmediato`, `retorno`, `inversion.duracion` y `programa`, `proximos_pasos`), hitos por evento (Nivelación, Detección, Reporte Final, Soluciones, 30-60-90), «reunión de arranque» en lugar de «kick-off» y `generar-habilidades-compacto.py --actualizar-css`. 8 slides, 9 campos (7 + 1 por parte), verificación y holguras en verde, `meta.json` sigue «Enviada» (25/09, ya se había enviado). El `overrides.css` de la v2 siguió valiendo. **Hallazgos:** (1) el script de migración no detecta «dos por semana» ni «por semana» como calendario, porque su regex acepta «por semana» (las tasas del cliente): buscar a mano `semana` en frentes, ritmo y hitos; (2) el CSS v3 hace que el detalle de las cajas de valor por parte quede a -0,5 px de su caja de monto con textos de ~50 caracteres: bajar a «Fundamentals y 4 subáreas · 18 h» y «Una solución en uso por subárea · 32 h»; (3) **gotcha:** el `datos.json` guarda espacios duros (`\\u00a0`) en «18 h», así que un `str.replace` con espacio normal no encuentra nada y falla en silencio si va en segundo plano: editar siempre cargando el JSON; (4) si el verificador falla, el script de PDF se detiene y deja el PDF anterior en la carpeta: comprobar la fecha del PDF antes de revisarlo. El `brief.md` no tiene bloque automático y no se recreó: se le añadió una actualización v3 al inicio. **Pendientes:** valor de cada parte y total, nombres de las 4 subáreas, calendario y orden en la reunión de arranque, modalidad, y reenviar avisando que reemplaza a la v2 del 08/10 y a la del 25/09.

## 2026-10-09 — [cliente:stilogres-det032] DET-032 y CAI-047 Stilogres: Detección y Cerebro Digital como dos propuestas separadas, «igual que» All Clean
Pedido de Ivana con la Ficha de Verónica Rubio (sin transcripción): «igual que la anterior», una propuesta solo de Detección (DET-032) y otra de Cerebro Digital (CAI-047), separadas. Se hicieron como quedaron las de All Clean: **DET-032** con 4 áreas como las nombra el cliente (Administración, Ventas, Compras, Logística), **16 h de levantamiento** (4 h por área) + 2 h de nivelación en IA para las 8 personas en un grupo (internas), arranque aparte: 18 h; Habilidades como segunda fase, sin Políticas, sin facilidad de pago, 8 slides. **CAI-047** con 1 Cerebro Digital de 6 h para una sola persona de la dirección (receta de la CAI-043, v3, sin procesos ni nada de la Detección), sin pago, 8 slides. Ambas con 7 campos, verificación y holguras en verde. **Hallazgos:** (1) la Ficha dice que **no hay líderes, solo encargados u operativos**: los textos por defecto de Detección hablan de «líder y su mano derecha» y hubo que sustituirlos (etapas, `metodo.pasos`, `por_que_orden`, `quien_construye`, `practica`, `logistica.participantes`, `inversion.programa`) por «el encargado de cada área»; (2) con 2 sedes y presencial, la nivelación podría ser un grupo por sede (4 h, total 20 h): quedó en un grupo y se anotó; (3) **error mío corregido:** al derivar el `datos.json` de la DET-031 quedó `titulo_destacado` «en All Clean» en la portada; el verificador no lo detecta, porque el nombre del cliente no aparece en ninguna regla: tras clonar de otra propuesta, buscar el nombre del cliente anterior en `datos.json` e `index.html` antes de generar el PDF; (4) el pedido decía «Stilpogres» y la Ficha «Stilogres»: se usó la Ficha; (5) para no asignar género, el Cerebro Digital usa «la dirección» y «una sola persona de la dirección» en vez de «el dueño». **No va al deck:** nombre y correo del cliente, el uso actual de IA de las asesoras (mostrar el producto en una foto), patrocinio «presente pero tibio» y presupuesto «en evaluación»; el sistema de gestión se nombra solo así. **Pendientes:** código y nombre confirmados, valor/descuento/total y facturación, transcripción, quién es el encargado de cada área, nivelación en 1 o 2 grupos, y coordinar cuál de las dos propuestas se presenta primero (ninguna menciona a la otra).

## 2026-10-09 — [cliente:all-clean-cai046] CAI-046 All Clean: Cerebro Digital de 6 h para el mismo dueño, sin mencionar nada de la DET-031
Pedido de Ivana: «la propuesta de cerebro digital tal como la hemos venido haciendo de 6 h, sin mencionar estos procesos ni nada, para el mismo jefe de All Clean». Propuesta nueva en compacto v3 (Habilidades, Educación, sin alianza, asesora Verónica Rubio, **código CAI-046 asumido** por ser el siguiente libre): **1 Cerebro Digital, una sola persona (la dirección), 6 h** = 3 entregables de 2 h con la receta de la CAI-043 pasada a v3 sin sesiones ni semanas (Project de Claude con la memoria de su rol, grafo de notas en Obsidian, Skill y plan de uso), reunión de arranque de 1 h aparte, garantía 30-60-90, retorno en modo método y **sin facilidad de pago** (como la DET-031 y los Cerebros anteriores). 8 slides, 7 campos, verificación y holguras en verde. **Sin procesos ni nada:** el deck no nombra procesos, áreas, sistemas, el bot, el CRM, las herramientas de IA que usan hoy ni la Detección; la portada usa 3 datos de la Ficha que no son procesos (uso suelto de la IA sin criterio ni formación, sin política de datos, y que busca ganar tiempo para atender más). Como no se sabe qué hará el cerebro, queda como el del rol de dirección y la tarea de la Skill se elige en el arranque. **Claude:** el cliente lo pidió; la licencia va aparte y dicha desde el inicio (Pro, USD 20 al mes de lista, sin mes ni fecha en el PDF porque el generador avisa de fechas en las notas; consultado el 08/10/2026 para la CAI-040, volver a verificar antes de enviar); el acceso se confirma en el arranque sin nombrar países ni prometer VPN. **Hallazgos:** (1) con 3 bloques y una línea de trabajo las slides 2, 3, 4 y 5 quedan vacías: se copió el `overrides.css` de Hernán (CAI-042, misma estructura) y se adaptó la slide 5 (1 entregable por columna, `min-height` 310 px); (2) en la slide 4 esa escala deja -0,8 px con el pie: bajar los `margin-bottom` de `mt-steps`, `mt-strips` y `mt-info` de 18 a 14 px; (3) `nombre_corto` del carril «Claude y Obsidian» desborda la tarjeta de la línea de trabajo en la slide 3: usar «Claude»; (4) se activó `alcance.sin_conteo_por_fila` desde el inicio, por el pedido de Ivana en la CAI-045 de quitar el chip «1 entregable»; (5) los `composicion` repetidos del nombre del entregable disparan el aviso de palabras repetidas entre slides 2 y 5. **Pendientes:** confirmar el código, que el cerebro es para el dueño y qué quiere que haga, valor/descuento/total y facturación, plan de Claude y quién lo paga, Obsidian y acceso, y coordinar con la DET-031 (mismo cliente, ninguna menciona a la otra).

## 2026-10-09 — [cliente:all-clean-det031] DET-031 All Clean: Detección como Fase 1 y Habilidades como segunda fase, en la plantilla de Detección v3
Pedido de Ivana con la Ficha de Levantamiento de Verónica Rubio (sin transcripción). Propuesta nueva con `"formato": "deteccion"`: 3 áreas como las nombra el cliente (Ventas, Almacén, Conciliación), **12 h de levantamiento en global** (4 h por área) + 2 h de nivelación en IA para las 10 personas en un solo grupo (internas), arranque aparte sin horas: 14 h. «Construir algunos durante las sesiones de detección» = los **3 logros inmediatos mínimos** de la plantilla (no uno por área). «Habilidades como segunda fase» = `ruta_completa` con solo Ahora (Detección) y Después (Habilidades), sin «Más adelante: Políticas» (y `inversion.notas` ajustada para no nombrarla). Portada con 4 hechos de la Ficha (4 personas en atención repetitiva, un bot que frustra al cliente, inventario sin trazabilidad entre ventas y almacén, ninguna formación ni regla de datos). Primero 9 slides con el pago estándar (50/50); **Ivana pidió quitar la facilidad de pago** el mismo día (`omitir: ["pago"]`): quedan **8 slides y 7 campos** en el PDF, verificación y holguras en verde. **Hoja aparte** `proceso-ejemplo.html` → `DET-031 Proceso automatizado de ejemplo.pdf` (1 página A4): pedido de Verónica para que el dueño vea el resultado final; muestra el recorrido de un pedido entre ventas, almacén y conciliación «Hoy» y «Después», con cada paso marcado como Persona, Automático o Valida; es ilustrativo (sin herramientas, cifras ni fechas) y dice que los pasos reales los define el levantamiento. Sale de lo que cuenta la Ficha del inventario, que además es el estado final que el cliente describió (almacén maneja el inventario y compras y dirección solo validan). Como los demás complementarios, se imprime después del script de PDF, que la aparta. **Hallazgos:** (1) con 3 áreas y sin lista de personal, la slide 2 queda con el panel «Qué auditamos» medio vacío: `deteccion.foco` ayuda a llenarlo (el recorrido de un pedido entre las tres áreas); (2) el aviso de `retorno.pasos` pide un ejemplo propio en «Volumen» y el de `metodo.datos` pide nombrar los datos sensibles del cliente; (3) una nota de inversión que nombra «Habilidades y Políticas» contradice una ruta de solo dos tarjetas: revisar `inversion.notas` al recortar `ruta_completa`; (4) la Ficha pide 1 persona por área a entrevistar, el estándar es líder y mano derecha. **No va al deck:** que el dueño paga ChatGPT de forma personal, las automatizaciones en n8n de su equipo de tecnología, los CRM que evalúan (solo «un CRM» como ejemplo de sistema nuevo fuera de alcance, sin afirmar que lo adopten), patrocinio «presente pero tibio» y presupuesto «en evaluación». **Pendientes:** transcripción de la reunión, valor/descuento/total (facturación sin definir), confirmar las 14 h y la división/alianza inferidas (Educación, sin alianza), y que Servicios participe en la presentación (la hoja aparte muestra el proceso, pero el pedido era que Servicios lo explique en vivo).

## 2026-10-09 — [scripts] Opción `alcance.sin_conteo_por_fila`: quitar la píldora «N entregables» de cada fila de la slide 2
Ivana pidió en la CAI-045 quitar el chip amarillo «1 entregable» de la slide 2. Con una sola herramienta sin `por_fases`, el generador ponía una píldora por fila (`s_alcance`); ahora `alcance.sin_conteo_por_fila: true` la omite (el conteo del encabezado del panel, «5 entregables · 5 bloques», se mantiene). Solo está activa en `simple-tv-cai045/datos.json`; el resto de propuestas no cambia. Verificado: 0 píldoras en el HTML, holguras OK, 7 campos en el PDF, temarios reimpresos tras el wrapper. **Pendiente:** documentar la clave en `plantillas/habilidades-compacto.md` §5 (requiere confirmación, es archivo estructural).

## 2026-10-09 — [cliente:simple-tv-cai045] CAI-045 Simple TV: webinar, Habilidades con Copilot y Claude para directivos, en una sola propuesta con un recuadro de valor por componente
Pedido de Ivana con la minuta de la reunión con Neliana y el grupo final de 70 personas. Propuesta nueva en compacto v3 (CAI-014 y CAI-015 quedan como base, intactas): **tres componentes con `inversion.partes`** (Webinar, Habilidades, Claude), cada uno con su caja de valor y la suma en la caja base. Horas: webinar 2 h; levantamiento 12 áreas x ~1 h = 12 h; TI avanzado 12 h x 2 grupos = 24 h (28 personas); corporativo 8 h x 2 grupos = 16 h (42 personas); Claude 3 h en un solo grupo de 10 directivos; **57 h** (grupos de hasta 25 personas y cada temario contado por grupo, el mismo criterio de la CAI-044). **Decisiones de Ivana:** el «kickoff» por área de la minuta se llama **levantamiento de información**; facilidad de pago omitida y modalidad de Habilidades sin mencionar («ventas lo negocia»); sin mención al acceso a Claude desde Venezuela («eso se resuelve»); ejemplos por área acordes a lo que pide el cliente (producción deportiva y análisis de métricas de visualizaciones en el webinar); «contenido de valor» solo mencionado como entregable transversal; etapa siguiente (segunda ola, sin fechas) con la meta del 80 % de la organización; **hoja aparte de temarios** (`temarios.html` → `CAI-045 Temarios.pdf`, una página A4 por componente, con el título «Tu tiempo, de vuelta», el enfoque y el esquema del webinar). **Hallazgos:** (1) `logistica.modalidad` es obligatoria: para no mencionarla se escribió una frase neutra («Se define con Simple TV para cada componente»); (2) con una sola herramienta y tres componentes que no son fases, se usó **un carril genérico («Formación», `nombre_corto` corto) y tres líneas de trabajo**, porque `por_fases` exige una sola herramienta y los carriles son máximo 2; (3) con **tres partes** las tarjetas de valor son angostas: nombre de una palabra y detalle corto («Copilot · 52 h») o el verificador marca el choque con la caja de monto; (4) `inversion.programa` admite tokens (`{h_frente_a}`…) y máx. 6 líneas; (5) el script de PDF mueve **todos** los PDF a `_pdf-anteriores/`: imprimir los temarios después. **Búsqueda:** las herramientas técnicas de TI/Ingeniería no constan en ninguna de las 8 propuestas de la cuenta (solo Microsoft 365 / Copilot y Claude), así que el módulo 5 del temario de TI se define en el levantamiento. Pendientes: valor de cada componente (vacío para ventas), desglose exacto de personas por área, demostración de métricas lista antes del webinar, NDA con los consultores, borrador de política interna. **Correcciones de Ivana el mismo día:** (a) se quitó el **valor por componente**: la hoja de cotización quedó única (`inversion.partes` fuera; Propuesta + inversión, descuento y total vacíos); (b) se quitó de toda la propuesta, hoja de temarios incluida, cualquier mención a que la gente **pida formarse** (demanda interna, «invitación abierta a pedir formación», «sin obligar a nadie», «ganas de más», «antojo para la siguiente ola»): «se ve horrible». El webinar pasó a plantearse como una demostración en vivo de cuánto tiempo libera la IA. Regla para webinars de lanzamiento futuros: el objetivo interno (generar demanda) no se escribe de cara al cliente.

## 2026-10-09 — [cliente:genica-cai044] CAI-044 Génica: nivelación de 40 a 60 pioneros (levantamiento, Fundamentos y cierre práctico de 20 procesos)
Pedido de Ivana con la Ficha de Levantamiento (Flavia Martínez, 08/10), la transcripción de la reunión y su resumen. Primera propuesta con la estructura de la CAI-032 (`por_fases`, `metodo_antes_de_ruta`) fuera de una Detección: levantamiento de información y evaluación de nivel (2 h) → Fundamentos con gobernanza, ética y seguridad de datos (6 h) → cierre práctico en Copilot (20 procesos x 6 h = 120 h); 128 h en total, Educación, sin alianza, una sola hoja de inversión, sin facilidad de pago (omitida; Ivana no se pronunció), seguimiento 30-60-90 y retorno en modo método. **Reglas de dimensionamiento que dio Ivana:** se redondea a 60 pioneros «para todo»; Fundamentos se divide en grupos de hasta 25 (60/25 = 3 grupos x 2 h = 6 h, regla de Fundamentals de las políticas comerciales); el cierre práctico es 6 h por proceso. **Decisiones de redacción:** el «kick-off» de más de 1 h se llama **levantamiento de información** (el de ~30 min sigue como reunión de arranque); «assessment» → **evaluación de nivel** y «Fundamentals» → **Fundamentos** (sin anglicismos); los niveles 2 y 3 solo como referencia (`ruta.siguiente_etapa` y `fuera_alcance`), sin horas ni valor, y **sin la meta de ~300 personas** (viene del plan confidencial). **Confidencialidad:** el plan estratégico no está en el repo; el deck solo usa cifras dichas en la reunión (40 a 60 pioneros, 20 requerimientos de más de 90), sin nombres de personas ni mención a la presidencia o al comité. **Discrepancia Ficha/reunión:** «6 de 29 iniciativas accesibles a IA» (Ficha) contra 29 → 15 → 6 (reunión): manda la transcripción y la cifra no se usa. **Hallazgos del generador:** `proceso_base: true` en el levantamiento y los Fundamentos es lo que espera `por_fases` (sin él avisa), pero deja los conteos de slides 2 y 4 en «1 entregable» (el de los 20 requerimientos): señalarlo a la persona que revisa. Pendientes: confirmar las 128 h y la línea base con servicio, que los pioneros tienen asignada la licencia paga de Microsoft 365 Copilot, y si va facilidad de pago. **Actualización (09/10/2026, a pedido de Ivana):** se agregó la **hoja de financiamiento** (la slide «Facilidad de pago», 9 slides y 9 campos editables: se suman `PagoCuota1` y `PagoCuota2`). Ivana no definió el plan: se usó primero el estándar de la política comercial, 50 % al aprobar y 50 % al cierre práctico; después pidió **3 cuotas** («faltaría la del medio») sin dar hito ni porcentajes, y se dejó **50 % al aprobar, 25 % al cerrar los Fundamentos y 25 % al cierre práctico** (se mantiene el anticipo de la política y se parte el saldo; 10 campos editables, con `PagoCuota1..3`). Alternativa anotada: 40/30/30 o una cuota a mitad del cierre práctico, porque los Fundamentos son solo 6 de las 128 h y con la cuota del medio ahí se cobra el 75 % antes del grueso del trabajo. Los montos van vacíos para ventas. Sin `facturacion` (la moneda y los impuestos siguen pendientes en `empresa/politicas-comerciales.md`; el texto de DUSA sobre «tasa BCV Euro» es de ese cliente y no se copia). Ventas confirma el plan antes de enviar.

## 2026-10-09 — [arquitectura] Integración de la v3 con el commit de Ivana (`a546b6b`) antes de subir a main
Pedido del usuario: «sube todos los cambios al repo en la rama main». `origin/main` había avanzado con el commit de Ivana (175 archivos: 12 propuestas en la plantilla v2, el «valor por parte» y la opción `anunciar_duracion`), hecho en paralelo a la v3. Se integró con un merge, sin reescribir su historia. **Decisiones:** (1) **valor por parte = la implementación de Ivana** (esquema `partes[{nombre, detalle}]`, `etiqueta_suma`, `etiqueta_partes`, su CSS, `precio_fields()`/`partes_cantidad()` en `agregar-campo-precio.py` y su chequeo de geometría en el verificador); la mía, equivalente, se retiró y Marcelo y Farma pasaron a su esquema. (2) `anunciar_duracion` (v2.1) queda **retirada en la v3**: el generador la ignora con aviso y `migrar-datos-v3.py` la quita; su `etiqueta_contacto` y el correo opcional de la asesora se conservan. (3) G-MAX, CAI-032 y CAI-040: quedan las versiones corregidas en v3 (pedidas por el usuario después de las de Ivana) y las de ella se archivan completas en `_anterior-8-slides/`; los briefs conservan sus secciones, marcadas como superadas. (4) En Farma, las partes van **sin texto de detalle**, como había pedido el usuario en la pasada de Ivana («solo 2 cuadros, uno que diga detección y otro habilidades, más nada»). (5) Las demás propuestas de Ivana (v2) no se tocaron: se migran con `migrar-datos-v3.py` cuando haya que modificarlas.

## 2026-10-08 — [cliente:laboratorios-farma-gestion-humana] CAI-032 corregida a la v3: Detección, entrenamiento compartido y 2 proyectos finales, por fases
Pedido: corregir el PDF de la CAI-032 que se envió (8 slides, hecho por Ivana sobre la plantilla v2, commit `a546b6b`: 20 h, entrenamiento en 4 sesiones, valor por parte) con las correcciones de Keiber en la reunión «Laboratorios Farma» y la minuta con el cliente. Se reconstruyó `datos.json` en v3 (el del repositorio era el compacto v1 de 6 slides y 15 h). **Correcciones de Keiber:** (1) un entrenamiento compartido para las 20 personas y **solo 2 proyectos finales** (Nómina y Selección), y que «se entienda visualmente»: el alcance mostraba Detección, entrenamiento, Nómina y Selección «como componentes exactamente iguales»; (2) fuera semanas y cronograma; (3) «Así trabajamos» como **tercera página**; (4) entregables «bien puestos» (las 4 sesiones figuraban como entregables, más «Para todas las áreas» y «Valor inmediato» con semanas, igual que en Marcelo). **Generador (tres opciones nuevas, opt-in y sin efecto en las demás propuestas; los seis ejemplos dan la misma salida byte a byte):** `por_fases` agrupa alcance, ruta y entregables por fase, numera las fases en el alcance, resalta la fase destacada y cuenta como soluciones solo las de las áreas que no son paso previo (una fase sin soluciones muestra sus horas; con una sola línea de trabajo la cabecera de la ruta no repite el conteo); `metodo_antes_de_ruta` pone «Cómo trabajamos» antes de la ruta; `areas[].soluciones[].incluye` lista lo que incluye un entregable, en viñetas menores y sin horas propias. Verificador: tolera filas sin píldora. 21 mutaciones dirigidas sin errores internos. **Para estandarizar (si Keiber lo pide):** «Cómo trabajamos» como tercera página en todas las propuestas es cambiar una línea de `ORDEN_EDUCACION`; no se hizo porque el usuario pidió solo corregir esta propuesta. Keiber tiene un hilo de correos con lo acordado con el cliente que no llegó: contrastar cuando llegue.

## 2026-10-08 — [cliente:marcelo-restrepo-cai040] CAI-040 combinada (mensajes + Cerebro Digital) corregida a la v3
Pedido: corregir con el estándar nuevo el PDF combinado «CAI-040 Monitoreo de mensajes y Cerebro Digital de marca personal con Claude» (8 slides, hecho por Ivana sobre la plantilla v2, commit `a546b6b`: une CAI-040 y CAI-041, con su «valor por parte») más las correcciones de Keiber en la reunión «Propuesta Marcelo». Se reconstruyó su `datos.json` en v3 desde el PDF y los `datos.json` v1 de CAI-040 y CAI-041 (mismas 9 soluciones y 18 h), sin semanas ni sesiones. **Correcciones de Keiber:** (1) «restos de la plantilla»: en una propuesta para **una persona**, «Para todas las áreas» y los textos por defecto que dicen «cada área» (ruta, calendario de garantía, ritmo) no aplican: se reescribieron; (2) **decir desde ya el plan de Claude** cuando el uso es intensivo («que no se sienta como un costo escondido»): «lo más probable es un plan superior al básico» en «Cómo trabajamos» y Max frente a Pro con su valor de lista y fecha en las notas (verificado en claude.com/pricing el 2026-10-08); (3) revisión técnica: Claude in Chrome en todos los planes de pago desde el 26/08/2026 y tareas en segundo plano solo con Chrome abierto (fuentes oficiales); la prueba de TikTok que mencionó Keiber queda pendiente. **Generador:** se reconstruyó aquí un `inversion.partes` equivalente al de Ivana; al integrar su commit quedó solo el de ella (ver la entrada de integración). **Para estandarizar después (Keiber: «después modificas IDIA con esto último»):** que el generador adapte solo los textos por defecto cuando la propuesta es para una persona, y que la regla del plan de Claude quede escrita; no se hizo porque el usuario pidió solo corregir la propuesta.

## 2026-10-08 — [cliente:g-max] DET-024 sin facilidad de pago y con los fundamentos de IA de regalo (solo G-MAX)
Pedido del usuario: quitar «la lámina del 50 50» y decir que los fundamentos de IA son un regalo de Intezia, «solo a esta propuesta de G-MAX, no estandarices esto». Se resolvió con `datos.json` (`"omitir": ["pago"]`, texto de la etapa «Nivelación» y primera línea de `Notas`), sin tocar generador, CSS, ejemplos ni reglas: 8 slides y 7 campos. **No es un criterio general:** el formato de Detección sigue con la facilidad de pago y sin regalo; `datos.ejemplo-deteccion.json` conserva la versión estándar. Las 4 h de nivelación siguen en `programa.md` (total de referencia 25 h); lo que se cotiza son 21 h, a confirmar con ventas.

## 2026-10-08 — [plantilla] Plantilla compacta v3: sin semanas ni sesiones en toda propuesta y formato propio de Detección
Pedido del usuario: «estandariza todas estas correcciones en el core/arquitectura de IDIA para que futuras propuestas (sean de habilidades o detección) salgan de esta forma». Fuente: la reunión de Keiber Quintana (CPO) con David y María sobre G-MAX DET-024 (entrada siguiente).
**Qué cambió:** (1) **Reglas nuevas** en `CLAUDE.md`: §4.22 (Detección compacta, bloqueante) y §4.23 (toda propuesta: ni semanas, ni sesiones, ni fechas; insumos = ficha + transcripción, manda la transcripción; que lo entienda quien no estuvo), y ajustes en §1, §4.1a, §4.9, §4.14, §4.21 (v3), §5, §6, §6.A, §7, §10 y §12. (2) **Generador** (`scripts/generar-habilidades-compacto.py`, plantilla 3.0, `"version": 3`): bloquea «semana» y «sesión» en las slides (salvo fuentes citadas y tasas del cliente como «12 h por semana») y los tokens `{semanas_txt}`, `{semana_medicion}`, `{tope_h_semana}`; quita `ruta.semanas_total`, `tope_h_semana`, `frentes[].semanas`, `fases[].rango` y `retorno.semana_medicion` (se ignoran con aviso); la cabecera de fase nombra la fase (`descripcion`) en vez del rango; hitos y cuotas por evento; retorno «a los 90 días del cierre de cada área»; ritmo y próximos pasos por defecto sin sesiones; título del pago con la palabra («dos cuotas»). (3) **Formato de Detección** en el mismo generador (`"formato": "deteccion"`): alcance con las áreas del cliente y sus departamentos, ruta por etapas con las horas de levantamiento en global, entregables nombrados sin conteos, al menos N logros inmediatos, y valores por defecto del servicio para método, retorno, inversión, pago y próximos pasos; bloquea «frente/área prioritaria», «resto corporativo» y «N entregables». Spec: `plantillas/deteccion-compacto.md`; ejemplo `datos.ejemplo-deteccion.json` (G-MAX) y plantilla `datos.plantilla-deteccion.json`. (4) **CSS v3.0**: `.rg-phase-name` y las slides `.s-det-*` (antes en el `overrides.css` de G-MAX). (5) **Verificadores**: `verificar-habilidades-compacto.js` mide las slides de Detección; `verificar-propuesta.sh` bloquea semanas y sesiones en los decks compactos v3. (6) **Migración**: `scripts/migrar-datos-v3.py` (v2 → v3: quita lo mecánico y lista lo que hay que reescribir); los cinco ejemplos y la plantilla anotada ya están en v3; el importador del docx emite v3 y deja las semanas del insumo como `supuestos`.
**Decisión de alcance (para confirmar):** en Habilidades se mantienen los conteos de soluciones y las horas por solución en pequeño (Keiber: en DUSA «es perfecto porque tenemos que dar los números exactos»); lo que se quita en ambos servicios son las semanas y las sesiones. Lo de Detección (sin prioridades, horas en global, logros a nivel proyecto, entregables sin conteos) aplica solo a Detección. Un combo Detección + Habilidades sigue en el formato de Habilidades.
**Pruebas:** los seis ejemplos generan sin errores, con holguras y desborde en verde; G-MAX regenerado desde `datos.json` da el mismo texto que la versión a mano en las 9 slides; 23.160 mutaciones sin errores internos (encontraron y se corrigieron 3 casos: `inversion.programa` vacío en Detección, `alcance` y `omitir` con tipo erróneo); PDF completo con 12 campos (Habilidades, 5 cuotas) y 9 (Detección, 2 cuotas); el importador probado con el docx real de DUSA.
**Pendiente / para el usuario:** (a) los decks v1/v2 ya entregados no se tocaron (se migran al pedirse un cambio); (b) Innovación, Integral y Políticas siguen con cronogramas por sesión en sus pilotos: §4.23 pide aplicarlo donde se pueda y avisar; (c) confirmar con Keiber que «ni semanas ni sesiones» vale también para Habilidades (se aplicó por su frase «yo le dije eso a Ivana») y si las 20 h de G-MAX eran el levantamiento o el total; (d) avisar a Ivana: sus `datos.json` v2 en curso se migran con `scripts/migrar-datos-v3.py`.

## 2026-10-08 — [cliente:g-max] DET-024 rehecha en v2 (9 slides) con las correcciones de Keiber para Detección
Pedido de David: «genera la propuesta de detección de GMAX basándote en la reunión con el cliente» (transcripción pegada). La DET-024 ya existía (enviada el 01/10, compacto v1 de 6 slides del 06/10); el usuario eligió rehacerla en v2 con el mismo código, aplicando la reunión de **Keiber Quintana (2026-10-08)**, que revisó el compacto de 6 slides. **Criterios de Keiber para Detección** (valen para las próximas): (1) en una Detección **no hay frentes prioritarios** antes de detectar, ni un «resto corporativo» que agrupe el grueso de las áreas; lo que el cliente señaló como interés no es la estructura; (2) **no juntar departamentos** en la misma sesión: cada líder con su mano derecha, por separado; (3) **horas en global** (aquí 20 h de levantamiento), **sin horas por área**: logística las reparte; (4) **ni semanas ni sesiones** en la propuesta: se cuadran en el kickoff; (5) el logro inmediato no se garantiza por área: **al menos 3 a nivel proyecto**; (6) entregables **sin conteos** («7 entregables») y sin volver a nombrar las áreas: una página de lo que recibe (arranque, nivelación, logros, Mapa de Calor, Informe Final, licencias); (7) alcance = auditar y dejar logros, y ahí van las áreas; (8) sin tarea previa para los líderes; (9) armar la propuesta desde la **transcripción de la reunión con el cliente** (y la ficha), no desde el resumen de la asesora; (10) mandársela a Keiber antes que a María.
**Cómo se armó:** la plantilla v2 calcula conteos, horas por área y semanas en alcance, ruta y entregables, así que el deck se armó **a mano** sobre el CSS v2 (sin `datos.json`, como `dusa-cai035/`): slides 1, 4, 6, 7, 8 y 9 salieron del generador con un `datos.json` de apoyo (no versionado) y las 2, 3 y 5 se escribieron a mano (`overrides.css`: `.s-det-scope`, `.s-det-route`, `.s-det-deliv`). Para que el verificador no falle, la slide de alcance conserva un contenedor `.scope-panels` y la de ruta un `.route-next`; la de entregables mantiene `.deliv-band` y `.db-box-1/2` en su sitio para `customize-habilidades-compacto.py`. PDF con `pdf-habilidades-compacto.sh` (sin `datos.json` se salta la generación): 9 campos. **Gotcha:** el wrapper pasa `meta.json` a «Enviada»; como Keiber revisa antes, se devolvió a «En corrección» a mano y se reindexó. Las slides armadas a mano no pasan el control de frases repetidas del generador: se revisó con un script aparte (n-gramas de 7 palabras entre slides).
**Pendiente / para el usuario:** confirmar con Keiber si las 20 h son el levantamiento (lectura usada; total interno 25 h con arranque y nivelación) o el total; formalizar estos criterios en `CLAUDE.md` §4.1a y en una plantilla de Detección (archivos estructurales: proponer antes de editar). El criterio «ni semanas ni sesiones» choca con la ruta en semanas de la plantilla de Habilidades: aclarar si aplica también ahí.
## 2026-10-08 — [plantilla][scripts] Compacto v2.1: preguntar en cada propuesta si se anuncian las semanas y las sesiones
Pedido: que la plantilla pregunte si hay que anunciar la cantidad de semanas y de sesiones. **Decisiones (AskUserQuestion):** se pregunta **en cada propuesta** (entrevista §4a punto 5), no se asume; con «no» se quitan solo las semanas del **titular de la ruta** (slide 3) y de la **Duración** de la inversión (slide 7). **Implementación:** clave `anunciar_duracion` en `datos.json` (ausente = `true`, los decks existentes quedan idénticos, comprobado con el ejemplo DUSA); error si `ruta.titulo` o `inversion.duracion` usan `{semanas}`/`{semanas_txt}`, aviso si nombran «semanas» a mano o si algún slide cuenta sesiones. **Queda visible con «no»:** los rangos de semanas de fases y líneas de trabajo (slide 3) y el «Hacia la semana N» del retorno (slide 6); el generador lo avisa y hay que confirmar con el usuario si también se ocultan. Archivos: `scripts/generar-habilidades-compacto.py`, `plantillas/habilidades-compacto.md` (§4a, §5, §14), `datos.plantilla.json`.

## 2026-10-08 — [cliente:ridery] CAI-043: 5 Cerebros Digitales de 6 h (30 h) con Claude y Obsidian, contacto Carolain, sin Ficha (plantilla v2, 8 slides)
Pedido: «una para Ridery bajo el CAI-043, igual colocas a Carol como contacto y son 5 Cerebros Digitales de 6 h cada uno». **Decisiones:** un cerebro por persona (5 personas a designar, «Cerebro Digital 1» a «5», patrón de CAI-039), 3 sesiones de 2 h por persona y por semana (Project de Claude, grafo en Obsidian, Skill y plan de uso) en 3 semanas, kick-off de 1 h aparte; 6 h es la tarifa de referencia, sin diferencia que avisar; hoja de inversión estándar sin «Valor por parte» y sin facilidad de pago; portada solo con hechos de contenido; contacto Carolain Fernandez con etiqueta «Escribe a tu contacto en Intezia» y sin correo. **Hallazgo:** Ridery es una empresa venezolana (con presencia en Panamá y República Dominicana), y Venezuela no está entre los países soportados de Anthropic; el deck no promete VPN ni seguridad: dice que el acceso a Claude depende del país y se confirma en el kick-off, dentro de las condiciones del proveedor, sin nombrar respaldo porque no se sabe qué herramientas usa. **Ejecución:** `overrides.css` con la tarjeta de línea de trabajo en dos filas (`.rg-front-row` con wrap, si no «15 entregables» se sale), las slides 4 y 5 escaladas y 3 áreas en la columna derecha de entregables. **Pendientes:** confirmar que «Carol» es Carolain y su correo, si son 5 personas o 5 funciones, el tratamiento del acceso a Claude, valores, calendario y modalidad.

## 2026-10-08 — [cliente:universal-de-seguros] DET-030: combo Detección + Habilidades genérico para 4 áreas priorizadas sin nombre, 64 h, con un contacto que no es asesora comercial (plantilla v2, 8 slides)
Pedido: «propuesta para Universal de Seguros bajo el DET-030; el contacto, porque no es asesora comercial, es Carolain; equipo de 50 personas; Detección 4 h para 4 áreas priorizadas (16 h) y 12 h por área en Habilidades (48 h)», sin Ficha. **Decisiones:** título genérico («Detección y soluciones de IA en uso en 4 áreas priorizadas de Universal de Seguros»), las áreas se llaman «Área priorizada 1» a «4» por indicación del usuario, la portada solo usa hechos de contenido (4 h, 12 h, 50 personas, 90 días) y no afirma ningún dolor; los `para_que` son idénticos a propósito; sin Fundamentals (no se pidió); 7 semanas propuestas por el sistema (Detección semanas 1 y 2, Reporte Final en la 3, Habilidades una área por semana en las semanas 4 a 7); hoja de inversión estándar sin «Valor por parte» (primero llevó dos cajas, «Detección» y «Habilidades», como la CAI-032, y el usuario pidió quitarlas); facilidad de pago omitida; datos de asegurados solo con ejemplos armados o anonimizados (propuesta del sistema). **Cambio al generador:** la slide final decía fijo «Escribe a tu asesora comercial» y exigía correo; ahora `proximos_pasos.etiqueta_contacto` (opcional) cambia el rótulo y el correo puede omitirse si hay teléfono (con aviso). No se inventó el correo de Carolain: la slide muestra su teléfono y el servicio@intezia.com general. Prueba de aceptación con los 5 ejemplos en verde. **Pendientes:** nombres reales de las áreas, correo de Carolain, valores, calendario y modalidad, si se agrega nivelación para las 50 personas. **Para proponer al usuario:** documentar `etiqueta_contacto` y el correo opcional en `plantillas/habilidades-compacto.md` (§5, fila `proximos_pasos`).

## 2026-10-08 — [cliente:laboratorios-farma-gestion-humana] CAI-032: hoja de inversión con cotización por partes (3 cajas de valor a la izquierda y suma automática)
Pedido: «agregar a la izquierda campos de cotización por módulo, más total, descuento y total con descuento, como en otra propuesta» (patrón `inversion.partes` de CAI-040 y DET-023). **Hecho:** 2 partes sin texto de detalle, «Detección» (4 h) y «Habilidades» (16 h), por corrección del usuario (la primera versión tenía 3 partes: Detección, Entrenamiento y Dos asistentes); `PrecioBase` pasa a sumar las partes y Descuento/TOTAL siguen igual; PDF con 8 campos de precio y notas (`PrecioParte1..3`, `PrecioBase` con JS, `Descuento`, `PrecioTotal` con JS, `Programa`, `Notas`) más los 2 de entregables. **Decisiones:** las partes siguen la división de servicios del deck (Detección y Habilidades); las tarjetas de licenciamiento salieron de la slide porque comparten zona y pasaron a la primera nota. **Detalles de ejecución:** el `habilidades-compacto.css` local de un deck anterior a CAI-040 no trae `.partes-wrap` (hace falta `--actualizar-css`); `detalle` es opcional y sin él queda solo el nombre; el nombre de la parte cabe en una línea hasta ~19 caracteres (el aviso del generador dice 26) y el detalle en 2 líneas de ~34. Estado `Enviada` y fecha 29/09 respetados; el PDF anterior quedó en `_pdf-anteriores/`.

## 2026-10-08 — [cliente:metalblanc] DET-028: Detección de 22 h anclada en la estructura de costos y los presupuestos, 5 áreas, con facilidad de pago (plantilla v2, 9 slides)
Pedido: «propuesta para Metalurgia Metalblanc bajo el DET-028, asesora Flavia», con la Ficha del 08/10 (pyme metalmecánica de 11 personas, Google Workspace, presupuestos a mano que pierden clientes, quiere Claude y a futuro un ERP) y un resumen de la reunión con puntos de valor. **Decisiones del sistema:** 22 h por el lineamiento (Fundamentals 2 h + 4 h por área en las 5 áreas de la Ficha), 4 semanas con la Estructura de costos en la primera semana de auditoría y como fase destacada; el quick win de la Ficha es la sesión de costos (primera estructura y un presupuesto de prueba, sin prometer una app ni un ERP); las 4 áreas restantes se mantienen porque la asesora pidió no quedarse solo con lo que la cliente nombró; **facilidad de pago incluida** (la cliente preguntó por cuotas), con el plan estándar 50/50 y montos vacíos. **Hallazgo importante:** Venezuela no está en la lista oficial de países soportados de Anthropic y su política prohíbe usar Claude estando físicamente en una región no soportada; la VPN puede llevar al bloqueo de la cuenta (el miedo de la cliente). El deck no promete «usar Claude con seguridad desde Venezuela»: dice que el acceso se define antes de arrancar dentro de las condiciones del proveedor y que, si no es viable, se trabaja con Gemini (que ya usan). La asesora prometió además un comparativo de licencias de Claude que debe decir lo mismo. **Patrones:** ERP/Odoo solo como «su siguiente paso, por ejemplo un sistema de gestión (ERP)» (§4.11); «estructura de costos» es un nombre del cliente y va en `frases_ok` (si no, el validador avisa de «costo»); 6 filas en la slide 2 exigen `alcance.compacto` y un `overrides.css` con el selector `.s-scope.compact`. Pendientes en `brief.md`. **Seguimiento (misma fecha):** el usuario pidió escribir en la propuesta que Claude se usa con VPN en Venezuela, que es seguro y que los datos están protegidos, y un PDF aparte con el valor de Claude Team (mensual y anual). No se escribió «seguro con VPN» (contradice la política de Anthropic); sí la protección de datos de Claude Team (sin entrenar por defecto) y el acceso como verificación previa con Gemini de respaldo, y se explicó al usuario. PDF `DET-028 Licencias de Claude Team.pdf` (valores de claude.com/pricing al 08/10: estándar $25 / $20 con pago anual, premium $125 / $100; 11 asientos estándar $3.300 mensual contra $2.640 anual). Un PDF complementario en la carpeta obliga a sacarlo antes de regenerar el deck.

## 2026-10-08 — [cliente:hernan-cai042] CAI-042: Cerebro Digital individual transversal a 4 actividades, 10 h, plantilla compacta v2 (8 slides)
Pedido: «crear la propuesta para Hernán bajo el CAI-042, la asesora es Verónica, a 10 h», con la Ficha de Levantamiento del 07/10 (servicio de interés **Innovación**, 1 persona, desde cero en IA, quiere su clon digital que cubra Liga Venezolana de Fútbol, Modo Caracas, La Salumería y otras vertientes, sesiones constantes, arranque deseado el lunes 12/10). **Decisiones del sistema (a confirmar):** servicio Habilidades por el código CAI (la Ficha dice Innovación: se avisó); 5 sesiones de 2 h en 5 semanas (una por semana, kick-off de 1 h aparte) con la receta de CAI-039 (Project, grafo en Obsidian, Skill, automatización) en 3 bloques de 2/2/1 entregables; las 10 h son las pedidas por el usuario y se anota que superan las 6 h de referencia por cerebro (por arrancar de cero y ser transversal); Obsidian se incluye por el patrón (el usuario no dijo «solo Claude»); sin facilidad de pago (criterio de las últimas propuestas); asesora Verónica Rubio con los datos de la DET-023. **Patrones:** un solo cerebro transversal a varios negocios no se parte en un cerebro por negocio; «sesiones constantes» = una sesión semanal, no la permanencia mensual de Innovación; la fecha de arranque de la Ficha queda en el brief, no en el deck (solo semanas). **Gotchas:** con 3 bloques y 3 columnas se copiaron los `overrides.css` de IOED (slides 2 a 5); se evita «frente» como palabra del cliente (usar «actividades»); la advertencia de 9 palabras repetidas entre portada y alcance se resolvió reescribiendo el subtítulo; `zsh` interpreta `echo "======"` como expansión. Pendientes en `brief.md`.

## 2026-10-08 — [cliente:ioed] CAP-098 rehecha como Fase 1 de Detección en la plantilla compacta v2 (8 slides) + resumen de una página en PDF
Pedido de la asesora (pegado por el usuario): solo la Fase 1 de la CAP-098 con nivelación, camino sin cotizar, apartado de confidencialidad «validado con Tecnología», trabajo dentro de Microsoft 365 E3 (con Claude como condición si IOED lo adquiere) y un resumen de una página. Resultado: 10 h (Fundamentals 2 h + 4 h por área en 2 mesas de 2 h, 2 áreas), 5 sesiones en 4 semanas, hoja de inversión estándar de un solo proyecto, deck de 17 slides y Resumen de 8 a `_anterior-17-slides/`. **Patrones nuevos:** (1) «ver el camino sin cotizarlo» = `ruta.siguiente_etapa` + `retorno.destino` (Ahora/Después/Más adelante) + límites del alcance y notas de la inversión, sin horas ni valor; (2) confidencialidad como eje: título de «Cómo trabajamos» propio, `metodo.datos` (≤ 250 caracteres, 5 líneas) con acuerdo previo, qué no se carga a la IA, dónde se procesa y que no entrena modelos, y el detalle en el resumen; el texto que afirma dónde se procesa o que no se entrena queda como pendiente de Tecnología (respaldo público de Microsoft y Anthropic en el brief); (3) si la herramienta puede ser externa (Claude), el texto de «dónde se procesa» no puede decir «solo Microsoft 365»: otra herramienta se valida antes con el cliente. **Gotchas:** el validador bloquea «firmado» en los próximos pasos (§4.15): el acuerdo de confidencialidad va en la slide 4, la inversión y el resumen; con 3 filas y 3 columnas hay que escalar slides 2, 3, 4 y 5 en `overrides.css`; el wrapper no tolera otros PDF en la carpeta, así que el resumen se imprime con Chrome después (y se saca antes de regenerar); `pypdf` no está en el Python del sistema (el wrapper usa el suyo); `rm -f` con glob sin coincidencias en zsh corta la cadena `&&` (usar `find -delete`). Código CAP-098 conservado (la instrucción fue «ajustar»). Pendientes en `brief.md`.

## 2026-10-08 — [cliente:sociedad-anticancerosa-clinica] DET-023 rehecha como combo Detección + Habilidades de 2 áreas en 4 subáreas en la plantilla compacta v2 (8 slides)
Pedido: «reajustar la DET-023 porque ahora se le incluye Habilidades», con la ficha nueva (05/10), «8 h por área de Habilidades en este caso particular, más la Detección que ya tenías, leyendo todo desde la ficha». **Dos pasadas:** la primera leyó la ficha al pie de la letra (6 sub-áreas, 74 h, 8 semanas); el usuario la corrigió: «son solo 2 áreas que se dividen en las que tienen dentro; 16 h de Detección más 8 h en las 4 (32 h) más Fundamentals de 2 h: 50 h». Quedó **2 áreas, 4 subáreas, 50 h en 6 semanas** (Detección 16 h + Fundamentals 2 h, Habilidades 32 h). La ficha no nombra las 4: se agruparon las 6 de sus paréntesis (Compras y pagos, Conciliación, Confirmación de pacientes, Médicos y procedimientos), propuesta del sistema. La ficha también cambió el cliente: ONG que pide el **total combinado** para gestionar financiamiento. **Cómo se hizo:** un solo carril «Detección y Habilidades», Fundamentals como etapa previa, `vocabulario.area` = «subárea» para que el deck diga «2 áreas, 4 subáreas» (nombre de la línea de trabajo «2 áreas, 4 subáreas»), cada subárea con **dos entregables** (diagnóstico con logro inmediato, F2; solución en uso, F3) y fases «Nivel / Mapa / Uso»; `servicio_rotulo` combo con `meta_servicio: deteccion`; garantía 30-60-90; `inversion.partes` (Detección 18 h | Habilidades 32 h + suma); sin facilidad de pago por el criterio de las últimas migraciones. Habilidades va **después del Reporte Final** (recomienda el ecosistema de IA) y no se inventan soluciones: «la solución prioritaria que señale la Detección»; la conexión al sistema de citas queda fuera y sin datos de pacientes (propuesta del sistema). **Gotchas:** (1) los textos por defecto de las metas del retorno dicen «área» aunque el vocabulario sea «subárea»: definir `retorno.metas` y `etiqueta_metas`; el rótulo «Para todas las áreas» de la slide 5 se cambia con `entregables.etiqueta_transversales`; (2) `nombre_corto` del carril ≤ ~12 caracteres si el conteo es «9 entregables» («Proyecto»); (3) con 5 filas el generador pone `roomy` en alcance y entregables: los overrides de Conserval (4 filas) se pasan de largo (slide 2 −57 px, slide 5 −219 px), hay que reducirlos; con 7 filas hacía falta `alcance.compacto` y el selector `.s-scope.compact .scope-panels.one …`; (4) el nombre corto del cliente sin artículo rompe los textos por defecto del gancho del retorno y del subtítulo de próximos pasos: se definieron `retorno.gancho` y `proximos_pasos.subtitulo`; (5) espacio duro `\u00a0` en «8 h», «18 h» para que no se parta la línea; (6) el `customize-<slug>.py` del deck viejo (Cierre escalera) se movió a `_anterior-12-slides/`. Estado `Enviada` → `En corrección` → `Enviada` (fecha_entrega 2026-09-25 respetada). Pendientes: valores de las dos partes, nombres de las subáreas, fechas y modalidad.

## 2026-10-08 — [cliente:n58-banco-digital] CAI-034 y CAI-037 migradas a la plantilla compacta v2 (8 slides cada una, separadas)
Pedido: «ajustar las CAI-034 y la CAI-037 al nuevo formato, cada una por separado, sin unirlas». Sin preguntas: contenido y datos ya decididos (CAI-037 con repositorio de práctica); facilidad de pago omitida por el criterio de las últimas propuestas. **Cómo se hizo:** `datos.json` v1.4 → v2 por la spec §13 en ambas (`para_que`, `frentes[].nombre`, `metodo` con los 4 pasos movidos desde `alcance`, `practica`, `datos`, `por_que_orden`, `logistica`, `proximos_pasos.asesora` Flavia Martínez, `omitir:["pago"]`); `overrides.css` copiado de la CAI-038 (misma forma: 3 módulos, 6 entregables, 1 línea de trabajo). **CAI-034 guarda un PDF complementario** (`Soberanía de Datos - N58 (Tecnología).pdf`): se apartó al scratchpad antes del wrapper y se devolvió con `cmp` idéntico; con copia previa de ambas carpetas. **Gotchas:** el generador sí avisó en estas dos (repeticiones entre slides: hecho de portada vs «para qué», composición vs celda de la ruta); en la CAI-037 las fases «Fundamentals/Construcción/Implementación» no caben en la cabecera con «N entregables» (→ «Bases», «Código», «Norma») y el carril «Claude Code y Codex» no cabía en la tarjeta de la ruta (`nombre_corto` «IA en código»); los hitos «S1 · …» de la CAI-034 pasan a «Semana 1 · …» (la v2 bloquea «S1-S3»); paso de próximos pasos de 4 líneas agranda la tarjeta: acortar. Los datos de la CAI-034 («sin información de clientes del banco») son propuesta del sistema, no del usuario: por confirmar. Estado de ambas `Enviada` → `En corrección` → `Enviada` (fecha_entrega 2026-10-01 y 2026-10-06 respetadas).

## 2026-10-08 — [cliente:acua-e] DET-025 migrada a la plantilla compacta v2 (8 slides)
Pedido: «mejorar la DET-025 con el nuevo formato» (código único: `acua-e/`). **Pregunta y respuesta:** una sola, los datos (la ficha no dice nada): **«solo procesos, sin datos sensibles»**, mismo criterio que G-MAX, Conserval y la clínica. Facilidad de pago omitida por el criterio de las últimas propuestas (sin preguntar). **Cómo se hizo:** `datos.json` v1.4 → v2 por la spec §13 (`para_que`, `frentes[].nombre`, `metodo`, `practica`, `datos`, `por_que_orden`, `logistica`, `proximos_pasos.asesora` Flavia Martínez, `omitir:["pago"]`), `--actualizar-css --forzar-overrides` y `overrides.css` copiado de la DET-026 (misma forma: 4 entregables, 3 áreas, 1 línea de trabajo), que midió en verde a la primera. **Gotchas:** el contacto de la asesora (teléfono y correo) no estaba en esta carpeta; salió de su propuesta de Fibraspol (`fmartinez@intezia.com`, +58 414 5756615), y su cargo es supuesto; al renombrar las fases hay que renombrar también los títulos de los hitos que usaban el nombre viejo («Prioritarias»). Estado `Enviada` → `En corrección` → `Enviada` (fecha_entrega 2026-10-06 respetada).

## 2026-10-08 — [cliente:clinica-santiago-de-leon] DET-027 migrada a la plantilla compacta v2 (8 slides)
Pedido: «ajustar la DET-027 al nuevo formato» (código único, sin preguntas: datos, grupos de Fundamentals y caso para la Junta ya estaban decididos; pago omitido por el criterio de las últimas cinco propuestas). **Cómo se hizo:** `datos.json` v1.4 → v2 por la spec §13 (`para_que` en las 5 filas, `frentes[].nombre`, `metodo` con 4 pasos propios de Detección, `practica` con «IA o automatización», `datos`, `por_que_orden`, `logistica`, `proximos_pasos.asesora` Verónica Rubio, `omitir:["pago"]`), `--actualizar-css --forzar-overrides` y `overrides.css` nuevo (slides 2, 3, 4 y 5). **Gotchas:** la v2 **bloquea «precio»** incluso cuando es el del cliente a sus pacientes («precios distintos al llamar y al llegar»): se reescribió como «montos distintos» en vez de agregarlo a `frases_ok`, que es para nombres propios del cliente; la ficha `logistica.modalidad` es obligatoria y la ficha no trae modalidad, y «por definir» lo rechaza el validador (POR_DEFINIR): se dijo «a acordar con la clínica». Con 5 filas en la slide 2 el relleno de las filas es menor que con 3 o 4 (padding 14/15). El análisis interno de límites de la IA sigue solo en `brief.md`. Estado `Enviada` → `En corrección` → `Enviada` (fecha_entrega 2026-10-06 respetada).

## 2026-10-08 — [cliente:steam-solutions] CAI-038 migrada a la plantilla compacta v2 (8 slides)
Pedido: «ajustar la CAI-038 al nuevo formato» (sin preguntas: el contenido ya estaba decidido y el criterio de pago es el de las últimas cuatro propuestas). **Cómo se hizo:** `datos.json` v1.4 → v2 por la spec §13 (`para_que` por módulo, `frentes[].nombre`, `metodo` con los 4 pasos y la regla «Intezia guía, el equipo construye» movidos desde `alcance`, `practica`, `datos`, `por_que_orden`, `logistica`, `proximos_pasos.asesora` Verónica Rubio), **`omitir: ["pago"]`** (quinta propuesta seguida sin facilidad de pago: queda dicho en brief y supuestos, por si Ventas la pide), `--actualizar-css --forzar-overrides` y `overrides.css` nuevo (slides 2, 3, 4 y 5; 3 columnas en la 5). «Precios de lista» → «valores de lista» y «costo hora» → «valor hora» (la v2 bloquea «precio»). **Gotchas:** el generador de Habilidades sí avisó (en la DET-026 no hubo avisos): `logistica.*` ≤ ~100 caracteres y frases repetidas entre slides (la práctica y la tarjeta de licencias decían lo mismo de la herramienta; se reescribió una); `carriles[].nombre_corto` «Desarrollo con IA» más «6 entregables» no cabía en la tarjeta de la ruta (la v1 lo evitaba con font-size 11.5): se acortó a «Desarrollo»; fase «Implementación» → «Flujo». Mismo límite de la slide 5 que en la DET-026: columna ≤ ~450 px. Estado `Enviada` → `En corrección` → `Enviada` (fecha_entrega 2026-10-06 respetada).

## 2026-10-08 — [cliente:conserval] DET-026 migrada a la plantilla compacta v2 (8 slides)
Pedido: «ajustar la DET-026 al formato nuevo» (código único: `conserval/`, sin colisión). **Preguntas y respuestas:** facilidad de pago **omitida** (cuarta vez consecutiva: CAI-032, DET-024, CAI-040); Fundamentals **«el equipo, sin cifra»**; datos **«solo procesos, sin datos»** (como G-MAX), así que el logro de Atención al cliente se prueba con ejemplos armados, no con capturas de ejemplo. **Cómo se hizo:** `datos.json` v1.4 → v2 por la spec §13 (`para_que` por área, `frentes[].nombre`, `metodo` con 4 pasos propios, `practica`, `datos`, `por_que_orden`, `logistica`, `proximos_pasos.asesora` Verónica Rubio, `omitir:["pago"]`), `--actualizar-css --forzar-overrides` y `overrides.css` nuevo (escala slides 2, 3, 4 y 5: 4 filas y 1 sola línea de trabajo). **Gotchas:** fases de ≤ 6 caracteres («Nivel», «Pagos», «Mapa»); las cajas de abajo de la slide 5 son campos del PDF y el verificador DOM no ve su posición real: con `min-height` de las columnas > ~450 px la columna se mete debajo de las cajas (se vio solo en el PDF), así que revisar la imagen. El `brief.md` conserva el análisis interno de Gemini (no se sobrescribe). Estado `Enviada` → `En corrección` → `Enviada` (fecha_entrega 2026-10-06 respetada). Pendiente: reenviar el PDF y confirmar con Verónica fechas, orden de áreas y quién asiste a Fundamentals.

## 2026-10-08 — [cliente:marcelo-restrepo-cai040] CAI-040 y CAI-041 unificadas en una sola propuesta, con cotización por partes (nueva opción del generador)
Pedido: «ajustar la CAI-040 y la CAI-041, unificarlas y en la hoja de cotización solo un espacio para sumar ambos precios». **Preguntas y respuestas:** código **CAI-040 para las dos** (la carpeta de la CAI-041 se archivó en `_anterior-cai041/`, fuera del índice, sin borrarla); calendario **una tras otra, 6 semanas** (mensajes en las semanas 1 a 3 con 2 sesiones por semana, Cerebro Digital en las 4 a 6 con 1 por semana; total 18 h, la suma de las dos); facilidad de pago **omitida**. La respuesta sobre la cotización fue abierta: «hoja estándar más un espacio para sumar ambos presupuestos; a la izquierda agregar clon digital y el otro de redes sociales y del lado derecho uno que sume ambos más los otros campos que ya tiene la estándar».
**Qué se construyó (sin cambiar los otros decks):** `inversion.partes` (2 o 3 `{nombre, detalle}`), `inversion.etiqueta_partes` y `inversion.etiqueta_suma` en `generar-habilidades-compacto.py`. A la izquierda, en la zona del licenciamiento, una tarjeta por parte con su caja de valor (`PrecioParte1..N`); a la derecha, la caja base pasa a ser la **suma automática** de las partes («Suma de ambas partes»), con Descuento y TOTAL como en la hoja estándar. `agregar-campo-precio.py`: el grupo «Propuesta Económica» ahora es un `fields_fn` (`precio_fields`) que, si la página trae las etiquetas «Parte N», agrega las cajas de las partes y le pone a `PrecioBase` el JS de suma; el orden de cálculo `/CO` queda [PrecioBase, PrecioTotal]. El JS lee «1.200», «1.200,50» y «2.250 REF» (el de la hoja estándar lee «1.200» como 1,2) y, con las partes vacías, respeta un monto tecleado en la base. CSS en la plantilla canónica (`.partes-wrap`, `.parte-card`, `.parte-frame`) y chequeos en `verificar-habilidades-compacto.js` (holgura contra el pie y las Notas, y que la caja del DOM coincida con el rect del campo del PDF).
**Regresión:** los 5 ejemplos de la plantilla salen **idénticos** (HTML, acroforms, programa y meta; solo cambia el CSS por las reglas nuevas) y una hoja estándar genera los mismos 7 campos con los mismos rects. **Límites:** el licenciamiento (`inversion.licencias`) y las partes comparten zona: el generador bloquea usar ambos (en Marcelo, el licenciamiento pasó a la primera línea de `Notas`). La suma corre solo en Adobe Reader (Preview no ejecuta JavaScript). `build_field` escribe los rects como enteros: se redondean, no se truncan. **Pendiente de proponer** (archivos estructurales, §8): documentar `inversion.partes` en `plantillas/habilidades-compacto.md` §5 y §7.
**Contenido:** 9 entregables en 6 bloques, una línea de trabajo y 2 fases (Mensajes, Cerebro); **un solo kick-off de 1 h** en lugar de dos; «Cómo trabajamos» recoge las dos reglas de alcance (Claude solo lee y avisa en los mensajes; Claude prepara y Marcelo monta y publica en el cerebro) y el cuidado de datos de terceros. «Clon digital» es la palabra del usuario para el Cerebro Digital: la tarjeta dice «Clon digital · Cerebro Digital de marca personal». **Gotchas:** con la slide de entregables en modo `roomy` hay que sobrescribir con `.s-deliv.roomy` (un `.s-deliv` suelto pierde por especificidad); un `timeout` de shell no existe en macOS, así que `timeout 280 comando | grep` imprime nada; un verificador con Chrome puede colgarse una vez: cerrar los procesos y relanzar.
**Sin resolver (en `brief.md`):** valores de las dos partes y descuento (vacíos para ventas); orden mensajes → cerebro (propuesto por el sistema); cómo se comunica el plan de pago; María Iribarren y su cargo; prueba real de TikTok e Instagram; si se reenvía y se avisa al cliente de que la unificada reemplaza a las dos del 06/10.

## 2026-10-08 — [cliente:g-max] DET-024: migración de la Detección compacta v1.4 a la plantilla v2 (6 a 8 slides)
Pedido: «ajustar la DET-024 con el formato nuevo, hazme las preguntas que necesites». **Preguntas y respuestas:** (1) cuál DET-024 (está repetido: G-MAX y Fibraspol): **G-MAX**, otra vez; (2) facilidad de pago: **omitirla**, como en la CAI-032 (`omitir: ["pago"]`); (3) cómo se cuidan los datos en una Detección: **se levantan procesos, sin datos personales** (criterio de la DET-027); (4) Grupo 1 de Fundamentals de ~29 personas sobre el máximo de 25: **dejarlo como está**. Sin contenido nuevo del cliente: es migración de formato, con 25 h, 7 entregables y 4 frentes intactos.
**Cómo se migró una Detección a la v2 (primera vez):** el `vocabulario` de Detección (entregable, frente, etapa previa) y `seguimiento.tipo: "cierre"` con `inversion.sin_garantia` pasan tal cual; lo que la v2 exige y la v1.4 no tenía se escribió con lo que ya estaba en el brief: `areas[].para_que` por frente, `frentes[].nombre`, `metodo.practica` y `metodo.datos`, `logistica` y `proximos_pasos.asesora`. Los pasos por defecto de `metodo` (construimos, probamos, adoptamos, medimos) y de próximos pasos (casos reales y línea base) no sirven para Detección: se sobrescribieron con los 4 pasos de G-MAX (entrevistamos, identificamos, construimos, dejamos listo) y 3 pasos de kick-off. Para `practica` se aprovechó el detalle ya documentado de la sesión de 4 h (45 min, 90, 75 y 30), no se inventó nada.
**Gotchas:** con `vocabulario.solucion` «entregable» las cabeceras de fase suman «2 entregables» y los títulos de 10 a 14 caracteres (Nivelación, Prioritarios, Resto del mapa) desbordan: bajaron a ≤ 6 (Nivel, Clave, Resto); un hito de ruta de 29 caracteres (Semana 3 · Resto corporativo) se parte en 2 líneas y desalinea la fila; `inversion.duracion` de 3 líneas queda pegada a «Programa» aunque el verificador la dé por válida (bajó a 2). La escala de `overrides.css` de la CAI-032 sirvió casi igual para las slides 3, 4 y 5; la 2 de G-MAX no la necesita (5 filas con composición). Primera Detección en la v2: **Fibraspol (el otro DET-024) sigue en el deck canónico de 13 slides** y cualquier Detección de v1.4 pendiente (Acua-e, Conserval, Clínica Santiago de León) necesitará la misma migración.
**Sin resolver (en `brief.md`):** valor del proyecto y plan de pago (sin slide); fechas y horas de las sesiones (el kick-off previsto para la semana del 12 de octubre ya está encima); cargo de la asesora (María Iribarren, teléfono y correo de sus otras propuestas); si se reenvía el PDF.

## 2026-10-08 — [cliente:laboratorios-farma-gestion-humana] CAI-032: devolución del cliente (6 puntos) y migración v1.4 a v2 (6 a 8 slides)
Pedido: «ajustar la CAI-032 usando el nuevo formato y agregar estos arreglos» (devolución del cliente pegada), dos veces. **Qué pasó:** la primera pasada se hizo sobre la v1.4 (6 slides) y se perdió del árbol de trabajo cuando el repositorio avanzó a la v2 (commit `93e0b67`; árbol limpio, sin stash ni commit; `git reflog` solo muestra el `pull`). Al repetirse el pedido se comprobó `git log` y `git status` antes de seguir, se vio que «nuevo formato» ya era la v2 y se **rehízo entera sobre la v2**, aplicando §4.21 punto 6 (rehacer sin volver a preguntar el formato; migrar el `datos.json` v1 con la spec §13 y `--actualizar-css --forzar-overrides`). Lección: ante un pedido repetido, mirar primero el estado real del repositorio; el trabajo sin commit puede no estar.
**Decisiones del usuario (se conservaron):** entrenamiento de todo el equipo a **8 h, 4 sesiones de 2 h** (antes 3 h; total 20 h en 4 semanas); currículos con **descarga manual y carga en lote** (una solicitud aplica el perfil, las otras afinan, límite de 5 al día). Nueva en la v2: **«no la agregues»** para la facilidad de pago, así que `omitir: ["pago"]` y el deck queda en 8 slides (el generador no avisó de la omisión; sí queda anotado en `supuestos`).
**Cómo encaja cada punto en la v2:** datos sensibles = `metodo.datos`; currículos y límite = `metodo.practica`; logística = `logistica` (4 fichas, la fecha del 11 de diciembre dispara el aviso y es deliberada); los 5 procesos de la Etapa 2 = `ruta.siguiente_etapa`; «Inversión del proyecto» y «valor» ya son el default y el verificador bloquea «precio». El módulo conjunto pasó de etapa previa a área con 4 entregables (uno por tema). **Gotchas de la v2 con pocos entregables:** `vocabulario.proceso_base` = «etapa previa» (la v2 bloquea «proceso base» y Detección no es un «paso previo»); con 1 línea de trabajo su nombre admite ~30 caracteres; los textos por defecto de `metodo.pasos` dicen que se prueba «con el equipo de tecnología del cliente» (no siempre es cierto: sobrescribirlos); los modos `roomy` de alcance y entregables no bastan con 4 áreas, hace falta un `overrides.css` (escala de las slides 2 a 5, sin inventar contenido).
**Sin resolver (en brief.md y `supuestos`):** valor del proyecto (de 15 h a 20 h, campos vacíos para ventas); cómo se comunica el plan de pago; cargo de la asesora (María Iribarren, teléfono y correo tomados de sus otras propuestas); qué cubre la licencia básica dentro de Outlook, Teams, Excel y Word; cuántos archivos admite una solicitud de Copilot básico (no verificado: el deck dice que se define en la Detección); «4 h para prácticas» = 4 h cada una.

## 2026-10-07 — [regla] Habilidades: la plantilla compacta v2 es el único formato, para toda categoría y cualquier cliente (sin guardia)
Instrucción del usuario: «a partir de ahora aplicarás este modelo/plantilla de propuesta para todos los servicios de habilidades de cualquier cliente; realiza los cambios internos que consideres necesarios». Hasta hoy `CLAUDE.md` §4.21 punto 5 pedía **preguntar una vez** si una charla, curso, diplomado o taller con programa de módulos iba en el compacto o en el deck canónico; ese paso desaparece.
**Qué cambió:** (1) `CLAUDE.md` §4.21: el compacto es el único formato del servicio; disparador por palabras (propuesta, cotización, charla, taller, capacitación, curso, diplomado); un programa de módulos se **reexpresa** sin preguntar y el deck canónico solo si el usuario lo pide expresamente; si pide «ajustar al formato nuevo» una propuesta previa, se rehace en v2 sin volver a preguntar. Se alinearon §1, §4.1a, §4.2, §6, `empresa/tipos-de-documento.md`, `plantillas/propuesta-comercial.md` y los tres `diseno-*.md` (quedan como guía para diseñar el programa, no como formato del deck). (2) `plantillas/habilidades-compacto.md`: nueva §1b con **recetas por categoría** (soluciones por área, capacitación por sesiones, Cerebros Digitales, charla, sesión única, curso, diplomado) y §4a con la **entrevista mínima** (una sola vez, todas las preguntas juntas). (3) Tres ejemplos nuevos probados (`datos.ejemplo-charla.json`, `-curso.json`, `-diplomado.json`, ficticios): los cinco ejemplos generan sin errores y con holguras y desborde en verde; el PDF completo de las variantes sin cotización deja solo los 2 campos de entregables. (4) Generador: con otro `vocabulario` el título de «Cómo trabajamos» y el subtítulo de entregables ya no hablan de «soluciones construidas, probadas y adoptadas»; el texto por defecto del destino del retorno se acortó para no marcar aviso con nombres de cliente largos. (5) `verificar-propuesta.sh` avisa (⚠, no bloquea) de toda propuesta con `servicio: habilidades` cuyo deck no sea el compacto.
**Para no olvidar:** en cursos, diplomados y charlas los textos por defecto (pasos del método, pasos del retorno) están escritos para soluciones por área: sustituirlos por los de la categoría, como hacen los ejemplos. Sin Ficha ni informe del cliente, los datos de portada son de contenido, no hechos del cliente.

## 2026-10-07 — [plantilla] Habilidades compacto v2.0: correcciones de la reunión de DUSA y feedback de Ventas (`correcciones.pdf`)
Pedido: «actualiza la plantilla genérica del servicio de Habilidades con las correcciones de este chat y todo lo que se mencionó en `correcciones.pdf`». Dos fuentes: la reunión de Keiber con María Iribarren sobre DUSA CAI-035 (2026-10-06, ya aplicada a mano en `dusa-cai035/`) y el documento de feedback de Ventas de María Iribarren, CCO (2026-10-07), que **aplica a todas las propuestas**. Keiber: «lo importante es estandarizar».
**Qué cambió (generador, CSS, verificador, spec y router §4.21):** (1) el orden es el de las preguntas del cliente: Portada · Alcance · Ruta · **Cómo trabajamos** · Entregables · **Retorno** · **Inversión (antepenúltima)** · **Facilidad de pago** · **Próximos pasos** (9 slides; 7 en Fundación o sin cotización). (2) **Lenguaje del cliente verificado por el generador**: bloquea «proceso base», «Frente A», «S1-S3», «F1», «carril», «8 de 15 h», «inversión por horas» y «precio»; avisa «costo»; «valor» o «inversión» siempre; compara los textos y avisa de frases repetidas entre slides. (3) El alcance dice qué resolvemos y para qué (`areas[].para_que`); las líneas de trabajo tienen nombre propio (`frentes[].nombre`). (4) «Cómo trabajamos»: pasos (el cuarto, medir), por qué en ese orden, **casos ya logrados con fuente documentada del cliente**, cómo funciona en la práctica con sus límites, cómo se cuidan los datos y 4 fichas de logística. (5) Retorno obligatorio y antes de la inversión, «Calendario de garantía y cálculo del retorno», «Hacia dónde va el proyecto» con tono aspiracional; la **contratación evitada** se plantea como probabilidad, nunca como compromiso. (6) **Facilidad de pago** en hoja aparte: cuotas ligadas a hitos, montos como campos editables y vacíos; los campos `PagoCuota1..N` se ajustan al número de cuotas que lee `agregar-campo-precio.py` en la página (`plan_pago_fields()`, misma geometría que `geometria_pago()`). (7) Próximos pasos con la **asesora comercial**. (8) Inversión del proyecto: duración con las soluciones primero y las horas al final; `Programa` con soluciones primero; `Notas` = garantía + términos. (9) Estimadores calibrados con medidas reales (alcance ±3 px, método ±1, retorno ±3) y modos de aire (`roomy`) para pocas filas.
**Conflicto resuelto con §4.10a:** Ventas pide explicar la metodología («cómo trabajamos y por qué en ese orden») y §4.10a retiró la slide ABR. Se resolvió con una slide que explica cómo se trabaja (pasos, límites, datos) y no la pedagogía; **decisión a confirmar con dirección**. También: el retorno pasó **antes** de la inversión (la reunión de DUSA lo dejaba al final) y, sin plan de pago propio, el generador usa el estándar 50/50 de `empresa/politicas-comerciales.md` con un aviso.
**Integración con GitHub (misma fecha):** el commit `369e87e` de Ivana trajo 13 propuestas compactas v1.x (G-MAX, Acua-e, Conserval, Clínica Santiago de León, CAI-034 a CAI-041, CH-015…) y cambios al generador: `vocabulario`, `composicion`, `servicio_rotulo`, `meta_servicio`, `meta_tipo`, `sin_hoja_cotizacion`, `seguimiento.tipo` y `inversion.sin_garantia`. La v2 los **absorbe** (se probaron con los 13 `datos.json` migrados de forma mínima) y agrega `omitir` para quitar método, retorno, próximos pasos, inversión o pago (charla). La ruta «las soluciones son las protagonistas» que pidió el usuario con la captura ya estaba en la v2 con otros nombres de clases. Las 13 propuestas v1.x **no se tocaron**: para modificar una, migrar su `datos.json` (spec §13) y regenerar con `--actualizar-css`; el generador v1.4 sigue en git (`369e87e`).
**Pruebas:** DUSA (9 slides) y Fundación (7) sin errores, holguras y desborde en verde; flujo completo de PDF con un slug temporal (12 campos con 5 cuotas, cada `PagoCuotaN` sobre su tarjeta); fuzz de 4.234 mutaciones sin un solo error interno; importador y hoja de captura del retorno con datos v2.
**Pendiente / para el usuario:** (a) `dusa-cai035/` (entregado, 7 slides hechas a mano) **no cumple** las reglas nuevas (sin «Cómo trabajamos» ni próximos pasos, retorno al final, «Frente A», «Inversión por horas de sesión»): se puede regenerar desde `datos.ejemplo-dusa.json` si se quiere enviar la versión nueva. (b) Las reglas de Ventas aplican a todos los servicios pero solo están implementadas aquí: los canónicos de Detección, Innovación y Políticas siguen como estaban. (c) Confirmar con servicio los datos de ejemplo (modalidad, asesora). (d) No se tocó nada operativo del correo de Ventas (fechas, rehacer propuestas, banco de casos).

## 2026-10-06 — [cliente:dusa-cai035] Correcciones de la reunión: soluciones antes que horas, entregables antes que precio, plan de pago y ejemplos ya construidos
Reunión de Keiber Quintana con María Iribarren sobre CAI-035 (deck de 7 slides; detalle en `clientes/propuestas/dusa-cai035/brief.md`). Lo que enseñó, en orden de utilidad
para futuras propuestas de Habilidades: (1) **Las horas generan rechazo**: poner la solución en grande y la hora en pequeño (frentes, celdas y fases de la ruta: «6 soluciones»
grande, «87 h» chico) y dejar «500 horas» al final de la frase de Duración. (2) **Orden de la lectura del cliente**: problema, qué se hace, cómo, **qué recibe**, cuánto cuesta,
cómo se paga, qué retorno. «Todo lo que recibe» va antes del precio. (3) **Plan de pago en hoja aparte** tras la cotización, para que esta no abrume: 5 cuotas ligadas a hitos
de la ruta (30, 25, 25, 10, 10 %), con **montos vacíos y editables** para que no se filtren. Grupo nuevo `PLAN_PAGO_FIELDS` (`PagoCuota1..5`, marker «Facilidad de pago» en el h2)
en `scripts/agregar-campo-precio.py`. (4) **Ejemplos ya logrados con el propio cliente** (los agentes construidos en las sesiones de Detección) en la slide de alcance, con las
cifras tal como las dice el informe de Detección: es el gancho más fuerte porque ya es real. Antes de usar una cifra dicha en voz alta, verificarla contra el informe: «casi 2 semanas»
era la demora actual de validar un pago, no un ahorro medido, y «9 soluciones instaladas» no figura. (5) **La contratación se plantea como probabilidad**, no como compromiso («alta
probabilidad de no tener que contratar las ≈10 posiciones»); no se pone un porcentaje sin base. (6) El cuarto paso por solución es **medir el retorno** («en tiempo y en
oportunidades de optimización»), y el calendario 30-60-90 se llama «Calendario de garantía». **Aplicado el 2026-10-07 en la plantilla v2** (ver la entrada de esa fecha; el grupo de campos pasó a `plan_pago_fields()`). Lo que se proponía: llevar estos cambios a la
plantilla compacta (`plantillas/habilidades-compacto.md`, generador y CSS: orden, módulo de plan de pago, franja de ejemplos, soluciones primero, cuarto paso) y documentar el grupo
nuevo en `plantillas/generar-pdf.md`. Mientras tanto la spec §12 deja de reproducir `dusa-cai035/` (el deck ya difiere en orden y en slides).


## 2026-10-06 — [cliente:n58-banco-digital] CAI-034: Mercadeo con Claude pasa del deck de 15 slides al compacto de 6
Pedido: «ajustar la CAI-034 hacia el nuevo formato». Se aplicó la misma estructura que su hermana CAI-037 (12 h = Fundamentals 2 + Construcción 3 sesiones de 2 + Implementación 2 sesiones de 2, kick-off de 1 h aparte), sin volver a preguntar el formato (destino ya fijado en [[ajustar-propuesta-previa-aplicar-reglas-de-fondo]]). **Mapeo:** carril «Claude», áreas = las 3 etapas (vocabulario «etapa»), cada sesión de 2 h = 1 entregable (6). Las 3 revisiones de la Construcción se leen como primer avance revisado, segundo ajustado y entrega final (más de 50 creativos y 4 artículos publicados): los nombres los propuso el sistema. La producción de Intezia entre sesiones no suma horas de sesión. Fases F1-F3 con títulos de 5-6 letras (Bases, Piezas, Skill) por la cabecera con conteo (ver DET-027).
**Cambios de fondo que el usuario debe conocer:** se retiran el certificado INTEZIA y el workbook del deck anterior (§4.21: no van por defecto), la slide de Impacto con estudios, Próximos pasos y Cierre; el retorno va en modo método. Se conserva el encuadre «parte del calendario de lanzamiento del banco, no un gasto aparte» y la modalidad presencial. Archivado en `_anterior-15-slides/`; `scripts/customize-n58-banco-digital.py` retirado.
**Gotcha del wrapper:** `pdf-habilidades-compacto.sh` aparta (y ante un fallo borra) TODOS los `*.pdf` de la carpeta y `customize-acroforms.py` exige uno solo: la carpeta de N58 guarda además `Soberanía de Datos - N58 (Tecnología).pdf`. Hubo que sacarlo antes de correr el flujo y devolverlo después. Lo mismo vale para cualquier carpeta con un PDF complementario. Hitos de la ruta: con 5 columnas, los títulos de más de ~28 caracteres se parten; «S5-S6 · Implementación» (notación ya usada en la misma slide) los resolvió.

## 2026-10-06 — [cliente:clinica-santiago-de-leon] DET-027: ruta al formato nuevo y entregables de Fundamentals sin «Grupo N»
Pedido: modificar la hoja de ruta «como debe ser ahora» y quitar «Grupo 1, 2, 3» de la slide 5. **Ruta:** el deck tenía el CSS viejo congelado (se hizo antes del cambio de la slide 3 «protagonistas = entregables, horas pequeñas»); se regeneró con `--actualizar-css` y se reescribieron los ajustes de ruta de `overrides.css` sobre las clases nuevas (patrón de Fivenca: `.rg-front-name`, `.rg-front-h b` a 16 px, no 24 px). **Gotcha:** la cabecera de fase suma el conteo («3 entregables») al rótulo y con 1 frente y 3 fases las columnas son angostas: los títulos de fase tienen que ser de **~6 caracteres o menos** (Inicio, Seguro, Logros; «Nivelación», «Seguros», «Pacientes» y hasta «Insumos» desbordaban). Los decks de Detección anteriores (Acua-e, Conserval, G-MAX) tienen títulos largos y lo van a necesitar al regenerarse. **Slide 5:** se preguntó entre 3 sesiones por áreas, 4 sesiones (24 h) o solo quitar «Grupo»; el usuario eligió **solo quitar «Grupo», sin repartir áreas**: «Primera/Segunda/Tercera sesión de nivelación en IA», subtítulo «uno por sesión y por área». Estructura y horas (22 h) sin cambios; «3 grupos» se conserva donde describe a los participantes.

## 2026-10-06 — [cliente:marcelo-restrepo-cai041] CAI-041: Cerebro Digital de marca personal con Claude para Marcelo Restrepo (compacto, 6 slides, 6 h)
Segunda de las 2 propuestas del mismo cliente (la 1 es CAI-040). Pedido: «haz la de cerebro bajo el CAI-041 para el mismo», con el contexto de la asesora: Cerebro Digital enfocado en su marca personal, que sirva para **editar videos y hacer diseños**. **Corrección del usuario:** sin horas en el pedido, la primera versión salió de 8 h en 4 sesiones (tomando como base el último precedente, CAI-039, que fue una excepción puntual) y el usuario respondió «este es de 6 h como los demás». Versión final: **1 cerebro de 6 h = tarifa de referencia** (CAI-025/027), 3 sesiones de 2 h una por semana (forma de CAP-060), reexpresado al compacto como 3 bloques y 3 entregables de 2 h: Marca (propósito, voz y audiencia + Project de Claude, todo en la sesión 1), Video y Diseño (una instrucción reutilizable cada uno). **Lección:** sin horas explícitas, un Cerebro Digital es de 6 h; el 8 h de Fivenca no es el precedente a copiar. La sesión 1 queda densa (fundamentos, documento de marca, Project y línea base) y depende de que el cliente traiga su material desde el kick-off.
**Alcance honesto de «editar videos»:** Claude no monta el archivo de video; prepara guion, plan de edición (cortes, ritmo, textos en pantalla), subtítulos, título y descripción por red, y el montaje lo hace el cliente en su herramienta (no nombrada). Automatizar el montaje exige terminal y queda como ampliación aparte. El deck lo dice en «fuera de alcance» y en las notas; el brief pide dejarle claro este alcance al cliente. Para diseño se verificó que Claude tiene funciones propias (vista previa, planes de pago a octubre de 2026): el deck dice «diseñar con Claude» sin nombrar el producto y la sesión 3 confirma qué incluye su plan.
**Decisión por confirmar:** versión **solo Claude, sin Obsidian** (los Cerebros Digitales anteriores CAI-005, 025, 027 y 039 llevan grafo de notas), por coherencia con CAI-040 y porque la memoria de una marca personal cabe en un Project. Si se quiere el estándar, se agrega y cambian las horas.
**Reglas del cliente repetidas:** el parentesco con el presidente de un banco sigue siendo contexto interno; el deck no menciona CAI-040, otras herramientas ni Obsidian. Misma cuenta de Claude para ambas propuestas: coordinar agenda y no repetir línea base ni fundamentos. Slides 2, 3 y 5 con el mismo `overrides.css` de CAI-040 (3 bloques apilados), con la escala de la ruta de Fivenca porque son 2 fases. En la ruta, títulos de hito de más de ~28 caracteres pasan a 2 líneas y descuadran la fila.

## 2026-10-06 — [cliente:marcelo-restrepo-cai040] CAI-040: monitoreo diario de mensajes directos de Instagram y TikTok con Claude (compacto, 6 slides, 12 h)
Pedido: «propuesta para Marcelo Restrepo bajo el CAI-040, asesora María» con el contexto de la asesora pegado. Eran **2 propuestas** (monitoreo de mensajes + Cerebro Digital de marca personal); el usuario pidió elaborar solo la 1.ª, con Claude en el navegador para ambas redes, **sin mencionar otras herramientas** (el contexto traía dos más, que no se nombran ni en el deck ni en el brief). La asesora pedía «sesiones, horas y entregables de cada parte» y no venía definido: el sistema propuso 6 sesiones de 2 h = 12 h (una solución por sesión, 3 bloques: criterio y aviso, Instagram, TikTok), 3 semanas, kick-off de 1 h aparte.
**Lo que cambia el diseño:** el cliente quiere **estar al tanto, no responder** (no quiere un chatbot que conteste), así que «Claude solo lee y avisa» va en alcance, fuera de alcance y notas. Es además la defensa de diseño contra instrucciones ocultas en mensajes de terceros. La viabilidad de TikTok es una incógnita de la red (bandeja en la versión web, verificaciones): se prueba en la sesión 1 y se ajusta en la 4; la ejecución diaria programada solo corre con el computador encendido y el navegador abierto, y el rescate de miles de mensajes consume uso del plan (va por lotes). Todo en `brief.md`, solo lo necesario en el deck.
**Sin salir del compacto:** 6 entregables dejaban 2/3 de la slide 2 y la 5 vacías (la plantilla está pensada para 40+). Se resolvió con `composicion` bajo cada bloque, `vocabulario.area` = «bloque» y `overrides.css` (slide 5: los 3 bloques apilados como filas anchas, nombre a la izquierda). Con 3 fases en columna, «4 h» se partía en dos líneas en la celda: `white-space: nowrap` y escala menor que con 2 fases. **El verificador no vio que la pila de la slide 5 tocaba las cajas inferiores** (mide contra otro elemento): solo la revisión visual lo detectó. Cuidado con apilar bloques por override: bajar la altura hasta que haya ≥ 20 px visibles.
**Privacidad del cliente:** el parentesco con el presidente de un banco y el episodio del mensaje que pedía una reunión son contexto interno (`brief.md`), no van en el deck. El hecho de portada «Miles de mensajes sin responder» se cita como dato declarado por el cliente y queda por confirmar con la asesora. Sin certificado (un solo participante). Asesora María Iribarren (confirmar). Código, división (Educación) y alianza (no) dados o inferidos, anotados en `supuestos`.

## 2026-10-06 — [plantilla] Slide 3 · Ruta del compacto: los protagonistas son las soluciones (procesos), no las horas
Pedido del usuario con una captura de la ruta de DUSA: «los protagonistas son los procesos y no las horas; sigue esta estructura a partir de ahora para todas las propuestas». El adjunto no coincidía con ningún deck del repositorio (ni el generador ni `dusa-cai035/` lo producían: ambos ponían las horas en grande), así que se implementó desde la imagen.
**Qué cambió:** (1) cabecera de fase = etiqueta + **«N soluciones»** a la derecha, rango de semanas y descripción (con la primera letra en mayúscula), sin horas; (2) tarjeta de frente = nombre del carril en grande + etiqueta («Frente A»), línea **«N soluciones · H h · S1-S11»** y áreas; (3) celda = **número grande + «soluciones»** y las horas pequeñas a la derecha; (4) la columna final se llama **«Garantía»** por defecto en Habilidades con garantía (con `inversion.sin_garantia` o `seguimiento.tipo` cierre/ninguno sigue «Seguimiento» o lo que diga el dato) y el subtítulo por defecto dice «seguimiento y garantía a 30, 60 y 90 días». El total de horas queda en la nota.
**Dónde:** `scripts/generar-habilidades-compacto.py` (`s3_ruta`, helper `mayus1`), `plantillas/habilidades-compacto-canonico/habilidades-compacto.css` y `scripts/verificar-habilidades-compacto.js` (comprueba que etiqueta y conteo de cada fase caben en una línea y que el nombre del frente no sobresale). Prueba de aceptación: DUSA (3 frentes) y Fundación sin errores y con todas las holguras en verde; verificado a ojo contra la captura.
**Cuidado:** las propuestas ya generadas llevan una copia congelada del CSS. Regenerar una de ellas sin `--actualizar-css` mezcla el HTML nuevo con el CSS viejo; con `--actualizar-css`, sus `overrides.css` de la ruta (escala tipográfica de `.rg-h`, `.rg-front-h`) hay que revisarlos. No se regeneró ninguna propuesta anterior. Sin actualizar todavía: `plantillas/habilidades-compacto.md` (§2 fila 3, glosario «Celda» y «Fase», §12 diferencias esperadas) y `CLAUDE.md`, pendientes de confirmación (§8).

## 2026-10-06 — [cliente:fivenca-cerebros-digitales] CAI-039: 5 Cerebros Digitales de 8 h para Fivenca (compacto, 6 slides, 40 h)
Pedido: «propuesta para Fivenca sobre cerebros digitales, son 5, 8 h cada uno, asesora María», sin ficha. Código CAI-039 (siguiente libre), Educación y sin alianza por las 5 propuestas previas de Fivenca (CAP-039, 061, 062, 105 y el express). Respuestas del usuario: un cerebro por persona, personas a designar; 4 sesiones de 2 h por persona; Claude + Projects + Skills + Obsidian, sin Claude Code. **Corrección a mitad de camino:** «la base es CAP-060, pero fíjate en otras como CAI-027» → contenido de CAP-060 (3 sesiones) con su 3.ª sesión dividida en dos para llegar a 4 sesiones, y estructura de grupo ×N de CAI-027 (tracks individuales, «Cerebro Digital 1 a 5» anónimos).
**Guardia §4.21 punto 5:** CAP-060 y CAI-027 son decks canónicos de 14 slides, así que se preguntó una vez compacto o canónico; el usuario eligió compacto. Primera propuesta de Cerebros Digitales en el formato compacto, sin tocar el generador: `vocabulario.area` = «Cerebro Digital», 5 áreas de 8 h con 2 entregables de 4 h (Project y grafo; Skill y automatización) = 10 entregables, 2 fases (semanas 1-2 y 3-4), una sesión por persona y por semana (10 h a la semana). Los hechos de portada son de contenido (5 cerebros, 8 h, grafo), no del cliente (lección de N58: sin ficha propia no se afirman hechos del cliente).
**Diseño:** la plantilla está pensada para 40+ entregables; con 10 la slide 5 quedaba con 2/3 de vacío. Se resolvió con `columnas_por_carril: [2]` y escala tipográfica mayor en `overrides.css` (slides 2, 3 y 5, base de DET-027). En la slide 2 la `composicion` va bajo el nombre del área, no pegada («Cerebro Digital 1 8 h» se leía mal).
**8 h contra la tarifa de 6 h por cerebro** (CAI-025/CAI-027): 40 h en vez de 30 h; decisión del usuario, queda en `brief.md` para ventas. Sin certificado por defecto (CAP-060 y CAI-027 sí lo tenían). Sin tocar `Obsequio de Intezia` ni el calendario con fechas de CAI-027: eran de ese caso.

## 2026-10-06 — [cliente:clinica-santiago-de-leon] DET-027: Detección en compacto para la Clínica Santiago de León, 6 slides, 22 h
Propuesta nueva con ficha (asesora Verónica Rubio). Misma lógica de DET-025/DET-026 sin tocar el generador. Con ~60 a 70 personas y máximo 25 por sesión salen **3 grupos de Fundamentals (6 h, un entregable por grupo como en G-MAX)** + 4 áreas de 4 h = 22 h, kick-off aparte. 4 semanas: Admisión y Finanzas juntas (flujo seguro-presupuesto), Atención al Paciente y Almacén después, Reporte Final en la semana 4.
**Pedido del usuario:** comentar lo que esté fuera del alcance de la IA o complicado, sin anexarlo a la propuesta. El análisis vive en `brief.md` (sección «Qué veo fuera del alcance de la IA o complicado») y en la respuesta. Lo central: el «logro inmediato» de la ficha (conectar triaje, seguro y presupuesto) es una integración de tres piezas con terceros, y mucho de lo pedido es automatización o proceso, no IA.
En el deck, solo una frase neutra de alcance («desarrollos e integraciones a medida: la etapa que sigue»), el logro como «foco» y no como promesa, el subtítulo «separando lo que necesita IA de lo que solo se automatiza» y la nota «sin datos que identifiquen a pacientes». Sin nombre ni cargo del contacto, sin su uso personal de IA, sin citas, sin HIPAA, sin el proceso 4 (Notion) ni el proyecto de investigación médica. «Caso para la Junta, con retorno e inversión» como entregable del Reporte Final: confirmar con servicio. Titular con «de Santiago de León» para no pasar de 82 caracteres.

## 2026-10-06 — [cliente:steam-solutions] CAI-038: desarrollo guiado por especificaciones con agentes de IA para el equipo de desarrollo de Steam Solutions (compacto, 6 slides, 12 h)
Propuesta nueva con ficha (asesora Verónica Rubio), código CAI-038 indicado por el usuario (libre). Habilidades en compacto sin preguntar la guardia §4.21: el contenido son soluciones concretas (método + 3 agentes), no un programa de módulos. Sin tocar el generador: misma receta que CAI-037 (`vocabulario` módulo/entregable, `composicion`, etiquetas propias y `overrides.css`).
**Instrucción del usuario:** el IDE con IA se define en el kick-off. El deck no nombra ninguna herramienta (ni las 4 que usa el equipo ni la de prototipado); el kick-off (1 h, aparte) es un hito y la licencia va aparte, con «pago y renovación estables desde Venezuela» como criterio de elección (la ficha pidió anticipar el problema de pago de una membresía).
12 h = tope del lineamiento (8 a 12 h por área, hasta 5 procesos): Fundamentals + método + 3 agentes + flujo común, 6 sesiones de 2 h en 6 semanas. Cada agente es una primera versión probada; «autónomo y robusto» se trata como horizonte del seguimiento, no se promete.
**Segunda ronda (misma fecha):** el usuario pidió quitar de «Fuera de este alcance» el punto «agentes terminados para producción» y destacar que Intezia guía la construcción para que los agentes funcionen, pero es el equipo quien los construye. Se cambió «construimos» por «guiamos» (subtítulo, pasos, lead, celda y hito de las semanas 3 a 5) y «Quién construye» pasó a «el equipo es quien lo construye». Con esto «autónomo y robusto» ya no se presenta como horizonte aparte: pesa más el seguimiento 30-60-90.
**Tercera ronda:** el usuario preguntó si 2 h por agente era muy poco. Respuesta honesta: sí, con la promesa de «funcione» (el número había salido de repartir el tope de 12 h, no de estimar el esfuerzo; CAI-032 tiene 4 h por asistente). Decisión del usuario: **4 h por agente «y quedamos con holgura»** = 18 h (2 + 2 + 3×4 + 2), una sesión de 4 h por agente en las semanas 3 a 5; excede el tope del lineamiento (12 h) por decisión suya. Lección: cuando el tope del lineamiento y la promesa del alcance chocan, estimar el esfuerzo por entregable antes de repartir el tope y decir de dónde sale cada cifra.
Datos de salud: ambiente de desarrollo con datos sintéticos (política del cliente), sin citar la norma. Sin nombres ni cargo de Juan, sin citas textuales, sin el juicio «no es riguroso». Sede y viáticos sin resolver (comercial). Una slide quedó con el aviso de «skills» glosado una sola vez (§4.12).

## 2026-10-06 — [cliente:conserval] DET-026: Detección en formato compacto para Conserval (marca Balance), 6 slides, 14 h
Propuesta nueva con ficha (asesora Verónica Rubio): Fundamentals 2 h + 4 h por cada una de las 3 áreas (Atención al cliente, Conciliación de pagos, Cuentas por pagar), kick-off aparte. Misma lógica de DET-025 (Acua-e), sin tocar el generador.
**Novedad:** la ficha dice que lo que les funciona son sesiones de 2 h, así que cada área de 4 h se parte en 2 sesiones de 2 h y el calendario sube a 4 semanas. Las 3 áreas comparten las mismas 2 o 3 personas.
**Pedido del usuario:** avisarle qué queda fuera de alcance con Gemini (el cliente no quiere salir de ahí) sin ponerlo en la propuesta. El deck no nombra Gemini ni sus límites; el análisis vive en `brief.md` (sección «Alcance con Gemini») y en la respuesta al usuario. Watiker no tiene información pública verificable: su API es la gran incógnita.
Sin datos personales ni nombres del cliente (dueño autodidacta, apego a Gemini, recursos escasos, miedo del equipo, urgencia de Instagram).

## 2026-10-06 — [cliente:n58-banco-digital-ti] CAI-037: Claude Code y Codex para el equipo de TI de N58 (compacto, 6 slides, 12 h)
Pedido: «propuesta para N58 bajo el CAI-035, asesora Flavia, uso de Claude Code y Codex como profesionales para el equipo de TI, sin más contexto». **CAI-035 ya era de DUSA** y CAI-036 de Alfonzo Rivas:
se preguntó y el usuario eligió **CAI-037**. Otras 3 respuestas: compacto (guardia §4.21 punto 5), enfoque (código, revisión y pruebas, uso seguro) y 12 h como CAI-034 (Fundamentals 2 + Construcción 6 + Implementación 4, kick-off de 1 h aparte).
Sin tocar el generador: `vocabulario` (módulo/entregable), `area.composicion`, `etiqueta_pasos`, `ruta.subtitulo`, `entregables.subtitulo` y las etiquetas del retorno (`etiqueta_pasos/metas`, `gancho`) quitan los «área» y «solución» por defecto; `overrides.css` escala las slides 2, 3 y 5 (3 módulos, un solo frente).
**Cuidado de diseño:** Claude Code y Codex envían código a servidores externos y N58 tiene la restricción de Sudeban sobre datos (documento de soberanía de CAI-034): las sesiones usan un repositorio de práctica, sin código de producción ni datos de clientes, y el deck no resuelve la arquitectura. Licencias aparte, sin precios de lista ni afirmar quién contrata.
Entregables y reparto de horas propuestos por el sistema (no había insumo del equipo de TI): confirmar con servicio. Pendiente: cantidad de personas, contacto de Tecnología, modalidad y fechas. Documentar en `plantillas/habilidades-compacto.md` las claves opcionales sigue pendiente de confirmación (§8).

## 2026-10-06 — [cliente:alfonso-rivas-ch015] CH-015: charla de 2 h de IA para líderes, sencilla y sin datos del cliente (compacto, 4 slides)
Pedido: "transforma esto en una charla de 2h de IA para líderes, no ofrezcas datos de departamentos ni cuántos son ni áreas ni nada de eso, hazla sencilla". «Esto» = CAI-036, que ya salió:
se creó una **propuesta nueva con código de Charla (CH-015, siguiente libre tras CH-014)** y CAI-036 quedó intacta. Sin tocar el generador: se combinó `sin_hoja_cotizacion`, `seguimiento.tipo: "ninguno"`
y se omitió `retorno` (una charla no mide retorno): 4 slides (portada, alcance, ruta, entregables) con solo 2 campos editables. **Qué se quitó por la consigna «sin datos del cliente»:** 800 colaboradores, edades,
sector, «departamento», «líderes de área» y cualquier cantidad; el deck solo lleva el nombre. Como `portada.hechos` exige 2-4 datos, se usaron 3 sobre el **contenido de la charla** (Qué / Cómo / Primer paso),
no sobre el cliente. Con horas enteras obligatorias, las 2 h se reparten en 2 partes de 1 h (módulos I y II de CAP-020, sin el stack). Se usó `portada.eyebrow` propio («Propuesta de charla · Servicio de Habilidades»)
en vez de «proyecto» y `vocabulario.area` = «parte». Guardia §4.21 punto 5: no se volvió a preguntar (el usuario ya había elegido el compacto para la cuenta y pidió «sencilla»); se declara en `supuestos`.
Entregables (guía rápida, preguntas clave, material en digital) son propuesta del sistema: confirmar con servicio.

## 2026-10-06 — [cliente:alfonso-rivas-cai036] CAI-036: propuesta rápida de IA para líderes (compacto, sesión de 3 h)
Pedido: "propuesta rápida de IA para líderes basada en lo que hemos realizado para Alfonzo Rivas". Antecedentes en la cuenta: CAP-020 (su Fase 2 ya era capacitación de líderes, 8 h en 4 módulos),
CAP-027 (plan masivo) y TA-036 (cortesía de 4 h, 30/09/2026). Guardia §4.21 punto 5 aplicada: se preguntó una vez (formato, duración, stack) y el usuario eligió compacto,
**sesión de 3 h** y **sin herramienta en particular**. Los 4 módulos de CAP-020 se condensaron en 3 bloques de 1 h, un entregable por bloque (criterio, mapa de oportunidades, hoja de ruta de 90 días),
con seguimiento 30-60-90 y garantía como en el estándar de Habilidades (CAI-032 hizo lo mismo). **Sin tocar el generador**: vocabulario `bloque`, `columnas_por_carril: [1]` para 3 entregables
y `overrides.css` para escalar las slides 2, 3, 5 y 6. Cosas que se evitaron a propósito: nombrar al contacto y a su coach, la dinámica interna de venta, TA-036/CAP-020/CAP-027, Empresas Polar y cualquier herramienta.
Los datos de la portada son de la ficha de mayo de 2026: reconfirmar vigencia. Cantidad de líderes, modalidad y horario no existen: se omiten.
**Segunda ronda (mismo día): «quítale los 90 días de seguimiento y la hoja de cotización».** El compacto de Educación exigía la hoja de inversión y la 5.ª columna de seguimiento, así que se agregaron
dos claves opcionales al generador: `sin_hoja_cotizacion: true` (raíz, el deck pasa a 5 slides con solo los 2 campos de la slide de entregables, igual que Fundación pero con logo de Educación) y
`seguimiento.tipo: "ninguno"` (la ruta termina en la última fase y no se exigen rango, texto ni check-ins). Sin seguimiento tampoco hay garantía 30-60-90 (vivía en la hoja de inversión). El retorno
dejó de hablar de metas a 30/60/90 y muestra qué queda definido al cerrar la sesión. El «plan de 90 días» se conservó como horizonte del entregable (no es seguimiento): se declara en `supuestos`
para que el usuario lo quite si lo entendía distinto. Regresión: DUSA, Fundación, G-MAX, CAI-032 y Acua-e salen idénticos con el generador nuevo. También se corrigió el plural «1 semana» en el brief generado.
**Pendiente de proponer (§8, archivos estructurales):** documentar `sin_hoja_cotizacion` y `seguimiento.tipo` en `plantillas/habilidades-compacto.md` §5, junto con `vocabulario`, `composicion` y `sin_garantia`.

## 2026-10-06 — [cliente:acua-e] DET-025: primera Detección NUEVA nacida en el formato compacto (6 slides)
Pedido: propuesta nueva para Acua-e (pyme farmacéutica, 12 personas, asesora Flavia Martínez) "siguiendo el formato nuevo", con la ficha adjunta. Se aplicó de entrada
el patrón de G-MAX (carril «Detección», sesiones como entregables, `vocabulario`, sin certificado, sin garantía, sin pre-recomendar herramienta, retorno en modo método).
**Dimensionamiento** por el lineamiento: Fundamentals 2 h (un solo grupo, 12 < 25) + 3 áreas × 4 h = 14 h; el kick-off va aparte y no suma horas (en G-MAX se incluyó solo por
instrucción explícita). Calendario de 3 semanas **propuesto por el sistema** (la ficha no dicta fechas): confirmar con servicio y con Flavia.
**Qué se dejó fuera del deck a propósito** (está en `brief.md`): edad, sucesión y valoración de la fundadora, su uso personal de un GPT, el sobrino candidato a líder de IA y las
citas textuales; el agente de marketing aparece solo como horizonte (Bloque F de la ficha pide Detección como primer paso).
**Generador:** el `brief.md` que crea por primera vez ya respeta `meta_servicio` (antes decía «Servicio de Habilidades» y «Capacitación In-Company» aun en una Detección).
Cambio opcional: DUSA, Fundación, G-MAX y CAI-032 salen idénticos (comparación archivo por archivo con la ruta de logos normalizada).
**Escala con pocas entregas** (4): `overrides.css` del deck amplía las slides 2, 3 y 5 (con una sola fila en la ruta y 4 entregables la plantilla quedaba medio vacía);
`columnas_por_carril: [2]` llena mejor el catálogo que 4 columnas con un entregable cada una; se usa espacio duro (`\\u00a0`) para que «12 h» no se parta en `inversion.duracion`.

## 2026-10-06 — [cliente:g-max] DET-024: primera propuesta de Detección en el formato compacto (13 → 6 slides)
Pedido: "mejorar la DET-024 con el formato nuevo aunque el definido es de Habilidades, adaptándolo con las reglas fijas de la propuesta".
**El código DET-024 está repetido** (`g-max/` del 2026-10-01 y `fibraspol/` del 2026-09-29, sin relación): se preguntó y el usuario eligió G-MAX.
Lo aprendido de CAI-032 se aplicó de entrada (sin esperar otra corrección): auditar el deck a fondo, compactar a qué/cómo/qué entrega/cuándo,
semanas en vez de fechas, sin Impacto con estudio, retorno en modo método. **Qué no cabía de Habilidades en Detección** y cómo se resolvió:
sesiones y frentes son «entregables» y «frentes» (no «soluciones» y «áreas»; clave opcional `vocabulario`), no hay seguimiento 30-60-90 (la 5.ª
columna de la ruta pasa a «Cierre»: Priorizar · Reportar · Proyectar; `seguimiento.tipo = "cierre"`), no hay garantía (`inversion.sin_garantia`),
y la composición de los 22 departamentos y de los 2 grupos de Fundamentals, que el usuario había pedido ver en el deck, va bajo cada frente
(`area.composicion`). Mapeo: kick-off = F0; Fundamentals y los 4 frentes = entregables por sesión (7, 25 h); Mapa de Calor, Índice de Madurez y
Reporte Final = entregables transversales (trabajo del consultor, sin horas de sesión). Hallazgo: el brief decía «3 semanas», pero en semanas
relativas son 4 (la sesión Asistencial cae el lunes de la semana 4). Generador comprobado idéntico para DUSA, Fundación y CAI-032. **Pendiente de
proponer** (archivos estructurales, §8): documentar en `plantillas/habilidades-compacto.md` §1 y `CLAUDE.md` §4.1a que Detección (y combos)
usan el compacto con estas claves. Fibraspol (el otro DET-024) sigue con el formato anterior.

## 2026-10-05 — [cliente:laboratorios-farma-gestion-humana] CAI-032: combo Detección+Habilidades ya enviado, reexpresado en el formato compacto (15 → 6 slides)
Pedido "ajusta la CAI-032 al formato nuevo". **Tres rondas, en orden**: (1) la plantilla compacta no cubre combos con Detección ni programas de
sesiones (§1 de la spec, guardia §4.21 punto 5): se preguntó y el usuario eligió mantener el deck canónico. (2) Error mío: tras esa elección
respondí "ya cumple" porque el verificador estaba en verde; el usuario lo rechazó ("era de antes, no puede estar perfecta") y apliqué las
reglas de fondo al deck de 15 (titular-objetivo, eyebrow «Propuesta de proyecto», línea base, sin certificado, sin nombres, sin cita no
verbatim). (3) El usuario dio el criterio de producto: **una propuesta responde qué, cómo, qué me entrega y cuándo; 15 slides es demasiado**;
pidió compactar con el formato nuevo "sin omitir lo importante" y aplicar lo que yo había dejado sin aplicar (slide de retorno, sin Impacto con
estudio, semanas en vez de fechas), con Detección 4 h, módulo conjunto 3 h y prácticas 4 h. Resultado: compacto de 6 slides (portada · alcance ·
ruta · inversión · entregables · retorno). **Cómo se mapeó un combo al esquema**: Detección y módulo conjunto como `proceso_base` (condicionan lo
demás), Nómina y Selección como las dos áreas; 1 carril (Copilot), 1 frente, 3 fases = 3 semanas; el mapa de licencias y la línea base como
entregables. **Cambio al generador** (opcional, sin efecto si no se usa): `servicio_rotulo`, `meta_servicio`, `meta_tipo`; comprobado idéntico
para DUSA y Fundación. Con solo 4 soluciones las slides 2 y 5 quedaban medio vacías: se escalaron con `overrides.css` del deck. **Pendiente de
proponer** (archivos estructurales, §8): actualizar `plantillas/habilidades-compacto.md` §1 y `CLAUDE.md` §4.1a para que un combo Detección+
Habilidades use el compacto con `servicio_rotulo`. **Hallazgo de sistema**: el campo `Acreditacion` de Beneficios v3 ya no es una acreditación
(es «Valor inmediato»), pero `good-latam`, `grupo-nena-cai033` y `unimet` aún traen las 3 líneas institucionales viejas (modelo ABR expuesto,
§4.10a); no se tocaron. Interpretación a confirmar: «4h para prácticas» = 4 h cada una (15 h en total). Detalle y mapa slide a slide: `brief.md`.
El deck de 15 slides y su PDF quedan en `_anterior-15-slides/` y `_pdf-anteriores/`.

## 2026-10-05 — [arquitectura] Habilidades pasa a plantilla compacta por defecto (`CLAUDE.md` §4.21)
Decisión del usuario: de ahora en adelante IDIA hace **todas** las propuestas del servicio de Habilidades con el esquema compacto de DUSA CAI-035 (5 slides, 4 en
Fundación, + retorno opcional, dirigido por `datos.json`). Cambios: nueva §4.21 en el router (reglas propias: titular-objetivo, eyebrow «Propuesta de proyecto ·
Servicio de Habilidades», retorno sin estudios ni web, cifras y posiciones solo con datos y aval del cliente, 7 campos de PDF, guardia para charla/curso/diplomado/programa
de módulos: preguntar antes de forzar); ajustes en §1, §4.1a (punto 4 y tabla servicio→patrón), §4.2, §4.9, §4.14, §5, §6 (Paso 0 y pasos), §6.A, §7 y §10;
`empresa/tipos-de-documento.md` (fila y nota de Habilidades), `plantillas/propuesta-comercial.md` (aviso y ejemplo de eyebrow), spec `habilidades-compacto.md` (§1 por defecto
y guardia, origen/aval/defaults por división, certificado fuera por defecto, validaciones nuevas). Los decks de Habilidades ya entregados no se tocan. `dusa-cai035` se
regeneró (PDF con la slide 6 sincronizada, par PDF-customize aplicado, verificador sin hallazgos); el PDF previo quedó en `_pdf-anteriores/`. Pendientes de datos del
cliente (no bloquean): costo hora, escalas, dotación, volúmenes, moneda de los parafiscales, informe de Detección en docx.

## 2026-10-05 — [plantilla] Habilidades compacto v1.3: titular-objetivo y slide de retorno sin citas (modelo: DUSA CAI-035)
Nueva plantilla genérica `plantillas/habilidades-compacto.md` (+ `habilidades-compacto-canonico/`, `scripts/generar-habilidades-compacto.py`,
`verificar-habilidades-compacto.js`, `customize-habilidades-compacto.py`, `pdf-habilidades-compacto.sh`, `habilidades-importar-insumo.py`,
`habilidades-retorno-xlsx.py`). Dirigida por datos (`datos.json` → deck + campos del PDF + `programa.md`); las cifras se calculan. La v1.3 toma como
modelo las dos últimas correcciones de dirección sobre DUSA: (1) el nombre del proyecto es una **frase-objetivo estilo título de tesis** (campo
`portada.titulo_lineas` + franja; el h1 baja de tamaño solo; aviso si el nombre del PDF `<CÓDIGO> <titular>` pasa de 90 caracteres) y el eyebrow dice
«Propuesta de proyecto»; (2) módulo opcional `retorno` (slide final, sin campos de PDF): modo `metodo` (cómo se calcula, metas 30-60-90, destino del
tiempo) o modo `cifras` (tabla por área con tipo de dato rotulado), **sin estudios ni referencias de la web** (el generador lo bloquea). Circuito de datos:
`habilidades-retorno-xlsx.py crear` → hoja azul/gris → `leer` → `datos.json`; se niega a inventar (una solución sin los tres datos no cuenta; cobertura
parcial se rotula «(n de m procesos)». Pruebas: 282 casos negativos + 55 del módulo + 45 de la hoja, sin errores internos; ejemplos `datos.ejemplo-dusa.json` (6 slides)
y `datos.ejemplo-fundacion.json` (5 slides). Endurecida tras revisión independiente (origen de datos, aval de posiciones, horas por posición, tipos de dato,
defaults de Fundación sin dinero, ids internos y línea base duplicada avisados). **Integrada al router el mismo día**: ver la primera entrada de arriba.

## 2026-10-05 — [regla] Portada: nombre del proyecto como frase-objetivo (estilo título de tesis) y slide de retorno sin citas externas (caso DUSA CAI-035)
Dos correcciones de dirección. (1) El nombre de la propuesta es una frase que responde al objetivo del servicio, estilo
título de tesis («Optimización de procesos y datos con inteligencia artificial en 10 áreas de DUSA»), no un titular de
dolor. Límite práctico: `generar-pdf.sh` arma el nombre del PDF con «<CÓDIGO> <h1>» y lo corta a 90 caracteres, así
que el título debe tener ≤ 82 caracteres (con código de 7) o el archivo queda cortado a media palabra; el h1 baja a
46 px en `overrides.css`. (2) La slide de retorno no cita estudios ni nada de la web: presenta el método de cálculo por
área y proceso, las metas 30-60-90 y el destino del tiempo recuperado, y recibirá cifras propias cuando se completen
los datos (`retorno-captura.xlsx`). La literatura verificada queda solo como respaldo oral en `programa.md` §6.
(Resuelto en la plantilla v1.3: `portada.titulo_lineas` de 1 a 3 líneas más franja, con tamaño de h1 según el largo.)

## 2026-10-05 — [regla] «Propuesta de proyecto» en vez de «Propuesta formativa» cuando el servicio ordena procesos y construye (caso DUSA CAI-035)
Revisión de dirección: la portada decía «Propuesta formativa», pero el proyecto ordena procesos y datos, construye
soluciones y mide su efecto; presentarlo como capacitación lo reduce. Cambio: eyebrow «Propuesta de proyecto · Servicio
de Habilidades» (sigue nombrando el servicio, §4.1a punto 4) y lead con verbos de proyecto. Ya aplicado en `dusa-cai035`
y en el default de la plantilla compacta; reflejado el mismo día en el ejemplo de §4.1a punto 4 de `CLAUDE.md` y en
`plantillas/propuesta-comercial.md → Reglas de copy`. Misma revisión: la cuenta de
dotación y nómina se plantea de frente a los dueños cuando el cliente lo avala, **con datos** (no se estima sin marcarlo):
ver la entrada siguiente y `clientes/propuestas/dusa-cai035/retorno-captura.xlsx`.

## 2026-10-05 — [regla] Propuestas a directivos llevan lámina final de retorno estimado (caso DUSA CAI-035)
Criterio comercial (David, vía el usuario): la directiva decide con dinero y tiempo, así que la propuesta
necesita el **retorno de inversión real o aproximado** (ahorro de tiempo, reenfoque del trabajo, crecer sin
sumar gente a la nómina, nunca "sacar gente") y una proyección de la organización, incluida la extensión a
otras áreas y líneas de negocio. Se agregó la slide 6 `.s-roi` a `dusa-cai035` (6 páginas). **Cómo se hace
sin inventar (§4.9)**: sin horas por proceso/tarifa/nómina del cliente no hay cifra propia; se usan 3 estudios
verificados con fuente primaria, cada barra con su base (producción por hora ≠ tiempo liberado ≠ autorreporte),
rotulados como estudios ajenos, y la medición real queda atada a la línea base de la semana 1 + seguimiento
30-60-90. La verificación corrigió datos de memoria (Brynjolfsson publicado = 15%, no 14%/34%; Bick 5,4% =
2,2 h/semana, no 1,1). Detalle y estudios descartados: `clientes/propuestas/dusa-cai035/{brief,programa}.md`.
Pendiente de decidir: llevarla como slide opcional al canon de Habilidades. **Actualización mismo día**: la dirección pidió además plantear de frente la reducción de puestos y de nómina (con el aval del cliente) y mostrar el retorno con datos duros por área y proceso; las fichas disponibles dicen «No declarado» en volumen y horas, así que la slide 6 con estudios ajenos queda provisional hasta tener esos datos.

## 2026-10-01 — [cliente:hjb-quimica] CAI-031 — reconstrucción total: de Habilidades pura a combo Detección+Habilidades
Tras mesa de trabajo real con Vianey Reyes, la propuesta cambió de estructura completa:
de "2 poblaciones de Habilidades" (gerencial + especializada) a Detección de 15 áreas +
Habilidades directiva con efecto cascada (modelo Venemergencia) y cierre con Cerebro
Digital. **Servicio reclasificado** de `habilidades` a `deteccion` (regla del combo, §4.1a
+ precedente `banco-activo-deteccion-negocios/` DET-021) — el código se mantuvo CAI-031
(código y servicio son decisiones independientes). Clonado estructuralmente de DET-021 (que
ya resolvía el patrón "Detección multi-área + Habilidades cotizada": roadmap `.rmx-linear`,
`.s-vision` reusada 2 veces, `.s-followup` reusado 2 veces, "Inversión por fases" con
`FASE_PRICE_FIELDS`). Agregado nuevo a la familia de componentes: `.s-org` (organigrama
recreado en estilo de marca, no el screenshot crudo del cliente), `.s-deliverables`
(entregables en tarjetas, familia visual `.rmx-card`) y `.hours-table` (tiempos detallados
por etapa en tabla simple) — los 3 reutilizables para el próximo combo similar.

**2 bugs/límites confirmados (ya documentados, se repiten):**
1. `<strong>` dentro de un `<li>` con `display:flex` (aquí `.s-pain ol li`) rompe el layout
   — mismo bug de `bug-strong-flex-specifics.md`, ahora confirmado también en `.s-pain`, no
   solo en `.s-goals .specifics`/`.s-schedule .ses-block`. Quitar `<strong>` de esos `<li>`
   siempre, sin excepción.
2. **Límite real de ancho del label `.rmx-facets li > span`**: el componente reserva 58px
   fijos. Labels de ~9 caracteres o menos ("Medimos", "Aportamos", "Resultado", "Detección")
   caben; labels más largos ("Metodología", "Levantamiento", "Compromiso", "Habilidades")
   desbordan el ancho y se montan sobre el párrafo adyacente — **el detector automático no
   lo ve** (no es overflow de página, es colisión interna). Revisar siempre a ojo cualquier
   `.rmx-facets` con labels nuevos, acortar a ≤9 caracteres.

Pendientes explícitos de usuario (no bloquean el resto del deck, se actualizan al llegar):
CV del consultor (slide "Por qué Intezia" se quedó institucional, sin nombre propio) y el
archivo del informe de DUSA como modelo visual (la slide de "Métricas de otros clientes"
usa a DUSA solo cualitativamente, sin cifras — no tiene Edu-Trace de cierre).

## 2026-10-01 — [cliente:grupo-nena] CAI-033 — clon dejado a medio editar entre sesiones
Grupo Nena, combo 2ª cohorte Habilidades (4 sesiones/11h) + Innovación (ciclo mensual, 3
meses), asesora Verónica Rubio. **Hallazgo de proceso**: al retomar la tarea en una sesión
nueva, la carpeta `grupo-nena-cai033/` ya existía con `brief.md`/`programa.md`/`meta.json`
completos (decisiones de dimensionamiento, diagnóstico, servicio, todo bien razonado), pero
`index.html`, `overrides.css` y `acroforms.json` eran aún el clon sin editar de `fastmed/`
(CAI-030) — contenido íntegro de otro cliente (agente de WhatsApp, Anabella, doble
autenticación), con un único cambio: el eyebrow de portada. Si una sesión se corta a mitad
del flujo de clonado, el riesgo no es "no avanzar" sino dejar documentos de planificación
(brief/programa) completos junto a un deck visual que sigue siendo el origen sin tocar —
hay que verificar el `index.html` real (no solo que el archivo exista) antes de dar un clon
por editado. Reescrito el deck completo con el contenido ya decidido en brief.md/programa.md,
creado `scripts/customize-grupo-nena-cai033.py` (clon de `customize-fastmed.py`). Bugs de
overflow encontrados: 2 por copy largo (portada, diagnóstico — acortado) y 1 estructural
(`.s-benefits-v2 .grid` fijo en 570px, heredado de fastmed/, excede el alto de slide por 8px
independiente del contenido — bajado a 557px en el `overrides.css` local). Recurrencia del
glitch de `<strong>` en `.impact-hook .hook-text` (mismo bug que `.s-goals .general p`, §4.8)
y defecto nuevo: el punto final fuera de `<span class="hl">` queda separado visualmente por
el padding del resaltado — mover el punto dentro del span, no solo en end-message (ver
`bug-punto-final-fuera-de-span-flota`, hasta ahora documentado solo para ese caso).

## 2026-09-30 — [cliente:unimet] TA-035 Unimet — primer Taller universitario sin hoja de cotización
Taller de 4h (sesión única, 2 bloques de 2h) para estudiantes de la Universidad Metropolitana,
en alianza con su Gerencia de Atención Socioeconómica Estudiantil. Eje: ecosistema Gemini
(Gmail/Docs/Slides/Drive/Gems) + Perplexity y Elicit para investigación académica + módulo de
ética y uso responsable (pedido explícito del usuario: revisión, iteración, análisis crítico,
verificación humana siempre). Clonado de `simple-tv-cai002/` (no del canónico `cumbre-andina/`)
para heredar directo el formato vigente — Beneficios v3 ampliado, Cierre escalera, eyebrow con
servicio — sin tener que retrofitear ABR/Equipo facilitador manualmente. **Slide `.s-price`
eliminada por completo** (instrucción directa del usuario, no solo precio vacío): confirma que
`agregar-campo-precio.py` omite con gracia los 3 grupos de marcador cuando no existen en el
HTML (mismo patrón que `urbe/` CU-012), sin tocar el script. Impacto con datos reales de
Digital Education Council (*Global AI Student Survey 2024* + *AI in Higher Education Global
Survey 2026*). Bug encontrado: `<strong>` en 2 puntos de `.s-pain ol li` (Gemini / Perplexity +
Elicit) rompió el layout — recurrencia número 8+ del bug ya documentado en
`bug-strong-flex-specifics` (memoria persistente), corregido quitando las negritas.

## 2026-09-30 — [bug] "Inversión por fases" sobre `_base/styles.css` compartido: campo AcroForm no coincide con el CSS
FastMed CAI-030 (retomada tras envío del 27/09, se le agregó Fase 2 · Innovación) es el
primer deck que usa el marcador "Inversión por fases" (2 filas) con `_base/styles.css`
compartido + `overrides.css` propio — los otros dos decks con esta variante
(`corporaciones-easyaccess/`, `simple-tv-det002/`) tienen un `styles.css` completo propio.
El supuesto "las filas de fase terminan muy por encima del bloque de Notas, no hace falta
mover nada más" es falso: `scripts/agregar-campo-precio.py` (`FASE_PRICE_FIELDS`) fija el
`/Rect` real de los campos (Notas, PrecioBase, Descuento, PrecioTotal) en coordenadas
absolutas **independientes del CSS del HTML** — calibradas para que el deck reposicione
manualmente `.block-notes-container`/`.notas-box`/`.cot-label-*`/`.*-frame`/`.cot-roi-box`/
`.cot-garantia-badge`/`.cot-terms-box`. Sin ese override, el campo Notas cae encima de donde
`.cot-roi-box` (heredado de `_base/styles.css`, pensado para el patrón sin fases) dibuja su
texto — el ROI sale tachado por el borde del campo, invisible para `verificar-overflow.js`
(no es overflow, es solapamiento entre elementos con posición absoluta). Fix: adoptar las
mismas coordenadas de `corporaciones-easyaccess/styles.css` (único otro deck de 2 fases) vía
overrides en el `overrides.css` del deck. Al usar "Inversión por fases" sobre `_base/`
compartido, revisar visualmente esa slide específica SIEMPRE, no solo correr el detector.
Ver `clientes/propuestas/fastmed/overrides.css` (comentario "CORRECCIÓN 2026-09-30") para
las coordenadas exactas a reutilizar.

---

## 2026-09-28 — [plantilla] Brief de Kickoff: numeración de sesiones corrida ("Sesión 1, 2, 3...") como estándar
El usuario pidió que todas las sesiones de todos los briefs de kickoff se numeren de forma
corrida ("sesión 1 2 3 y así"), sin reiniciar el contador por etapa. Ya existía este patrón
como excepción puntual (`puro-lomo-bajo-mercadeo/kickoff.html`, CAP-101, al rehacer un brief
en marcha) — ahora se generaliza como estándar desde el primer brief, no solo al rehacer.
Cambio: `.sc-no` pasa de etiqueta pequeña ("Sesión 1 · 2h") a número grande (30px, dorado) sin
`<h4>` de título temático dentro de `.scard` (el tema va como primera frase en negrita de
`.sc-desc`, o se omite). Excepción: los check-ins de Seguimiento 30-60-90 mantienen `.sc-no`
= "Check-in" (no son sesiones de trabajo secuencial); `filaSesiones()` en JS distingue ambos
casos por regex. Actualizado en `plantillas/kickoff-canonico/kickoff.html`,
`plantillas/brief-kickoff.md` §3/§8, y en `clientes/propuestas/fasto/kickoff.html` (CAP-104,
recién creado) y `aerocentro-clon-salomon/kickoff.html` (sin fechas llenas todavía, seguro de
retocar). `puro-lomo-bajo-mercadeo/kickoff.html` ya seguía el patrón, no se tocó.

---

## 2026-09-25 — [plantilla] Nuevo tipo de documento: Reporte de post-servicio (one-pager, "mapa de activos")
El usuario pidió replicar para Zoom un reporte que Grupo Nena ya recibió (CAP-016, "Lo que
quedó instalado"): un one-pager ejecutivo con franja de KPIs, mapa de activos (Gems/asistentes
construidos por área con estado de adopción), casos destacados y "lo que viene". No existía
plantilla ni archivo fuente de ese reporte en el repo (solo el PDF de ejemplo) — es un tipo de
documento nuevo, no documentado hasta ahora en `CLAUDE.md` ni en `plantillas/`.

1. **Diferencia clave con Grupo Nena**: el original declara que los activos y su estado fueron
   **presentados por el cliente en una sesión de revisión real** (frase textual en el footer).
   Para Zoom no hubo tal sesión — el usuario confirmó explícitamente usar como fuente los 6
   Dashboards de Impacto Edu-Trace ya entregados (Legal, Sistemas, Miami, Mercadeo, Ventas,
   Operaciones). **Nunca simular una sesión con el cliente que no ocurrió** (mismo principio de
   honestidad que §4.9/§4.17): el copy y el footer dicen "según Dashboard de Impacto de cierre",
   nunca "declarado en sesión". Nombres de Gems salen de `programa.md` de cada propuesta
   (planificado, no confirmado operativo); el **estado de adopción** (En uso / Adopción inicial
   / En consolidación) se infiere honestamente del % de participantes que reportan horas
   ahorradas "aún no medible" en el Bloque E de cada `resultados.json` — no se inventan cifras
   operativas (consultas/día, etc.) que no están en la fuente.
2. **Sin testimonios inventados**: el original citaba a una persona entre comillas. Sin una cita
   real y completa en los datos disponibles, esa sección se reemplaza por datos agregados reales
   sin atribución individual, con fuente explícita (`ÁREA X · CÓDIGO` vs. `RECOMENDACIÓN
   INTEZIA` cuando el punto lo aporta Intezia, no el cliente).
3. **Formato**: no es un deck de `.slide` A4 landscape (patrón de propuestas/dashboards). Es un
   documento de una sola pieza continua, fluye a varias páginas A4 verticales al imprimir sin
   forzarlo a 1 página — evitar `break-inside:auto` en tarjetas/secciones para no cortar
   contenido a la mitad entre páginas.
4. **Gotcha de generación de PDF**: el `@media (max-width: 860px)` de responsive-para-pantalla-
   angosta se activaba también al imprimir si el `--window-size` de Chrome headless usado para
   generar el PDF era angosto (794px, el ancho "natural" de A4), colapsando el grid de 3
   columnas a 1 y disparando páginas de sobra con mucho blanco. Fix: `@media screen and
   (max-width: 860px)` (nunca en print) + generar con `--window-size` ancho (≥1100px).
5. Vive en `clientes/dashboards/zoom-post-servicio/` (no en `clientes/propuestas/`, porque
   consolida 6 propuestas/áreas distintas y deriva de dashboards ya entregados, no es un deck de
   venta). Sin plantilla formal todavía en `plantillas/` — construir la próxima vez que se pida
   este tipo de reporte para otro cliente, si el patrón se repite (regla de adaptabilidad §9).

## 2026-09-24 — [cliente:grupo-corpos] DET-009 reescrita: "Detección con logros inmediatos", Matriz de Impacto vs. Esfuerzo, 24h (antes 6h)
Reescritura mayor de DET-009 (Grupo Corpos), a partir de una instrucción extensa del usuario
respondiendo dudas del cliente por correo. Cambios de fondo:

1. **Nuevo planteamiento**: "la Detección no es solo averiguar, es diagnosticar y construir al
   mismo tiempo" — Grupo Corpos no parte de cero (viene de una Fase 1 real, `CAP-045`, que NO
   se nombra en el deck, mismo criterio de independencia ya vigente, pero el concepto de "ya
   construyeron algo" sí se refleja).
2. **Horas: 6h → 24h**. 5 áreas del holding **ahora sí nombradas explícitamente**
   (Vicepresidencia, Automotriz, DENSA, Dirección Industrial, Servicios Corporativos) × 4h
   (20h) + 4h de reserva con líderes/tomadores de decisión = 24h. Esto **reversa** una
   instrucción anterior del mismo cliente (2026-09-07: "no nombrar las áreas") — instrucciones
   de un mismo cliente pueden cambiar de una conversación a otra; la más reciente manda,
   documentado explícitamente en brief.md para no confundir con la versión vieja.
3. **Nueva slide "Matriz de Impacto vs. Esfuerzo"** (`.s-matrix`, pedida explícitamente por el
   cliente) — 4 cuadrantes con respuesta distinta cada uno: alto impacto/bajo esfuerzo = quick
   win que Intezia construye en la propia Detección; bajo impacto/bajo esfuerzo = lo construye
   el propio equipo; alto impacto/alto esfuerzo = se mapea para Habilidades futuro (cotizado
   aparte); bajo impacto/alto esfuerzo = a decisión del cliente. CSS nuevo reutilizando el
   banner negro de `.s-program` (no `.modules`, que trae reglas de compactación por cantidad
   de módulos no aplicables a un grid 2x2 fijo).
4. **Nueva slide "La ruta completa"** (`.s-vision`) — mismo patrón conceptual que
   [[patron-vision-de-ruta-en-deteccion]] (`la-tienda-del-blumer/`), pero esta vez **completa-
   mente autocontenida** (fondo oscuro propio) en vez de heredar `.s-roadmap`, porque este
   deck nunca tuvo ese componente — prueba de que el patrón "visión de ruta" no depende de
   tener ya un roadmap: se puede montar como slide aislada en cualquier deck. Muestra
   Detección (ahora) → Habilidades (después, Cerebros Digitales de alto esfuerzo) → **Políticas
   de IA** (complemento, no secuencial: manual de uso + matriz de riesgo de fuga de
   información) — primer caso de 3 pasos donde el 3ro es "complemento" en paralelo, no un paso
   siguiente en la secuencia.
5. **Argumentario de venta NO trasladado literal al deck**: el usuario respondió varias
   preguntas específicas por correo (costo-beneficio, si acortar expectativas, cuánto costará
   la próxima fase). La sustancia se destiló en Beneficios/ROI ("evitar construir Cerebros
   Digitales de más — no necesariamente 17 para 17 líderes, sino 1 general o 1-3 por área");
   el formato pregunta-respuesta se quedó en `brief.md` como contexto interno. **Regla**: un
   PDF de propuesta no debe leerse como un documento de objeciones respondidas — la sustancia sí
   entra al deck, el formato FAQ no.
6. **Hoja de cotización actualizada al estándar vigente** (descuento urgente + ROI, sin
   garantía por ser Detección pura) — el deck original (2026-09-07) predataba ese estándar.

**Bug de overflow atrapado**: 6 módulos en `.s-program .modules` (5 áreas + reserva) con una
frase `.obj` repetida de 58 caracteres desbordó +20px — el modo compacto de 5-6 módulos solo
fija `min-height`, no reduce padding/fuente como sí hace el modo de 7+ módulos. Fix: acortar
`.obj` a ~37 caracteres. Confirma [[bug-program-modules-5-6-no-compact]] con un caso nuevo:
"solo min-height baja" sigue vigente, incluso con contenido idéntico repetido N veces.

PDF verificado end-to-end: `verificar-propuesta.sh` OK, 13 slides revisadas visualmente sin
overflow, `/AP` confirmado por pypdf en Programa/Notas. Deck pasa de 10 a 13 slides.

## 2026-09-24 — [regla][redacción] Títulos de portada: describir mecánica no es propuesta de valor; y nunca inventar una cita atribuida al cliente
El usuario corrigió los títulos de portada de las 3 propuestas de Banco Plaza (CAI-024,
CAI-025, CAI-026): "5 Cerebros Digitales, para quienes usted designe" y equivalentes "no son
atractivos a simple vista y no causan el impacto que queremos lograr" — son descripciones de
**mecánica** (quién decide, para quién es, cómo se llama el producto), no una **propuesta de
valor**. Se reescribieron los 3 para cerrar con el beneficio/transformación central en vez de
un dato administrativo:
- CAI-024: "El contenido del mes, y la skill para repetirlo." → "Contenido que atrae, solo y
  sin sumar más personas."
- CAI-025: "5 Cerebros Digitales, para quienes usted designe." → "5 Cerebros Digitales, y el
  fin de empezar de cero."
- CAI-026: "Copilot, a la medida del día a día de Producto." → "De usar Copilot, a que
  Copilot te entienda."

**Patrón de redacción reutilizable**: un buen título de portada no describe QUIÉN decide, A
QUIÉN es para, o CÓMO se llama el mecanismo — cierra con LA TRANSFORMACIÓN o el BENEFICIO que
el mecanismo ya produce en otra parte del deck (ej. "el fin de empezar de cero" reusa
literalmente el diagnóstico "cada conversación empieza de cero" ya escrito en la propia
slide 2). El patrón "De [estado actual], a [estado deseado]." (ya usado con éxito en AMV
"Del criterio manual a la decisión con datos.") es un molde seguro y reutilizable.

**Bug de layout atrapado al aplicar esto**: el primer intento de CAI-024 ("Contenido que
atrae solo,<br>...") generó un h1 de 4 líneas porque la primera línea (25 caracteres) no
cabía completa en el ancho de portada a ese tamaño de fuente y se partió sola, dejando "solo,"
huérfano en su propia línea antes de llegar al `<br>` explícito — mismo tipo de "línea
huérfana" que el bug del punto fuera de span, pero por longitud de línea, no puntuación. Fix:
acortar la primera línea (sin resaltar) a ~20 caracteres o menos, dejando que la segunda línea
(resaltada) absorba el resto y envuelva libremente — el envolvido DENTRO del `<span
class="hl">` se ve bien a 2 líneas, el problema es solo cuando la línea SIN resaltar se ve
forzada a partirse.

**Segunda corrección, más pequeña, en el mismo lote**: la cita de la slide 2 de CAI-024
("Necesitamos más contenido, no más personas.") **no era algo que el cliente dijo** — el
usuario lo marcó como riesgo real (atribuir palabras textuales inventadas). Se reescribió
como síntesis del enfoque estratégico ("ahorro de tiempo, el departamento atrae solo"), sin
usarla como cita literal atribuida. **Regla**: el h2 entre comillas de `.s-pain` debe ser o
(a) una cita textual real de la ficha/reunión, o (b) una síntesis que no se presenta como
palabras literales del cliente — nunca una frase inventada que suene a cita directa.

## 2026-09-24 — [cliente:amv-tecnologia-cerebro-digital][regla] CAI-023, 3ra corrección: el deck ENTERO debía pivotar al patrón "asistente personal" de Banco Plaza, no solo 1 slide
Tras 2 correcciones que solo tocaban la slide explicativa, el usuario aclaró la instrucción
de fondo: *"no menciones los departamentos ni menciones personas deja claro que hace un
cerebro digital que son 6h por persona y ya esta."* Esto no pedía ajustar una slide — pedía
**reescribir el deck completo**: el patrón "sistema por funciones" original (Compras
Inteligentes + Memoria de Servicio Técnico, 24h, roadmap de 4 etapas, nombres Juan/Yamil) se
reemplazó por el patrón **"asistente personal" genérico** de
`banco-plaza-cerebros-digitales/` (CAI-025) — 2 Cerebros Digitales (interpretación: mismo
número de necesidades ya identificadas, sin nombrarlas) × 6h cada uno = 12h de propuesta
(antes 24h), clonando casi literalmente Programa, slide "Su segundo cerebro" (`.s-graph`,
ahora SÍ correctamente genérica desde el HTML), 3 sesiones, Beneficios e Impacto de CAI-025.

**Lección central, más contundente que en las 2 correcciones previas**: cuando 2 correcciones
sucesivas sobre el mismo elemento no resuelven la queja del usuario, el problema casi seguro
NO es ese elemento — es el ENCUADRE de toda la tarea. Las 2 primeras correcciones asumieron
que "hazlo como Banco Plaza" se limitaba a una slide explicativa; la 3ra dejó claro que se
refería a la ESTRUCTURA COMERCIAL COMPLETA (patrón de servicio, unidad de cobro, alcance). Ante
la 2da corrección sobre el mismo punto, vale la pena preguntar explícitamente qué tan amplio
es el cambio pedido, en vez de asumir que el alcance de la 1ra corrección seguía siendo
válido. Número de personas (2) quedó como interpretación no confirmada — documentado en
brief.md para que el usuario lo corrija si no es el correcto. Verificado end-to-end:
`verificar-propuesta.sh` OK, 14 slides revisadas visualmente, `/AP` confirmado en
Programa/Notas.

## 2026-09-24 — [cliente:amv-tecnologia-cerebro-digital][regla] CAI-023, 2da corrección el mismo día: la explicación del mecanismo debe ser GENÉRICA, no por función
Tras la primera corrección (slide "Así funciona el cerebro digital" con 2 tarjetas, una por
función), el usuario corrigió de nuevo: *"no, en este caso tiene que ser generico porque lo
que quieren saber es que hace el cerebro no apliques temas al cerebro hazlo como la propuesta
de banco plaza."* La slide se rehizo de cero: en vez de 2 tarjetas atadas a Compras
Inteligentes/Servicio Técnico, ahora es **una sola explicación genérica** (texto + 3 bullets +
un flujo visual de 3 pasos: Datos reales → Cerebro digital → Respuesta con contexto) que no
menciona ninguna función — el mismo nivel de generalidad que "Su segundo cerebro" de
`banco-plaza-cerebros-digitales/`, pero sin su mecanismo específico (grafo de Obsidian, que no
aplica al patrón "sistema conectado" de AMV). **Lección**: cuando el usuario pide "que sea
como X", verificar si pide el NIVEL DE GENERALIDAD/CLARIDAD de X (lo más probable, como aquí)
o el mecanismo literal de X — la primera corrección asumió que "explicar mejor" significaba
"por función", cuando el usuario quería una sola explicación aplicable a cualquier función.

**Bug atrapado en el camino** (reconfirma [[bug-punto-final-fuera-de-span-flota]]): el h2 de
la nueva slide tenía el punto final fuera del `<span class="hl">` resaltado
(`...digital</span>.`) — al envolver a 2 líneas, el punto quedó huérfano en su propia línea,
visible como un punto suelto flotando entre el título y el párrafo. Fix: mover el punto
DENTRO del span (`...digital.</span>`). Mismo bug ya corregido esta semana en la portada de
CAI-025 (Banco Plaza) — confirma que es un patrón recurrente a revisar en CADA `<span
class="hl">` nuevo que envuelva a 2+ líneas, no solo en portadas.

## 2026-09-24 — [cliente:amv-tecnologia-cerebro-digital][regla] CAI-023 corregida: falta explicar el MECANISMO del Cerebro Digital, no solo el resultado
El usuario pidió corregir CAI-023 (AMV, Cerebro Digital "sistema por funciones": Compras
Inteligentes + Memoria de Servicio Técnico) "como la acabamos de hacer con banco plaza dejando
en claro que hace el cerebro y como los puede ayuda en su caso". Diagnóstico: el deck ya
explicaba el RESULTADO de cada función ("sugiere la orden de compra", "centraliza el
conocimiento") pero nunca el MECANISMO — qué hace el cerebro digital concretamente, con qué
datos, paso a paso. `banco-plaza-cerebros-digitales/` (CAI-025) sí tenía esa claridad, vía su
slide dedicada "Su segundo cerebro" (grafo relacional de Obsidian).

**Importante — se copió el ESTÁNDAR DE CLARIDAD, no el mecanismo literal**: el patrón
"asistente personal" de Banco Plaza (Claude + Projects + grafo Obsidian) no aplica al patrón
"sistema por funciones" de AMV (conectado a su sistema de gestión real, ya documentado así en
brief.md desde la construcción original). Se construyó una slide nueva y propia (`.s-explain`,
"Así funciona el cerebro digital", nueva slide 05) con 2 tarjetas en paralelo — una por
función — cada una con 3 facetas: **Datos que usa / Qué hace / Cómo te ayuda**, con las cifras
reales de AMV (7 modelos × 50-65 variantes; manuales/boletines/casos de ingenieros). Reutiliza
`.rmx-card`/`.rmx-facets` ya cargadas (mismo patrón que `.s-followup .followup-cards`: 2
tarjetas en paralelo sin nodos ni flechas, no es un roadmap secuencial). Deck pasa de 16 a 17
slides. **Lección generalizable**: una slide de Beneficios/Roadmap que describe el resultado
de un Cerebro Digital (o cualquier entregable técnico) sin explicar su mecanismo deja al
lector sin criterio para evaluar si aplica a su caso — el mecanismo + datos reales del cliente
es lo que hace tangible la promesa. Verificado end-to-end: `verificar-propuesta.sh` OK, slides
revisadas visualmente sin overflow, `/AP` confirmado por pypdf en Programa/Notas.

## 2026-09-23 — [cliente:la-tienda-del-blumer] DET-020: Detección de 7 áreas con slide nueva de "visión de ruta" hacia Habilidades y autonomía tecnológica
Primera propuesta para La Tienda del Blumer (retail familiar), a partir de Ficha de
Levantamiento de la asesora Verónica Rubio. Mismo patrón que `amv-tecnologia/` (DET-019,
Fundamentals + N áreas a 4h con logro inmediato, roadmap `.rmx-linear` de 3 etapas), escalado
de 3 a 7 áreas y de 2h a 4h de Fundamentals (pedido explícito del usuario) → **32h totales**
(4h Fundamentals + 7×4h Detección). Mismo dolor ancla que AMV (revisión manual de facturas en
Contabilidad) — se reutilizó el mismo estudio de Impacto ya verificado (Ardent Partners,
Accounts Payable Metrics 2025), sin volver a buscar fuentes.

**Novedad de esta propuesta**: instrucción explícita del usuario de dar "visión de ruta" —
la Detección no debía presentarse como servicio aislado, sino dejar visible que la clienta
(Mariana Duque) ya proyecta un camino más largo (Habilidades después, luego autonomía del
propio equipo de Sistemas en IA). Se resolvió con una **slide nueva** ("La ruta completa",
`.s-vision`) con 3 pasos horizontales: Detección (sólido, "cotizado en este documento") →
Habilidades (borde punteado, "a futuro, no cotizado") → Autonomía en IA (borde punteado,
"visión de Mariana") — separada del roadmap operativo interno de la Detección (que sigue
mostrando solo sus propios 3 pasos: Fundamentals+Áreas → Priorización → Reporte Final). Se
descartó mezclar las 2 fases futuras dentro del roadmap operativo (habría quedado en 5-6
nodos en una sola fila, con riesgo real de desborde) — mismo principio de fondo que `amcor/`
(Fase 1 cotizada + Fase 2 "a la medida del diagnóstico"), pero con slide propia en vez de vivir
dentro de un roadmap ya ocupado. El ROI de la hoja de cotización menciona explícitamente
ambos elementos por pedido directo del usuario: el logro inmediato por área Y la hoja de ruta
trazada — no alcanza con mencionar solo el diagnóstico.

**Bug de overflow atrapado y corregido**: el facet "Con quién" de la Etapa 1 del roadmap
(que lista las 7 áreas por nombre) desbordó la slide +29px al escribir los 7 nombres completos
("RRHH, Tesorería, Contabilidad, Sistemas, Administrativo, Logística/Compras e Inventario.")
— con solo 3 áreas (AMV) ese mismo patrón cabía sin problema. Fix: para N alto de items
enumerados en un facet de card compacta, resumir ("Las 7 áreas de la empresa.") en vez de
enumerar todos los nombres — el detalle completo ya vive en el Programa/Diagnóstico.

Sin garantía 30-60-90 (Detección pura, ese marco es solo de Habilidades) ni certificado
(mismo criterio que toda Detección). Hora de kick-off no especificada por el usuario para
este cliente — se usó 10-11 por consistencia con el resto de propuestas del día, marcado
"confirmar con Verónica" en `brief.md`. Calendario resumido por bloque de área (9 filas) en
vez de las 16 sesiones individuales de 2h, para no desbordar `.steps-calendar-grid`. PDF
verificado end-to-end: `verificar-propuesta.sh` OK (tras el fix de overflow), 13 slides
revisadas visualmente, `/AP` confirmado por pypdf en Programa/Notas.

## 2026-09-23 — [cliente:banco-plaza-copilot-producto] CAI-026: tercera propuesta de Banco Plaza, combo Detección+Habilidades para 1 persona con temario pendiente de la Detección
Tercera propuesta de Banco Plaza el mismo día. 1 solo participante (Alexis, área de
Producto), Copilot (licencias ya adquiridas por toda la organización). El usuario pidió
explícitamente combinar **Detección (4h, levantamiento) + Habilidades (8h, sesiones
prácticas) = 12h**, con el temario de Habilidades como **hipótesis preliminar** (instrucción
de Jean: investigar qué hace un área de Producto en un banco) que puede ajustarse tras la
Detección. **Servicio en `meta.json`**: `deteccion`, siguiendo el criterio ya documentado en
CLAUDE.md §4.1a para combos Detección+Habilidades (mismo patrón que `simple-tv-det002/`
DET-002) — pero el **código de carpeta/documento es CAI-026**, por instrucción explícita del
usuario (continúa la numeración de las 2 propuestas anteriores de la cuenta), no DET-. Esto
confirma que el código de catálogo (prefijo DET-/CAI-) y el campo `servicio` de `meta.json`
son dos decisiones independientes: el primero lo puede fijar el usuario libremente, el
segundo sigue la taxonomía del sistema para que `clientes/INDEX.md` agrupe bien el combo.

Clonado de `banco-plaza-mercadeo/` (CAI-024, mismo shell que las 2 propuestas anteriores de
la cuenta) en vez del patrón "Inversión por fases" de `simple-tv-det002/`/`amcor/` (2 cajas
de precio separadas) — con un alcance chico (12h, 1 persona) y sin una segunda propuesta
competidora, una sola hoja de cotización con el total es más clara. El roadmap de 2 etapas
(Detección + Habilidades) + estrella se resolvió reutilizando literal la plantilla de
roadmap de 1 página de 2 etapas ya usada en CAI-024/CAI-025 (`rmx-node-f2`/`rmx-node-f3`/
`rmx-node-r`), solo cambiando el contenido de las tarjetas.

**Dos bugs de mecánica atrapados y corregidos en este deck:**
1. **Marcador de Beneficios roto por copy personalizado**: al escribir el h2 de la slide de
   Beneficios como "Lo que **se lleva**." (singular, por ser 1 solo participante),
   `scripts/agregar-campo-precio.py` dejó de encontrar el marcador exacto "Lo que se llevan"
   que busca para inyectar los campos `Entregables`/`Acreditacion` — el primer
   `generar-pdf.sh` reportó "(omitido) 'Lo que se llevan' — no presente en este deck" en vez
   de agregar esos 2 campos. Fix: el h2 de esa slide es un **marcador fijo del sistema**, no
   texto de venta editable por audiencia — siempre "Lo que se llevan.", sin importar si el
   deck es para 1 persona o un equipo.
2. **Frase viajera evitada a propósito**: el hook de Impacto de `maurel-prom-copilot/` ("la
   diferencia no es la herramienta, es saber usarla") ya está marcado como frase viajera
   vendida a 3 clientes (`plantillas/redaccion.md`) — se redactó un hook nuevo, anclado al
   caso real de Alexis/Producto, en vez de reusarlo.

PDF verificado end-to-end: `verificar-propuesta.sh` OK (tras corregir 1 guion largo en un
h3 de Programa), 13 slides revisadas visualmente sin overflow, `/AP` confirmado por pypdf en
Programa/Notas.

## 2026-09-23 — [cliente:banco-plaza-cerebros-digitales] CAI-025: segunda propuesta para Banco Plaza, primera que aplica la tarifa "Cerebros Digitales" de extremo a extremo
Segunda propuesta para Banco Plaza el mismo día (la primera fue CAI-024, Mercadeo). El
usuario la describió como "básicamente lo que hicimos con Venemergencia, solo que en vez de
15, únicamente 5" — pero al preguntar por AskUserQuestion qué profundidad de "Cerebro
Digital" replicar (la ligera de catálogo/DHL, 6h/persona sin Claude Code, vs. la profunda de
la Fase 2 de `venemergencia/`, 12h/persona con Claude Code), el usuario confirmó la **ligera**
y **sin fase colectiva previa** — es decir, el nombre "Venemergencia" fue la referencia
mental del usuario, pero el contenido real coincide con el modelo ya vigente en el sistema
(`dhl-cerebro-digital/`), no con el deck de Venemergencia en sí. **Lección**: cuando un
usuario invoca un cliente pasado como referencia de un producto ("lo que hicimos con X"),
confirmar la profundidad/versión exacta antes de clonar — puede haber más de una versión del
mismo concepto en el sistema con horas muy distintas (aquí: 6h vs 12h por persona, ×2 el
costo total). Horas finales confirmadas explícitamente por el usuario en el mismo mensaje:
"esta propuesta debería ser de 30h en total, 5 personas 3 sesiones de 2h por c/u" → 5
participantes × 6h cada uno (3 sesiones de 2h) = 30h, coincidiendo con la tarifa "Excepción —
Cerebros Digitales" (6h/Cerebro) ya documentada en `empresa/politicas-comerciales.md` desde
el caso `grupo-corpos/DET-009` — **esta es la primera propuesta que construye esa tarifa de
punta a punta** (Grupo Corpos solo tiene la Detección que la originó). Clonado de
`dhl-cerebro-digital/` (CAI-005, mono-fase, sin roadmap, `.ruta` de progreso lineal),
generalizando el copy de "Miguel" (1 participante nombrado) a "cada líder"/"cada
participante" (5 personas, cargos aún sin definir — el propósito explícito de la propuesta es
que el presidente decida a quién asignar). Se le agregaron los estándares de Habilidades
vigentes desde hoy que DHL no tenía por ser anterior (descuento urgente, ROI, garantía
30-60-90 + slide `.s-followup`): como ese componente vive en `overrides.css` por deck (no en
`_base/styles.css`), hubo que copiar el bloque completo de CSS `.rmx-card`/`.s-roadmap` desde
`banco-plaza-mercadeo/overrides.css` aunque el resto del deck no usa ningún otro roadmap —
las reglas de nodos/flechas quedan sin uso, inofensivas. **Sin calendario de inicio**: a
diferencia de CAI-024, el usuario no dio fecha de arranque para esta propuesta — se omitió
`.steps-calendar` en vez de inventar fechas (regla ya establecida
[[omitir-no-inventar-placeholder]]). **Bug de nombre de archivo evitado**: el H1 de portada
tenía el punto final fuera del `<span class="hl">` (mismo patrón que
[[bug-punto-final-fuera-de-span-flota]], pero manifestado aquí como un espacio huérfano antes
de ".pdf" en el nombre del archivo generado, no solo como flotación visual) — se detectó en
el primer `generar-pdf.sh` y se corrigió moviendo el punto dentro del span antes de continuar
el trío. PDF verificado end-to-end: `verificar-propuesta.sh` OK, 14 slides revisadas
visualmente sin overflow, `/AP` confirmado por pypdf en Programa/Notas.

## 2026-09-23 — [cliente:banco-plaza-mercadeo] CAI-024 sube a 4 etapas / 10h tras 7 ajustes de alcance en vivo, mismo día
Mismo día, después de construida la v1 (3 etapas, 5h): el usuario pidió incluir al cliente en
las sesiones de Construcción ("debería ser una propuesta de 10h"), y ajustó el desglose de
horas en 6 mensajes seguidos (historial completo en `brief.md` de este cliente) hasta fijar
el orden y las horas **definitivos**: **Kick-off (1h, aparte — no cuenta en el total) →
Fundamentals (2h) → Construcción (4h, 2 sesiones de revisión con Mercadeo) → Implementación
(4h, 2 sesiones) = 10h de propuesta**. Dos correcciones intermedias vale la pena registrar
porque Claude las infirió mal: (1) al pedir "10h" y reordenar Construcción al medio, Claude
subió Kick-off de 1h a 2h para cuadrar la suma — el usuario corrigió tajante ("el kick off es
máximo 1h... y no se cuenta dentro de las horas de propuesta"); (2) con Kick-off de vuelta en
1h aparte, la suma quedaba en 8h (2+4+2) en vez de 10h — ahí sí correspondía señalar el
desfase en vez de inferir, y el usuario lo cerró subiendo Implementación a 4h (2 sesiones).
**Lección**: ante una instrucción de horas que no cuadra con un total ya dado, señalar el
desfase explícitamente en vez de adivinar qué etapa absorbe la diferencia.

Esto subió el roadmap de 3 a 4 etapas — se aplicó el mismo split en 2 páginas de
`amv-tecnologia-cerebro-digital/`, y esta vez el roadmap **no** empujó `.rmx-ethics` contra
el `.foot` (facets escritas cortas desde el principio, aplicando la lección de
[[gotchas-clonar-rmx-card-y-cierre-escalera]]). Sí volvió a aparecer el bug de Duración en
`.s-price` (texto con los 4 nombres de etapa desbordó a 3 líneas) — mismo fix de siempre:
acortar a "N etapas · Xh totales", el detalle completo ya vive en el bloque Programa de al
lado. Confirma que estos 2 gotchas (roadmap card / Duración) son los primeros que hay que
revisar cada vez que se le agrega una etapa a un roadmap ya cotizado, en cualquier deck.
Además, Construcción pasó a tener su propia schedule slide (Temas/Timebar/3 columnas), igual
tratamiento que Fundamentals/Implementación — pedido explícito del usuario ("hazle una lámina
como se lo hiciste a las demás"), no solo vivir en roadmap + calendario. PDF final verificado
end-to-end: `verificar-propuesta.sh` OK, 15 slides revisadas visualmente sin overflow, `/AP`
confirmado por pypdf en Programa/Notas.

## 2026-09-23 — [cliente:banco-plaza-mercadeo] Primera propuesta nueva con todos los estándares del día (CAI-024, sin Ficha Comercial)
Habilidades, Banco Plaza, Mercadeo — servicio de producción de creativos (50/mes, a cargo de
Intezia) en paralelo a Fundamentals de Claude + construcción de una Skill, dado directo por
el usuario sin Ficha Comercial. Reutilizó `amv-tecnologia-cerebro-digital/` (CAI-023) como
base estructural (mismo shell, todos los estándares de hoy: descuento urgente, calendario
completo, ROI, garantía + slide de Seguimiento 30-60-90, `.timebar`), simplificado a 1 solo
track de 3 etapas (sin los 2 "funciones" de CAI-023). Precedentes de contenido:
`puro-lomo-bajo-mercadeo/` (CAP-101, patrón "Skill por proceso" + contacto de Flavia
Martínez) y `venezolano-de-credito/` (CAI-018, banco + Mercadeo).

**2 bugs de overflow interno encontrados y corregidos** (ninguno lo vio el detector
automático — mismo blindspot de siempre, cajas que se hornean después del render):
1. **Roadmap `.rmx-card` con texto más largo que CAI-023 empujó `.rmx-ethics` hasta
   solaparse con el `.foot`** — las facets de "Qué pasa" tenían frases más largas que el
   original (ej. "Alineamos objetivos y contexto de marca antes de producir nada." en vez de
   algo más corto), lo que hizo crecer las 4 tarjetas lo suficiente para empujar la barra de
   metodología casi hasta el pie de página. Fix: acortar las 3 facets de cada tarjeta del
   roadmap a frases de una línea donde sea posible — **al reutilizar el patrón `.rmx-card` en
   un deck nuevo, no asumir que el mismo largo de texto del original cabe igual**, cada
   contenido nuevo puede ser más verboso y estas tarjetas no tienen altura fija.
2. **Cierre escalera, Paso 1 — la caja más chica de las 3 (37.5pt de alto) no tolera más de
   ~24 caracteres**: "Kick-off y parámetros de marca" (30 caracteres) se cortó visualmente
   contra el borde de la caja. Los pasos 2 y 3 tienen cajas más altas (75pt y 112.5pt) por el
   efecto escalera y toleran más texto — **Paso 1 siempre necesita el texto más corto de los
   3**, no simétrico con los otros dos.
Ambos corregidos antes de declarar el PDF entregable — confirma que la revisión visual
slide-por-slide (§4.10) sigue siendo obligatoria incluso clonando de un deck ya verificado
el mismo día.

## 2026-09-23 — [cliente:amv-tecnologia-cerebro-digital] Timebar faltante, slide 30-60-90 nueva, y calendario agrandado (4ta ronda del mismo día)
Tras el fix de `.ses-body` (entrada de abajo), el usuario aclaró que el vacío en las páginas
7-10 de CAI-023 no era (solo) un problema de CSS: **faltaba contenido real**. `.s-schedule`
tiene 5 elementos siempre presentes (Temas, **Tiempo/`.timebar`**, 3 columnas) — documentado
en `propuesta-comercial-ref.md` desde antes, pero CAI-023 se construyó sin el `.timebar` en
sus 4 slides de sesión. Se agregó el bloque real (mismo patrón que `amv-tecnologia/`: barras
`.seg` proporcionales a los minutos, ej. "2h Entrevista sobre criterio de compra"). Ahora sí
es contenido, no relleno visual — y de paso confirma que mi fix anterior de `.ses-body` (CSS)
seguía siendo válido, solo que no era la corrección completa por sí sola.
Además, 3 pedidos más el mismo día:
1. **Nueva slide "Seguimiento 30-60-90"** (solo Habilidades, después de Propuesta Económica):
   explica los 3 check-ins con el texto que el usuario dio al principio de la conversación
   (ya vivía en `empresa/tipos-de-documento.md §0.2`) + ROI expandido conectado a esa curva
   de tiempo. Reutiliza `.rmx-card`/`.rmx-facets` del roadmap en 3 columnas sin nodos. CAI-023
   pasa de 15 a 16 slides.
2. **Calendario agrandado**: se veía "muy pequeño" — subió `font-size` y padding en
   `.steps-calendar`/`.cal-row` (ambas propuestas). Esto **rompió el detector de overflow**
   en el caso de 7 filas por columna (CAI-023, +34px) — se corrigió bajando el padding
   vertical de `.cal-row` a 5px, quedando dentro de la slide con margen. Queda documentado
   como el límite probado: ~7 filas por columna a esta tipografía es el máximo seguro.
3. **ROI de DET-019**: se pidió sumar mención de los logros inmediatos que se construyen en
   cada sesión de área (ya establecidos en el propio Cronograma del deck), no solo el
   hallazgo de auditoría — refuerza que Detección entrega algo funcionando, no solo un
   informe.
Se encontraron y corrigieron 2 errores reales del verificador automático en el camino
(guion largo en `.followup-intro`, overflow del calendario agrandado) — ambos antes de
declarar el trabajo terminado, como corresponde según §10.
Detalle: `plantillas/propuesta-comercial.md` (Reglas de layout, Calendario de inicio, nueva
sección "Seguimiento 30-60-90").

## 2026-09-23 — [regla] `.s-schedule .ses-body` — mismo bug de "espacio vacío feo" que Programa, ahora en el desglose instructivo
Tercer caso del mismo patrón (ver entradas de arriba: `.s-program .modules`). El usuario
reportó las páginas 7-10 de CAI-023 (Diagnóstico/Adopción/Implementación por función) con un
vacío grande y feo entre los chips de "Temas" y las 3 columnas de abajo. Causa: `.ses-body`
usaba `justify-content: space-between`, que reparte TODO el aire sobrante entre los 2 hijos
— con pocos ítems (3 bullets por columna) el vacío queda enorme y partido justo en el medio
de la slide. Fix: `justify-content: flex-start` + `gap: 32px` fijo — las columnas quedan
pegadas debajo de Temas, el sobrante de alto queda como aire al final de la slide (antes del
footer), no en el medio del contenido. Afecta a **toda** propuesta con `.s-schedule`, no solo
CAI-023 — mismo principio que ya se aplicó a `.s-program .modules`: no estirar
espaciado/cajas a llenar el resto de la slide cuando el contenido es sparse. Sin riesgo de
overflow nuevo para decks con contenido denso (4-5 ítems): el cambio no agrega ni quita
límites de altura, solo redistribuye dónde cae el aire sobrante.

## 2026-09-23 — [bug][scripts] Programa y Notas invisibles en Adobe/Preview desde el 2026-08-31 — bug de sistema, no de estas 2 propuestas
Al revisar DET-019 y CAI-023 tras la ronda de correcciones de arriba, el usuario reportó que
"Programa" y "Notas" no aparecían en la hoja de cotización. Investigado con pypdf directo
sobre el PDF (no con el extractor de Claude, que SÍ los mostraba bien y por eso el bug pasó
desapercibido antes):

- **Causa raíz**: `Programa` y `Notas` tenían `/V` correcto (el texto SÍ estaba en el campo)
  pero **sin `/AP` horneado** (sin apariencia). Con `/NeedAppearances: False` — fix de
  2026-08-31 para el bug `bug-needappearances-cliente-regenera-campos.md` — Adobe Reader y
  Preview **no regeneran** la apariencia de un campo que no la tiene: lo muestran en blanco
  aunque el valor esté ahí. El extractor de PDF que usa Claude (poppler) sí regenera
  apariencias sin importar la bandera, por eso el problema no se veía en las revisiones
  visuales previas de este sistema — **es un punto ciego real del proceso de QA actual**.
- **Alcance real del bug**: no es exclusivo de estas 2 propuestas. `rebake_bold_fields()`
  (`scripts/acroform_appearance.py`) solo horneaba `BOLD_FIELDS` (Entregables, Acreditacion)
  y `REGULAR_BAKED_FIELDS` (Paso01-03 Titulo/Body) — nunca cubrió `Programa` ni `Notas`.
  **Cualquier propuesta regenerada con `customize-acroforms.py` desde el 2026-08-31** (fecha
  del fix de NeedAppearances) probablemente tiene el mismo problema en Adobe/Preview, aunque
  el HTML y el extractor de Claude la muestren bien. No se auditaron retroactivamente todas
  las ~130 propuestas del índice — pendiente si el usuario lo pide.
- **Fix**: se agregó `"Programa"` y `"Notas"` a `REGULAR_BAKED_FIELDS` en
  `acroform_appearance.py` — ahora se hornean igual que los Pasos, sin cambiar nada más del
  flujo (`rebake_bold_fields()` ya se llama en el punto correcto). Campos de precio
  (`PrecioBase`/`Descuento`/`PrecioTotal` y variantes Fase/Ciclo) quedaron **fuera** a
  propósito: nacen vacíos por diseño, no hay texto pre-llenado que pueda quedar invisible.
- **Cómo verificar de ahora en adelante**: el extractor de PDF de Claude NO sirve para
  detectar este tipo de bug (regenera apariencias igual). Verificar con pypdf directo:
  `campo.get('/AP')` debe existir para todo campo con `/V` no vacío que el sistema pre-llena.
- Aplicado y verificado en `amv-tecnologia/` y `amv-tecnologia-cerebro-digital/`
  (2026-09-23) — ambas regeneradas con el fix, `/AP` confirmado presente en Programa y Notas.

## 2026-09-23 — [regla] 4 correcciones generales aplicadas a DET-019/CAI-023 y a todo el sistema
El usuario pidió correcciones "en general para las propuestas" al revisar DET-019/CAI-023 ya
regeneradas. Las 4 aplican como estándar de aquí en adelante, no solo a estas 2:
1. **Tarjetas de Programa sin espacio en blanco excesivo**: `.s-program .modules` tenía
   `flex:1` (estiraba la grilla a llenar TODO el alto restante de la slide, y con
   `align-items:stretch` cada `.module` se inflaba con pocos temas). Fix: se quitó `flex:1`,
   se fijó `min-height:320px` en la tarjeta base (1-3 módulos). El resto de anchos por
   volumen (4/5-6/7-9/10+) ya tenían su propio min-height menor, sin tocar. Afecta a **toda**
   propuesta con `.s-program`, no solo estas 2.
2. **Descuento urgente — texto más corto y letra más grande**: "Descuento válido por
   aprobación en 15 días" (9px) → **"Descuento válido por 15 días"** (13px). Mismo criterio
   para la variante Innovación ("Beneficio válido por...").
3. **Calendario de inicio completo** (`.steps-calendar`, nueva variante junto a
   `.steps-projection`): el usuario pidió listar TODAS las sesiones de la propuesta,
   kick-off incluido, no solo una fecha resumen. Requirió compactar `.step-card` (400px →
   200px de min-height) para dejarle espacio — cascada obligatoria en
   `scripts/agregar-campo-precio.py` (rects de `Paso01-03` recalculados) y `_base/
   styles.css`. Sesiones de más de 2h en una cadencia de slots fijos (ej. "4h por área" con
   slots de 2h) se parten en `(1/2)`/`(2/2)`; etapas sin sesión (Construcción) quedan como
   fila marcadora `cal-marker`, sin hora. Fechas de este caso: kick-off martes 29 sep,
   sesiones regulares martes/jueves 10-12 desde la semana del 5 de octubre.
4. **Sin ejemplo anecdótico centrando el deck**: el título, hook de Impacto, ROI y varios
   bullets de DET-019/CAI-023 centraban la venta en "Juan consolidó 80 facturas, de 8h a 10
   min" — un ejemplo que el cliente dio en vivo de algo que ya hizo solo. El usuario pidió
   retirarlo de títulos y menciones (riesgo de disonancia si se sobre-enfoca ahí en vez de
   vender el proyecto completo). Se conserva una mención genérica ("ya probó que la IA
   funciona"), sin nombrar el proceso ni las cifras. Nuevo título DET-019: "Del criterio
   manual a la decisión con datos." (antes: "De 8 horas a 10 minutos.") — el PDF viejo se
   borró (el nombre del archivo se deriva del H1).
Detalle completo: `plantillas/propuesta-comercial.md` (Slide 4, Reglas de copy, Calendario de
inicio, Checklist), `plantillas/generar-pdf.md`, `empresa/marca-visual.md`.

## 2026-09-23 — [plantilla] Calendario de inicio implementado: `.steps-projection` dentro de paleta oficial
Tercer y último elemento pendiente de la hoja de cotización nueva (§ver entrada de abajo).
El usuario dio la fecha directo ("martes y jueves a partir de la semana del 5 al 9" → martes
6 y jueves 8 de octubre de 2026) para DET-019 y CAI-023, pidiendo que "denote urgencia".
1. **Visual**: a diferencia del descuento urgente, este bloque **no** usa la excepción
   roja/rosada (esa queda acotada solo a ese badge) — la urgencia se logra con contraste
   negro/amarillo de marca: franja negra ancho completo, borde amarillo 8px, tag en
   mayúsculas amarillas + fechas en blanco bold grande + proyección de resultado atenuada
   con separador. Clases: `.steps-projection`/`-tag`/`-dates`/`-result`.
2. **Ubicación**: dentro de `.s-steps`, debajo de las 3 `.step-card` — no toca los campos
   AcroForm `Paso01-03`. Cabe con margen antes del `.foot` (que es `position:absolute
   bottom:24px`) sin necesidad de slide nueva.
3. **Dato sin Ficha Comercial**: como no había `resultados_esperados` explícito de ningún
   cliente, la proyección de resultado se redactó desde el alcance/logro ya establecido en
   cada brief (facturas para DET-019, adopción a 30 días para CAI-023) — no se re-preguntó
   al usuario por ese dato puntual, solo por la fecha que sí pidió dar directamente.
Detalle: `plantillas/propuesta-comercial.md` → *Próximos pasos — calendario de inicio*.

## 2026-09-23 — [cliente:amv-tecnologia-cerebro-digital] CAI-023 pasa a 4 etapas (24h) + primer uso real del formato nuevo de cotización
Al repetir DET-019 y CAI-023 (AMV Tecnología) con el formato nuevo de hoja de cotización, el
usuario pidió agregar una 4ta etapa a CAI-023: **Implementación** (2 sesiones de 2h por
función × 2 funciones = 8h), además de Diagnóstico/Construcción/Adopción ya existentes.
Total de sesiones con el cliente sube de 16h a **24h**.
1. **Roadmap de 4 etapas en un servicio único (no Integral)**: se replicó el patrón de
   `simple-tv-all001/` (dividir en 2 slides `.rmx-linear` de 2 etapas + resultado cada una,
   en vez de comprimir 4 cards + resultado en una sola fila de 5 columnas) — primera vez que
   ese patrón se usa fuera de una propuesta `integral`. Evita el riesgo de overflow interno
   que `verificar-overflow.js` no detecta (mismo problema ya documentado en
   `roadmap-3-etapas-flex-minheight.md` para ir de 2 a 3 rutas).
2. **Bug real encontrado (no lo cachó el detector)**: el `.block-value` de Duración en
   `.s-price` es flujo normal (no absolute) y `.block-programa` está fijo en `top:195px` —
   agregar "+ Implementación (8h)" empujó el texto a 3 líneas y la 3ra se solapó con el label
   "PROGRAMA". Fix: acortar a solo nombres de etapa sin repetir horas individuales
   ("Diagnóstico + Construcción + Adopción + Implementación · 24h totales"), ya que el
   bloque Programa de al lado repite el desglose completo.
3. **Primer uso real de los 3 elementos nuevos de cotización** (§ver entrada de abajo,
   2026-09-23): descuento urgente + ROI + garantía (CAI-023, Habilidades) y descuento
   urgente + ROI sin garantía (DET-019, Detección — sin marco 30-60-90 propio todavía).
   Ambas cupieron sin desborde una vez resuelto el bug de Duración.
4. **Orden del trío en decks con `customize-<slug>.py` propio**: quedó reconfirmado el orden
   correcto — `generar-pdf.sh` → `customize-acroforms.py` (con paths explícitos si la carpeta
   tiene 2+ PDFs, como `amv-tecnologia/` con la nota de licencias aparte) → script propio AL
   FINAL. Invertir el orden re-hornea Beneficios v3 en blanco/negro y dobla el trabajo.
Detalle: `clientes/propuestas/amv-tecnologia-cerebro-digital/brief.md` y `programa.md`.

## 2026-09-23 — [regla] Descuento urgente: excepción de color rojo/rosado (rechaza la alternativa en naranja)
Al implementar el punto 1 de la entrada de abajo, Claude propuso primero una variante
tintada del naranja de marca (dentro de paleta, siguiendo la regla de `marca-visual.md` de
proponer alternativa antes de aceptar un color fuera de marca). El usuario la rechazó
explícitamente: "tiene que ser a juro rojo... sino no es visualmente atractivo". Queda
como **excepción de color permanente pero acotada a un único elemento** — el badge de
descuento urgente (`.cot-urgent-note`/`.cot-sign-minus`), tokens `--discount-urgent-red:
#D32F2F` / `--discount-urgent-pink-bg: #FCE4EC`. El resto del deck (fondos, textos, otros
acentos) sigue exclusivamente en la paleta oficial — esta excepción no se extiende a nada
más. Detalle: `empresa/marca-visual.md` → *Descuento con urgencia — excepción de color
explícita*, `plantillas/propuesta-comercial.md` → checklist de paleta.

## 2026-09-23 — [plantilla] Hoja de cotización como cierre de venta (descuento urgente, calendario, ROI, garantía) + lenguaje "construimos, no solo enseñamos"
El usuario pidió convertir la hoja de cotización en palanca de cierre y reposicionar el
lenguaje de venta. Cambios, todos para propuestas nuevas de aquí en adelante (no
retroactivo):
1. **Descuento con urgencia**: prefijo estático `−$` + etiqueta "Descuento válido por
   aprobación en 15 días" (fijo, convive con "Cotización válida por 30 días"). Visual:
   rojo `#D32F2F` + fondo rosado `#FCE4EC` — excepción explícita a la paleta oficial, ver
   entrada de arriba (2026-09-23, "Descuento urgente: excepción de color rojo/rosado").
2. **Calendario de inicio**: dentro de "Cómo arrancamos" (no slide nueva), fechas sugeridas
   + proyección de resultados, sourced de `brief.md → fecha_arranque_deseada /
   resultados_esperados` (Ficha Comercial o pregunta directa; sin dato, se omite).
3. **ROI estimado**: bloque narrativo en la Cotización, redactado por Claude desde lo que el
   cliente dice que quiere lograr (Ficha Comercial) — proyección, nunca cifra garantizada.
4. **Garantía 30-60-90**: solo servicio Habilidades por ahora (único con marco de
   seguimiento definido, §0.2 de tipos-de-documento.md). Copy tipo sello, sin mecanismo
   financiero específico (ni reembolso ni repetición prometida) — mensaje de acompañamiento,
   confirmado con el usuario tras aclarar que "retrocedemos sin costo" era una forma de
   hablar, no un compromiso literal.
5. **Ficha Comercial pasa a ser el flujo esperado** (ya no "modalidad vieja, la mayoría no
   la tiene") — habilita 2 y 3. Ver `CLAUDE.md §6 Paso 3`.
6. **Lenguaje**: "capacitación" convive con "construimos, probamos y dejamos instalado" en
   Objetivos/Beneficios — responde "¿ustedes lo hacen o lo hacemos nosotros?". No toca
   nombres de categoría del catálogo (Capacitación In-Company, códigos CAI-/TA-/CU-/DIP-
   siguen igual).
Detalle completo: `plantillas/propuesta-comercial.md`, `plantillas/generar-pdf.md`,
`empresa/marca-visual.md`, `empresa/politicas-comerciales.md`, `CLAUDE.md §6`.

## 2026-09-23 — [plantilla] Especificación completa del Seguimiento 30-60-90 (servicio Habilidades)
El usuario explicó qué mide cada uno de los 3 check-ins post-servicio y reemplaza la lógica
anterior ("uso vs. esperado → refuerzo → escala o cierra Habilidades/pasa a Innovación"). El
objetivo pasa a ser verificar que las habilidades instaladas se usen, se multipliquen y
generen impacto real: **30 días** = uso real de lo entregado (nivelación y recomendaciones);
**60 días** = ya no se revisa el skill entregado, se mapean skills/soluciones **nuevas**
construidas por el equipo; **90 días** = no se cuentan skills, se mide **tiempo** ahorrado, en
qué se reinvierte y productividad actual del área. Especificación completa en
`empresa/tipos-de-documento.md §0.2`. Aplicado a `plantillas/kickoff-canonico/kickoff.html`
(las 3 `.scard` de Etapa 4 + resumen de ruta) y `plantillas/brief-kickoff.md §5`. No
retroactivo a briefs de kickoff ya generados para clientes (mismo criterio `CLAUDE.md §4.10a`).

## 2026-09-14 — [regla] Sin link de Calendly en el cierre (Dashboards + Propuestas)
El cierre (`.s-end`) de Dashboards de Impacto y propuestas comerciales deja de enlazar a
`calendly.com/intezia/30min` de aquí en adelante. Caso base: Cavedatos (dashboard CAI-001),
donde el usuario pidió quitarlo y confirmó que aplica a ambos flujos, no solo al dashboard en
curso. Para propuestas, esto formaliza algo que el cierre "escalera" ya hacía desde
2026-08-26 (`<span class="cta">` sin link) pero que el checklist de
`propuesta-comercial.md` no reflejaba (seguía pidiendo `<a href="calendly...">`). El
contacto de cierre pasa a ser solo la asesora comercial en `.end-contact`. No retroactivo:
decks y dashboards ya entregados (incluido el piloto `apb-group/`) conservan su CTA.
Detalle: `plantillas/dashboard-edutrace.md` y `plantillas/propuesta-comercial.md` → checklist.

## 2026-09-09 — [regla] Especificación completa del servicio Políticas
El usuario compartió el documento maestro interno de Políticas (Dirección de Productos y
Servicios): metodología (cuestionario Genérico + Específico por área, 9 dimensiones de
gobernanza AI Verify/IMDA, 3-5 semanas), las 4 etapas (Kick-off → Diagnóstico de madurez por
área → Cuestionario dirigido por hallazgos → Redacción y validación, con la «Brújula IA» en
paralelo en la etapa 4), roles y los 7 entregables tangibles (Informe de diagnóstico, Manual
de políticas, Matriz de riesgos, Marco de gobernanza, Brújula IA, sesión de socialización,
ruta confirmada en Kick-off). Documentado en `empresa/tipos-de-documento.md §0.1` (nuevo) y
referenciado desde `empresa/politicas-comerciales.md`. **No resuelve** la decisión pendiente
de formato de la propuesta comercial (deck vs. informe de consultoría, Ivana + David) — eso
sigue bloqueante para construir cualquier propuesta real de Políticas.

## 2026-09-09 — [regla] Dimensionamiento de horas/entregables por servicio (los 4 del Modelo Intezia)
El usuario formalizó cómo calcular cuánto cotizar en toda propuesta nueva, por servicio
(§4.1a): **Detección** = 4h por área + 2h de Fundamentals grupal (máx. 25 personas por
sesión; más gente → varias sesiones de Fundamentals). **Habilidades** = 8-12h por área
(hasta 5 procesos) + 4h por proceso extra sobre el quinto — **excepción**: si el entregable
se enmarca explícitamente como construir Cerebros Digitales (no automatización de procesos
regular), la tarifa es 6h por Cerebro Digital en su lugar, nunca combinando ambas reglas.
**Políticas** = por entregable (una sola entrega: borrador + demás componentes, sin tema de
horas) — specs completas del entregable (incluye un componente tipo "brújula") aún
pendientes de que el usuario las envíe, no inventar mientras tanto. **Innovación** = sin
cambios, sigue el patrón de INN-001 (Zoom). Documentado en
`empresa/politicas-comerciales.md` → "Dimensionamiento por servicio".

## 2026-09-04 — [cliente:dhl] DET-004: 3 fases, menos foco en Copilot, Claude nombrado como opción
El usuario pidió 3 ajustes tras conversar con Miguel (DHL): (1) suavizar el foco exclusivo
en Copilot en toda la redacción, sin que la propuesta se lea como "todo es Copilot"; (2)
fusionar visualmente Fase 1 (Detección) y la nivelación de Copilot en un solo bloque —ya
lo eran en el cronograma real, el problema era solo la slide "El camino" mostrándolas como
3 tarjetas separadas—; (3) partir Habilidades en Fase 2 y Fase 3, con Fase 3 dejando espacio
abierto para procesos adicionales que la auditoría identifique (mismo principio de "no
inventar" ya aplicado en `good-latam-cai010/` y `bidzi/`). Confirmado con AskUserQuestion:
agrupación por bloque operativo/estratégico, las 3 fases cotizadas ya.
**Corrección mid-turn del usuario**: pidió explícitamente nombrar a **Claude** como la
herramienta alternativa a evaluar (no dejarla genérica) — a diferencia del patrón "no
inventar" de otros casos, aquí el usuario SÍ tenía la información directa de la conversación
con el cliente y pidió nombrarla. Lección: "no inventar" aplica a lo que el sistema infiere
sin respaldo; cuando el usuario da la instrucción directa con conocimiento de primera mano,
se ejecuta tal cual, incluso si contradice una restricción `§4.11` anterior de una ficha más
vieja (se documentó el reemplazo en brief.md, sin borrar el registro histórico).
**Patrón técnico**: 3ra variante de `make_fase_subtotal_js(N)` en la sesión (N=1 good-latam,
N=2 bidzi, y aquí N=3 — que resultó ser el default nativo de `agregar-campo-precio.py`, sin
necesitar ninguna limpieza de campos).
**Error propio cometido y corregido**: al simplificar `customize-dhl.py` edité el docstring
para decir "ya no elimina PrecioFase3" pero olvidé borrar el código real que sí lo hacía —
el script siguió comportándose igual hasta que el `grep`/pypdf post-generación lo expuso.
Recordatorio: un docstring actualizado no es evidencia de que el código cambió — verificar
el código ejecutable, no el comentario que lo describe.
**Mismo bug de Cierre repetido una 4ta vez** (`bug-cierre-default-vive-en-script-no-html`):
edité los defaults de `CierrePaso2`/`CierrePaso3` en `index.html` pero no en
`customize-dhl.py`; solo se detectó en la revisión visual del PDF. Memoria reforzada con
regla más prescriptiva (grep del texto viejo en el customize script como parte del mismo
paso de edición, no como verificación posterior).

## 2026-09-04 — [cliente:bidzi] CAI-011 corregida: de Habilidades sola a combo Detección + Habilidades
La 1ra versión de CAI-011 (Bidzi, institución financiera) se construyó como Habilidades pura,
razonando que el Bloque de Detección de la Ficha venía casi vacío. El usuario corrigió: la
Ficha SÍ pedía ambos servicios ("la propuesta tenía detección y no la coloqué"), y un bloque
vacío en la ficha significa "auditar con lo que hay", no "omitir el servicio". Contexto
adicional: la reunión con el cliente fue limitada (fue directo a pedir cotización) — los 12
departamentos y el único proceso mencionado de pasada NO deben ser el techo de la propuesta,
sino el punto de partida de una auditoría real.
**3 decisiones resueltas con AskUserQuestion**: (1) código CAI-011 se mantiene pese a que el
servicio de entrada pasa a ser Detección — inconsistencia código/servicio documentada en
brief.md, sin precedente exacto en el sistema; (2) Detección audita las 12 áreas de forma
amplia, no solo el proceso ya conocido; (3) Habilidades queda como programa único con
tronco común + 1 pista ya identificada + pistas adicionales "a definir" (nunca inventadas)
según lo que arroje la Detección.
**Patrón técnico nuevo**: "Inversión por fases" con **2 fases cotizadas** (no 1+diferidas
como amcor, ni 1 cotizada+2 notas como good-latam-cai010) — se generalizó
`make_fase_subtotal_js(N)` a N=2, eliminando solo `PrecioFase3` huérfana. Mismo mecanismo,
tercera variante de N en la misma sesión.
**Mismo bug de truncado de AcroForm, 2da vez en el mismo día**: el layout "ampliado" de
Beneficios v3 (355-474pt, no el rect chico de 158×117pt) también se desbordó — ver memoria
`bug-entregables-acroform-box-narrow` actualizada con este caso. Ninguno de los dos tamaños
de caja es inmune; solo la revisión visual a resolución alta lo detecta.

## 2026-09-04 — [cliente:good-latam-cai010] Automatización de Creación — 1er caso de "N departamentos = N fases diferidas"
Nueva propuesta CAI-010, independiente de `good-latam/` (CAP-109), retomando la nota interna
de "Creación/Compras/Digital como propuesta separada" dejada al acotar CAP-109 a
Administración. El usuario compartió el proceso real de Creación ("Proceso de grillas", 12
pasos) pero **no** los de Compras/Digital ("no me darán documentos hasta que estén seguros
de cómo trabajamos"). Al preguntarle si convenía inventar procesos similares para Compras/
Digital "de entrada", se recomendó explícitamente **no hacerlo** (riesgo: un proceso
inventado que no coincide con la realidad del área comunica lo contrario de lo que se busca)
— el usuario aceptó cotizar solo Creación y dejar las otras 2 "a definir".
**Patrón nuevo**: roadmap de 3 fases = 3 **departamentos** (no 3 etapas de un mismo
departamento) + hoja de precio "Inversión por fases" Patrón A diferido (memoria
`patron-fases-cotizadas-vs-diferidas`, mecánica de `amcor/customize-amcor.py` reutilizada
tal cual: solo se quitan PrecioFase2/3 y se recalcula el subtotal a 1 fase). Reutilizable
para cualquier cliente que pida escalar un servicio a varias áreas/departamentos sin tener
todavía la documentación de todas.
**Corrección a mitad de sesión (1/3)**: el usuario aclaró que Good Latam usa **Gemini, no
Claude**, y no quiere cambiar de herramienta — dato que no estaba en ningún brief anterior.
Sirve de recordatorio: preguntar explícitamente qué herramienta de IA ya usa el cliente antes
de asumir Claude por defecto del sistema.
**Corrección 2/3**: *"no haremos un cerebro digital, no usamos n8n solo usamos herramientas
del ecosistema google workspace"* — se retiró el naming "Cerebro Digital" (sin reemplazo por
otro nombre de producto) y n8n como capa de automatización, sustituido por **Google Apps
Script** (nativo de Workspace, incluye llamadas a APIs externas como Basecamp vía
`UrlFetchApp`).
**Corrección 3/3**: *"ellos usan google ai studio y podemos incluir otras que de verdad los
ayuden"* — los asistentes de IA (redacción, estructuración de feedback) pasaron de "Gemas
(Gems)" de Gemini a construirse en **Google AI Studio**. Patrón para clientes con stack de IA
ya definido: no asumir de una sola vez todo el stack (modelo + producto + capa de
automatización) — preguntar cada pieza por separado si no viene en el brief inicial, en vez
de inferir el paquete completo de una sola corrección.
**Bug re-encontrado durante los ajustes**: al alargar el copy de `Entregables` (mencionando
las 3 herramientas nuevas), el texto se truncó de verdad dentro de la caja AcroForm (193×355pt
— ver memoria `bug-entregables-acroform-box-narrow`), cortando el último ítem a media
palabra. El detector automático no lo vio (la caja está vacía en el HTML, el texto solo vive
en el `/V` del PDF). Se resolvió acortando el copy, no agrandando la caja.
**Bug encontrado**: `bug-impact-bar-val-narrow-overflow` — el valor de una barra angosta de
Impacto (`.s-impact .bar-val`, ej. "+5–15%" en una barra de 15%) se parte en 2 líneas o se
vuelve ilegible; el detector automático no lo agarra (no es un clip por overflow:hidden).
Fix aplicado localmente en este deck (valor reposicionado fuera del fill).

## 2026-09-03 — [cliente:grupo-ferrara] DET-005 gana etapa Fundamentals, CAI-007 gana Cerebro Digital compartido
Dos ajustes de contenido pedidos por el usuario sobre las 2 propuestas ya enviadas de Grupo
Ferrara. **DET-005**: el marco IADD (4 etapas) no tenía ningún paso de nivelación pese a que
la definición oficial de Detección (`empresa/tipos-de-documento.md §0`) exige "nivelar al
equipo... antes del informe final" — se agregó una etapa **Fundamentals** entre Iniciación y
Auditoría (1 sesión grupal de 2h, marco pasa a 5 etapas, 8h→10h total), con precedente en
Good Latam CAP-109. Decisión de alcance puntual, no se tocó el marco IADD de catálogo.
**CAI-007**: se reincorporó el concepto "Cerebro Digital" (Claude + grafo Obsidian) que se
había descartado al construir el deck original — aquí **compartido para la Dirección** (el
dueño y su hijo usan 1 sola IA con el contexto de la empresa), no individual como en
`dhl-cerebro-digital/`. Slide `.s-graph` reincorporada (12→13 slides).
**Bug re-confirmado**: `bug-cierre-default-vive-en-script-no-html` — al reincorporar el
Cerebro Digital, el HTML del Cierre se editó correctamente pero el PDF siguió mostrando el
texto viejo hasta regenerar el PDF base completo (`generar-pdf.sh`) antes de correr el
customize propio — el script solo agrega las 4 cajas de Cierre si no existen todavía, no
las actualiza si ya están presentes en el PDF.

---

## 2026-09-01 — [regla] Portada: el eyebrow debe nombrar el servicio, no solo el tipo de documento
Instrucción explícita del usuario: en la Portada, donde antes solo decía el tipo de documento
genérico ("Propuesta formativa · Capacitación in-company"), ahora debe mencionar el/los
servicio(s) reales de `brief.md → servicio` — "Servicio de Habilidades", o "Servicio de
Detección y Habilidades" si son 2 cotizados juntos. Nueva regla bloqueante: `CLAUDE.md §4.1a`
punto 4 + detalle y ejemplos por servicio en `plantillas/propuesta-comercial.md` → *Reglas de
copy*. Aplica a toda propuesta nueva o regenerada de aquí en adelante, no retroactivo. Caso
base aplicado ya: Simple TV CAI-002 ("Capacitación in-company" → "Servicio de Habilidades").

---

## 2026-08-30 — [plantilla] Brief de Kickoff: 2do rediseño — archivo HTML local, no Artifact
Segundo rechazo del formato del Brief de Kickoff (1er rechazo: 2026-08-26, deck PDF → Artifact
interactivo). El usuario aportó un ejemplo completo propio ("Ejemplo Gato") y aclaró que ya
existe una familia de **artefactos comerciales** (Ficha Comercial, Resumen modelo, Ruta del
servicio — no viven en este repo) con un patrón resuelto: **archivo HTML local** abierto con
`file://` (no un Artifact publicado en claude.ai), con casillas de fecha/hora reales por
sesión, botón "Agendar todo" que genera un `.ics` (JS puro, sin backend) para importar a
`servicio@intezia.com`, botón "Generar PDF" que arma un `#print-view` oculto y dispara
`window.print()`, y un toggle "Modo interno/cliente" que oculta las instrucciones del
consultor antes de compartir pantalla. Paleta y tipografía propias, distintas de la oficial
de propuesta (nueva: `empresa/marca-artefactos.md` — fondo `#0A0A0A`, dorado `#F4BA1A`,
naranja `#E58423`, crema `#F5EFE0`, dim `#9a948a`, Poppins + Space Grotesk vía Google Fonts,
válido porque es local y no tiene el CSP de un Artifact). Se descartó por completo el enfoque
anterior: `scripts/kickoff-embed-logos.py`, el Artifact ya publicado de Puro Lomo CAP-101, y
la sección de objetivos (se omite del todo, no solo se abrevia). Nuevo activo:
`logos/intezia/{BLANCO,NEGRO}.png` (logo genérico sin división, renombrado desde archivos que
el usuario ya había preparado). Spec reescrita: `plantillas/brief-kickoff.md`, con tabla de
las 4 rutas reales por servicio (Detección/Habilidades/Políticas/Innovación) dictada por el
usuario — solo Habilidades tiene piloto construido (canónico en
`plantillas/kickoff-canonico/kickoff.html`, cliente demo "Gato"); los otros 3 quedan "sin
piloto, construir caso por caso" (mismo criterio que sus decks de propuesta). Se mantiene la
regla bloqueante de confirmar aprobación de la propuesta antes de generar (no se genera junto
con la propuesta por defecto, a pesar de que el usuario lo insinuó al inicio — confirmado
explícitamente que sigue siendo un paso aparte). Caso base regenerado: CAP-101 Puro Lomo,
respetando que su propuesta específica (2026-08-11) no incluye EduTrace/dashboard/seguimiento
30-60-90 aunque el modelo Habilidades estándar sí los tenga — se muestran solo los
entregables realmente vendidos.
**Lección para el futuro**: "herramienta que se llena en vivo" no implica automáticamente
"Artifact de claude.ai" — antes de elegir la plataforma de publicación, preguntar si ya existe
un patrón local establecido. Ver `[[artifact-vs-pdf-para-vivo]]` en memoria.

## 2026-08-30 — [regla] Capacitación In-Company cambia de código: CAP- → CAI-
Instrucción directa del usuario: "ya no se harán CAP in company para servicios nuevos...
sigue con CAI... de ahora en adelante será así a menos que yo te indique lo contrario".
`CAI-001..003` ya existían como código ad-hoc (Cavedatos, Simple TV x2); desde `CAI-004`
(Yoyokids) es la serie oficial de Capacitación In-Company, reemplazando `CAP-`. Taller
sigue siendo `TA-` (sin cambios). No retroactivo: las ~114 propuestas `CAP-###` existentes
se quedan como están. Actualizado en `empresa/catalogo.md`, `empresa/tipos-de-documento.md
§1`, `plantillas/diseno-taller-capacitacion.md`, `CLAUDE.md §2/§4.12`.

---

## 2026-08-30 — [cliente:zoom-innovacion] INN-001 primer piloto del servicio Innovación
Zoom pidió un plan de acompañamiento continuo (sesiones mensuales que se definen mes a mes
según objetivos reales, no un programa cerrado) con cotización a 3/6/12 meses y beneficio
creciente por permanencia. Servicio Innovación estaba "Pendiente" desde
`empresa/tipos-de-documento.md §0` (2026-08-26): sin piloto, sin estructura de deck, sin
mecánica de precio. Resuelto con `clientes/propuestas/zoom-innovacion/`:
- **Roadmap del ciclo mensual**: se portó el componente `.rmx-linear` (single-track, de
  `grupo-osorio/`) a un clon con `_base` + `overrides.css`, adaptando el 4º nodo de "★
  resultado final" a "↻ se repite" — 3 etapas (Kick-off/Ejecución/Medición) + tarjeta de
  cierre que explica la lógica cíclica, más `.rmx-ethics` para la metodología ("planificación
  viva, no temario cerrado"). Primer overflow (+105px) vino de un h2 forzado a 2 líneas y un
  párrafo de metodología casi el doble de largo que el original portado; se resolvió
  acortando contenido, no el CSS.
- **Cotización nueva "Inversión por Permanencia"**: variante de `agregar-campo-precio.py`
  (`CICLO_PRICE_FIELDS`) con 3 columnas de duración (3/6/12 meses), cada una con
  `Cuota{N}m` + `Descuento{N}m` editables, sin auto-cálculo entre columnas. La 12m se
  resalta como "mayor beneficio". Todo el layout de esta variante usa `position:absolute`
  explícito por elemento (no flujo de documento) — un primer intento con `position:relative`
  habría desalineado el `/Rect` real del PDF respecto a la caja visible en CSS, además de
  colisionar el badge con el texto explicativo de arriba.
- Beneficios v3 y Cierre escalera reusados sin cambios de diseño (solo copy) desde el
  patrón `simple-tv-cai002/`.
- Documentación actualizada en cascada: `CLAUDE.md §4.1a`, `empresa/tipos-de-documento.md
  §0`, `plantillas/propuesta-comercial.md` (tabla Propuesta Económica por servicio),
  `plantillas/generar-pdf.md` (nueva variante documentada).

---

## 2026-08-28 — [cliente:dusa] CH-007 reconvertida de Claude/autonomía a Copilot/optimización de procesos
Nueva ficha de requerimientos de DUSA (`Ficha de requerimientos DUSA.csv`) + precisiones
directas: 30 participantes, 90 min, Copilot cuenta gratuita, práctica, en Word/Excel/
PowerPoint, eje = optimizar procesos interdepartamentales (no autonomía de líderes de
Comercial/Finanzas como la versión original). Se conservó el código `CH-007`, el título de
marca "La Próxima Destilación" (la metáfora de destilar un proceso sigue aplicando) y la
estructura de 9 slides ya establecida (sin `.s-orange`, sin `.s-price`, con `.s-impact`).
Se reescribió contenido completo: Portada, Diagnóstico (de la ficha), Objetivos, Programa (4
módulos: Proceso/Word/Excel/PowerPoint, 15+25+30+20=90 min), Cronograma, Beneficios,
hook de Impacto (ya no menciona Comercial/Finanzas), Próximos pasos, Cierre. Confirmado con
`dusa-cap088` que el ecosistema real de DUSA es Copilot (Claude solo como apoyo puntual) — el
cambio de herramienta encaja mejor con el resto de propuestas de este cliente, no es un
capricho aislado. Overflow de +15px en el Cronograma por texto nuevo demasiado largo,
resuelto acortando copy en 2 rondas hasta 0px.

## 2026-08-28 — [bug][cliente:corporaciones-easyaccess] Cierre escalera: texto fantasma si falta la regla @media print
Al retrofitear CAP-107 con el Cierre escalera (`.end-summit`/`.stair-field`, primer deck que
pasa de Cierre viejo→escalera dentro de esta sesión, a diferencia de Cavedatos/Go Pharma que
ya nacieron con escalera), apareció texto doblado/fantasma en toda la slide: el texto demo de
`.acro-default-text` se veía duplicado, ligeramente desplazado. Causa: la regla `@media print`
que oculta `.acro-default-text` antes de que Chrome hornee el HTML a PDF (para que solo quede
visible el texto que el AcroForm hornea después) solo cubría `.acro-area`/`.acro-bullet` — las
clases nuevas `.end-summit`/`.stair-field` no estaban en esa lista, así que Chrome baked el
texto demo como contenido normal de página, y el widget agregado después por el
customize-<slug>.py se dibujó encima. **Fix**: agregar toda clase contenedora nueva de un
campo AcroForm horneado a la regla `@media print { ... .acro-default-text { display:none } }`
existente — no asumir que el nombre de clase no importa. Aplica a cualquier deck que agregue
Cierre escalera por primera vez (los que ya nacieron con ella, como Cavedatos/Go Pharma, la
tienen bien desde el HTML original).

## 2026-08-28 — [cliente:corporaciones-easyaccess] CAP-107 corregido: Intezia no desarrolla software
Corrección sobre la actualización de contenido del mismo día (ver entrada siguiente): esa
primera pasada mantenía Etapa 2 "Construcción guiada" y Etapa 3 "Implementación" prometiendo
que Intezia construía el CRM y el motor de cotizaciones junto al equipo de tecnología del
cliente, cotizadas de forma progresiva. Instrucción del usuario: *"no vas a mencionar que
vamos a construir el crm ni nada por el estilo... el objetivo principal no puede ser
desarrollo porque nosotros para este momento no desarrollamos."* Se reescribió el deck entero
a un servicio de Detección de **fase única**, 4 etapas IADD (Iniciación, Auditoría,
Diagnóstico, Diseño) — mismo framework que `embutidos-zeus/` (DET-003), sin la parte de
sesiones por departamento porque aquí es un solo equipo. El bot y la cotización manual quedan
solo como cuellos de botella diagnosticados, nunca como algo que Intezia construye; el
entregable insignia pasa de "CRM construido" a "Reporte Final con hoja de ruta priorizada".
**Bug encontrado de nuevo**: la caja AcroForm de Entregables (angosta, ≈27 chars/línea) se
desbordó con 5 destacados largos — el detector automático no la cacha (es un campo AcroForm
horneado, no HTML), hay que revisar visualmente. Se resolvió acortando a 4 ítems concisos
(mismo patrón que Zeus). Ver memoria `bug-entregables-acroform-box-narrow`.

## 2026-08-28 — [bug][scripts] Orden del par customize con script propio: rebake_dark SIEMPRE al final
Al regenerar embutidos-zeus/DET-003, corrí `customize-<slug>.py` (rebake oscuro v3 de
Beneficios) ANTES de `customize-acroforms.py`. `customize-acroforms.py` llama a
`rebake_bold_fields()` (`acroform_appearance.py`), que re-hornea Entregables/Acreditación con
fondo blanco/texto negro por defecto (no tiene entrada en `FIELD_COLORS` para esos dos campos)
— pisó el fondo oscuro y el layout ampliado que el script propio acababa de hornear. Fix:
volví a correr `customize-<slug>.py` al final y quedó correcto (lee `/Rect` y `/DA` ya
existentes en el PDF, no valores por defecto). **Regla:** el orden documentado en §10 CLAUDE.md
(`generar-pdf.sh → customize-acroforms.py → customize-<slug>.py`) no es solo convención — invertirlo
rompe visualmente cualquier campo que el script propio pinte con colores no-default (Beneficios
v3 oscuro, Cierre escalera). Los campos con entrada en `FIELD_COLORS` (Cierre) sobreviven el
orden invertido porque `acroform_appearance.py` los conoce; los que NO tienen entrada ahí
(Entregables/Acreditación en su variante oscura) no.

## 2026-08-28 — [cliente:corporaciones-easyaccess] CAP-107 actualizado a Detección (contenido, sin retrofit visual)
Reunión de seguimiento trajo detalle nuevo (bot VirtualScape → handoff manual, cotización en
Google Sheets, complejidad multi-proveedor nacional/importado, necesidades de CRM+motor de
cotizaciones). Se mantuvo el código `CAP-107` (nomenclatura vieja) pero se fijó
`servicio: "deteccion"` en `meta.json` — primer caso de código `CAP-` con servicio Detección,
documentado como excepción deliberada. Contenido reescrito en brief.md/programa.md/index.html
(Descubrimiento → Detección en las 12 slides, título-eco "Excel manual" → "cotizar a mano");
overflow de +19px (Diagnóstico) y +37px (Roadmap) por texto nuevo demasiado largo, resuelto
acortando copy, no tocando CSS. **A propósito NO se tocó**: Metodología ABR, Equipo facilitador,
Beneficios formato viejo, Cierre con Calendly — ese retrofit visual no se pidió para este deck
(a diferencia de Cavedatos/Go Pharma/Amcor, donde sí se pidió explícitamente).

## 2026-08-28 — [cliente:go-pharma,amcor] Retrofit Beneficios v3 (layout ampliado) completado en los 3 pendientes
Mismo pedido que Cavedatos (ver entrada anterior), esta vez para Go Pharma CAP-030 y Amcor
DET-001 — **con esto se cierran los 3 decks que quedaban en v2** desde que se creó v3
(2026-08-28). Ambos usan hoja de estilos local completa (no `_base`+`overrides.css`), así que
el bloque `.s-benefits-v2` se reemplazó directo en `styles.css` de cada uno (mismo bloque
exacto que Cavedatos/CAI-002/etc., verificado que ambos comparten los mismos valores base de
`.s-benefits` — padding 56/56/80, h2 32px/1.05/22margin — antes de aplicar el cálculo de
posición de las cajas AcroForm). `customize-go-pharma-cap030.py` y `customize-amcor.py` ya
tenían lógica propia (recorte de fases de precio a 2/1) — se les agregó `rebake_dark()` +
`BENEFICIOS_LAYOUT` como un paso más del mismo script, sin tocarles la lógica existente.
Sin cambios de contenido ni horas en ninguno de los 2, solo el bullet `•` en
Entregables/Acreditacion (parte del look v3) y el aspecto visual de la slide.

## 2026-08-28 — [cliente:cavedatos] Retrofit Beneficios v3 (layout ampliado) — solo aspecto, sin tocar contenido
El usuario pidió actualizar Cavedatos CAI-001 al estándar visual vigente (mismo que
CAI-002/CAI-003/DET-002/DET-003/ALL-001), explícito en que **no se toca contenido ni horas**,
solo el aspecto. Cavedatos era el único deck de los "3 pendientes" (Cavedatos/Go Pharma/Amcor)
que se retroaplicó hasta ahora — Go Pharma CAP-030 y Amcor DET-001 siguen en v2, sin pedido
todavía. Cambios aplicados: `overrides.css` (grid v2 de 240px → v3 ampliado de 570px, 2
tarjetas blancas → 4 oscuras), `customize-cavedatos.py` (nuevo `rebake_dark()` +
`BENEFICIOS_LAYOUT`, mismo patrón que los demás decks), `acroforms.json` (bullet `•` agregado
al inicio de cada línea de Entregables/Acreditacion — es parte del look de checklist v3, no
un cambio de redacción, la única edición de texto permitida bajo "solo aspecto"). HTML sin
tocar: la estructura de bloques (`.grid` con 4 `.block`, labels) ya era idéntica entre v2 y
v3, el cambio vive enteramente en CSS + AcroForm.

## 2026-08-28 — [regla] Beneficios v3 "layout ampliado" — ahora estándar, corrección de una imprecisión documental
El usuario pidió en CAI-002 que la slide de Beneficios usara letra más grande y todo el
espacio disponible (el v3 original, grid de 250px, dejaba ~300px de negro vacío debajo de
las 4 tarjetas). Fix aplicado: grid a 570px, padding/tipografía ampliados, cajas AcroForm
(Entregables/Acreditacion) agrandadas de 158×117pt a 145×355pt con fuente de 10 a 13pt (vía
un nuevo parámetro `layout` en `rebake_dark()` que también reescribe el `/Rect` real del
campo, no solo la apariencia horneada — si no, el visor escala el `/AP` al rect chico
original y el texto sale distorsionado). **Primer intento centraba verticalmente el
contenido de las 2 tarjetas de texto (Resultados / Por qué [Servicio]) y eso produjo un
desnivel visible: cada tarjeta tiene distinto largo de texto, así que cada una centraba a una
altura distinta.** Fix final: sin centrado, los 4 bloques arrancan en el mismo `padding-top`.
El usuario declaró esto **estándar para toda propuesta de aquí en adelante** y pidió
retroaplicarlo a DET-002 de inmediato — documentado en `plantillas/propuesta-comercial.md`
(sección "Layout ampliado") con los valores exactos, para que cualquier deck nuevo nazca así.
**Retrofit pendiente** (no se ha pedido aún): Cavedatos CAI-001, Go Pharma CAP-030, Amcor
DET-001 — los 3 siguen en v2 (ni siquiera v3), ver nota de abajo.
**Corrección de una imprecisión encontrada de paso**: `propuesta-comercial.md` afirmaba que
v3 se había "propagado el mismo día [2026-08-28] a Cavedatos CAI-001, Go Pharma CAP-030 y
Amcor DET-001" — **eso nunca pasó** (verificado por grep: los 3 siguen con el CSS de v2, 2
tarjetas blancas). La confusión probablemente viene de que **v2 sí** se había propagado a
esos 3 decks el día anterior (2026-08-27) — quedó anotado y corregido en el archivo.

## 2026-08-28 — [cliente:simple-tv-det002] DET-002 · horas confirmadas (8h Detección + 16h Habilidades = 24h)
Ajuste post-entrega: el usuario definió las horas exactas de las 2 fases. **Fase 1 ·
Detección = 8h**: 4 sesiones individuales de 2h, una por cada IA Champion (no una auditoría
grupal). **Fase 2 · Habilidades = 16h**: 2 módulos (Copilot Avanzado + Prompting Ampliado) ×
4 sesiones de 2h cada uno — mismo total y misma unidad de sesión (2h) que CAI-002, aplicado a
2 módulos en vez de 4 porque DET-002 no necesita el módulo de Fundamentos (ya lo cubre la
Detección) ni el Marco de Estrategia (exclusivo de CAI-002). La Fase 2 pasó de 1 slide de
cronograma a 2 (una por módulo) para no cramear 8 sesiones en un solo timebar — mismo
criterio de densidad visual que ya se usó en CAI-002 al mostrar 4 sesiones por slide. El
deck pasó de 12 a 13 slides. Reemplaza el lenguaje vago anterior ("sesiones con cada
Champion", "contenido a definir tras el diagnóstico") en el deck, `brief.md` y `programa.md`.

## 2026-08-28 — [arquitectura] Servicio "integral" (5to valor) — plan de los 4 servicios en uno
Primer caso de un cliente pidiendo **los 4 servicios del Modelo Intezia como un solo plan
estratégico secuencial** (Simple TV ALL-001: Detección → Habilidades → Políticas →
Innovación). Ninguno de los 4 valores existentes de `servicio` encajaba (no es un combo
parcial de 2 como DET-002), así que **se confirmó con el usuario** (no se asumió) agregar
`integral` como 5to valor — documentado en `CLAUDE.md §4.1b` y `empresa/tipos-de-documento.md
§0`. Código `ALL-001`, asignado por el usuario (nomenclatura nueva, sin heredar prefijo de
ningún servicio individual).
**Decisión de alcance clave**: un deck `integral` **no resuelve** las plantillas pendientes de
Políticas ni Innovación (siguen "sin piloto canónico propio") — representa esas 2 fases al
nivel de **resumen de roadmap** (1 tarjeta de etapa + 1 de resultado, con el contenido que el
sistema ya tiene escrito en `tipos-de-documento.md §0`/`catalogo.md`: Manual de políticas /
Brújula IA / Matriz de riesgos para Políticas; cadencia mensual + evaluación continua para
Innovación), no con una plantilla dedicada nueva. Eso sigue pendiente si algún cliente
contrata Políticas o Innovación por separado.
**Hallazgo técnico útil**: extender el roadmap `.rmx-linear` (`clientes/propuestas/aerocentro/`,
declarado estándar 2026-08-07) de 3 a 4 fases **no requirió ningún cambio de CSS** — el grid
ya es flexible por número de columnas (`.rmx-lcol { flex: 1 }`), así que agregar una 4ta
página de roadmap fue solo agregar HTML siguiendo el mismo patrón (nodos E-numerados de forma
corrida, tarjeta de etapa + tarjeta de resultado). Fases de una sola etapa (Políticas,
Innovación) usan el layout de 2 columnas que aerocentro ya usaba para su propia Fase 3, en vez
del de 3 columnas de las fases con 2 etapas.
**Retrofit aplicado al clonar aerocentro** (más nuevo que aerocentro pero anterior a este
deck): Beneficios v3, cierre escalera, sin Metodología ABR — incluyendo la barra `.rmx-ethics`
("Metodología de retos...") que vive DENTRO de cada slide de roadmap, no solo la slide
dedicada `.s-orange` (§4.10a aplica igual a ambos lugares, aunque el texto oficial de la regla
solo mencionaba la slide completa).

## 2026-08-28 — [bug] Overflow dentro del /AP horneado del Cierre, invisible al detector HTML
`node scripts/verificar-overflow.js` renderiza el **HTML/CSS** del deck — nunca ve el texto
final que vive dentro del **/AP horneado** de un AcroForm (`acroform_appearance._make_appearance`
usa sus propias tablas de ancho de fuente, un layout distinto al de Chrome). En CAI-003
(Simple TV), el texto de `CierrePaso1` ("Diagnóstico y fundamentos por área", 35 caracteres)
pasó el detector limpio, pero en el PDF final la caja más chica de la escalera (`.stair-1`,
altura 50px) lo envolvió en **3 líneas** en vez de 2 y la última se cortó — visible solo en
la revisión manual página por página (§4.10, "el script terminando sin error no equivale a
PDF correcto"). Fix: acortar a "Diagnóstico por área" (21 caracteres). **Regla práctica**:
`CierrePaso1` (la caja más chica de las 3) se mantiene ≤ ~25 caracteres; `CierrePaso2`/`3`
toleran más (cajas de 100px/150px) pero igual se revisan a ojo tras cada regeneración — este
tipo de desborde solo aparece en el PDF horneado, nunca en el HTML.

## 2026-08-28 — [cliente:simple-tv-cai003] CAI-003 · Rollout organizacional (14 áreas, Habilidades con Detección integrada)
Tercera propuesta de la cuenta Simple TV (después de DET-002 y CAI-002, ambas para el piloto
"IA Champions" de 4 personas): esta escala a **las 14 áreas de la organización (~260
personas)**. Diseño validado por el cliente en la llamada: **un bloque integrado por área**
(2h de Detección fija + 8-12h de Habilidades, fundamentos comunes + quick wins propios en el
mismo bloque) — **sin separar en fases** como hacía la vieja CAP-035. La comparación contra
CAP-035 es la razón de diseño, pero **no se menciona en el deck de cara al cliente** (mismo
criterio que ya aplicó en DET-002 con "no comparar contra el alcance de CAP-035").
**Código `CAI-` y no `DET-`** pese a incluir Detección: la Detección aquí es una sesión fija
subordinada dentro de un bloque de Habilidades, no una fase separada cotizable — decisión
explícita del usuario al asignar el código, documentada en `brief.md` para que quede el
razonamiento por escrito.
**Slide nueva, no existe en los decks hermanos**: "Cobertura organizacional" —
componente `.s-coverage` (grid CSS, no flexbox, de las 14 áreas + cifra de personas),
reusando gratis el header negro/eyebrow/h2/meta de `.s-program` vía clases combinadas
(`class="slide s-program s-coverage"`). CSS Grid en vez de flex-wrap es lo que evita que
nombres de área de longitud muy distinta ("IT" vs "Riesgo, Auditoría Interna, Cumplimiento y
Seguridad") desalineen filas — la fila entera se empareja a la altura del ítem más alto.
Ver [[roadmap-fork-reusado-como-punto-de-entrada]] para el patrón hermano de reusar CSS de
una sección para un propósito nuevo.

---

## 2026-08-28 — [cliente:simple-tv-det002] DET-002 · IA Champions (Detección + Habilidades combo)
Segunda propuesta de Detección del sistema, primera que combina Detección + Habilidades para
un **grupo piloto pequeño** (4 "IA Champions": RR.HH. + Calidad y Procesos), no toda la
empresa. Sin Ficha Comercial (instrucción directa + minuta de llamada). Vive en carpeta propia
`simple-tv-det002/` — el cliente ya tenía `simple-tv/` con CAP-035 (mayo 2026, alcance
distinto: fundamentos para toda la empresa); **nunca se usa una propuesta vieja del mismo
cliente como guía de contenido**, solo como referencia de identidad/sector, y si el alcance es
otro, va en carpeta nueva. Argumento de valor explícito: productividad **por persona en equipo
chico**, no volumen — criterio real que usó el cliente para elegir a los Champions, no
jerarquía. La slide de Fase 1 y Beneficios dejan explícito **qué aporta la auditoría de
Intezia que el diagnóstico interno del cliente no cubre** (tabla comparativa en `programa.md`)
— importante cuando el cliente evalúa "hacerlo con su propio diagnóstico" en vez de contratar
Detección. **Fuera de alcance por ahora**: variante "solo Habilidades, con diagnóstico propio
del cliente" — mencionada por el cliente pero no solicitada explícitamente; documentada como
pendiente en el brief, no construida (habría ido bajo código `CAI-00X`, servicio
`habilidades`, no como parte de este DET-002).

**Beneficios v3** (reemplaza v2 del día anterior): el usuario señaló que v2 "solo le cambió el
color" y pidió algo más impactante, mostrando como referencia una slide de roadmap
(`.rmx-card`/`.rmx-result-card`: pill-tag, borde superior de acento, glow, checklist). v3
reusa esa misma DNA visual para Beneficios: las 4 tarjetas quedan oscuras con pill-tag y borde
de acento (antes 2 de las 4 eran blancas). Las cajas AcroForm de Entregables/Valor inmediato
se re-hornean con fondo oscuro y texto blanco **en el `customize-<slug>.py` del deck**,
importando `_make_appearance`/`_WIDTHS_BOLD` directo de `acroform_appearance.py` (no se toca
`FIELD_COLORS` global — eso rompería el fondo blanco por defecto de esos mismos nombres de
campo en las ~80 propuestas restantes). El "checklist" de las cajas horneadas es texto real
con bullet `•` tipeado en el `/V` (carácter válido en WinAnsiEncoding) — un `::before` de CSS
no existe dentro de un campo de formulario horneado.

**Bug nuevo, sistémico, corregido en las 4 propuestas activas**: `<strong>` dentro de
`.s-goals .general p` (el párrafo de Objetivo general) genera una línea tipo tachado sobre el
texto envuelto, en Chrome headless — el `.general p` ya es `font-weight:700` de por sí, así
que el `<strong>` es semánticamente redundante *y* dispara el glitch visual. Fix: quitar el
`<strong>` en ese párrafo específico (sin pérdida de énfasis, ya que todo el párrafo es bold).
Corregido en simple-tv-det002, go-pharma, amcor y cavedatos. **No corregido** en los canónicos
ni en las ~80 propuestas legacy (no se tocan retroactivamente) — el patrón viene de
`aerocentro`/`ioed`, así que cualquier deck de ese linaje puede tenerlo latente; revisar si se
vuelve a tocar esa slide.

## 2026-08-27 — [regla] Beneficios v2 (estándar único, todos los servicios) + correo de cierre
Dos ajustes de pulido, aplicados a **todas las propuestas de aquí en adelante** (y
retroactivamente a las 3 vigentes bajo el esquema nuevo: Cavedatos, Go Pharma, Amcor):

1. **Hoja de Beneficios unificada**: reemplaza el viejo "Perfil de egreso / Beneficio del
   programa / Entregables / Acreditación" (incluso para Habilidades, que antes lo conservaba)
   por **Resultados · Por qué [Servicio] · Entregables · Valor inmediato**. El campo AcroForm
   `Acreditacion` se repurpone como "Valor inmediato" en todos los servicios (nombre de campo
   conservado por compatibilidad con `agregar-campo-precio.py`).
2. **Rediseño visual obligatorio**: la slide pasa de cuadros blancos serios a **fondo negro
   con tarjetas** — 2 tarjetas oscuras con acento amarillo (Resultados, Por qué [Servicio],
   con `border-radius` y sombra, estilo roadmap/impacto) + 2 tarjetas blancas (Entregables,
   Valor inmediato, donde vive el AcroForm horneado). Clase `.s-benefits-v2` en el
   `<section>`; CSS en `overrides.css` (clones mono-fase con `_base`) o directo en el
   `styles.css` local (decks con hoja completa propia, tipo aerocentro/ioed/go-pharma/amcor).
   Logo del `.foot` pasa a BLANCO (fondo oscuro).
3. **Correo de cierre**: `servicio@intezia.com` reemplaza `info@intezia.com` en el bloque
   "Empresa" de `.end-contact`, en toda propuesta nueva.

Documentado en `plantillas/propuesta-comercial.md` (nueva sección "Beneficios — formato v2")
y `CLAUDE.md §4.10a`. Caso base: Cavedatos CAI-001; propagado el mismo día a Go Pharma
CAP-030 y Amcor DET-001 (sin tocar canónicos ni las ~80 propuestas legacy).

## 2026-08-27 — [regla] Sin foco legal en propuestas de Habilidades salvo pedido explícito
Cavedatos CAI-001 traía en su propuesta vieja un módulo entero de "Legalidad" (derechos de
autor, propiedad intelectual). El usuario pidió no mencionar la palabra "legalidad" ni
profundizar en el tema: es una propuesta de **Habilidades**, no de Políticas/gobierno — ese
enfoque le compete al servicio de Políticas del Modelo Intezia (Brújula IA, marco de 9
dimensiones), no a una capacitación práctica. Se retiró de diagnóstico, objetivos, programa
(módulo I renombrado "Prompting Técnico Avanzado"), cronograma y cierre. Aplica como criterio
general: no forzar contenido de otro servicio dentro de un deck de Habilidades salvo que el
cliente lo pida explícitamente.

## 2026-08-27 — [cliente:cavedatos] CAI-001 · primera propuesta de Habilidades (modelo nuevo, sin Ficha Comercial)
Primera propuesta con la nomenclatura nueva de Habilidades (**CAI-001**), re-emitiendo una
propuesta vieja de Cavedatos (CAP-002, «IA Generativa Avanzada para Equipos de Prensa») bajo
el modelo nuevo, **sin Ficha Comercial** (modalidad vieja: contenido del PDF viejo + input
del usuario). Servicio `habilidades`, división educacion, asesora Flavia. Base: clon de
**cumbre-andina/** (mono-fase canónico, enlaza `../_base/styles.css`) + **overrides.css**
local con el cierre escalera (que _base aún no trae; se carga después de _base). Cambios del
esquema nuevo aplicados sobre la propuesta vieja: se retiró la slide de Metodología ABR y el
bloque de Equipo facilitador (§4.10a); próximos pasos sin «firmamos acuerdo/factura 50%»
(§4.15); cierre escalera; 30 días + T&C (sin «7 días / pago en Bs / anticipo»). Habilidades
**sí conserva** Perfil de egreso + Acreditación en Beneficios (a diferencia de Detección).
Contenido: 4 módulos del viejo reagrupados en **2 sesiones de 5h**; quick wins nuevos (Avatar
interno, presentaciones Canva ágiles, flyers/audiovisuales ágiles) en Entregables; Gemini +
stack (Canva, CapCut, Luma Labs, Freepik, Envato). Impacto §4.9: MIT (Noy & Zhang, Science
2023, −40% tiempo de redacción), Canva Visual Economy Report 2024 (−70% diseño), McKinsey
State of AI 2024 (65% adopción). `customize-cavedatos.py` solo agrega el cierre (precio
estándar, sin fases). **Nota infra**: el detector `verificar-overflow.js` falló por el Chrome
abierto del usuario (puerto de depuración); la verificación §4.10 se hizo por revisión visual
del PDF. Bug corregido en revisión: el `lead` de portada a 4 líneas se solapaba con la línea
de código; se acortó a 3.

## 2026-08-26 — [cliente:amcor] DET-001 · primera propuesta de Detección (modelo nuevo, desde Ficha Comercial)
Primera propuesta del sistema bajo el eje Servicio y primera nacida de una **Ficha Comercial
Intezia** (Amcor Rigid Packaging, área de Compras, asesora Flavia Martínez). Servicio
`deteccion`, código nuevo `DET-001`. Estructura: Fase 1 · Detección + nivelación básica de
Copilot en paralelo (ÚNICO cotizado) → Fase 2 · Habilidades (contemplada, cotizada tras el
diagnóstico, patrón aerocentro). Clonada de `go-pharma/` (esquema nuevo). Decisiones clave:
solo Copilot dentro del entorno Microsoft 365 (§4.11, no se afirma migración; no se menciona
Claude porque el cliente debe validarlo; no se expone SAAP ni ODOO). Beneficios por servicio
Detección: sin Perfil de egreso ni Acreditación; las 2 cajas AcroForm se repurposan como
"Entregables del diagnóstico" (`Entregables`) y "Valor inmediato" (`Acreditacion`, nombre de
campo conservado por compatibilidad). Hoja "Inversión por fases" con **solo Fase 1** cotizable
(`customize-amcor.py` quita PrecioFase2/3 y recalcula PrecioBase a 1 fase, + agrega cierre
escalera). Impacto §4.9: McKinsey *Transforming procurement for an AI-driven world* (compras
+25-40%, selección de proveedores +30%) y Microsoft *Work Trend Index 2024* (77% más
productivos, 29% más rápidos). **Bug evitado**: el h2 de Beneficios DEBE contener el marcador
"Lo que se llevan" (plural) o `agregar-campo-precio.py` no inyecta Entregables/Acreditacion
(un "Lo que se lleva" singular rompió la primera pasada).

## 2026-08-26 — [arquitectura] Servicio como eje primario (Modelo Intezia de 4 servicios)
Se sumó el eje **Servicio** (Detección · Habilidades · Políticas · Innovación) como campo
bloqueante paralelo a División, más la bandera `alianza` aparte. Origen: `MODELO MAESTRO DE
SERVICIO` + `Manual de la Ficha Comercial Intezia` (Dirección de Productos y Servicios, ago
2026). Cambios: `CLAUDE.md` (identidad, §4.1a nueva con tabla servicio→patrón, Paso 0 clona
por "mismo servicio+tipo+división", tabla de delegación, brief referencia la Ficha Comercial,
§4.19/4.20 trackean `servicio`/`alianza`), `empresa/tipos-de-documento.md` (§0 Servicio, las
3 categorías curriculares quedan anidadas dentro de Habilidades), `empresa/catalogo.md`
(reorganizado por servicio). Habilidades = estructura de siempre; Detección clona de
`pilotes-perforados/`; Políticas e Innovación **pendientes de decisión de formato** (Ivana +
David). Convivencia intacta: la modalidad vieja (charla/taller/curso/diplomado sin Ficha
Comercial) sigue igual. Pendiente de código: `scripts/indexar.py` todavía no agrupa por
`servicio`. Backfill retroactivo: no (legacy queda sin servicio, mismo criterio §4.19).

## 2026-08-26 — [regla] §4.10a Sin Metodología ABR ni Equipo facilitador en el deck
La slide de Metodología ABR (`.s-orange`) y el bloque de Equipo facilitador (`.team` en
`.s-benefits`) **no se muestran al cliente** en propuestas nuevas/regeneradas. Razón: ventas
ya cubre la metodología en el Levantamiento y tenía un enfoque demasiado académico para una
propuesta de negocio. No retroactivo (canónicos y entregadas no se tocan; al clonar, retirar
a mano). Beneficios por servicio: Habilidades conserva Perfil de egreso + Acreditación; los
demás servicios los omiten y refuerzan el paquete de entregables. Caso base: Go Pharma CAP-030.

## 2026-08-26 — [plantilla+scripts] Cierre tipo ruta/escalera editable + logo Intezia nuevo
Nuevo cierre (`.s-end`): cinta de Resultado + 3 escalones ascendentes, 4 cajas AcroForm
editables (`CierreResultado`, `CierrePaso1..3`), CTA sin link. Metáfora genérica de "pasos al
éxito", sin mencionar los 4 servicios. Las 4 cajas se agregan en el `customize-<slug>.py`
(no en `agregar-campo-precio.py`) y se hornean con color de fondo por escalón vía
`acroform_appearance.FIELD_COLORS` (nuevo: soporte de `bg_rgb`/`text_rgb` en el /AP). Logo:
`logos/educacion/{BLANCO,NEGRO}.png` reemplazados por el wordmark "INTEZIA" (sin "EDUCATION");
respaldo en `logos/educacion/_anterior/`. Fundación sin tocar. Caso base: Go Pharma CAP-030.
Pendiente: propagar el cierre a los canónicos y mover su AcroForm a `agregar-campo-precio.py`.

## 2026-08-26 — [preferencia] Brief de Kickoff: Artifact interactivo, no PDF/deck de propuesta
La primera versión del Brief de Kickoff (mismo día, ver entrada siguiente) se generó como un
deck A4 landscape con el mismo lenguaje visual que una propuesta comercial (11 slides, PDF vía
Chrome headless). El usuario la rechazó explícitamente: *"no me gustó generarla como propuesta,
la idea es que se pueda ir rellenando de forma interactiva."* Rediseño completo: el brief ahora
es una página web (Artifact) de scroll único. Reglas fijadas tras 3 preguntas de alcance:
(1) **solo Logística y Cómo arrancamos son campos en vivo** — objetivos y etapas los sigue
redactando IDIA de antemano y quedan fijos; (2) **el Artifact reemplaza al PDF por completo**,
no se genera un PDF de este documento; (3) **sin persistencia entre sesiones** — se llena
durante la llamada y un resumen de texto autogenerado se copia a mano al `brief.md` al cerrar.
Se descartaron `scripts/generar-brief.sh` y el PDF/CSS de la versión anterior. Nuevo activo:
`scripts/kickoff-embed-logos.py` (los Artifacts no acceden al filesystem del repo — los logos
se embeben como data URI antes de publicar). Canónico reescrito en
`plantillas/kickoff-canonico/kickoff.html` (autocontenido, sin CSS/PDF aparte). Caso base:
CAP-101 Puro Lomo, primer brief real generado con este formato.
**Por qué importa para el futuro**: cuando un documento se usa EN VIVO frente al cliente para
acordar algo (no solo para presentar algo ya decidido), el formato correcto es una herramienta
que se llena, no un PDF que se lee.

## 2026-08-26 — [plantilla] Nuevo tipo de documento: Brief de Kickoff (hoja de ruta del servicio)
Segundo tipo de deck de cara al cliente, post-venta (paralelo a propuestas y dashboards).
Se presenta en el **kickoff** (primer encuentro del equipo de servicio con el cliente) y
muestra la **hoja de ruta por etapas**: qué se hace, con quién, cuántas sesiones y qué se
entrega en cada etapa (cada etapa responde a un objetivo específico de la propuesta). Origen:
reunión con Keiber (CPO) 2026-08-26. **Bloqueante**: IDIA debe confirmar con el usuario que la
propuesta está **aprobada** antes de generar el brief. En el kickoff **solo se cierra logística**
(fechas/ZH, grabación, acceso/participantes, agenda); nunca contenido/herramientas (ya vino del
levantamiento de ventas) ni economía (§4.15). Entregables nuevos: spec `plantillas/brief-kickoff.md`,
canónico autocontenido `plantillas/kickoff-canonico/` (11 slides, sin AcroForms, componente
roadmap lineal `.hr-*` con variante `.hr-build` para etapas Intezia-only), script
`scripts/generar-brief.sh` (render limpio, no toca `meta.json` ni el índice). Registrado en el
router `CLAUDE.md`: fila en §5, cruce en §6, mapa en §7 y flujo completo en el nuevo §12.

## 2026-08-25 — [bug] Placeholder visible también en AcroForm "Programa" (no solo "Notas")
`agregar-campo-precio.py` pre-carga **ambos** `Programa` y `Notas` con `/V` de placeholder
entre corchetes (`PROGRAMA_DEFAULT` / `NOTAS_DEFAULT`). El bug documentado en
`bug-notas-acroform-placeholder-visible` (2026-08-13) solo mencionaba `Notas`, pero
`Programa` tiene el mismo problema: si se omite la clave en `acroforms.json` pensando que
"queda vacío", el placeholder `[Nombre del programa formativo]` queda visible en el PDF.
**Cuando el apartado comercial (Programa/Notas) no aplica** (ej. propuestas sin fases,
como CAP-113 Daniela Chiesa), declarar `"Programa": ""` y `"Notas": ""` explícitos en
`acroforms.json` — omitir ambas claves, no solo una.

## 2026-08-19 — [cliente:good-latam] CAP-109 auditoría con 4 sesiones individuales (no pares)
Clon de `pilotes-perforados/` (Fase 1 auditoría cotizada + Fase 2 abierta), pero con **4
sesiones individuales de 2h** (una por departamento: Creación, Compras, Administración,
Digital) en vez de 2 sesiones combinadas — el cliente pidió explícitamente "una sesión con
cada área". El roadmap (`rmx-fork`/`rmx-routes`) sigue soportando solo 2 rutas visuales: se
agruparon las 4 sesiones en 2 bloques (A: Creación+Compras, B: Administración+Digital) solo
para el diagrama, mientras las 4 slides de cronograma detallan cada sesión por separado — no
forzar el componente a 4 rutas (arriesga desborde, no está diseñado para eso).
También: Mapa de Calor con **7 filas** (no 8) para evitar el desborde conocido de
pilotes-perforados (`capacidad-cajas.md`); y se agregó `.cot-progressive` + `.cot-terms-box`
a `styles.css` porque el pilotes-perforados original no los tenía (clon anterior al estándar
2026-08-13).

## 2026-08-17 — [cliente:zoom-comercial] CAP-058 ampliado a multi-track Ventas + Mercadeo
El deck original solo cubría Mercadeo. El cliente aclaró que el área Comercial de Zoom
también incluye Ventas (Cuentas Corporativas, Cuentas al Detal, Inteligencia Comercial), cada
equipo ve su formación por separado. Se aplicó el patrón multi-track de
`robin-agency-cap080/` duplicando Objetivos/Programa/Cronograma (2 slides c/u) por track,
mantendiendo Diagnóstico, Metodología, Beneficios, Impacto y Próximos pasos compartidos.
11→15 slides. Impacto sumó cifras reales de Salesforce State of Sales Report (7ª ed. 2026 y
6ª ed. 2024) junto a las de CoSchedule ya existentes (§4.9). `meta.json` pasó por
`En corrección` (el hook de `generar-pdf.sh` lo subió a `Enviada` de nuevo, sin tocar
`fecha_entrega` ya puesta — comportamiento esperado de §4.19).

## 2026-08-16 — [bug] `.cot-progressive` reintroducido en un clon de `fasto/` colisiona con `.cot-terms-box`
Caso: `corporaciones-easyaccess/` (CAP-107). `fasto/` es fase única cerrada (sin cotización
progresiva): su clon retiró el párrafo `.cot-progressive` del HTML, pero el `styles.css`
heredado subió `.cot-terms-box` a `top: 556px` a `top: 526px` para llenar el hueco, dejando
la regla `.cot-progressive` (top: 528px) como CSS muerto sin romper nada. Al clonar `fasto/`
para un proyecto que sí necesita cotización progresiva (patrón `aerocentro/`, Fase 1 cotizada
+ Fase 2-3 progresivas) y volver a escribir `<p class="cot-progressive">` en el HTML, el
párrafo reaparece exactamente encima de la caja "Importante", tapándola — colisión interna
que `verificar-overflow.js` no detecta (no es overflow de página). **Fix**: si se reintroduce
`.cot-progressive` en un clon derivado de `fasto/`, devolver `.cot-terms-box` a `top: 556px`
(el valor de `aerocentro/`, que sí lleva ambos elementos). Revisar visualmente la slide de
precio siempre que se mezcle contenido entre un clon "fase única" y uno "fase progresiva".

---

## 2026-08-13 — [bug] Caja `Notas` de `.s-price`: omitirla en `acroforms.json` deja el placeholder `[Condiciones de pago...]` visible en el PDF entregable
Caso: `luppro/` (CAP-103). `agregar-campo-precio.py` pre-carga el campo AcroForm `Notas`
con un `/V` real (no solo un hint visual): `"[Condiciones de pago: moneda, tasa, anticipo]" /
"[Cláusula legal de garantía / devolución]"` (`NOTAS_DEFAULT`). A diferencia de los campos
de precio (vacío intencional, sin texto) o de `Entregables`/`Acreditacion` (bloqueantes en
el checklist §10), `Notas` **no está en la tabla de campos mínimos de §4.14 ni en el
checklist §10**, así que el verificador automático no lo revisa — pero si la propuesta no
tiene un caso especial de Notas (como sí lo tenía `puro-lomo-bajo-auditoria/` con el
traslado del facilitador), omitir la clave del `acroforms.json` dejó ese placeholder entre
corchetes como texto real y visible en el PDF final, detectado solo al revisar visualmente
(§4.10 punto 1). **Fix**: cuando no hay caso especial, declarar explícitamente
`"Notas": ""` en `acroforms.json` para que `customize-acroforms.py` limpie el `/V` — no
basta con no incluir la clave. Relacionado con memoria `verificador-acroforms-economicos`
("Notas sigue vacío, NO se pre-llena con T&C") — el "vacío" ahí significa string vacío
explícito, no ausencia de la clave.

## 2026-08-13 — [cliente:fasto] CAP-104: roadmap de 3 etapas en 1 sola página (piloto de un solo equipo) + bug de fondo negro en `.s-program` heredado del canónico
Fasto (cadena de supermercados) pidió la solución directamente sobre un solo equipo
(Compras, 3 personas): a diferencia de `canguro/`/`aerocentro/` (varias fases, varios
departamentos, roadmap en 2-3 páginas), aquí las 3 etapas (Diagnóstico → Construcción →
Implementación) son un solo track sin fork. Se extendió `rmx-linear` con un **tercer nodo en
la misma página** (antes solo soportaba 2 nodos + resultado por página): `.rmx-node-f4` /
`.rmx-card-f4` en **blanco sobre negro** (Diagnóstico=amarillo f2, Construcción=blanco f4,
Implementación=naranja f3) — el fondo de `.s-roadmap` es negro, así que el 3er acento no
puede ser negro como en el patrón fork de `pago-tronic/` (ver `roadmap-3-etapas-flex-minheight`
en memoria); acá tocó blanco. `rmx-linear` es flex-column de alto automático (no el
`.rmx-journey` fijo del componente fork), así que agregar un 4to `.rmx-lcol` + arrow no
generó el bug de `min-height:0` — sin incidentes de overflow.

**Bug heredado encontrado**: la slide `.s-program` (Programa / "El camino") tiene el
`.meta` (línea bajo el h2) matemáticamente destinado a caer ~6px por debajo del banner
negro de 160px cuando el h2 ocupa 2 líneas (56 padding + eyebrow + h2 2L + meta ≈ 166px) —
**esto ya pasa en `canguro/` (CAP-100), ya "Enviada"**, no es exclusivo de este clon.
Corregido solo en `fasto/styles.css` (banner 160px → 178px, local, no toca `_base` ni otros
clientes). No se corrigió retroactivamente en `canguro/`/`aerocentro/` — si se retoma
alguno de esos decks, aplicar el mismo ajuste local.

**Recomendación Gemini+Claude, una sola vez**: el cliente ya tiene Workspace + Gemini Pro;
el deck menciona una sola vez (Etapa 2 · Construcción, en `.s-schedule`) que Gemini es buen
punto de partida pero se sugiere sumar Claude para el proceso reglado de punta a punta —
sin volver a comparar herramientas en el resto del deck, por instrucción explícita del
usuario ("no centres la propuesta en Gemini/Claude, enfócate en resolver el problema").
Al redactar esa línea se reprodujo el bug de `bug-strong-flex-specifics` (`<strong>` en un
`<li>` de `.s-schedule .ses-block` reordena el texto visualmente) — quitado el `<strong>`,
confirma que la memoria sigue vigente y aplica también fuera de `.s-goals .specifics`.

## 2026-08-13 — [bug][plantilla] Vigencia de cotización 7→30 días + bloque de términos y condiciones (estándar aerocentro, NO Notas)
El clon canónico mono-fase (`cumbre-andina/`) decía "Válido únicamente por 7 días en
divisas", contradiciendo `empresa/politicas-comerciales.md` (vigencia oficial = 30 días).
Corregido a "Cotización válida por 30 días." + agregado el bloque `.cot-terms-box` con link
a los términos y condiciones institucionales — el patrón que `aerocentro/`, `pago-tronic/`,
`pilotes-perforados/` (y 5+ decks más) ya usaban correctamente; el mono-fase era el único
linaje sin el bloque. CSS agregado a `_base/styles.css` para que todo clon de
`cumbre-andina/` lo herede. **Corrección sobre un primer intento equivocado en esta misma
sesión**: había pre-llenado `Notas` con anticipo 50%/cancelación — el usuario corrigió:
`Notas` sigue vacío para ventas (como siempre), los términos y condiciones van con link, no
como texto de condiciones de pago. Revertido en Servicom CAP-102 y documentado bien en
`plantillas/generar-pdf.md`. Los ~40 decks ya entregados con "7 días" (linaje mono-fase) no
se tocan retroactivamente.

## 2026-08-13 — [cliente:servicom] CAP-102: sin cifra de horas total, cronograma sin minutos
A pedido del usuario, la propuesta no compromete una cantidad total de horas (modalidad y
alcance quedan "a confirmar"): se quitó de portada, Programa, Propuesta Económica y también
de los badges/labels de los 3 slides de cronograma (el timebar conserva las proporciones
`flex` pero ya no imprime minutos). El diagnóstico cierra con una nota breve: los cuellos de
botella detectados son "hasta el momento" (se pueden mapear otros casos de uso) + por qué
Claude es la herramienta ideal para esas tareas — en 1 párrafo corto sobre `.s-pain`, no una
slide nueva.

## 2026-08-12 — [cliente:catalogo/TA-033] Rediseño de currículo: de "3 sistemas GerenSer" a "4 capacidades avanzadas de Claude"
A pedido del usuario, TA-033 pasó de mapear 1:1 los 3 sistemas del brochure GerenSer
(ManyChat/Make/N8N traducidos a Claude) a un eje de 4 capacidades avanzadas de Claude que
generan automatizaciones: prompting + RCTF, Proyectos y Conectores, API y agentes autónomos,
MCP y herramientas. Nuevo título: "Claude Avanzado para Automatizaciones". Se mantuvo la
alianza GerenSer (casos reales transversales, ya no 1 sistema por módulo). Aprendizajes:
1. **MCP se suma al set de siglas a explicar (§4.12)**: "Protocolo de Contexto de Modelo
   (MCP)" — igual regla que RCTF, expandir por slide en un `<p>`/`<li>`, nunca crudo en un chip.
2. **Reemplazo global de texto repetido**: un `replace_all` sobre una etiqueta de pie de
   página idéntica (13 apariciones) puede coincidir parcialmente con el mismo texto dentro de
   un `<title>` más largo si comparte el mismo prefijo — revisar el resultado del `<title>`
   después de un `replace_all` amplio, no asumir que solo tocó los pies de página.

## 2026-08-12 — [cliente:rush-academy] TA-034: primera alianza co-facilitada con cliente real (no catálogo)
Primera propuesta de alianza donde el aliado (RUSH Academy) co-facilita módulos completos con
un cliente real como destinatario (`clientes/propuestas/rush-academy/`), a diferencia de
TA-032/TA-033 (alianzas GerenSer, pero como producto de catálogo sin cliente asignado). Se
reutilizó el patrón de co-marca de TA-033 (único precedente: `.logo-big-dual`, `.ally-logo`,
`.foot-logos`, `.end-logo-dual`) copiado a un `overrides.css` local. Aprendizajes:
1. **Clonar desde un producto de catálogo pierde la slide de Impacto.** TA-016 (base curricular
   de TA-034) es "producto de catálogo, no propuesta a cliente final" y por eso no trae
   `.s-impact` (§4.9 no aplicaba). Al convertirlo en propuesta real hubo que trasplantar el
   bloque CSS completo de `.s-impact` desde `_base/styles.css` al `styles.css` local. Antes de
   clonar cualquier catálogo como base de una propuesta real, verificar que las 11-14 slides
   canónicas estén completas (`plantillas/estructura-canonica.md`), no asumir que un catálogo
   ya es canon completo.
2. **Logo de aliado sin versión NEGRO**: cuando el aliado solo entrega una versión (blanca,
   para fondo oscuro), se usa `filter: invert(1)` en el pie de slide (fondo claro) y
   `filter: none` sobre `.s-impact` (fondo negro) en vez de pedir/fabricar una segunda versión.
3. El checklist §10 no distingue slide: `verificar-propuesta.sh` marca como error económico
   (§4.15) cualquier término prohibido en **todo** `acroforms*.json`, incluida la caja `Notas`
   de la slide de precio (donde "cotización" es lenguaje normal, no una falla real). Confirma
   [[verificador-acroforms-economicos]]: evitar la palabra en cualquier campo, no solo en Pasos.

## 2026-08-11 — [scripts] Nuevo patrón "Inversión por fases" (cotización por fase + total) en CAP-098 IOED
El usuario pidió cambiar la hoja de precio de CAP-098 (IOED) del patrón "solo Fase 1
cotizada, Fase 2-3 progresivas" (default aerocentro) a **cotizar las 3 fases por separado +
un total**, siguiendo el modelo de la propuesta económica de Cinex (CAP-072, deck externo no
presente en el repo, adjuntado por el usuario como PDF de referencia). Se añadió un grupo
nuevo `FASE_PRICE_FIELDS` a `scripts/agregar-campo-precio.py`, activado por un marker propio
("Inversión por fases", el H2 de la slide) que no colisiona con "Propuesta Económica" — cada
PDF se procesa por separado, así que **no afecta a ningún otro deck existente**. Campos:
`PrecioFase1/2/3` (editables) + `PrecioBase` (subtotal auto-calculado vía nuevo
`make_fase_subtotal_js()`, sumando las N fases) + `Descuento` + `PrecioTotal` (Base −
Descuento, sin cambios) + `Notas`. Se generalizó `add_calculation_action` para aceptar un
`calc_js` custom por spec (antes solo usaba `make_calc_js` a secas). Decisión explícita del
usuario: Fase 2 y 3 (alcance aún no definido, depende del diagnóstico) llevan la **misma**
caja vacía que Fase 1, **sin distinción visual ni nota de advertencia** — ventas decide qué
escribir. Se quitó el bloque `.block-cotizacion` ("Cotización" como header genérico): se
solapaba visualmente con el label "Inversión total del plan" al reducir el layout a 2
columnas sin el bloque `Programa` (removido — redundante con las 3 filas de fase, que ya
comunican el alcance). Referencia si se repite el patrón: `clientes/propuestas/ioed/` +
`scripts/agregar-campo-precio.py` (grupo `FASE_PRICE_FIELDS`).

## 2026-08-11 — [catálogo] TA-032 y TA-033: hoja de cotización sin caja de T&C + fix validez
Se quitó `.cot-terms-box` (caja "Importante" con enlace a términos y condiciones) de la
slide `.s-price` en ambos decks de catálogo, a pedido explícito. CSS muerto (`cot-terms-*`)
removido de sus `overrides.css`. Sin overflow: el resto del bloque usa posicionamiento
absoluto, no depende de la caja. Además se corrigió `cot-validity`: decía "Válido
únicamente por 7 días en divisas" (preexistente, no introducido en esta sesión) — la
política real es **30 días** (§3 CLAUDE.md, `empresa/politicas-comerciales.md`). Texto
final homologado al usado en aerocentro/pago-tronic/beeper: "Cotización válida por 30 días."
**Hallazgo sin resolver:** ese mismo "7 días" aparece en ~90 decks más de
`clientes/propuestas/` (legacy) — no se tocaron, solo se corrigieron TA-032/TA-033 por ser
el alcance pedido. Backfill masivo pendiente de instrucción explícita.

## 2026-08-07 — [cliente:calzados-discovery] CAP-097 revisado: sin bloque de Claude, cotización única para las 3 etapas

Segunda pasada sobre CAP-097 (ver entrada anterior) a pedido explícito del usuario: (1) se
quitó por completo el bloque de nivelación en Claude (Skill/Project/Artifact) — el proyecto
arranca directo en Auditoría/Diagnóstico; (2) se eliminó el patrón de cotización por fase
heredado de CAP-082 Aerocentro (Fase 1 sola + Fase 2-3 progresivas) — para Calzados Discovery
**una sola hoja cubre las 3 etapas** (Auditoría/Diagnóstico + Desarrollo + Implementación).
La Fase 3 "Manual de políticas" de Aerocentro dejó de ser una etapa con cronograma propio y
pasó a ser un entregable dentro de Implementación. El roadmap bajó de 3 páginas a 2
(`.rmx-linear`: página 1 = Etapa 1+2 con checkpoint intermedio, página 2 = Etapa 3 + entregable
final), reutilizando el mismo componente sin tocar CSS — el deck bajó de 16 a 15 slides.

**Bug confirmado (extiende [[verificador-acroforms-economicos]])**: la palabra suelta
«Cotización» (sustantivo, no solo el verbo «cotizar») en el campo `Notas` de `acroforms.json`
("Cotización única para las 3 etapas del proyecto.") disparó el check §4.15 vía `cotiza\w*`.
El label estático "Cotización" en el HTML de `.s-price` (`block-eyebrow`) no lo dispara — el
grep de §4.15 solo escanea la sección "Cómo arrancamos" del HTML, pero escanea **todo**
`acroforms.json` sin excepción. Corregido reformulando a "Alcance único: las 3 etapas del
proyecto van juntas."

Esto significa que el esquema de CAP-082 (fases separadas + cotización progresiva) **no es
universal** incluso siendo el estándar declarado: aplica cuando el proyecto tiene fases que
el cliente quiere cotizar por separado; cuando el cliente pide "todo junto" (como Calzados
Discovery), se cotiza en una sola hoja aunque el roadmap conserve varias etapas.

---

## 2026-08-07 — [cliente:calzados-discovery] CAP-097 clonado directo de aerocentro (CAP-082) · usuario lo declara estándar de propuestas multi-fase

Nueva capacitación CAP-097 (agente de IA que califica y atiende leads de Meta Ads hasta el
punto de venta, entregando al equipo comercial para el cierre) clonada **directamente de
`aerocentro/` (CAP-082)**, no de `pago-tronic/`. El usuario declaró explícitamente que el
esquema de CAP-082 (3 fases / 5 etapas numeradas de forma corrida, 1 sola hoja de cotización
para Fase 1 con Fase 2-3 cotizadas de forma progresiva, roadmap en 3 páginas independientes)
es **el estándar de propuestas multi-fase de ahora en adelante** — no una decisión puntual de
Aerocentro. Pendiente: confirmar con el usuario si esto implica actualizar la tabla de decks
de referencia en `CLAUDE.md` §6 (hoy apunta a `pago-tronic/` para el patrón de 3 etapas) para
que apunte a `aerocentro/`/`calzados-discovery/` en su lugar, o si conviven ambos según el
caso (ver nota en `clientes/propuestas/calzados-discovery/brief.md`).

Dos aprendizajes de contenido: (1) **Posicionamiento competitivo explícito en el roadmap**:
cuando el cliente está comparando proveedores que ofrecerían una solución "llave en mano", el
contraste (factura nueva por cada ajuste de un tercero vs. el propio equipo ajustando lo que
construyó) se insertó en el `rmx-ethics` de la página 2 del roadmap (la fase de
Desarrollo/Adopción), no en la slide de dolor — es el lugar natural porque ahí se describe
cómo se construye. (2) **Slide de Impacto con métrica no-porcentual (HBR "7x más probable de
calificar un lead en la primera hora")**: no encaja en el gauge circular (diseñado para
rangos 0-100%), así que se llevó al `impact-hook` (texto libre) y el gauge se reservó para una
métrica en % (Salesforce, 83% de equipos con IA generativa vio crecer ingresos).

---

## 2026-08-06 — [cliente:agromundial] Piloto CAP-096 clonado de pago-tronic · 2 módulos · caja de términos y condiciones (patrón CAP-082)

Nueva capacitación CAP-096 (piloto Compras y Comercial, 7 personas, escalamiento a Finanzas no
cotizado) clonada de `pago-tronic/` en vez de `aerocentro/` porque el patrón de negocio (varias
áreas como un solo sistema, roadmap por defecto Diagnóstico→Construcción→Implementación) encajaba
mejor que el de 3 fases secuenciales de Aerocentro. Tres aprendizajes: (1) **Grid de 2 módulos**
ya tiene precedente reutilizable en `robin-agency/styles.css` (`:has(> .module:nth-child(2))`) —
se copió tal cual a `agromundial/styles.css`, no hubo que inventar el patrón. (2) **Caja de
términos y condiciones** (`.cot-terms-box` + `.cot-progressive`) solo existía en `aerocentro/`
(CAP-082) hasta ahora — se portó su CSS completo (bloque "Importante" con borde naranja + enlace
real a Drive) a un deck de una sola fase; queda como bloque reutilizable para cualquier propuesta
que necesite este candado comercial, no solo multi-fase. (3) Dos bugs confirmados solo al revisar
el PDF renderizado (§4.10, invisibles al detector automático): `<strong>` dentro de `.s-pain ol
li` rompe el flex igual que en `.s-goals .specifics`/`.s-schedule .ses-block` (ver
`bug-strong-flex-specifics` en memoria) — y la caja AcroForm `Entregables` desborda si se listan
7 destacados largos en vez de 2 propios + los 3 institucionales fijos de `ENTREGABLES_DEFAULT`
(ver `bug-entregables-acroform-box-narrow`).

---

## 2026-08-06 — [cliente:beeper] Auditoría por área añadida a Fase 1 · roadmap a 3 rutas · bug de colisión en slide de precio

Se restructuró CAP-079 (ya enviada) para agregar un componente protagonista a la Fase 1:
**Auditoría y diagnóstico por área** (Sesiones 5-6, Módulos V-VI), levantamiento directo con
Comercial y con Finanzas/Administración, distinto del ejercicio grupal de la Sesión 4. Tres
aprendizajes reutilizables: (1) **Extender `.s-roadmap` de 2 a 3 rutas funcionó en el primer
intento** aplicando la memoria `roadmap-3-etapas-flex-minheight` al pie de la letra
(`min-height:0` en `.rmx-route`, fork/merge recalculado a tercios con conector recto para la
fila del medio, 3er acento negro+blanco, cards compactadas ~12%) — confirma que la receta es
generalizable, no solo para el patrón Diagnóstico/Construcción/Implementación. (2) **`.s-price
.block-programa` es `position:absolute; top:195px` fijo**, asumiendo que el bloque `Duración`
de arriba (flujo normal) cabe en ≤2 líneas: alargar ese texto a 3 líneas monta "PROGRAMA"
encima de la última línea, y el detector automático **no lo ve** (colisión interna entre un
bloque en flujo normal y uno absoluto, mismo patrón que `bug-benefits-grid-280px` /
`bug-entregables-acroform-box-narrow`). Se corrigió acortando el texto de Duración a la
longitud original (~96 chars), nunca tocando el CSS compartido. (3) Al ampliar de 4 a 6
sesiones, los 4 items de `.s-goals .specifics ol` (capacidad "3 a 4") llegaron al límite:
+1 item nuevo + texto más largo en el objetivo general desbordó +12px; se resolvió acortando
ambos, no quitando el ítem.

---

## 2026-08-06 — [cliente:aerocentro] Segunda pasada: de 4 fases/4 cotizaciones a 3 fases/1 cotización progresiva

Misma tarde, corrección sobre la revisión anterior (ver entrada siguiente). Tres aprendizajes
reutilizables: (1) **Enlace real en slide de precio**: un T&C que debe ser clicable no puede vivir
en un campo AcroForm (los form fields no soportan hipervínculos) — va como `<p><a href="...">`
estático en el HTML, fuera de las cajas `multi-box` editables. (2) **Patrón "1 hoja + cotización
progresiva"**: cuando solo la primera fase tiene alcance cerrado, se cotiza solo esa (`.s-price`
única) y se agrega una nota estática (no en AcroForm) del tipo «las fases N y N+1 se cotizarán de
forma progresiva according a lo que arroje el diagnóstico» — evita inventar precio para trabajo
sin alcance definido. (3) **El roadmap de 4 rutas es reversible a 3**: como el CSS de 4 rutas se
construyó *extendiendo* el patrón original de 3 (mismo archivo, mismas clases base `.rmx-node-f2/
f3/f4`), revertir fue restaurar `.rmx-up/.rmx-mid/.rmx-dn` (arriba/centro recto/abajo) y borrar
`.rmx-b1-4`/`.rmx-node-f5`/`.rmx-card-f5` — sin rehacer el componente. **Deliverable nuevo sin specs
del cliente** (Fase 3 "Manual de políticas y uso de IA"): se redactó por inferencia razonable
(lineamientos de uso responsable + roles/permisos + manejo de datos, análogo al AUP mencionado en
CLAUDE.md §4.12) y se dejó marcado en `brief.md → Pendientes` para confirmar con el cliente, en vez
de preguntar y frenar la iteración.

## 2026-08-06 — [cliente:aerocentro] Roadmap extendido a 4 etapas: de "6 áreas × 3 etapas" a "4 fases en equipo"

CAP-082 Aerocentro se reestructuró de una entrega por área (6 áreas × diagnóstico/construcción/
implementación) a **4 fases para toda la empresa en conjunto**: Fase 1 · Conociendo la IA con Claude
(nivelación en Skills/Projects/Artifacts, horas fijas) → Fase 2 · Diagnóstico (horas fijas) → Fase 3 ·
Desarrollo (cliente participa, sin horas fijas) → Fase 4 · Implementación (en equipo, ya no por área,
sin horas fijas). Patrón nuevo, reutilizable: **4 hojas `.s-price`** (una por fase, campos
`Programa`/`Notas` + sufijo `_2`/`_3`/`_4`, mismo mecanismo de `robin-agency-cap080`) para fases sin
horas fijas — el precio queda abierto en Adobe Reader hasta cerrar alcance. El componente `.rmx-*`
del roadmap (pensado para 2, extendido a 3 en Pago Tronic) se **extendió a 4 rutas**: fork/merge pasan
de 3 ramas (up/mid/dn) a 4 (`.rmx-b1`–`.rmx-b4`, centros en 12.5/37.5/62.5/87.5%, sin rama recta
central porque con n par no hay fila en el 50% exacto) + 5º acento de color (`.rmx-node-f5`/
`.rmx-card-f5`, gradiente de marca) para la 4ª ruta. `capacidad-cajas.md` ya permitía "3 a 5 fases" en
el roadmap, así que 4 no requirió tocar esa ficha. Al quitar la segmentación por área también se
retiró la slide de Mapa de Calor (la priorización impacto×esfuerzo×riesgo por área dejó de aplicar);
el conteo total de slides se mantuvo en 18 porque -1 (heatmap) +3 (precio 1→4) se compensan.

## 2026-08-05 — [cliente:alianza-team] Nivelación en IA en 2 fases: clonar pilotes con Fase 2 = capacitación a la medida

Alianza Team CAP-094 (I+D · 12 equipos · 17 líderes / 95 colaboradores · online síncrono). Clon de
`pilotes-perforados` (roadmap de 2 etapas) con dos adaptaciones que sirven de patrón para casos de
**nivelación/diagnóstico previo a capacitar**: (1) el pivot del roadmap entrega Mapa de Calor **+
temario a la medida** y la Fase 2 es la **capacitación** (no «aplicación de soluciones» como en
Pilotes); (2) el fork del roadmap y las 2 `.s-schedule` mapean **frentes organizativos** del cliente
(Conocimiento / Desarrollo), no dos sesiones de una misma ruta. Slide `s-heatmap` marcada «ejemplo
ilustrativo» cuando aún no hubo diagnóstico, para no fabricar hallazgos. Ángulo de copy: cliente que
ya tiene un área de IA adentro → posicionar como **nivelar al resto a esa altura**, no evangelizar.

## 2026-08-05 — [regla] §4.15: «cotiza/cotización» en `acroforms.json` (incluso en Notas) bloquea el verificador

El grep §4.15 de `verificar-propuesta.sh` sobre `acroforms*.json` incluye `cotiza\w*` y aplica a
**todo** el JSON, no solo a los pasos. Poner «se cotiza la Fase 2» en el campo `Notas` disparó el
error bloqueante. Reescribir sin el verbo: «Esta propuesta económica cubre solo la Fase 1» / «la
Fase 2 se define a partir del Mapa de Calor». Hermano de [[verificador-acroforms-economicos]].

## 2026-08-04 — [scripts] Los h2 de slide son marcador de texto para `agregar-campo-precio.py` — no renombrar sin saberlo

Al condensar CAP-060 (14 slides, 3 módulos/6h) en CAP-093 (11 slides, 1 sesión/2h, regalo para
David Nibia · Doral), personalicé el h2 de `.s-benefits` de "Lo que se llevan." a "Lo que se
lleva David." `generar-pdf.sh` corrió sin error, pero el log mostró `(omitido) 'Lo que se
llevan' — no presente en este deck`: el script ubica la página de cada bloque de campos
AcroForm (Beneficios, Próximos pasos, Propuesta Económica) buscando el texto **literal** del
h2/marker en el PDF renderizado, no por posición ni por clase CSS. Al no matchear, los campos
`Entregables`/`Acreditacion` simplemente no se insertaron — sin error visible, solo un aviso
fácil de pasar por alto en el log. Revertir el h2 a "Lo que se llevan." (idéntico al marker en
`agregar-campo-precio.py`) lo arregló: 8/8 campos añadidos. **Regla**: los h2 "Lo que se
llevan.", "Cómo arrancamos." y "Propuesta Económica" son texto de sistema, no copy libre —
personalizar alrededor (subtítulo, body) pero no el h2 mismo, o si se cambia, actualizar
también el marker en `agregar-campo-precio.py` (cambio estructural, confirmar antes). También
confirmé el patrón ya conocido [[verificador-acroforms-economicos]]: el campo `_comentario` de
`acroforms.json` mencionaba "no se cotiza" y disparó el bloqueo §4.15 (`cotiza\w*`) aunque es
metadata interna, no copy de cliente — evitar esas palabras hasta en comentarios internos del JSON.

## 2026-08-03 — [cliente:puro-lomo-bajo] Colisión de código CAP-089 + patrón para "espacio para cotizar" algo aparte (traslado)

Al crear CAP-090 Puro Lomo Bajo (el usuario pidió CAP-089, pero ya estaba asignado hoy mismo a
Laboratorios Conspat — confirmado con el usuario, se usó el siguiente libre en `INDEX.json`).
El cliente pidió "un espacio para cotizar el traslado del facilitador" (sesión presencial en
Villa de Cura). Se resolvió con el campo `Notas` ya existente de `.s-price` (logística +
línea en blanco `Traslado: _____________` para que ventas escriba el monto), sin agregar un
AcroForm nuevo (cambio estructural que exige confirmación explícita, `generar-pdf.md` §4.6).
Al redactar esa nota, el primer intento ("se cotiza aparte") disparó el chequeo §4.15 de
`verificar-propuesta.sh` — el regex bloquea `cotiza\w*` en cualquier campo de `acroforms.json`,
no solo en los pasos de arranque (confirma [[verificador-acroforms-economicos]]). Reemplazo:
"monto aparte" en vez de "se cotiza aparte".

## 2026-08-03 — [cliente:dusa-cap087] Dos colisiones internas invisibles al detector: caja Entregables angosta y chips de Impacto

Al construir DUSA CAP-087 (Manual de Políticas y Gobernanza Ética de IA, clonado desde
`pago-tronic/` para reusar el roadmap `.rmx-*` de 3 etapas ya extendido), `verificar-overflow.js`
dio limpio pero el PDF renderizado mostraba dos recortes/solapamientos que el script no cubre:

1. **Caja AcroForm `Entregables`** (158×117pt, Helvetica-Bold 10pt ≈ 27 chars/línea, ~9 líneas):
   destacados largos (ej. una frase de 90 chars con departamentos entre paréntesis) envuelven a
   3 líneas y el conjunto se corta al fondo de la caja en el PDF — el detector mide desborde de
   la slide HTML, no de un campo AcroForm horneado. Fix: destacados de una sola línea corta
   (~≤27 chars). Detalle: memoria `bug-entregables-acroform-box-narrow`.
2. **`.s-impact .gauge-panel .chips`** con 2 chips de labels largos (60-70 chars) envuelve cada
   uno a 2-3 líneas y el conjunto crece hasta solaparse con la banda `.impact-hook` de abajo
   (dos hermanos en flujo normal, no un contenedor que recorta). Fix: 1 solo chip con label
   corto. Detalle: memoria `bug-impact-gauge-chips-collision`.

- **Regla derivada**: además de `verificar-overflow.js`, renderizar SIEMPRE el PDF a imagen
  (`pdftoppm -r 110 -png <pdf> <prefix>`) y mirar slide por slide antes de entregar — en
  particular las slides de Programa (cards con `:has()` compacto), Beneficios (cajas AcroForm
  angostas), Roadmap (colisión de 3 rutas) e Impacto (chips vs. hook): son los 4 puntos donde
  ya se han visto colisiones internas invisibles al detector automático.
- También se corrigió un falso positivo de §4.15 en `verificar-propuesta.sh`: el regex
  `cotiza\w*` capea legítimamente la palabra "Cotización" dentro de la caja `Notas` de
  Propuesta Económica (no es un acuerdo económico en "Cómo arrancamos", es la slide de precio
  hablando de sí misma). Se evitó reescribiendo a "Precio único y consolidado..." en vez de
  tocar el script compartido sin confirmación.

---

## 2026-08-03 — [cliente:dusa] Clonar una charla vieja (CH-001/CH-002) a CSS canónico exige portar su `.session`/`.grid` propio

Las charlas CH-001 (`smartkeep`) y CH-002 (`ia-mundo-real`) son anteriores al `../_base/styles.css`
compartido: viven con una copia local de `styles.css` que incluye un componente `.sessions >
.session > .header + .grid` (tabla ligera de 5 columnas para el cronograma) que **no existe en
`_base`**. Al clonar CH-002 para `dusa` (CH-007) y migrar el link de CSS a `../_base/styles.css`
+ `overrides.css` (para dejar de arrastrar la copia desactualizada), la slide de cronograma quedó
sin ningún estilo (`.session`/`.grid` sin reglas) y desbordó **+734px** — el contenedor crecía sin
límite porque nada lo acotaba. Solución: portar el bloque CSS completo (`.s-schedule`,
`.session`, `.header`, `.grid`, `.grid .label`) de la copia local del clon de origen al
`overrides.css` del nuevo deck antes de correr `verificar-overflow.js`.

- **Regla derivada**: al modernizar el CSS de un clon legacy (local → `_base` + overrides),
  diffear el `styles.css` de origen contra `_base` (`diff _base/styles.css <origen>/styles.css`)
  **antes** de borrar el archivo local, y portar a `overrides.css` cualquier bloque que solo
  exista en el origen (marcado `>` en el diff).
- **Además**: CH-001/CH-002 también son anteriores a dos reglas hoy vigentes de
  `plantillas/propuesta-comercial.md` — charlas **no** llevan slide `.s-orange` (ABR), y sí
  llevan `.s-impact` (Impacto). Un clon nuevo de charla debe aplicar la estructura vigente
  (sin ABR, con Impacto), no copiar literal la de CH-001/CH-002.

---

## 2026-07-28 — [bug] `.s-benefits .grid` (slide 8) se solapa con "EQUIPO FACILITADOR" cuando un bloque excede 280px

El grid de 4 bloques de la slide de Beneficios (`.s-benefits .grid`, `_base/styles.css`)
tiene `height: 280px` fijo y cada `.block` no tiene `overflow: hidden`. Si el contenido de
cualquiera de los 4 bloques (Perfil de egreso, Beneficio del programa, Entregables o
Acreditación) excede esa altura, el texto se derrama por debajo de su propio borde y se
solapa visualmente con la etiqueta "EQUIPO FACILITADOR" de la franja negra de abajo.
**`verificar-overflow.js` no lo detecta** — el bloque no excede los límites de la *slide*,
solo su propio contenedor interno, y el script solo mide desborde a nivel de slide.

- **Confirmado en dos decks**: el PDF ya **entregado** de `zoom-comercial/` CAP-058
  (enviado 2026-07-28) tiene el defecto en su columna "Beneficio del programa formativo".
  Se detectó al clonar el mismo template para `zoom-operaciones/` CAP-059 (misma fila
  overflowing, esta vez en "Perfil de egreso").
- **Cura aplicada en CAP-059**: acortar el texto de los bloques más largos (Beneficio del
  programa formativo y, sobre todo, el ítem "Saber ser" de Perfil de egreso) hasta caber en
  ~280px sin tocar el CSS compartido — ver `zoom-operaciones/brief.md` para el detalle y los
  textos antes/después.
- **Pendiente de decisión**: (a) si se sube el `height` de `.s-benefits .grid` en
  `_base/styles.css` o se añade `overflow:hidden` + reducción de `font-size`, lo que
  arreglaría el defecto de raíz para todos los decks que usan esta plantilla; (b) si se
  re-emite el PDF ya enviado de `zoom-comercial/` CAP-058. Ninguna de las dos se ejecutó
  (archivo estructural — requiere confirmación, CLAUDE.md §8).
- **Regla operativa mientras no se arregle el CSS**: al escribir Beneficios (slide 8) de
  cualquier deck canónico, mantener cada bloque de la fila de 4 en ≤ ~9-10 líneas visuales a
  11.5px (revisar visualmente el PDF, no confiar solo en el detector automático).

---

## 2026-07-28 — [cliente:zoom-comercial] Zoom Mercadeo CAP-058 (Fase 2) · 3er curso de la ruta Zoom, sin fondo por corregir

Capacitación In-Company de Mercadeo/Estrategia Digital para Zoom (4 mód / 4h / 2 sesiones), tercer curso construido de la ruta Zoom junto a `zoom-miami` (CAP-046, bootcamp base) y `zoom` (CAP-029, Legal). El usuario confirmó explícitamente **"sin observaciones de fondo"**: solo aplicar los 4 **puntos transversales** ya acordados 2026-07-28 y documentados en `zoom-miami/brief.md`.

- **Los 4 puntos transversales replicados** (ver `zoom-miami/brief.md` → Notas internas para el acuerdo original): (1) **Reto IA ZOOM** como nombre único del concurso — este curso llamaba a su reto final "Laboratorio de Proyectos · MVP" (uno de los 4 nombres distintos que el acuerdo prohíbe); renombrado en el módulo IV, chip de cronograma y sesión 2 (lanzamiento en sesión 1, cierre en sesión 2, adaptado a que este curso solo tiene 2 sesiones en vez de 3). (2) **Prompt ejecutivo (5 partes)** referenciado como el método de prompting ya adoptado en la ruta Zoom, mencionado en la estrategia de enseñanza de sesión 1 (no en Objetivos: ver bug de overflow abajo). (3) **Expectativas realistas sobre Gems**: encuadre honesto añadido en Perfil de egreso y en estrategia de enseñanza de la sesión de Gems ("qué automatiza y qué sigue dependiendo del criterio humano"). (4) **Medición de tiempo ahorrado** (línea base + 30 días): añadida a Beneficios, Entregables (`acroforms.json`) y Paso03 de "Cómo arrancamos" (renombrado "Kick-off y línea base").
- **Sin slide de Propuesta Económica** (se cotiza dentro de la ruta Zoom ya en curso, mismo patrón que `empleate/`): los 5 campos de precio no aplican, los 8 no-económicos (Entregables/Acreditación/Pasos) siguen obligatorios. Confirmado que sin el marcador "Propuesta Económica", `agregar-campo-precio.py` simplemente omite esos 5 campos sin error.
- **3 defectos propios cazados en la primera pasada del verificador** (útil para no repetirlos): (a) un guión largo (§4.13) que yo mismo escribí al renombrar el reto ("Reto IA ZOOM — Laboratorio MVP") — corregido a `·`; (b) **falso positivo §4.15 nuevo**: la palabra **"acuerdo"** en el comentario `_comentario` de `acroforms.json` ("acuerdo marco con Zoom") disparó el grep de términos económicos — mismo patrón que "Pago Tronic" con "pago" ([[nombre-cliente-falso-positivo-4-15]]), pero esta vez el disparador es una palabra de redacción interna, no el nombre del cliente; regla ampliada: evitar también "acuerdo" en comentarios internos de acroforms.json; (c) **overflow +15px en Objetivos** al añadir "aplicando el método Prompt ejecutivo (5 partes)" al objetivo específico 1 (ya cargado): la cura fue mover la mención del método a un lugar con más aire (estrategia de enseñanza de la sesión, que ya lo tenía) en vez de forzarlo en la caja `.s-goals .specifics` (capacidad 3-4 ítems, ya al límite).

Cliente pidió, en reunión presencial, un **plan de negocio + "cerebro digital"** (sistema central de IA) para 6 áreas (Marketing, Ventas, Compliance, Documentación, Desarrollo, Auditorías y certificaciones), con la condición explícita de **lenguaje de negocio, no técnico**: nada de describir skills o herramientas de IA por nombre, solo el movimiento de punto A a punto B por área.

- **Clon de `pilotes-perforados`** (no de cumbre-andina): el patrón diagnóstico → roadmap (`.s-roadmap`) → mapa de calor (`.s-heatmap`) encaja mejor con un "plan de negocio" que con un temario de sesiones. `.s-program` se usó para las **6 áreas como module cards** (no como 2 fases): h3 = área, `obj` = frase A→B en ≤80 chars, 2 chips de outcome por card (sin nombrar herramientas de IA).
- **Revisión 2026-07-23 (feedback del usuario):** el diagnóstico y la implementación son **por área**, no agrupados. Estructura final: cada una de las 6 áreas recorre, de forma independiente, hasta **2 sesiones de diagnóstico** (entender necesidades) + **2 sesiones de implementación** (activar el cerebro digital y enseñar a usarlo) — hasta 24 sesiones en total. Esto pasó las 2 slides `.s-schedule` agrupadas (3+3 áreas) a **6 slides, una por área**, cada una con 3 columnas propias — "Diagnóstico · hasta 2 sesiones" / "Implementación · 2 sesiones" / "Recursos y entornos" — en vez de las etiquetas genéricas "Estrategias de enseñanza/aprendizaje" del template. El `.s-roadmap` pasó de "2 grupos de áreas" a **2 etapas secuenciales que aplican a las 6 áreas por igual** (Etapa 1 Diagnóstico / Etapa 2 Implementación). Deck final: **18 slides** (antes 14).
- **`.s-heatmap` rediseñado a 1 fila por área** (6 filas, columna "Área" en vez de colspan por grupo + sub-filas de tareas). El heatmap original de pilotes-perforados con sub-filas de tareas (12 filas: 4 áreas × 3) **ya tiene un desborde conocido** (`plantillas/capacidad-cajas.md`); a nivel de negocio (1 fila = 1 área) no hace falta ese detalle y se evita el riesgo. Columna "Herramienta" se reemplazó por "Qué construye el cerebro digital" con tags de outcome, no de producto/vendor — más alineado al pedido de no-técnico.
- **Cotización única consolidada** (no multi-track como Robin Agency CAP-080): el cliente pidió el cerebro digital como un sistema, no 6 servicios sueltos. 1 sola `.s-price`.
- **Bug de plantilla descubierto**: `<strong>` dentro de `.s-goals .specifics ol li` rompe el layout en columnas — el `li` tiene `display:flex` (para el número circular) y el texto con `<strong>` se fragmenta en anonymous flex items en vez de fluir como texto normal. Ningún deck anterior había puesto negrita ahí. Mitigación aplicada: sin negrita en esa lista. Pendiente si se quiere negrita ahí: cambiar `.s-goals .specifics ol li` a `display:block` + `padding-left` en vez de flex (fuera de alcance de esta propuesta puntual).
- **Nombre del cliente colisiona con el filtro §4.15**: "Pago Tronic" contiene la palabra "pago", que el regex de `verificar-propuesta.sh` (términos económicos en `acroforms*.json`) cachea como falso positivo. Solución: evitar escribir el nombre del cliente dentro de los campos `Paso*`/`Notas` del AcroForm (usar "la empresa" o simplemente omitir el nombre); no se tocó el script compartido.
- Datos de Impacto (McKinsey — *economic potential of generative AI* 2023, *Unleashing developer productivity with generative AI* 2023, *How agentic AI in banking drives KYC/AML transformation* 2025) vía WebSearch — eje temático nuevo (fintech/remesas/compliance), no había estudios ya citados en otro deck para reusar.
- **Revisión 2026-07-23 (2ª ronda):** se insertó una **Etapa 2 · Construcción (Intezia)** entre Diagnóstico e Implementación en el roadmap (slide 11) — Intezia arma el cerebro digital con los hallazgos del diagnóstico, sin sesiones con el cliente, antes de activarlo con el equipo. El componente `.rmx-*` (fork/merge) estaba hecho para exactamente 2 rutas; extenderlo a 3 requirió (a) `min-height:0` en `.rmx-route` — sin eso el contenido no se encoge y desborda la altura fija de `.rmx-journey` **sin que el detector automático lo note** (colisión interna, no desborde de página); (b) compactar padding/tipografía de las cards ~15%; (c) un 3er acento de color negro/blanco (sin salir de la paleta); (d) recalcular los conectores del fork de 25/75% a 16.667/50/83.333%, con conector recto (sin curva) para la fila central. Detalle en memoria `roadmap-3-etapas-flex-minheight`.
- **Instrucción del usuario (2026-07-23): este patrón de 3 etapas pasa a ser el default** para el roadmap de toda propuesta multi-fase / capacitación de ahora en adelante (no exclusivo de Pago Tronic). Documentado en `plantillas/propuesta-comercial.md` → *Roadmap — patrón de 3 etapas* y en `CLAUDE.md` §6 (tabla de decks de referencia para clonar: `pago-tronic/` para roadmap de 3 etapas, `pilotes-perforados/` solo si un proyecto puntual no separa una fase de construcción propia).

---

## 2026-07-20 — [cliente:robin-agency-cap080] Robin Agency CAP-080 · 3 formaciones por departamento en una sola propuesta

Capacitación in-company que capacita a **3 departamentos distintos** (Medios Digitales 6 · Cuentas 30 en 2 grupos de 15 · Talento Humano 4 = 40 part.) con foco propio cada uno, en **una sola propuesta** (no fases: pueden ir en simultáneo o escalonadas). Slug nuevo `robin-agency-cap080` porque `robin-agency` ya tenía CAP-032. Eje: IA aplicada a la productividad de una agencia (Gemini + Claude).

- **Clon multi-track de `pilotes-perforados`.** El componente `.s-schedule` (ruta 1/2/3) se reusa como **una slide de detalle por departamento** (ruta = «formación N de 3», fill 33/66/100%), no como sesiones de una misma ruta. El `.s-program` de 3 módulos (grid `repeat(3,1fr)` por defecto) = las 3 formaciones. El `.s-orange` de 3 pilares presenta el **arranque común por departamento** que el cliente enfatizó: Nivelación → Kick-off con el líder (levantamiento) → Profundización práctica.
- **3 hojas de cotización, una por formación — multi-página NATIVO.** `agregar-campo-precio.py` ya soporta **varias slides `.s-price` con el marker «Propuesta Económica»**: la 1ª mantiene los nombres canónicos (`PrecioBase`, `Programa`, `Notas`…), la 2ª y 3ª reciben sufijo `_2` / `_3`, y el JS de `PrecioTotal_N` autocalcula su propio par por instancia. Para pre-llenar los `Programa_2/_3` y `Notas_2/_3` basta declararlos como claves en `acroforms.json` (`customize-acroforms.py` itera todas las claves genéricamente). Sin `customize-<slug>.py`, sin tocar scripts. (16 slides tras añadir el Kick-off conjunto como Sesión 01 en la ruta `.s-schedule` de 4 nodos.)
- **Ojo:** el verificador grepa **todo** `acroforms*.json` por términos económicos §4.15 (no solo los Paso). Poner «Cotización/Pago/BCV» en `Notas` lo bloquea. Notas debe ser logística pura; el pago va en `brief.md` (interno) y lo maneja ventas.

## 2026-07-18 — [cliente:empleate] Empléate TA-030 · taller de fundamentos con audiencia mixta, alianza sin precio

Taller único de **4 h** (alianza, **sin slide de precio**, sin asesor de ventas) para los **cinco equipos de Empléate juntos** (Administración, Comunicaciones, Servicios, Tecnología, Estrategos). Clon de `dr-care/` (taller 4h / 2 bloques / sin precio ya resuelto). Eje: **fundamentos de IA con criterio y buenas prácticas**, multi-herramienta (Gemini, Copilot, Qwen, DeepSeek).

- **Encuadre del cliente = diseño del deck.** El cliente pidió explícitamente **bases + expectativas realistas** (la IA "no es panacea"), no soluciones por equipo, para luego desarrollar cada área por su cuenta. Se honró: 6 módulos de fundamentos (qué es y qué no, ecosistema de herramientas, prompting con método, criterio/buenas prácticas, IA aplicada, cómo seguir solos). Las **necesidades de cada equipo entran como ejemplos y casos**, nunca como módulos separados.
- **Audiencia mixta → herramientas del cliente, no stack impuesto.** Los ejercicios usan lo que ya usan (Gemini/Copilot/Qwen/DeepSeek) en vez de imponer Claude. Impacto reusó las cifras verificadas de dr-care (Stanford HAI · McKinsey · Anthropic) porque son cross-funcionales y encajan con los 5 equipos; hook reorientado a "la diferencia no es la herramienta, es el criterio".

## 2026-07-16 — [cliente:beeper] Beeper CAP-079 · multi-fase invertido (formación primero) y la objeción de costos como slide

Capacitación In-Company para **Beeper** (delivery B2C desde 2020, **5 personas sostienen toda la operatividad**, sin departamento de tecnología, procesos 100% manuales). Clon de `diram/` (multi-fase canónico más reciente), **16 slides** (Diram tiene 14: +2 por tener 4 sesiones en vez de 2).

- **El multi-fase se puede invertir.** En Diram/Pilotes la Fase 1 es un *diagnóstico* y la Fase 2 la formación. En Beeper es al revés: **Fase 1 = formación** (Intezia Fundamentals con casos ajustados), **Fase 2 = agentes**. El `rmx-journey` y el Mapa de calor **aguantan la inversión sin tocar CSS**: el Mapa de automatización pasa a ser el entregable *de dentro* de la Fase 1, y las 2 rutas del fork agrupan las 4 sesiones en bloques (nodos `1·2` / `3·4`). La estructura canónica es más reusable de lo que sugiere su narrativa de origen.
- **La objeción comercial se responde en una fila del Mapa de calor, no se esquiva.** El cliente usa Claude Pro ($20/mes) personal y teme quemar créditos en un canal 24/7. **Tiene razón**, así que la fila lo declara con badge **«Fuera de alcance»** («Sostener ese canal sobre el plan personal de 20 $ al mes» · Riesgo Alto · «la preocupación de Beeper es correcta»). Mismo movimiento que el caso #4 de Diram: **darle la razón primero es lo que compra autoridad** para vender la arquitectura correcta (integración de pago por uso) en la fila de arriba.
- **§4.9 · la heterogeneidad del estudio ES el argumento de venta.** Brynjolfsson, Li y Raymond (NBER 31161, 2023) miden **5.179 agentes de atención al cliente**: +14% promedio, **+34% en novatos**, «impacto mínimo» en expertos. Beeper declara nivel *principiantes* en su ficha y su dolor #4 es atención 24/7: el estudio mide **literalmente su población y su tarea**. Gauge con Noy y Zhang (Science, 2023, 453 profesionales): −40% tiempo, +18% calidad. **La barra de «expertos» no lleva cifra** (el paper dice «minimal impact» sin darla): `bar-val` = «Efecto mínimo», ancho 4% cualitativo, declarado en un comentario del HTML. Nueva clase `.bar-min` en `overrides.css` (saca el texto al track, hermana de `.bar-neg` de Diram).
- **§4.12 cazado en revisión manual, no por script**: `rmx-ethics-tag` decía «Metodología ABR» y ABR solo se expande en la slide 10. Cura §4.12.3: **quitar la sigla** («Aprendizaje Basado en Retos · Nivelar antes de automatizar»), no forzar la glosa en un tag sin espacio. Diram arrastra el mismo defecto sin corregir.
- **El gap vertical de `.s-schedule` sin `.timebar` es canónico**, no un defecto: Diram entregado lo tiene idéntico. Verificado comparando PDFs antes de «arreglarlo». Útil para no romper el canónico persiguiendo un falso positivo visual.

## 2026-07-16 — [bug] `<strong>` suelto dentro de un `<li>` flex rompe el párrafo

`.s-pain ol li` y `.s-goals .specifics ol li` son `display: flex`. Un `<strong>` puesto directo en el `li` **se vuelve un ítem flex hermano del texto**: las palabras se separan en columnas y el punto sale destrozado (se vio en Ailyn Gruszka CAP-070, «Unificar los **Excel de nóminas** de varias organizaciones» renderizó como texto partido y desalineado).

- **Regla**: en esos `li`, el contenido con negrita va **envuelto en un `<span>`** — `<li><span>…<strong>…</strong>…</span></li>`. La canónica ya lo hacía en el objetivo 2 de `.s-goals`; era un patrón sin escribir.
- **Trampa**: §4.8 pide resaltar palabras clave en `<li>`, así que el choque aparece cada vez que se añade negrita a un diagnóstico u objetivo nuevo.
- **El detector de overflow NO lo caza** (nada se sale de la caja, solo se ve mal). Lo caza la revisión visual del PDF (§4.10.1).

## 2026-07-16 — [bug] El detector de overflow NO ve el texto de los AcroForms

`verificar-overflow.js` renderiza el **HTML**, pero los campos `Entregables` / `Acreditacion` van **vacíos en el HTML** (§4.14): su texto vive en el `/V` + `/AP` horneado del PDF. Resultado: **el detector da 0 desbordes y aun así el PDF entregable sale con el texto recortado a media palabra.** Caso base: Diram CAP-078, `Entregables` con 7 ítems largos se cortó en «Workbook digital…» y el verificador dijo OK.

- **Capacidad real de la caja `Entregables`**: `/Rect (438, 338, 596, 455)` = 158×117 pt → **~11 líneas visuales a 10 pt**, ~27–31 chars por línea. Un ítem de 70 chars ocupa 3 líneas, no 1.
- **Regla**: al escribir `acroforms.json`, contar **líneas envueltas**, no ítems. 4 destacados de una línea + los 3 de `ENTREGABLES_DEFAULT` ≈ 8–9 líneas = seguro.
- **Único control que lo caza**: la revisión visual del PDF (§4.10.1). Es la prueba de que ese paso no es opcional aunque el script termine en verde.

## 2026-07-16 — [bug] `.bar-val` se desborda cuando la barra de Impacto es corta

En `.s-impact`, `.bar-val` es `position:absolute; right:10px` **dentro de `.bar-fill`**: si el texto es más ancho que la barra, se sale y **colisiona con la fila de abajo**. Con `--w:19%` un valor como «19% más lentos» rompe el panel. `.bar-track` no tiene `overflow:hidden`, así que no se recorta: se solapa.

- **Regla**: el `bar-val` lleva **solo la cifra** («+55,8%», «−19%»); el qualifier va en el `.bar-label`.
- Para barras muy cortas, sacar el valor al track con `left: calc(100% + 10px)` (el track es oscuro, el naranja de marca se lee). Ver `clientes/propuestas/diram/overrides.css`.

## 2026-07-16 — [cliente:diram] Diram CAP-078 · reencuadre «IA que dibuja» → «IA que programa», y honestidad como estrategia

Capacitación In-Company para **7 ingenieros eléctricos (no programadores)** de Diram (México, calidad de energía, proyectos EPC). El cliente pidió «una herramienta que dibuje» y **ya se quemó**: probó claude.ai en el navegador y falló, porque un LLM no genera DWG (binario, propietario, cerrado). **Tiene razón en el hecho y se equivoca en la conclusión**: la vía es que la IA escriba el **código** (Python/ezdxf, AutoLISP) y que AutoCAD produzca el archivo.

- **Estructura multi-fase** (clon de `pilotes-perforados`): Fase 1 auditoría técnica cotizada (auditar DWG reales + sesión con TI) · Fase 2 formación abierta. El levantamiento lo exigía: sin abrir un archivo, la viabilidad de 2 de los 4 casos es especulación.
- **El Mapa de calor se usó como slide de honestidad**: las filas declaran `DWG Compare` y `DATAEXTRACTION` («Ya lo pagan») como solución **sin IA**, y el caso #4 va con badge **«Fuera de alcance»** dándole la razón al cliente. Decirlo nosotros primero es lo que recupera la autoridad técnica.
- **Impacto (§4.9) sin extrapolar**: no existe estudio que mida IA en unifilares o CAD. Se citaron estudios de **generación de código**, que es lo que el programa enseña, **incluido el resultado negativo de METR** (expertos 19% más lentos creyendo ir 20% más rápido) como argumento de por qué se capacita con método. Un dato en contra, bien usado, vende más que tres a favor.
- §4.11 aplicado: Diram es Microsoft-first y TI es «medio paranoico»; el deck **nunca** dice que migran, solo que la arquitectura se apoya en «el entorno Azure que ya usan».

## 2026-06-18 — [cliente:petroval] Petroval CAP-064 · Fundamentals Claude-forward para área administrativa desde cero

Capacitación In-Company «Fundamentos de IA» para 7 personas del área administrativa de Petroval que **parten de cero** (sin licencias ni formación) pero **usan Excel intensivamente**. Decisión del usuario: **centrar el programa en Claude** (no multi-herramienta balanceado como Fivenca) por ser lo que más transforma el trabajo administrativo sin curva técnica. **Excel = puerta de entrada concreta.** 4 mód / 8h / 2 ses. de 4h (subido de las 6h de Fivenca para dar aire a la práctica). Estructura: I Fundamentos+cultura · II Claude copiloto (Proyectos, análisis de documentos) · III Datos de Excel con IA (análisis, gráficos, dashboards) · IV Informes, presentaciones y diseño. **Clon de `fivenca-fundamentos-ia` (CAP-061)** = el analog Fundamentals canónico; re-anclado Claude-forward. Equipo Education, asesora María Iribarren, modalidad sin afirmar. Impacto sin recifrar (§4.9). [[project_petroval_cap064]]

## 2026-06-18 — [arquitectura] Estado de reposo = «Enviada» (terminado = enviado); «En corrección» para reenvíos

El usuario aclaró su flujo real: **en cuanto una propuesta queda lista, la envía al cliente ese mismo instante** — no existe limbo «generada pero sin enviar». El único hueco lo abre una corrección: vuelve a revisión y se reenvía apenas se cierra. **Cambio al modelo de estados (§4.19):** el escalón «Entregada» se elimina del flujo de reposo → `estampar-entrega.py` ahora pasa **Borrador (o En corrección) → Enviada** al generar (antes Borrador→Entregada); append-only protege solo el **resultado de venta** (Aprobada/Perdida) + la `fecha_entrega` ya puesta. Nuevo modelo: **Borrador → Enviada → Aprobada/Perdida**, con **En corrección** como desvío lateral que el usuario marca a mano cuando una propuesta vuelve. **«Entregada» queda como valor legacy tolerado** (≈ Enviada). **Migrados los 18 `meta.json`** «Entregada»→«Enviada» (todas fueron enviadas; el outcome lo marca el usuario). `indexar.py` surfacea «En corrección» en su propia sección (cotización en pausa, fuera de la ventana de 30 días). Verificado: estampador correcto en los 3 casos + append-only intacto; índice → «Pipeline: Enviada: 18». [[project_idia_columna_vertebral_relacional]]

## 2026-06-17 — [arquitectura] Columna vertebral relacional `clientes/INDEX.{json,md}` (sync) + IDIA en conversación

El usuario pidió que el sistema funcione **como un OS** con **base de conocimientos relacional**, eligiendo backend **en archivos (sin nube)**, primer paso **columna vertebral + sync**, y nombre **IDIA** (cambio del depto. de Educación) **solo en conversación, sin tocar archivos de identidad aún**. **Construido:** `scripts/indexar.py` recorre los `meta.json` (§4.19, fuente fechada) y los enlaza en un modelo relacional Propuestas↔Clientes↔Dashboards → escribe `clientes/INDEX.json` (máquina) + `clientes/INDEX.md` (vista legible: pipeline por estado/división, **cotizaciones en su ventana de 30 días** §3 como señal de OS, clientes recurrentes, y las 46 carpetas **a oscuras** listadas como *pendiente backfill*, no escondidas). División = best-effort desde `brief.md` (respaldo: ruta del logo), «?» si no hay señal — **no inventa** (§4.9). **Sync** enganchado en `generar-pdf.sh` tras `estampar-entrega.py`: cada entrega reindexa sola (no bloquea si falla). Estado real revelado: **18/64 registradas, las 18 en «Entregada»** (pipeline de ventas Enviada/Aprobada/Perdida **sin rastrear**), 46 sin `meta.json`. **Decisiones del usuario pendientes** (ofrecidas, no ejecutadas): backfill de las 46 · pipeline de ventas vivo · automatizaciones n8n/hooks · alcance del rename IDIA. [[project_idia_columna_vertebral_relacional]]

## 2026-06-17 — [preferencia] Crear slides/componentes nuevos brandeados a la medida = valor (sin romper lo canónico)

El usuario elogió explícitamente el patrón de **diseñar componentes nuevos a la medida** (`.rmx-band` timeline secuencial en el re-enfoque de Laboratorios Farma; antes `s-graph` grafo Obsidian en CAP-060, `s-demo` stepper mes a mes en fivenca-acompanamiento) en vez de recombinar mecánicamente o forzar el contenido en un molde que no le queda: *«no rompes el diseño estandarizado, sino que aportas valor creando algo nuevo y sumándolo a lo ya conocido»*. **Regla:** cuando el caso lo justifique, crea el componente nuevo **respetando** estructura canónica, paleta §4.1 y tokens de marca (`--gradient-warm`/`--yellow`/`--orange`/`--black`/fonts), con su CSS en `overrides.css` (selectores propios, sin pisar el base) y certificado con `verificar-overflow.js` + revisión visual. Suma, no reemplaces; si el contenido entra bien en una slide canónica, úsala. [[feedback_slides_a_medida_brandeadas]]

## 2026-06-17 — [cliente:laboratorios-farma] Re-enfoque de las 3 fases por feedback de ventas + mapa de proyecto secuencial (`rmx-band`)

Ventas devolvió la propuesta CAP-049 por **no ser fiel al requerimiento conversado**: la estructura de 3 fases se reordenó. **Antes** (Formación por competencias → Gobernanza/AUP → Medición de ROI). **Ahora**: **Fase 1 Fundamentos** (productividad y efectividad, = lo que ya estaba) → **Fase 2 Especialización por áreas** (capacidades transversales: datos/análisis · contenido/comunicación · procesos/documentación, cada una con **proyecto por área**) → **Fase 3 Capacidad propia** (automatización y agentes con el equipo de TI · **Centro de Excelencia de IA** · gobernanza y políticas). Decisión clave: la **medición de ROI no se elimina** (era el pilar #1 de la cuenta), se **absorbe dentro del Centro de Excelencia** (F3, módulo II). Stack de agentes/automatización **multi-herramienta** (Copilot Studio + Power Automate dentro del entorno Microsoft, n8n/Claude donde aporten más valor; §4.11: «dentro de su entorno», no migración). **Aprendizaje reusable de diseño:** cuando un deck multi-fase pasa de **paralelo** (F1 origen → bifurcación → F2‖F3 → convergencia → ★, el `rmx-journey` de Damasco) a **secuencial** (F1→F2→F3→★), el diagrama de fases debe **rehacerse como timeline vertical** (nuevas clases `.rmx-band` en `overrides.css`: 3 bandas con riel de gradiente + nodo F#, head tag/name/meta y 3 facetas horizontales, + ribbon ★ con tag «cotización única»); el fork/merge ya no representa la realidad. **Dos defectos §4.10 cazados solo en revisión visual** (el detector no los caza): (1) **Entregables AcroForm clipaba** con 8 ítems que envolvían a ~13 líneas → cura a **8 líneas de un renglón** (≤ ~30 chars; refuerza [[project_entregables_lineas_cortas]] y el caso fivenca-acompanamiento); (2) el `block-value` de **Duración** a 3 líneas **solapaba** el label «Programa» de la slide económica → acortar a ≤ 2 líneas. Detalle en `clientes/propuestas/laboratorios-farma/brief.md` (sección Re-enfoque). [[project_laboratorios_farma_cap049]]

## 2026-06-17 — [cliente:fivenca-acompanamiento] Nuevo formato «acompañamiento continuo» (CAP-062) · 3 meses, 4 h/semana, sobre los proyectos del cliente

Primer deck de **acompañamiento continuo** (no una capacitación de currículo cerrado): Intezia **guía** a un grupo selecto de Fivenca durante **3 meses, 4 h/semana (2 sesiones de 2 h, ~24 sesiones)** para que **ellos** construyan, automaticen y optimicen sus **proyectos reales** hasta dar resultados; se reevalúa al cierre. **4ª carpeta Fivenca**, clon de `fivenca-fundamentos-ia` (linaje cumbre→anabella, ya anclado a Fivenca: sector, estudios de impacto, marco sin-Copilot). **Modelado sobre la canónica mono-fase**, sin pilotes (memoria multifase-currículo): la slide de **Programa (`s-program`) se reusa como las 3 fases mensuales** (3 cards I/II/III «Diagnóstico y nivelación · Construcción guiada · Optimización y resultados»; cada `.obj` cierra con «Resultado: …»; cifras en el título, no en la `.meta`). La slide de **cronograma (`s-schedule`) se reconvierte en «una semana tipo»**: `timebar` de **2 segmentos 50/50** (Sesión 1 Taller aplicado · Sesión 2 Revisión y optimización), `ruta-node` con glifo **↻** + step «Ciclo semanal · se repite durante los 3 meses». **Metodología ABR re-acuñada al diferenciador**: «Acompañamiento, no entrega» (el resultado y la capacidad quedan en el cliente, no en Intezia) · «Sobre proyectos reales» · «Revisión y optimización continua». Eje **Claude protagonista + automatización (n8n)**, ecosistema-agnóstico (§4.11: el grupo selecto **ya maneja Claude** y lo profundiza; no es adopción org-wide ni migración de stack). Grupo **sin nº ni áreas definidas** → copy genérico «tu proyecto / el grupo selecto». Dupla **Andrés Fornerino + Isaac** en Beneficios (como el express), **María Iribarren** en el cierre. Precio: slide estándar `s-price`, Duración «3 meses · 4 h por semana», comercial vacío para ventas; reevaluación trimestral va en el copy (Fase 3/metodología), no en campos. **Slides «demo mes a mes» (`s-demo`, slides 5-7, a pedido del usuario):** 3 slides que demuestran la dinámica concreta de cada mes (como ritmo semanal pero por mes) para que el cliente la visualice; maqueta propia en `overrides.css` (stepper de meses `is-active`/`is-done` + flujo «Qué traes → Qué hacemos juntos → Con qué sales», 3ª tarjeta = resultado en amarillo + franja «Al cierre del mes»). **Dinámica genérica, sin proyecto-ejemplo** (aún no se conocen sus proyectos). Estáticas, sin AcroForms; el `agregar-campo-precio.py` ubica los campos **por contenido**, así que insertar slides NO rompe los AcroForms (Beneficios/Económica/Pasos se re-detectan en su nueva página). 14 slides. **Frases viajeras re-acuñadas** (Objetivos «A dónde llevamos…» → «Autonomía real, en 3 meses.»; Impacto «La evidencia no deja lugar a dudas» → «Usar IA no es lo mismo que dar resultados.»; metodología «se aplica al día siguiente» fuera). **Trampa §4.10 cazada en revisión visual:** la caja AcroForm de **Entregables clipa el contenido** y `verificar-overflow.js` **no lo caza** (el texto vive en el `/V` del PDF, no en el HTML) → 7 entregables largos = ~14 líneas visuales > ~10 que caben; cura = entregables a **líneas de un renglón** (≤ ~28 chars). Deriva [[project_fivenca_acompanamiento_cap062]].

## 2026-06-16 — [cliente:clon-digital-claude] Deck genérico de catálogo «Crea tu Clon Digital con Claude» (CAP-060) + slide a la medida `s-graph` (grafo de Obsidian)

Primer deck **genérico de catálogo** (sin cliente, sin facilitador con nombre, sin asesora): se vende el mismo a varios públicos de perfil no definido. Clonado de `skalto` (mismo eje), genericizado: portada con descriptor neutro («Capacitación · 6 horas») en vez de nombre de cliente, footers `Intezia · Propuesta`, **cierre sin línea de asesora** (solo datos institucionales). Código **CAP-060** y rótulo «Capacitación» (el usuario la llama capacitación; CAP- = Capacitación In-Company). **Nueva slide a la medida `s-graph`** (slide 05, eje «04 · Tu segundo cerebro»): grafo relacional de **Obsidian** en `overrides.css` — slide oscura, nodo central «Tu clon» con resplandor + 6 categorías + notas-hoja, **dibujado con SVG `<line>` (aristas) + `<span>` absolutos posicionados por su centro** (left/top px = unidades del viewBox 520×540, `translate(-50%,-50%)`); el detector de overflow lo cubre igual que a cualquier slide. Obsidian además tejido en el currículo (Mód II «conocimiento y grafo»; Mód III «Conecta Obsidian al clon» vía MCP). Aprendizaje de overflow: alargar el `.obj` de un módulo de `s-program` con 6 temas desborda +19px → mantener `.obj` ≤ ~95 chars (la cura es el contenido, §4.10). `.hl` de marca = **caja amarilla + texto negro con padding** (igual que s-impact/s-cover), NO texto con degradado (`background-clip:text` quedó a medias en el render). Deriva [[project_clon_digital_claude_cap060]].

## 2026-06-16 — [cliente:apb-group-rh] Segundo Dashboard Edu-Trace del mismo cliente · departamento RRHH (N=8, Índice 95)

**APB Group** ya tenía un dashboard (`apb-group`, Tecnología/n8n, N=11). Ahora cerró su capacitación de **«IA para la Eficiencia en RRHH»** (Gemini aplicado a tareas administrativas y de talento) y subió su `encuesta.csv` de cierre. **Un mismo cliente puede tener varios dashboards Edu-Trace, uno por capacitación/departamento**: slug con sufijo (`apb-group-rh`) para no colisionar con la carpeta existente. Clonado del piloto **chart-forward** (`tu-herraje`: radar de ejes + donut rings de retención + donut de composición), **solo salida cliente** (sin interno, §11 desde 2026-06-10). N=8 (Gestión Humana 5 · Tecnología 2 · ITS 1). Resultados: **Índice 95/100, retención medida 100%, 5/5 estrellas**, salto percibido +1.3. **Bloque C de selección con los 8 idénticos y correctos** en las 3 preguntas → 100%. Clave deducida **por lógica pedagógica, no por repetición** (§4.18): objetivo = automatizar lo administrativo para liberar tiempo estratégico · prompt = rol/contexto/formato · principio = supervisión humana + ética; las tres son la respuesta textualmente correcta de una formación RRHH, así que el 100% es legítimo (no un acierto colectivo falso). **Honestidad de muestra (§4.17):** solo Gestión Humana (n=5) se destaca con su índice (94); Tecnología (n=2) e ITS (n=1) se marcan **referenciales**, no se rankean. Donut de composición de 3 segmentos (clases `seg-gh`/`seg-tec`/`seg-its`, circunferencia 490.09: 306.3/122.5/61.3 con offsets acumulados). Verificador OK: overflow 0, PII 0 (cédula/correo nunca en JSON ni HTML), em-dash 0, cohort 0; 10 slides revisadas a ojo. Deriva [[project_apb_group_rh_dashboard]] · piloto [[project_tu_herraje_dashboard]].

## 2026-06-12 — [bug] El badge `.rmx-badge` (slide de fases) tiene ancho acotado y el detector NO lo caza

En Bit Honor CAP-054 puse `<span class="rmx-badge">Cotizado ahora · 18 h · 15 personas</span>` y «PERSONAS» se salía del pill: el `.rmx-badge` del journey (`s-roadmap`, clon cumbre/damasco) está dimensionado para un texto corto tipo «Cotizado ahora · 18 h». **`verificar-overflow.js` dio OK** (el texto desborda el borde visual del pill pero queda dentro de los límites de la slide), así que el corte solo se ve a ojo en el PDF. **Reglas:** (1) el `rmx-badge` se mantiene ultra-corto (≤ ~22 chars); el total de participantes va en las tarjetas de ruta (5 + 10 personas), no en el badge. (2) Revisar SIEMPRE a ojo la slide de fases aunque el detector pase: pills, nodos y chips de ese diagrama pueden desbordar su caja sin salirse de la slide. Caso base: 2026-06-12 Bit Honor (slide 03).

## 2026-06-12 — [arquitectura] Registro fechado de entregas (`meta.json` por carpeta + hook en `generar-pdf.sh`)

Antes no había fuente determinista para «qué propuestas se entregaron en tal semana»: 60 carpetas en `clientes/propuestas/` sin fecha de entrega ni estado (solo 8 tenían `acroforms.json`, que guarda contenido, no metadata). Adivinarlo por mtime o git omite entregas reales e incluye ruido. **Solución de 3 piezas:** (1) un **`meta.json` por carpeta** con `{codigo, cliente, tipo, eje, estado, fecha_entrega}`; estados `Borrador → Entregada → Enviada → Aprobada / Perdida`; nace en `Borrador`/`null`. (2) **Hook en `generar-pdf.sh`** → llama a `scripts/estampar-entrega.py`: como toda entrega pasa por ese script, al generar el PDF estampa `fecha_entrega` (si vacía) y sube `Borrador→Entregada`; **append-only**, nunca pisa estado manual (`Enviada/Aprobada/Perdida`) ni fecha ya puesta; sin `meta.json` imprime **advertencia visible** (no falla en silencio). (3) Regla **§4.19** en CLAUDE.md + puntero en §6 Paso 3 + nota de **resetear `meta.json` al clonar** (`cp -r` arrastra el del origen). **Backfill:** creados 13 `meta.json` (`estado: Entregada`) para las entregas del 5–11 jun (crediya, intezia-ventas-claude, colchones-regal, ninja-park, venemergencia, anabella, laboratorios-farma, corporacion-bel, joalca, patricia, skalto) + meru/bit-honor (12 jun, hoy); las ~52 legacy no se backfillean. Probado end-to-end con Chrome: Borrador→Entregada+fecha en run nuevo, Aprobada sin cambios al regenerar. Consulta: `find clientes/propuestas -name meta.json` + filtrar `fecha_entrega`.

## 2026-06-12 — [cliente:meru] Capacitación In-Company CAP-056 «Claude de la A a la Z» · 6 módulos/12h, setup técnico Venezuela

**Meru** (contacto Loredana): alianza de **4 mujeres profesionales independientes** (distintas empresas/áreas, admin, 30-45, principiantes pragmáticas) que **ya pagan Claude Pro** y lo subutilizan. Clon de **crediya** (mismo eje Claude productividad/automatización, misma asesora María). Decisión del usuario: **6 sesiones/12h (6 módulos)** en vez de 5/10h, con un **módulo I dedicado al setup técnico de Venezuela** (acceso con VPN, app de escritorio, gestión de tokens/«barra de consumo») porque la fricción técnica es parte explícita del dolor. Ruta de 6 nodos (16.6/33.3/50/66.6/83.3/100%), 16 slides. **El override de programa de crediya ya cubre 6 módulos**: la regla `:has(.module:nth-child(5)):not(:has(:nth-child(7)))` aplica a 5 **y** 6 (grid 3×2), sin tocar CSS. Facilitador = **Equipo Education** genérico (avatar ED). Entregables a líneas cortas (7): repositorio de prompts maestros + plantillas por área + entorno Claude resuelto (VPN/app) + plan 30 días + workbook + encuesta + certificado. Modalidad **sin afirmar** («sesión en vivo»). **Trampa §4.9 cazada en revisión visual**: al adaptar la slide de Impacto cambié la barra central a «Tareas de redacción +40%» (cifra inventada, sin respaldo de las fuentes citadas) → **revertida** a la original vetada «Desarrollo de software +26%». Lección: las barras de Impacto son un set coherente con su fuente; no relabelar/recifrar una sola sin fuente nueva. Verificador OK + revisión visual slide por slide (cero overflow). **Ajuste posterior (mismo día, instrucción del usuario):** toda capacitación de Claude debe incluir **capacidades nativas como fundamento**, no solo prompting: (1) **qué modelo usar y cuándo** (Opus/Sonnet/Haiku) + **optimizar tokens** → reconvertí el Módulo II en «Fundamentos y modelos de Claude» (2.2 Opus/Sonnet/Haiku · 2.3 Optimizar tus tokens), y moví la privacidad a 3.3 y la interfaz a 1.3; (2) **Skills, plugins y conectores (MCP)** → el Módulo V pasó de «Projects: tu asistente adoctrinado» a «Projects, Skills y conectores» (5.2 Skills y plugins · 5.3 Conectores/MCP). MCP glosado en la slide de sesión (chip «Conectores (MCP)» + recurso «Conectores (Model Context Protocol, MCP)»); en la slide de Programa se evita la sigla cruda (5.3 «Conectores a tu suite») porque el chip compacto no admite glosa (§4.12.3). Refuerza [[feedback_claude_training_capacidades_actuales]]: los 6 módulos caben sin agregar uno (redistribución de temas).

## 2026-06-11 — [cliente:patricia] Capacitación express «Claude de principio a fin» · sesión única 2 h, SIN código

**Patricia** (trabaja en marketing pero quiere **Claude general**, no marketing): capacitación 1 a 1 **presencial de 2 horas** para recorrer la mayor cantidad de temas con **ejemplos en vivo** y que crezca por su cuenta. Marketing solo como guiño, no foco. Clon de **anabella** (capacitación 1-a-1 moderna con `acroforms.json`), reducido a **11 slides** (1 sola sesión = 1 slide de cronograma vs. 4): los 4 bloques (I Claude desde cero · II Crea en vivo · III Claude conectado · IV Lleva Claude más lejos) se recorren en la misma sesión; el cronograma usa 1 nodo de ruta al 100% y timebar de 4 segmentos (35/30/30/25). Tres decisiones del usuario: (1) **sin código** → quité el `span.codigo` de la portada (el PDF toma solo el título, "Claude, de principio a fin.pdf") y la Acreditación va **sin `[CÓDIGO]`** («Programa registrado en INTEZIA Education.»); (2) **facilitador = Isaac**, equipo de 1 persona; (3) **sin asesora de ventas** → fuera el segundo `.person` y la línea de asesora del cierre (queda Facilitador + Empresa). **Trampa cazada**: cambié el h2 de Beneficios a «Lo que te llevas» y `agregar-campo-precio.py` **no creó** Entregables/Acreditación porque busca el marker literal **«Lo que se llevan»** (con `requires:["Entregables"]`). Ese h2 debe quedar **literal** o los campos no nacen. MCP glosado en objetivos («conectores (MCP, Model Context Protocol)») y en lenguaje natural en el chip apretado del programa (§4.12.3). Impacto reusa fuentes reales del canónico (Stanford HAI 2026 · McKinsey 2025 · Anthropic Economic Index 2025), hook sin ancla de cliente. Verificador OK + 11 slides revisadas a ojo (cero overflow). Precio: slide presente, campos vacíos para ventas.

## 2026-06-11 — [cliente:corporacion-bel] Capacitación «Liderazgo Aumentado con IA» (CAP-055) · multi-herramienta sobre stack del cliente

**Corporación Bel**: 30 líderes y gerencia de primera línea, IA dispersa, quieren algo **práctico** (ya conocen lo básico). Eje resuelto contra la ficha, no contra la pregunta inicial: la ficha marca stack **Google + Microsoft** (Claude NO marcado en «ecosistema preferido»), así que el eje quedó **multi-herramienta sobre lo que ya tienen** (Gemini + Copilot) con **Claude como sparring estratégico** (complemento recomendado, nunca migración §4.11). Cuando la ficha contradice una respuesta previa del usuario sobre el eje, **prevalece la ficha y se confirma**. Clon **cumbre-andina** (13 slides, mono-fase), 3 módulos / 6 h (3 sesiones de 2 h): I Productividad en tu día a día · II Decidir mejor con IA · III **Efecto cascada** (diagnóstico de oportunidades por área → mapa de priorización → a quién capacitar después). Dos pedidos explícitos del cliente codificados en el deck: (1) **diagnóstico previo de nivel** = Paso 01 de «Cómo arrancamos» (formulario + kick-off entrevista, personaliza), y (2) **efecto cascada** = objetivo específico 3 + Módulo III + entregables (mapa de priorización + informe de desempeño). Modalidad **híbrida confirmada en ficha** → sí se afirma. Facilitación **Equipo Education**, asesora **Flavia Martínez** (`+58 414 5756615 · fmartinez@intezia.com`). Impacto con fuentes reales nuevas (Copilot 7.000 empleados 2025 · Generative AI at Work/NBER 2025 · McKinsey 2025 · EY); barra angosta +14% con `bar-fill--out`. Verificador OK + 13 slides revisadas a ojo.

## 2026-06-11 — [cliente:skalto] Taller «Crea tu Clon Digital con Claude» (TA-026) · producto de alianza

Alianza estratégica **Intezia + Skalto** (canal de referidos en Miami; referente: Gabriela, CEO de Skalto). Taller mono-fase **productizado**: Gabriela lo prueba sin costo y luego lo ofrece a sus referidos, incluso a grupos grandes (ej. 30 personas), por eso debe quedar **autónomo y replicable**, no hiper-personalizado. Clon de **cumbre-andina** (13 slides, mono-fase), 3 módulos / 6 h (3 sesiones de 2 h): I Fundamentos del clon (Claude + prompting) · II El cerebro (Projects + conocimiento + Skills + Claude Design) · III En acción (Conectores/Plugins/MCP + Cowork + automatización + uso seguro). Eje = **clon digital** (segundo cerebro/agente) construido con herramientas accesibles de Claude (no Claude Code terminal, que es lo técnico de la Fase 2 de Venemergencia; aquí se reencuadra a Projects/Skills para audiencia de negocio). Facilitación **Equipo INTEZIA Education** (sin nombre, replicable), asesora **Isabella Palazzone**, modalidad **sin afirmar** («sesión en vivo», se cierra en arranque). Deck a nombre de Skalto pero con copy genérico que cualquier empresa referida puede recibir. `acroforms.json` estándar; impacto reusa fuentes reales del canónico (Stanford HAI 2026 · McKinsey 2025 · Anthropic Economic Index 2025). Overflow s-program: 7 topics + h3/obj largos desbordaban +14px → bajar a **6 topics** por módulo + acortar títulos/obj (mismo patrón que cumbre). Verificador OK + 8 slides revisadas a ojo.

## 2026-06-10 — [cliente:joalca] Capacitación Gemini avanzado + Google Antigravity (CAP-053)

Representaciones Joalca (ficha Google Forms + correo de Flavia Martínez): gerentes y asistentes de Junta Directiva (15-20), manejan **Gemini básico**, quieren **dominar Google Antigravity** y salir con un proyecto. Enfoque acordado: profundizar lo que no conocen de Gemini (Gems, Deep Research, NotebookLM, Workspace) + grueso en **Antigravity con prototipo departamental**. Clon de **cumbre** (Capacitación mono-fase), 6 módulos / 6 sesiones × 2h presencial = 16 slides, modo compacto s-program 5-6 vía `overrides.css` (patrón sfic/corpoez). Facilitación = **Equipo Education** (sin nombre individual), asesora Flavia Martínez. **Encuadre honesto de Antigravity** (es plataforma agéntica de *desarrollo* sobre Gemini 3 Pro, pero audiencia no técnica): se vende como «dirigir agentes en lenguaje natural para prototipar herramientas internas SIN código; de la idea al prototipo, a producción con tu equipo técnico» — no se promete software en producción ni se afirma adopción previa. Impacto con datos reales citados (BCG/Harvard n=758 +25%/+40% · Forrester TEI Workspace +30% · Google Cloud ROI of AI 2025: 52% usa agentes / 74% ROI año 1). Verificador + 8 páginas revisadas a ojo: cero overflow. Pendiente: correo/teléfono directos de Flavia para el cierre (hoy `info@intezia.com`).

## 2026-06-10 — [cliente:laboratorios-farma][arquitectura] Plan integral 3 fases (formar/gobernar/medir)

Capacitación masiva sin ficha ni minuta, solo contexto de ventas (pilares: ROI post-capacitación + refuerzo, gobernanza estilo Eurobuilding, personalización metódica con proyecto final por módulo). **Arquitectura reutilizable de «plan integral»**: clon de cumbre (multi-fase tipo currículo de formación, NO pilotes) con 3 slides `s-program` de 3 cards para las fases (F1 Formación por competencias + 3 `s-schedule` con «Proyecto: …» por sesión · F2 Gobernanza: AUP/comité-roles/zona-no-uso · F3 ROI: línea base-KPIs/30-60-90 días/refuerzo). 16 slides, cero CSS custom, cero overflow. Eje **Copilot + multi-herramienta** (M365): Copilot columna vertebral, las demás como «apoyo cuando aportan más valor». **Bug de slide económica**: el `block-value` de Duración solo admite ~2 líneas (~85 chars); más largo se solapa con el eyebrow «Programa» y el detector de overflow NO lo caza (posición absoluta) → revisar slide 14 a ojo. **Código CAP-049** (se había usado CAP-053 por error; corregido a mitad de proyecto en todo el material y renombrado el PDF).

**Iteración con feedback del usuario (mismo día):** (1) **«cohorts» prohibido** → «grupos» (anglicismo, §4.4) — ver [[feedback_no_usar_cohorts_anglicismo]]. (2) Copilot sigue siendo la IA generativa **principal** (el usuario dijo «Claude» por error y corrigió); en Fase 1 se abre el repertorio con **creación visual con IA + notas de reunión (Fathom/Fireflies)** como apoyo. (3) **Slide de esferas obligatoria en toda propuesta por fases**: se agregó la slide `s-roadmap` (rmx, esferas de Damasco) como overview de fases — proyecta el WOW (F1 → F2/F3 → ★ organización transformada), reemplaza al mapa de tarjetas s-program. F2/F3 con «duración a coordinar». **BUG corregido** en `plantillas/slides/roadmap.css` (2 errores de sintaxis: `}` suelto + falta cierre de `.rmx-origin-bot`; ahora 64 llaves balanceadas). (4) **«cohort/cohorts» bloqueado** en `verificar-propuesta.sh` (check §4.4, revisa HTML + acroforms*.json) + documentado en CLAUDE.md §4.4. (5) **Desglose por proceso en TODAS las fases**: a petición del usuario, F2 y F3 reciben su propio desglose como la Fase 1 (deck 16→22 slides). Patrón reutilizable para fases sin tiempos: `s-schedule` SIN timebar + `ses-dur`=«A coordinar» + bloque `Procesos` (chips) + línea `En qué consiste` (clase `.ses-desc`, rellena el hueco del timebar y explica el proceso) + 3 columnas «Cómo lo construimos · Qué hace el equipo · Entregable». Convence al cliente de que no compra solo la Fase 1.

## 2026-06-10 — [plantilla][regla] Guía de redacción `plantillas/redaccion.md` (v1.1) — oficio positivo del copy

Auditoría de redacción de las 5 propuestas cerradas (venemergencia, damasco, tu-herraje, crediya, cashea) con subagentes haiku. Hallazgo central: las **frases viajeras** (hooks reciclados entre clientes, ej. «La diferencia no es la herramienta, es saber usarla» vendida a 3 clientes) no vienen de plantillas sino de la clonación — principal fuente del "suena robótico". Nace `plantillas/redaccion.md`: 5 reglas de oro con ejemplos verbatim del corpus ganador (dato operativo observado, cliente tejido en todo el deck, honestidad comercial, ritmo, resultado tangible), tabla viva de frases viajeras prohibidas, y checklist de redacción. **Validada con Isaac vía A/B sobre 3 slides reales**: metodología y módulos aprobados; hook calibrado a "punto medio" — re-acuñar como aforismo corto (≤~15 palabras) con UNA ancla del cliente, nunca estirar a narrativa larga. Decks entregados intactos; aplica a futuro. Pendiente: cablear a CLAUDE.md §5 y chequeo de frases viajeras en verificador.

## 2026-06-10 — [bug][plantilla] Diagnóstico (.s-pain): items centrados se veían caídos → flex-start en _base

El usuario rechazó la alineación del punto 01 del Diagnóstico en Anabella CAP-052: `.s-pain ol li` usaba `align-items: center` y la celda del grid se estira a la fila más alta, así que un item de 2 líneas junto a uno de 3 quedaba centrado (texto caído respecto a su número). **Fix de raíz en `_base/styles.css`**: `align-items: flex-start` + `padding-top: 3px` (compensación óptica con el dígito). Misma familia que `feedback_grid_alineacion_tope` (alinear al tope, nunca centrar, en grids multi-columna). Aplica a todos los clones futuros sin tocar decks entregados.

## 2026-06-10 — [cliente:anabella][scripts] CAP-052 con flujo acroforms.json + título ancla de Beneficios

Primera propuesta nacida con el flujo nuevo (`acroforms.json` + `customize-acroforms.py anabella`, sin script propio). Hallazgo: `generar-pdf.sh` ancla los campos `Entregables`/`Acreditacion` al **h2 literal «Lo que se llevan.»** de la slide de Beneficios; al personalizarlo a «Lo que te llevas.» el generador los omitió en silencio (solo 11 de 13 campos, con un «(omitido)» en el log). El h2 de Beneficios NO se personaliza. Deck: capacitación 1 a 1 híbrida, 4 módulos / 8 h, eje liderazgo + marketing (Google + Claude), sin creación visual.

## 2026-06-10 — [arquitectura][scripts][regla] Flujo acroforms.json + regla de subagentes haiku + fix §4.15 en generar-pdf.md

**Segunda ronda de optimización (mismo día).** (1) **Customize unificado:** `scripts/customize-acroforms.py` potenciado — modo carpeta (`customize-acroforms.py <slug>` localiza el PDF único y lee `acroforms.json` de la propuesta), valores como listas (se unen con `\r`), títulos de pasos a 14 pt + borrado de `/AP` (el estándar de los 14 customize recientes) y aviso de campo no encontrado. **Las propuestas nuevas ya no clonan un `customize-<slug>.py`** (~1k tokens y riesgo de heredar textos de otro cliente): declaran `acroforms.json` (ejemplo en `_base/acroforms.ejemplo.json`); un script propio solo para casos especiales (resize `/Rect`, lógica condicional). Los 41 existentes se conservan y funcionan. `verificar-propuesta.sh` acepta `acroforms*.json` como par válido y aplica el chequeo §4.15 también al JSON; `generar-pdf.sh` sugiere el comando correcto según exista script propio o JSON. Probado en copia (/tmp): 3 modos OK, 8 campos, negrita re-horneada. (2) **Regla en §5:** lecturas masivas (auditorías, comparaciones, inventarios) se delegan a subagentes haiku que devuelven solo el hallazgo; la lectura §4.14 de lo que se va a editar sigue siendo directa. (3) **Bug §4.15 cazado en `plantillas/generar-pdf.md`:** la «pauta estándar de los 3 pasos» aún decía «firmar acuerdo + factura del 50 % de anticipo» — contradicción directa con la regla bloqueante; reescrita a logística (fechas · acceso y logística · arranque). (4) Tabla de 13 campos AcroForm deduplicada: vive solo en `generar-pdf.md` (propuesta-comercial.md apunta). (5) Extracción de bloques del workbook **descartada** a propósito: el `index.html` canónico es fuente de clonado; partirlo en dos archivos añade riesgo estructural por ~1.5k tokens únicos.

## 2026-06-10 — [arquitectura][regla] Optimización de tokens del sistema + propuestas entregadas = inmutables

**Disparador:** auditoría de consumo de tokens (subagentes haiku sobre todo el repo). Hallazgos: la lectura §4.14 costaba 25–28k tokens por modificación (releer el clon canónico completo cada vez), `aprendizajes.md` tenía 60 entradas (3× el límite de ~20) con 27k tokens, CLAUDE.md cargaba ~2k tokens de narrativa histórica por sesión, y 10 fichas de memoria duplicaban reglas §4 ya codificadas. **Cambios:** (1) rotadas 42 entradas de mayo al `aprendizajes-historico.md` (104 KB → 41 KB); (2) **nuevo `plantillas/estructura-canonica.md`**: referencia compacta de cumbre-andina (13 slides) y pilotes-perforados (14 slides) — §4.14.6 ahora apunta ahí y el `index.html` del clon canónico solo se lee ante duda no resuelta; (3) párrafos «Aprendizaje base» de §4.10–§4.15 comprimidos a una línea con puntero al histórico; (4) depuradas 10 memorias redundantes con §4/§6/§10 (índice anotado); (5) eliminado `catalogo-viejo.pdf.pdf` (899 KB de basura en la raíz). **Regla nueva (§6 Paso 0): nunca clonar un deck legacy** (styles.css local copiado, cronograma `.sessions` viejo sin `.ruta`): por ahí se colaban los diseños del pasado (desglose en tabla) a propuestas nuevas. **Directiva del usuario (bloqueante): las propuestas ya producidas NO se modifican** — la optimización aplica solo a futuro; tocar un deck existente (aunque sea para deduplicar CSS o limpiar formato viejo) requiere consultarle antes y solo si genera conflicto activo de diseño. Memoria `feedback_no_tocar_propuestas_entregadas`.

## 2026-06-10 — [arquitectura][regla][scripts] Dashboard Edu-Trace = salida única de cara al cliente (se retira el deck interno)

**Disparador:** el usuario indica que ya no se debe emitir nunca más un dashboard interno además del de cara al cliente: el doble deck encarece y hace menos eficiente el proceso. **Decisión (AskUserQuestion):** se elimina **todo lo interno**, no solo el deck — fuera `index-interno.html`, `_INTERNO · <Cliente>.pdf` y la nota `siguiente-venta.md` (cierre de ciclo). El Bloque E vive solo como «recomendaciones de expansión» de valor en el deck cliente. **Cambios:** (1) `CLAUDE.md §11` (paso 4 un solo deck, paso 6 un solo HTML, paso 7 «cierre de ciclo» eliminado), nota de §11 + §4.16.3 sin «cliente e interno», estructura §7 a `index-cliente.html`; (2) `plantillas/dashboard-edutrace.md` §1 salida única + nota de retiro, §5 tabla sin columna «Cliente vs Interno», §6 «Cierre de ciclo» eliminada (privacidad renumerada §7→§6, referencia cruzada actualizada en §4.16); (3) `plantillas/generar-dashboard.md` §0 estructura, §3/§4/§5 un solo HTML/PDF, §6 eliminada; (4) `scripts/generar-dashboard.sh` sin `HTML_INT`/`PDF_INT` ni render interno. **Retroactividad:** los dashboards internos ya generados se conservan donde estén; la regla aplica solo a futuras generaciones. Memoria `feedback_dashboard_solo_cliente`.

## 2026-06-09 — [cliente:tu-herraje][preferencia] Dashboard Edu-Trace «Tu Herraje» (Marketing/Gemini, N=2) · variante CHART-FORWARD (más gráficos, menos métricas)

**Disparador:** el usuario pide el dashboard de cierre del taller de Tu Herraje y aclara que «el diseño a nivel de información está genial pero queremos **más gráficos y menos métricas**». **Datos:** N=2 (Sandra Esquivel · Marketing, Emily Silva · Diseño gráfico); taller de **marketing de contenidos con IA** (Gemini, buyer persona, ventana de contexto, consistencia de tono). Índice **85/100**, retención objetiva (Bloque C medido) **67%** (4/6: buyer persona 50%, ventana de contexto 50%, tono entre piezas 100%), salto percibido +1.5, Bloque D **todo 5.0**. **Decisiones (AskUserQuestion):** N=2 confirmado (muestra referencial, **sin ranking entre áreas**) · título «Marketing Estratégico y Generativo» (TA-005) · facilitador **Juan Figuera** (metadato) · **sin asesora** en la slide de cierre (se elimina la línea de asesora, queda solo Empresa). **Rediseño chart-forward (clave):** se clona el piloto `apb-group` pero se sustituyen las cajas de número grande por **gráficos SVG/CSS puro** (cero dependencias → render fiable en Chrome headless + pasa `verificar-overflow.js`): slide 03 «Desglose por eje» → **radar de 4 ejes** (en vez de 4 cards de métrica) con leyenda compacta a la derecha; slide 05 «Retención» → **3 donut rings** (50/50/100) en vez de filas de %; slide 06 «Por departamento» → **donut de composición** del grupo (Marketing/Diseño 50/50) en vez de hbars con ranking (n=1 por área no se rankea). Gradiente `url(#warm)` definido una vez en un `<svg>` oculto al abrir `<main>`. **Inteligencia comercial (interno):** Bloque E → Ventas objetivo #1 (TA-008 IA para Ventas) + imagen/video con IA (TA-009 Producción Audiovisual) + sesión de refuerzo de estrategia para subir la retención. **Verificación:** overflow 0 en ambos decks · PII 0 (cédula/correo fuera de JSON y HTML; solo la palabra «cédula» en comentarios §4.16) · sin guion largo en HTML (los `—` viven solo en comentarios CSS) · revisión visual de las 10 slides por imagen (charts renderizan perfecto). **Patrón nuevo:** los dashboards Edu-Trace pasan a **chart-forward** por preferencia del cliente — priorizar radar/donut/barras sobre números grandes; el piloto canónico sigue siendo `apb-group` (metric-heavy) hasta confirmar si se migra el estándar. Memoria `feedback_dashboard_chart_forward` + `project_tu_herraje_dashboard`.

## 2026-06-09 — [cliente:venemergencia][arquitectura][scripts] CAP-047 reenfocado: DOS decks en una carpeta (Fase 1 práctica + Fases 1+2 con clon digital) · multi-deck en scripts

**Disparador:** el usuario pide subir el valor de Venemergencia: (1) Fase 1 más **práctica** (que el directivo salga con **procesos automatizados** desde la F1) sumando **Cowork, Conectores, Plugins, Claude Design** y un toque de Claude Code dentro de la app; (2) **dos propuestas en la misma carpeta** — Deck A solo Fase 1, Deck B Fases 1+2 con la Fase 2 reescrita como **inmersión técnica en Claude Code (terminal/IDE)** donde cada gerente construye su **clon digital** («segundo cerebro» que apoya decisiones y automatiza trabajo). **Decisiones (AskUserQuestion):** cascada como *porqué* pero **F3 retirada** del relato · Fase 1 = **5 módulos/10 h** (mismo tamaño, contenido nuevo: I Fundamentos · II Ecosistema+Claude Design · III Cowork+Skills · IV Conectores/Plugins/MCP/automatización · V Seguridad+cierre cascada) · Fase 2 = **6 sesiones/12 h** (Claude Code a fondo → diseño/construcción del clon → conexión MCP → automatización de decisiones → seguridad/producción) · **mismo CAP-047, dos alcances** (Deck A `CAP-047`, Deck B `CAP-047 · Fases 1+2`). **Arquitectura (clave):** dos HTML en la misma carpeta — `index.html` (Deck A, 16 slides) + `index-completo.html` (Deck B, 22 slides) — con `generar-pdf.sh` y `verificar-propuesta.sh` **generalizados** para aceptar un **2º arg opcional con el nombre del HTML** (`HTML="$DIR/${2:-index.html}"`, aditivo, cero regresión; `verificar-overflow.js` ya aceptaba ruta `.html`). Cada deck su `customize-venemergencia[-completo].py`; los PDFs no colisionan porque el nombre sale de `span.codigo`+`h1`. **Roadmap linealizado:** se quitó la bifurcación F1→F2/F3 del clon BDV; ahora F1 → F2 → ★ con conector `.rmx-link` (barra horizontal) en `overrides.css`; las rutas/fork/merge viejas quedan sin uso. **Bug visual (NO lo caza el detector):** la caja **Entregables del Deck B desbordó** — líneas de Fase 2 largas («Un clon digital funcional en Claude Code.») envolvían a 2 renglones. Fix: acortar cada entregable a **un renglón** en el customize («Clon digital en Claude Code.», «Agente conectado a tus apps.»…). Reconfirma `project_entregables_lineas_cortas`. **Reglas:** §4.12 MCP glosado en cada slide donde aparece · §4.11 el clon **se integra sin cambiar su stack** · §4.15 pasos logísticos. Ambos decks: verificar-propuesta + overflow OK, par PDF-customize corrido, revisión visual por imagen (A: 4/5/9/10/12; B: 4/5/11/14/18). Memoria `project_venemergencia_claude_cascada` actualizada. **Patrón nuevo:** **varios decks por carpeta** = `index.html` canónico + `index-<variante>.html`, scripts con 2º arg HTML, un customize por deck.

## 2026-06-09 — [cliente:ninja-park] TA-025 Ninja Park · Intezia Fundamentals re-enfocado a reportes y datos (clon cumbre, online síncrono, 4 gerentes)

**Disparador:** ficha «Preguntas Clave» (solicitante Flavia Martínez) + contexto de ventas. Ninja Park Barquisimeto (parque de trampolines), gerencia (Gerente General, Sub Gerente, Administradora) que parte de **cero en IA** y arma a mano los reportes mensuales (estadísticas, gráficas, comparación de resultados, métricas, costos y gastos). Ventas pidió tomar **Intezia Fundamentals · IA + Productividad (TA-003)** como base y re-enfocarlo a esos cuellos de botella. **Decisiones del usuario (AskUserQuestion):** facilitador = **Equipo Education sin nombrar** (como la plantilla de catálogo), asesora = **Flavia Martínez** (`fmartinez@intezia.com`, +58 414 5756615, tomado de ubii-pagos), código = **TA-025** (siguiente Taller de la serie TA-, no CAP), **con** slide de precio (campos vacíos). **Construcción:** clon de `cumbre-andina/` (canónico mono-fase, `_base/styles.css`, 13 slides con Impacto). 6 h = 3 sesiones × 2 h → **3 módulos** (uno por sesión), no 5 (evita el problema de compactación 5-6 módulos del `_base`). Eje re-pesado a **Gemini + Google Workspace/Sheets** (ecosistema Google = preferencia explícita de la ficha; Microsoft/Copilot fuera). Módulos: I Fundamentos + primer reporte (RCTF) · II Datos, métricas y gráficas en Sheets (costos/gastos) · III Reportes automatizados (plantilla + Gem) + uso responsable. **§4.9 Impacto** con estudios reales citados verbatim: Noy & Zhang (*Science* 2023: −40% tiempo / +18% calidad en redacción), McKinsey (*The State of AI* 2025: 78% usa IA, 71% IA generativa), St. Louis Fed/RTPS 2025 (2.2 h/sem ahorradas, 1 de 3 usuarios diarios ahorra 4+ h) — verificadas con WebSearch. **§4.11:** el deck se apoya en «el entorno Google que ya conoce» sin afirmar que adoptó Gemini ni que migra. **§4.12:** RCTF glosado (Rol, Contexto, Tarea, Formato) en Objetivos y Programa; en chips se escribe natural. **§4.15:** pasos = logística pura (fechas · acceso de los 4 participantes y agenda · kick-off). **Facilitador sin nombrar:** bloque de equipo usa «Equipo INTEZIA Education» + «Coordinación Intezia» (avatares IE/PM). **Bug visual (revisión slide-por-slide, NO lo caza el detector automático):** la caja **Entregables desbordó** en la 1ª pasada — 7 entregables con frases largas («Asistente de IA para reportes (Gem)», «Workbook digital por participante») envolvían a 2 renglones y la última línea («Certificado de participación INTEZIA») se recortaba abajo. **Fix:** acortar cada entregable a **un renglón** (≤~28 chars) en el customize («Asistente de reportes (Gem)», «Workbook digital», «Certificado INTEZIA»…). Reconfirma `project_entregables_lineas_cortas`: el detector de overflow NO ve el desborde de campos AcroForm rellenados por el customize; solo la revisión visual del PDF. Par PDF-customize corrido, verificar-propuesta OK, 13 slides revisadas a imagen. Memoria nueva: `project_ninja_park_ta025`.

## 2026-06-08 — [cliente:colchones-regal][preferencia] CAP-043 ajustado: COTIZACIÓN ÚNICA de ambas fases + slide de fases estilo s-program (mapa BDV) + Isaac retirado del equipo

**Disparador:** tres correcciones del usuario sobre el deck ya entregado. **(1) Slide de fases (03):** no le gusta el track de flechas `.rm-*` viejo («ya lo he mencionado antes»); quiere el **DIAGRAMA tipo journey de la slide 11 de DAMASCO CAP-037** (`.s-roadmap` con `.rmx-*`: nodo origen circular → bifurcación con ramas curvas → una ruta/tarjeta por fase con nodos F1/F2 → convergencia → nodo destino ★ con resultados + franja de alcance). **Iteración:** primero probé tarjetas `s-program` (estilo «Mapa del Plan» de BDV) y el usuario aclaró que NO, que era el diagrama de Damasco. Fix final: slide 03 = `s-roadmap`, CSS `.rmx-*` clonado de Damasco al `overrides.css`, contenido adaptado (origen «Capacitación in-company 18 h» → Fase 1 Marketing / Fase 2 Desarrollo → destino «operación con IA de punta a punta»; franja «una sola propuesta, cotización única»). **Regla en memoria (corregida):** `feedback_slide_fases_estilo_program_no_roadmap` = el diagrama de Damasco, NO s-program ni rm-*. **(2) Cotización única:** el usuario decide UNA sola cotización para ambas fases (revierte el patrón de 2 cotizaciones del cambio anterior). Fix: slide 20 migrada de la `s-invest` a medida a la **canónica `s-price`** (título «Propuesta Económica» → el script compartido `agregar-campo-precio.py` crea los 5 campos estándar PrecioBase/Descuento/PrecioTotal/Programa/Notas). Se eliminó el bloque `.s-invest` de `overrides.css` y la inyección de 7 campos del `customize-colchones-regal.py` (ahora el customize solo pre-llena Entregables/Acreditación/Pasos). Duración = «18 horas en total». **(3) Barra de equipo:** Isaac (Fase 2) retirado por instrucción del usuario → quedan 2 personas (Equipo Education + Isabella). Con el override de 3 col, Isabella quedaba descentrada y con hueco a la derecha; fix: **eliminado el override de 3 col** → vuelve al canónico de 2 col del `_base` (`1fr 1fr`, como cumbre), Isabella llena la mitad derecha. Rol del Equipo Education generalizado de «Facilitación · Fase 1» a «Facilitación» (cubre ambas fases). verificar-propuesta + overflow OK, par PDF-customize corrido, revisión visual p.3/18/20. Memorias `project_colchones_regal_manychat` y `MEMORY.md` actualizadas. **Patrón:** la económica de **cotización única** es la canónica `s-price` (la maneja el script compartido); el patrón de N-cotizaciones-en-una-slide a medida solo aplica cuando hay varias cotizaciones reales.

## 2026-06-08 — [cliente:colchones-regal] CAP-043 reestructurado a DOS fases separadas y AMBAS cotizadas (Marketing 8h + Desarrollo 10h 1-a-1) · 22 slides · Económica única de dos cotizaciones

**Disparador:** el usuario deja de unir ambos departamentos. Ahora son **dos formaciones independientes, ambas cotizadas en el mismo deck**: **Fase 1 · Marketing** (8h, 4 sesiones de 2h, Equipo Education) con IA generativa (**Gemini** copy, **Higgsfield** imágenes y video) + primer bot de Instagram con **ManyChat**; **Fase 2 · Desarrollo** (10h, 5 sesiones de 2h, **1 a 1 con Isaac**) IA agéntica con **n8n** para agente conversacional **omnicanal** (Instagram + WhatsApp vía Kommo o conexión directa) que centraliza el seguimiento. **Cada fase con su propio desglose instructivo y horas.** **Parámetros fijados con el usuario (4+2 preguntas):** sesiones de 2h en ambas; **modalidad SIN afirmar** («sesión en vivo», recursos neutros, modalidad al paso de arranque); Fase 1 = Equipo Education, Fase 2 = Isaac; asesora Isabella; **CAP-043 para ambas fases**; desglose **1 slide por sesión** (4+5=9 slides); Económica **una sola slide** de dos cotizaciones (corrección en vivo del usuario, antes había pedido 2 slides). **Estructura 14→22 slides:** portada + diagnóstico + mapa «Las dos formaciones» (reusa `s-roadmap`, ambas «Cotizada») + [Fase 1: objetivos/programa 4 mód/4 desglose] + [Fase 2: objetivos/programa 5 mód/5 desglose] + ABR + Beneficios (2 perfiles de egreso + Entregables + Acreditación, equipo de 3) + Impacto + **Económica de dos fases** + pasos + cierre. **Decisión técnica clave (Económica única de 2 cotizaciones):** el script compartido `agregar-campo-precio.py` solo coloca UN juego de campos por página (multi-instancia es por-página, no sirve para 2 cotizaciones en 1 slide) → la slide se titula **«Propuesta de inversión»** (sin la cadena «Propuesta Económica» que busca el marker) para que el compartido la **omita limpiamente**, y los 7 campos (PrecioBase/Descuento/PrecioTotal ×2 fases + Notas compartida) se **inyectan a medida en `customize-colchones-regal.py`** con coordenadas pt PDF que matchean los frames CSS de `overrides.css` (factor 0.75) + JS de autocálculo por fase. Cero cambios al script compartido. **Otros:** Programa Fase 2 (5 módulos) necesita compactado en `overrides.css` local (`_base` solo fija min-height para 5-6, memoria `feedback_base_program_5_6_modulos`); Beneficios con equipo de **3 personas** → grid 3 col + color del 3er avatar en overrides. verificar-propuesta + overflow OK (22 slides), par PDF-customize corrido, revisión visual p.1/3/4/5/9/11/16/18/20. PDF viejo de 1 fase eliminado. Memoria `project_colchones_regal_manychat` actualizada. **Patrones:** (a) **dos formaciones cotizadas en un solo deck** = bloques Objetivos+Programa+Desglose por fase entre secciones compartidas (diagnóstico/ABR/impacto/pasos/cierre); (b) **Económica con N cotizaciones en una slide** = titular distinto de «Propuesta Económica» para que el compartido la omita + inyectar campos a medida en el customize del slug (no tocar el script compartido).

## 2026-06-07 — [cliente:intezia-ventas-claude] CAP-INT-01 · capacitación INTERNA «Claude para Ventas» (2 h, mono-sesión) para el equipo comercial propio · clon dr-care (sin precio) · 10 slides

**Disparador:** Isaac (facilitador) pidió un temario tipo deck-propuesta **pero interno** y **sin slide económica** para capacitar a su equipo de ventas en Claude. Nivel del equipo = **básico** (lo usan tipo ChatGPT, sin método). Foco hands-on = **su propio trabajo de ventas** (la opción «demostrar lo que vendemos» se pospone a una Capacitación 2). **Decisiones:** clon de `dr-care/` (taller sin precio, basado en facilitador) → 10 slides (1 sola slide de Programa con 3 módulos + 1 sola slide de Cronograma de sesión única, vs. las 2+2 de dr-care). Estructura curricular: **M-I Qué es Claude de verdad** (términos clave: Claude/Anthropic, contexto, Proyectos, Artifacts, conectores) · **M-II Cómo hablarle bien** (método RCTF + límites/alucinaciones) · **M-III Claude en tu día de ventas** (4 hands-on: investigar prospecto, redactar/seguimiento, resumir reuniones, responder objeciones, + montar Proyecto de ventas con ADN de Intezia). Cronograma = **agenda 2 h en una timebar de 5 segmentos** (10/25/20/50/15), ruta 100% «Sesión única · 2 horas». **Impacto (§4.9):** cifras nuevas verificadas por WebSearch — Brynjolfsson, Li & Raymond *Generative AI at Work* (NBER 2023): **+14%** soporte, **+34%** agentes noveles; Noy & Zhang *Science* 2023: **40% menos tiempo** redacción. Gancho de ventas «quien menos sabe, más gana» (el +34% novato), ideal para audiencia básica. **Barra angosta +14%:** `dr-care/styles.css` NO traía la clase `bar-fill--out` (solo robin-agency) → se copió la regla `.s-impact .bar-fill--out .bar-val{left:calc(100%+10px);color:var(--white)}` al styles.css local para sacar el valor del fill. customize-intezia-ventas-claude.py pre-llena Entregables (RCTF + biblioteca prompts + Proyecto configurado + 3 institucionales) + Acreditación (CAP-INT-01) + 3 pasos logísticos. verificar-propuesta OK, par PDF-customize corrido, revisión visual p.1-10. **Patrones:** (a) **capacitación interna sin precio** = clon de `dr-care/` (no cumbre, que sí trae s-price), facilitador propio (Isaac), cierre sin asesora de ventas; (b) **mono-sesión de pocas horas** = 1 slide Programa + 1 slide Cronograma con la agenda como timebar de N segmentos; (c) si la barra de Impacto es <~25% el valor no cabe dentro → clase `bar-fill--out` (puede no existir en el styles del clon, copiarla).

## 2026-06-07 — [cliente:crediya] CAP-048 · capacitación 1 a 1 sobre Claude (fundamentos→automatización) · clon cumbre · 5 módulos/5 sesiones · modalidad SIN afirmar · sin consultor nombrado

**Disparador:** propuesta para CrediYA (crédito/fintech), capacitación **1 a 1** donde el participante quiere aprender Claude de cero a avanzado y automatizar tareas repetitivas; objetivo comercial = que vea la utilidad **personal Y organizacional**. **Decisiones:** 10 horas, narrativa **personal → organizacional**, con slide de precio, **sin consultor asignado**, asesora María. Nombre del participante irrelevante para el deck; casos **realistas y posibles dentro de Claude** (nada de integraciones imposibles). **Correcciones del usuario en 2ª vuelta (clave):** (1) **NO había confirmado modalidad** → prohibido afirmar «online». Solución: neutralizar TODA mención de modalidad en el deck — ses-mod «Módulo X · **Sesión en vivo**» (síncrono sin comprometer presencial/online), recursos sin «Google Meet» («Sesión en vivo con el facilitador»), portada sin «formato online», paso 01 «fechas, **la modalidad** y zona horaria». brief/programa: modalidad «sin definir, a confirmar». (2) **5 módulos, sesiones de 2 h** (antes 3 módulos/3 sesiones 4+3+3): deck pasó de 13 → **15 slides** (5 schedule slides), ruta-fill en quintos (20/40/60/80/100), «Sesión N de 5», contadores /15. **Cómo se resolvió:** clon de `cumbre-andina/`. Programa 5 módulos arco personal→organizacional: I Fundamentos · II Prompting y verificación · III Claude en tu día a día · IV Automatiza con Projects y conectores · V De lo personal a lo organizacional. Estrategias adaptadas a **1 a 1** (acompañamiento/coaching 1 a 1, práctica individual; NO parejas/breakouts/plenaria). **Sin consultor nombrado** → equipo facilitador genérico en Beneficios («Facilitador Intezia»/«Gestión del proyecto», avatares IN/PM). **Slide Programa con 5 módulos:** el `_base` solo fija `min-height` para 5-6 módulos (no compacta) → se creó **`overrides.css` local** replicando el modo compacto del caso de 4 módulos pero en 3 columnas (3×2), con el mismo selector `:has(> .module:nth-child(5)):not(:has(> .module:nth-child(7)))`; enlazado tras `../_base/styles.css`. customize-crediya.py pre-llena Entregables + Acreditación (CAP-048) + 3 pasos logísticos (paso 01 = «5 sesiones»). verificar-propuesta OK, par PDF-customize corrido, revisión visual p.4/5/8/9. **Patrones:** (a) capacitación 1 a 1 = clon + estrategias individuales + equipo genérico si piden no nombrar consultor; (b) si la modalidad NO está confirmada, no afirmarla en el deck → «sesión en vivo» + recursos sin plataforma + modalidad en el paso de arranque; (c) Programa 5-6 módulos sobre `_base` exige overrides.css local (memoria `feedback_base_program_5_6_modulos`).

## 2026-06-05 — [cliente:colchones-regal] Replanteo CAP-043: WhatsApp sale de la Fase 1 (ManyChat falla con WhatsApp) → omnicanal a Fase 2 con n8n + Kommo/API directa · slide Hoja de ruta de 2 fases

**Disparador:** el usuario pide reenfocar el deck para que cada departamento (desarrollo incl.) tenga su «apartado funcional» y avisa que **ManyChat no se puede usar para WhatsApp** (da errores). Investigación de contexto: el deck/brief/programa de CAP-043 **prometían WhatsApp** en todo el Módulo III (perfil egreso, objetivo específico 3, chips de Sesión 3, recurso «WhatsApp Business») → choque real entre la decisión ManyChat y un requisito que el propio deck ofrecía. **Decisión final (tras 4 preguntas):** ManyChat **se queda solo para Instagram** en la Fase 1 (marketing, 6h/3 sesiones, sin cambios de duración); **WhatsApp y lo omnicanal se difieren a la Fase 2** (equipo de desarrollo) con **n8n** como hub + mensajería vía **Kommo o la API directa de WhatsApp** (las dos opciones, presentadas al cliente al llegar a esa fase). **Cambios:** (1) Módulo III reescrito de «Omnicanal y puesta en marcha» → **«Puesta en marcha y medición»** (bandeja/Live Chat de ManyChat, escalamiento a humano, buenas prácticas 24h, publicación, medición, mantenimiento) en index.html + programa.md; objetivo específico 3 «Unificar IG y WhatsApp» → «Centralizar las conversaciones de Instagram»; portada encuadra «primera fase»; quitado todo WhatsApp de Fase 1 (grep = solo aparece en la slide nueva). (2) **Slide add-on Hoja de ruta** (`s-roadmap`, custom con `.rm-*` en `overrides.css` local — NO la plantilla `roadmap.html`, que es metro-line de diagnóstico y tiene el CSS roto): dos tarjetas Fase 1 (Instagram/ManyChat/marketing) ↔ Fase 2 (omnicanal/n8n/WhatsApp/Kommo-API/desarrollo) + nota «por qué en fases». Insertada tras Impacto → deck **13→14 slides**, contadores y comentarios renumerados, eyebrow «08 · Hoja de ruta», Próximos pasos a «09». (3) brief.md actualizado (Fase 1 Instagram-only + Fase 2 n8n/Kommo/API). **Ajuste visual:** primera versión de la slide quedó top-heavy (mucho vacío abajo) → `.rm-phase min-height 372px` + listas `justify-content space-between` + fuentes +1-2px. verificar-propuesta + overflow OK (14 slides), par PDF-customize corrido (customize sin cambios, ya era Instagram-only), revisión visual de p.4/7/11. Memoria: `project_colchones_regal_manychat` actualizada. **Patrón:** ManyChat NO sirve para WhatsApp → en bots no-code, WhatsApp/omnicanal va a una Fase 2 con n8n (+ Kommo o API directa), no a ManyChat.

## 2026-06-05 — [cliente:venemergencia] Capacitación nueva CAP-047: adopción de Claude en cascada (train-the-trainer) · 3 fases, multi-fase clonada de cumbre (no pilotes)

**Disparador:** alianza Intezia + Venemergencia (servicios de emergencia). El cliente quiere adoptar Claude con modelo **cascada**: empezar por la capa gerencial (perfil multiplicador) y bajar por la pirámide. Grill-me previo resolvió todas las ramas. **Estructura de 3 fases (solo F1 cotizada):** F1 = adopción de Claude · 5 módulos · **10h en 5 sesiones de 2h** (1 módulo/sesión); F2 = Claude Code (roadmap); F3 = acompañamiento en réplicas masivas (roadmap, ya solicitado). Modelo **híbrido train-the-trainer** (formamos líderes para que repliquen). **Decisión de base (importante):** aunque el canónico multi-fase es `pilotes-perforados`, ese deck está modelado para un *diagnóstico* (Mapa de Calor, 2 sesiones de auditoría) y NO encaja con un currículo de formación. La F1 es una capacitación-currículo idéntica en forma a **`cumbre-andina`** (mismo eje Claude, usa `_base`, asesora María Iribarren ya correcta) → se clonó cumbre y la **narrativa multi-fase se llevó en la slide de programa** (s-program con 3 cards: F1 con sus 5 módulos como chips, F2, F3). 15 slides. **Ciberseguridad** (interés del cliente) = NO foco; se trató como Módulo IV «Seguridad e información sensible» con **protocolos reales y verificables de Anthropic** (datos de API no entrenan los modelos, retención 7 días, SOC 2 Tipo II / ISO 27001 / ISO 42001, HIPAA con BAA, Zero Data Retention) citando Centro de Privacidad + Trust Center (§4.9). Impacto con fuentes primarias: Noy & Zhang (Science 2023, +40% redacción), Brynjolfsson/Li/Raymond (NBER w31161 · QJE 2025, +14% atención / +34% novatos), McKinsey State of AI 2025 (88% usa IA, 72% gen-AI, solo 7% escalado → gancho cascada). Audiencia general/transversal (n y áreas a confirmar en kick-off, sin inventar). Slide económica incluida, precio vacío. **Sin consultor asignado** → «Equipo INTEZIA Education». Asesora María Iribarren. customize-venemergencia.py (Entregables del desglose + Acreditacion CAP-047 + 3 pasos logísticos §4.15). Par PDF-customize, verificar-propuesta + overflow OK, revisión visual 15/15. Memoria: `project_venemergencia_claude_cascada`.

## 2026-06-04 — [cliente:colchones-regal] Capacitación nueva CAP-043: bot de atención al cliente en Instagram con ManyChat (no-code, mono-fase)

**Disparador:** minuta + ficha de Colchones Regal (fábrica de colchones, venta detal/mayor). Dolor: alto volumen de DMs de Instagram desde anuncios pagados que la directora responde a mano y pierde clientes. El equipo de desarrollo de Intezia está copado → en vez de construirles el bot, **se les capacita para construirlo y mantenerlo solos** (autosuficiencia, sin retainer). **Decisión de herramienta (analizada con el usuario):** descartados Claude (ingeniería de software, inviable para el equipo/plazo) y n8n (sobra y complica para este perfil) → **ManyChat 100% no-code + IA nativa de ManyChat** (Intention Recognition + AI Step); el usuario decidió no integrar Gemini («no requieren algo tan escalable»). **Matices verificados con WebSearch que van al deck/brief (§4.9):** API de Instagram solo responde a quien escribió en últimas 24h (no DM en frío) + tope 200 llamadas/hora (2026); no afecta el caso. **Construcción:** clon mono-fase `cumbre-andina/` → 13 slides, 3 módulos = 3 sesiones × 2h (6h presencial, formato elegido por el usuario tras evaluar 6 vs 8h: sin la pieza técnica de Gemini, 6h es el tamaño correcto). Facilitador **Isaac Rodríguez** (el propio usuario), asesora María Iribarren (default institucional, a confirmar). Impacto con estudios reales: McKinsey gen-AI customer care (+45% productividad, ~30% menos volumen, ~25% menos tiempo de gestión), Gartner (deflection hasta 80%), HBR 2011 (7× contacto en 1ª hora), Lead Response Management Study/MIT 2011 (21× leads en 5 min). **Fix visual:** 3ª barra de Impacto «+20 pts» en barra angosta (20%) partía el valor en 2 líneas → cambiada a «25% menos tiempo de gestión» (McKinsey, valor corto que entra). customize-colchones-regal.py (Entregables del desglose + Acreditacion CAP-043 + 3 pasos logísticos §4.15). Par PDF-customize corrido, verificar-propuesta + overflow OK, revisión visual slide por slide. **Fase 2 (n8n + estudio de mercado + asistentes) mencionada en brief como evolución, no cotizada.** Memoria persistente: `project_colchones_regal_manychat`.

## 2026-06-04 — [cliente:ubii-pagos][bug] Propuesta nueva CAP-042 (auditoría de adopción de IA) + heatmap del clon multi-fase desborda +44px

**Disparador:** ficha de requerimientos + mensaje de ventas de Ubii Pagos (fintech de pagos): quieren un esquema de adopción de IA en dos fases (Fase 1 = auditoría/levantamiento del uso de IA por departamento, cotizada; Fase 2 = guía modular a la medida con niveles de prioridad). Caso casi idéntico a `pilotes-perforados` (misma asesora Flavia Martínez, mismo patrón diagnóstico→plan abierto). **Cómo se construyó:** clon de `pilotes-perforados/` (multi-fase canónico) → reescritura de copy a eje «adopción ordenada de IA», ecosistema **Google + Claude** (no Microsoft/Copilot), 4 áreas ilustrativas de la ficha (Marketing, Talento Humano, Desarrollo, Dirección General), consultor **Andrés Fornerino** (decisión final del usuario; CAP-040 quedó para Protex → Ubii es CAP-042). Impacto con estudios reales (Noy & Zhang 2023, Brynjolfsson et al. 2023, McKinsey 2023/2025). **Bug encontrado:** la slide 10 `s-heatmap` del clon multi-fase **desborda +44px de fábrica** (el propio `pilotes-perforados` lo reporta) cuando lleva 8 filas `proc-row` × `height:49px` + 4 `area-row`. **Fix (en styles.css local del deck):** `proc-row td height 49→41px` + `score-pills gap 3→2px` + `.pill padding 2px→1px` → ahorra ~64px, las pills (3 apiladas) siguen entrando. **Recordatorio §4.16-titulo:** el título de Próximos pasos se recorta a ~20 chars; «Mapa de Calor y Roadmap» (23) se cortó → «Roadmap de adopción» (19). Verificado slide por slide. Memoria persistente: `project_ubii_pagos_auditoria` + `feedback_heatmap_multifase_desborda`.

## 2026-06-03 — [regla][scripts][bug] Truncado con «…» en chips de Programa = bloqueante propio (§4.10.5)

**Disparador:** correo del directivo de Educación (Keiber Quintana) rechazando propuestas entregadas con chips de Programa cortados con puntos suspensivos: «2.1 Cómo comunicarse con I…», «5.1 Guiones con estructura vi…». «Esos detalles no pueden estar» → o se acorta el subtítulo o se extiende la casilla. **Causa raíz:** `.s-program .module .topics li` traía `white-space: nowrap` + `overflow: hidden` + `text-overflow: ellipsis` en `_base/styles.css` y `pilotes-perforados/styles.css`. El «…» es el peor desborde porque *parece intencional*: oculta el texto perdido sin romper el diseño, así que pasa la revisión a ojo. **Fix triple:** (1) **CSS deja de truncar**: el chip envuelve (`white-space: normal; overflow-wrap: anywhere`) en ambos CSS → un tema que no cabe ahora desborda visiblemente y el detector lo caza; prohibido reintroducir nowrap+ellipsis. (2) **`verificar-overflow.js` gana chequeo dedicado de ellipsis** (tolerancia ~0, distinto del recorte genérico de 12px): cualquier «…» real sale como `TEXTO TRUNCADO con «…»`. (3) **Regla §4.10.5** + ficha `capacidad-cajas.md` + resumen §10. La cura siempre es acortar el contenido (chip ≤ ~28 chars) o repartir el tema, nunca el «…». Memoria persistente: `feedback_sin_ellipsis_truncado`.

**Addendum (mismo día) · dr-care TA-024:** los decks con `styles.css` **local** (clonados antes del fix, no enlazados a `_base`) arrastran su propia copia del patrón prohibido. `dr-care/styles.css` aún traía `nowrap`+`overflow:hidden`+`ellipsis` en `.s-program .module .topics li` → varios temas se cortaban («1.5 IA tradicional vs gener…», «3.1 Optimizar tareas repetiti…»). Fix doble: (1) reemplazado por `white-space: normal; overflow-wrap: anywhere` (idéntico a `_base`); (2) temas acortados a ≤ ~28 chars («1.5 Tradicional vs generativa», «3.1 Tareas repetitivas», «5.1 Guiones virales», «6.5 Palabras clave»…). Al revisar un deck con CSS local, grep `ellipsis` en su `styles.css`, no solo en `_base`.

## 2026-06-03 — [cliente:grupo-nena] CAP-016: cliente aprobó y pidió reenviar SIN el módulo de Ética y Gobernanza (Módulo V eliminado)

**Cambio del cliente (Droguería Nena)**: revisó la propuesta CAP-016, la aprobó y pidió reenviarla sin el módulo de Ética y Gobernanza de IA. Se eliminó el **Módulo V en su totalidad** y todos sus efectos en cadena. **Recálculos:** 5 módulos→**4**; 6 cards Programa→**5**; 6 sesiones calendario→**5**; **14h→11h por participante** (3 comunes de 3h + 1 IV de 2h); **16h→13h facilitación** (Douglas 14h→11h, Rafael 2h); 6 semanas→**5**; cotización por 5 sesiones. **Tema gobernanza arrancado de todo el copy** (portada, diagnóstico, objetivos, metodología, beneficios, equipo, pasos, cierre): se retiraron sus entregables (Política de Uso Aceptable/AUP, Desafío de IA, plan 90 días). Diagnóstico 5→4 puntos (quitado el de gobernanza), objetivos específicos 4→3, cierre «con gobernanza»→«con Google AI». **Contadores 15→14** (renumerados todos), rutas cronograma «de 6»→«de 5» y % fill (20/40/60/80/100). Tocados index.html, styles.css, brief.md, programa.md, customize-grupo-nena-cap016.py (Entregables sin AUP/Desafío, Paso01Body 4 sesiones/5 semanas, Paso03Body sin Desafío/AUP). Par PDF-customize corrido, verificar-propuesta + overflow OK, revisión visual slide por slide. **Anula parcialmente** la entrada 2026-06-01 (el Módulo V reenfocado a Ética/Gobernanza ya no existe; el resto de esa minuta —solo IV se divide A/B— sigue vigente).

**[bug CSS heredable]**: la slide `.s-program` tiene banda negra de header con **altura fija 160px**; la `.meta` larga solo se compacta vía reglas `:has(nth-child(6))` (6 mód) y `:has(nth-child(7))` (7+). Con **exactamente 5 módulos** no había compactación → la 3ª línea de `.meta` (amarilla) desbordaba la banda y caía sobre fondo blanco (invisible). Mismo patrón que el bug de 4 módulos ([[feedback_program4_y_paso_titulo_recortes]]). Fix: regla `:has(.modules > .module:nth-child(5)):not(:has(.modules > .module:nth-child(6)))` con meta 11.5px + h2 margin 4px + padding 48px (espejo de la de 6). **Nota:** el verificar-overflow.js NO detecta este caso (la banda `::before` es decorativa, no es caja de contenido) → revisar a ojo el header de Programa al cambiar el número de módulos.

## 2026-06-01 — [cliente:damasco] CAP-037 reconstruido: split de Desarrollo por función (no por nivel) y nivelación avanzada ≠ remedial

**Contexto:** el deck DAMASCO (3 rutas departamentales, 17 slides) existía solo como PDF; la carpeta fuente nunca se guardó. Se reconstruyó clonando `inversiones-romitec` (canónico 17→14 slides, _base). **Feedback de ventas + Douglas:** la "nivelación de 2h a un grupo medio para que siga con el avanzado" en Desarrollo no era práctica y las horas confundían; láminas 5/7/9 ("Contenido detallado") con letra ilegible. **Causa raíz (minuta 26-may):** Desarrollo (9) es **avanzado y parejo**, no mixto; el deck inventó un split por nivel. La nivelación real de la minuta es **Soporte** (6, nivel básico). **Fix de estructura:** (1) Desarrollo = un solo grupo 8h, sin pistas; el "split" se reencuadra **por función** (Mesa A programadores: agentes + tokens · Mesa B SAP/BI: bases de datos con IA que **alimentan Power BI**, sin construir dashboards nuevos, [[feedback_no_competir_con_bi_cliente]]); los 9 están las 8h completas, dos mesas en la práctica → horas dejan de confundir. (2) **Pasarelas de pago fuera** (tema delicado, va a fase posterior). (3) Soporte 4h básico, Marketing 6h intermedio. Total 18h. **Fix de legibilidad (opción A aprobada):** se eliminaron las 3 láminas "Contenido detallado" a la medida (no canónicas, causaban la letra chica) y su contenido se fundió en el **cronograma canónico** (`.s-schedule`) por ruta. El detalle por tema vive en `programa.md §5.2`. **Roadmap:** reusa el layout de `s-program` (3 cards, blanco, cero CSS nuevo); corregido a Fase 1 (3 equipos) / Fase 2-plus (asistentes virtuales + agentes, CRM con Claude) — se eliminó la "Fase 2: Admin/Tesorería/Ventas" que el deck inventó (no está en la minuta). Consultor = Rafael Carreño, asesora = Isabella Palazzone.

## 2026-06-01 — [preferencia] Redacción humana y concreta, nunca genérica ("voz de IA")

Directriz general del usuario: todo output de cara al cliente debe sonar **humano y concreto** (datos duros del cliente: 60-100 SKUs los viernes, 100.000 facturas/día, 54 sucursales; herramientas que ya usa: SAP Business One, Power BI, Claude Code), nunca abstracto ni de molde. Refuerza [[feedback_sin_guion_largo]] y §4.8. Guardado en memoria persistente como `feedback_redaccion_humana_no_generica`.

## 2026-06-01 — [arquitectura] Nuevo flujo: Dashboard de Impacto Edu-Trace (post-cierre de cliente)

**Segundo flujo del sistema**, paralelo al de propuestas: cuando termina el proceso de un cliente y los participantes responden la **Encuesta Edu-Trace** (Google Form de cierre), se genera un Dashboard de Impacto que se archiva interno y se entrega al cliente. **Fuente única:** un `encuesta.csv` por capacitación cerrada. **Estructura de la encuesta = 4 bloques con lógica distinta:** A identidad · B impacto autopercibido (Likert) · C conocimiento objetivo (3 preguntas técnicas a la medida, se CALIFICAN) · D calidad/facilitador (Likert) · E inteligencia comercial (textos abiertos → próxima venta). **Resultado medible = Índice de Impacto Edu-Trace 0-100** ponderando 4 ejes priorizando lo medido (Retención objetiva 35% · Competencia 30% · Aplicabilidad 20% · Calidad 15%); el salto Competencia−Brecha se reporta aparte como *percibido/retrospectivo*. **Vive en `clientes/dashboards/<slug>/`** (hermano de propuestas, subcarpeta por cliente). **Dos salidas de un mismo motor:** `index-cliente.html` (Bloque E como recomendaciones de valor) e `index-interno.html` (Bloque E como prospección). **Reutiliza el stack visual:** enlaza `../../propuestas/_base/styles.css` + `overrides.css`, reusa `.s-cover`/`.s-impact` (gauge + barras)/`.s-end`. **Sin AcroForms** (el dashboard no es editable → no hay customize). **Archivos creados:** `scripts/edutrace-procesar.py` (CSV→Índice→`resultados.json`, descarta PII), `scripts/generar-dashboard.sh`, `plantillas/dashboard-edutrace.md`, `plantillas/generar-dashboard.md`. **CLAUDE.md:** nuevas reglas bloqueantes §4.16 (PII: cédula nunca en salida; `encuesta.csv` gitignored), §4.17 (honestidad de medición: solo Bloque C es «medido», B/D «percibido»; tags `.tag-medido`/`.tag-percibido`), §4.18 (clave Bloque C deducida por lógica, preguntar si ambigua), §11 (flujo) y fila en §5. **Piloto:** APB Group · Tecnología (n8n/IA) · N=11 · **Índice 86/100**, retención objetiva 97%. El Bloque E señaló **RRHH como #1 a formar**, respaldando la propuesta CAP-033 RRHH ya en curso (cierre de ciclo real). v1 = núcleo (pipeline + PDF cliente + vista interna estática); filtros interactivos y web → v2. Overflow OK en ambos decks, PDF revisado slide por slide, grep PII = 0.

## 2026-06-01 — [cliente:grupo-nena] Minuta del líder educativo: solo Módulo IV se divide A/B, V unificado y reenfocado a Ética y Gobernanza (no Looker)

**Cambio del lider educativo (CAP-016)**: la propuesta inicial duplicaba IV y V por grupo (IV-A/IV-B y V-A/V-B → 7 cards Programa, 7 sesiones calendario). Minuta corrige: **solo el Módulo IV se diferencia por perfil** (IV-A sin código con Douglas para Grupo A, IV-B Apps Script con Rafael Carreño para Grupo B). **El Módulo V se unifica y se reenfoca a Ética y Gobernanza de IA**: razón explícita en la minuta — el equipo de BI de Nena centraliza dashboards en Power BI para mantener gobernanza de datos, por lo que el módulo de Looker Studio no aplica; se reemplaza por co-creación de la Política de Uso Aceptable (AUP), Desafío de IA y plan de implementación a 90 días (Douglas, los 40). Resultado: **5 módulos, 6 sesiones calendario, 6 cards en Programa**. Se ajustaron index.html (6 cards Programa, 4 cronograma + S6 V común reescrito de cero), brief.md, programa.md, customize-grupo-nena-cap016.py (Entregables: AUP + Desafío + plan 90 días; quitado «Dashboard»; Paso01Body actualizado a 6 semanas). **Regla heredable**: cuando el cliente tiene un equipo BI centralizado en otra plataforma (Power BI, Tableau, etc.), el cierre de la propuesta NO entra a competir con esa herramienta — se reenfoca al marco de gobernanza/política/plan firmable que sí cae en el alcance de Intezia. **CSS Programa**: agregada regla `:has(> .module:nth-child(6)):not(:has(> .module:nth-child(7)))` con cards compactas (min-height 0, padding 38px 13px 12px, font-size 13.5/10.5/9.5) — antes solo había modo 5 y 7+ módulos, y 6 cards en 3×2 con min-height 235 desbordaba +139px. Par PDF-customize corrido, verificador OK.

