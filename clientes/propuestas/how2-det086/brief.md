# Brief · How2 · Servicio de Detección (DET-086)

> Generado por `scripts/generar-habilidades-compacto.py` la primera vez (no se sobrescribe después, salvo el bloque marcado como automático). Completar a mano lo que falte; los datos del deck viven en `datos.json`.

## Datos administrativos

- **Cliente**: How2
- **Slug**: `how2-det086`
- **División Intezia**: `educacion`
- **Servicio (§4.1a)**: `deteccion`
- **Alianza**: `no`
- **Tipo de documento**: Detección · 8 áreas, 18 personas · 35 h internas (32 h de levantamiento, 2 h de nivelación y 1 h de arranque) · un solo proyecto · virtual · formato compacto de Detección v3 (`DET-086`); formato compacto de 8 slides (con hoja de inversión (campos de monto vacíos para ventas))
- **Eje temático**: Mapa de oportunidades de IA y procesos estandarizados en las 8 áreas de una agencia de marketing digital, para que el trabajo dependa del proceso y no de cada persona
<!--auto:inicio-->
- **Alcance**: 8 áreas (Administración, Diseño y Video/Arte, Project Manager, Creatividad, Estrategia, Ventas, Medios (compra de medios), Operaciones) · 32 h de levantamiento en global, sin reparto por área (internas: arranque 1 h, nivelación 2 h) · logros inmediatos cuando el proceso lo permite, sin cifra
- **Orden de las slides**: 1 Portada · 2 Alcance · 3 Ruta · 4 Cómo trabajamos · 5 Entregables · 6 Retorno · 7 Inversión · 8 Próximos pasos
- **Asesora comercial que ve el cliente (última slide)**: Verónica Rubio, Business development · verubio@intezia.com · +58 422 3355505
<!--auto:fin-->
- **Estado**: `Borrador`
- **Insumos (CLAUDE.md §4.23)**: Ficha de Levantamiento + transcripción de la reunión con el cliente (indicar la fecha de cada una y qué se tomó de cada una). Si se contradicen, manda la transcripción; el resumen o correo de la asesora no define la estructura de la propuesta.
- **fecha_arranque_deseada**: (preguntar; se usa en el kickoff, no en la propuesta: la propuesta no lleva fechas, semanas ni sesiones)
- **resultados_esperados**: (preguntar; sin esta respuesta no se agrega ROI, no se inventa)

## Origen y fuente

- **Origen**: Reunión de levantamiento del 15/12/2026 por videollamada (transcripción) con el decisor y las responsables de Ventas y Administración de How2, y Ficha de Levantamiento de Verónica Rubio (15/12/2026). Pedido de Ventas en el hilo «Minuta y ficha de levantamiento How2» (17/12/2026)
- **Fuente del insumo**: Transcripción de la reunión del 15/12/2026 y Ficha de Levantamiento del 15/12/2026 (la ficha se registró el 17/12). Si se contradicen, manda la transcripción
- Las horas internas (arranque, nivelación y levantamiento) y el detalle de áreas, departamentos y etapas están en `programa.md`, generado desde `datos.json`.

## Decisiones y supuestos (confirmar con el usuario)

- **Código:** Keiber pidió DET-085, pero ese código ya es de Fundición Pacífico (commit 1949a01, `fundicion-pacifico-det085/`). Se usó **DET-086**, el siguiente libre, por decisión de Keiber (17/12/2026). Ivana lo registra con DET-086 en NocoDB y el codificador.
- **Insumos (§4.23):** transcripción de la reunión del 15/12/2026 por videollamada y Ficha de Levantamiento de Verónica Rubio (registrada el 15/12 y enviada el 17/12). La ficha y la transcripción coinciden. De la ficha, «sin ERP» no consta en la transcripción y no se afirma; en la portada solo va «Sin CRM» (dicho por el cliente: «todo se maneja en Excel»).
- **Áreas (8), como las nombra el cliente:** Administración, Diseño y Video/Arte, Project Manager, Creatividad, Estrategia, Ventas, Medios (compra de medios) y Operaciones. Sin áreas prioritarias ni orden (§4.22): lo que el cliente dijo que más le duele, Administración, va en la conversación del arranque y no en la estructura. Personas según la ficha: Administración 2, Diseño y Video/Arte 6, Project Manager 3, Creatividad 2, Estrategia 1, Ventas 1; las 3 restantes entre Medios y Operaciones, sin detallar. Total 18.
- **Horas (estimación mía, por confirmar con Servicio): 35 h internas** = arranque 1 h, nivelación 2 h y levantamiento 32 h. Criterio: 4 h por área × 8 áreas, el estándar de Peroca DET-062, Cobeca DET-068 y JM DET-065. Solo se muestran las 32 h de levantamiento (en global) y las 2 h de nivelación, como en LS Group y Fundición Pacífico. Administración (nómina y pagos a proveedores, datos confidenciales) podría pedir más de 4 h, como en Prodimic (6 h); Estrategia y Ventas son una persona cada una y podrían pedir menos. Lo reparte logística en el kickoff.
- **Nivelación:** 2 h de fundamentos para las 18 personas, un solo grupo en la propuesta. El número de grupos va al kickoff (§4.23). El cliente dijo que el equipo está disperso y que se reúne presencialmente 2 o 3 veces al año.
- **Modalidad:** virtual (equipo 100 % remoto, repartido entre Querétaro, Puebla y Cuernavaca, según la ficha). Sin viáticos.
- **Seguridad:** el cliente preguntó por contratos, Excel y datos de terceros. La propuesta lo trata en «Cómo trabajamos» (cuidado de los datos) y en la meta «Control» del retorno; no pre-recomienda herramienta ni modo de uso (§4.22). La explicación de Verónica sobre IA local y sistemas administrativos conectados en modo lectura se queda en la reunión: eso lo decide el Informe Final.
- **Licencias:** el cliente quiere pasar de licencias individuales a cuentas de empresa. Va como «Inversión inteligente en licencias» (entregable) y «Invertir con criterio» (objetivo). Sin nombrar ni recomendar ninguna herramienta; las que usan hoy (Claude, ChatGPT, Gemini, Perplexity, herramientas de video y arte) no se citan en el deck.
- **CRM y Habilidades:** Verónica anticipó que después de la Detección podría haber un CRM con IA (Go High Level). No va en el deck: «Sistemas nuevos, como un CRM» queda en «Fuera de este alcance» y la ruta completa dice Habilidades «lo que el Mapa de Calor ponga primero». Es oportunidad de venta cruzada para Ventas.
- **Calendario y fechas:** no van en el deck (§4.23). Datos para Ventas y el kickoff: el equipo sale de vacaciones el 20/12/2026 y la decisión se retoma la segunda semana de enero de 2027, con arranque a inicios de año; el decisor pidió la propuesta y la presentación esta misma semana para alinear antes a su equipo.
- **Pago:** sin hoja de facilidad de pago (`omitir: pago`, regla de Ivana del 13/11/2026). El deck queda en 8 slides.
- **Cuadro «Impacto»:** enfoque `operacion` por criterio estándar; falta que Ivana lo confirme. División Educación y sin alianza: criterio estándar, sin confirmar (agencia boutique de 18 personas, primer contacto). Sin personas nombradas del cliente.
- **Asesora:** Verónica Rubio, Business development, con el cargo, correo y teléfono de su firma del correo del 17/12/2026.

## Reglas aplicadas (resumen; detalle en plantillas/habilidades-compacto.md, plantillas/deteccion-compacto.md y CLAUDE.md §4.21 a §4.23)

- **Orden = las preguntas del cliente** (Ventas, 2026-10-07): qué hago y para qué · cómo · cómo trabajamos · qué recibo · qué retorno espero · cuánto cuesta · cómo se paga · qué sigue y a quién escribo. La inversión es la antepenúltima.
- **Sin semanas, sesiones ni fechas** (Keiber, 2026-10-08): el calendario, el número de sesiones y su duración se acuerdan en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12). La duración se dice en horas y la ruta, por fases o etapas.
- **Lenguaje del cliente**: sin «proceso base», «Frente A», «S1-S3», «carril» ni «8 de 15 h»; «valor» o «inversión», nunca «precio» ni «costo»; cada cifra dice de qué es y la entiende quien no estuvo en la reunión. Sin repetir información entre slides.
- Sin Metodología ABR ni Equipo facilitador (§4.10a); «Cómo trabajamos» explica los pasos, por qué en ese orden, cómo funciona en la práctica (límites incluidos) y cómo se cuidan los datos.
- El nombre del proyecto (titular de portada) es una frase-objetivo estilo título de tesis, y la propuesta se presenta como proyecto, no como capacitación.
- Detección (`plantillas/deteccion-compacto.md`, Keiber 2026-10-08): sin frentes ni áreas prioritarias antes de detectar (lo que el cliente señaló como interés guía la conversación, no la estructura); cada departamento por separado, con su líder y su mano derecha, sin tarea previa; horas en global, sin reparto por área; logros inmediatos cuando el proceso o el área lo permite, sin decir cuántos; entregables nombrados, sin conteos.
- Retorno esperado (módulo `retorno` de `datos.json`): sin estudios ni citas de la web. En modo método explica cómo se estima el retorno de cada oportunidad y qué decide el cliente con el Informe Final, sin compromiso de resultado; en modo cifras muestra solo datos del cliente con su tipo (medido, declarado, estimación).
- Montos de inversión, descuento, total: vacíos, los llena ventas.

## Pendientes

- Servicio: confirmar las 35 h internas (arranque 1, nivelación 2, levantamiento 32 a 4 h por área) y si Administración pide más horas.
- Verónica: confirmar con How2 cuántas personas tienen Medios y Operaciones (3 en total sin detallar) y quién lidera Operaciones (la directora no estuvo en la reunión).
- Verónica: enviar también la presentación de los servicios de Intezia que Jorge pidió en la reunión (para alinear a su equipo antes del 20/12); no es parte de este PDF.
- Ventas llena inversión, descuento y total del proyecto; moneda REF.
- Ivana: confirmar el enfoque del cuadro «Impacto» (operación), la división Educación, la alianza (no) y la nivelación de 2 h dentro de la Detección.
- Ivana: registrar DET-086 (How2) en NocoDB y en el codificador.
- Confirmar con el decisor si estará en la presentación de la propuesta (la ficha dice «por confirmar»); la reunión de presentación sería la segunda semana de enero.

## Flujo de generación

```bash
python3 scripts/generar-habilidades-compacto.py how2-det086      # datos.json -> index.html, acroforms.json, programa.md
bash scripts/pdf-habilidades-compacto.sh how2-det086             # verifica, genera el PDF y ajusta los campos
```
