# Brief · Katy · Servicio de Habilidades (CAI-160)

> Generado por `scripts/generar-habilidades-compacto.py` la primera vez (no se sobrescribe después, salvo el bloque marcado como automático). Completar a mano lo que falte; los datos del deck viven en `datos.json`.

## Datos administrativos

- **Cliente**: Katy
- **Slug**: `uba-cai160`
- **División Intezia**: `educacion`
- **Servicio (§4.1a)**: `habilidades`
- **Alianza**: `no`
- **Tipo de documento**: categoría de catálogo Capacitación In-Company (`CAI-160`), presentada al cliente como **propuesta de proyecto**; formato compacto de 8 slides (con hoja de inversión (campos de monto vacíos para ventas))
- **Eje temático**: Construir el Cerebro Digital de Katy, que reúne su marca personal, sus clientes de consultoría y su academia de dirección comercial, y el de una persona de su equipo
<!--auto:inicio-->
- **Alcance**: 7 soluciones en 2 Cerebros Digitales · 18 h de trabajo · seguimiento a 30, 60 y 90 días
- **Orden de las slides**: 1 Portada · 2 Alcance · 3 Ruta · 4 Cómo trabajamos · 5 Entregables · 6 Retorno · 7 Inversión · 8 Próximos pasos
- **Asesora comercial que ve el cliente (última slide)**: María Iribarren, Directora comercial · miribarren@intezia.com · +58 414 0570056
<!--auto:fin-->
- **Estado**: `Borrador`
- **Insumos (CLAUDE.md §4.23)**: Ficha de Levantamiento + transcripción de la reunión con el cliente (indicar la fecha de cada una y qué se tomó de cada una). Si se contradicen, manda la transcripción; el resumen o correo de la asesora no define la estructura de la propuesta.
- **fecha_arranque_deseada**: (preguntar; se usa en el kickoff, no en la propuesta: la propuesta no lleva fechas, semanas ni sesiones)
- **resultados_esperados**: (preguntar; sin esta respuesta no se agrega ROI, no se inventa)

## Origen y fuente

- **Origen**: Correo de María Iribarren (16/12/2026) tras la reunión presencial del 15/12/2026 en la sede de la UBA (San Joaquín de Turmero, Aragua). Sin transcripción ni Ficha de Levantamiento
- **Fuente del insumo**: Correo de Ventas (16/12/2026); sin transcripción ni ficha
- Las tablas completas (solución, horas C/T/A, fase) están en `programa.md`, generado desde `datos.json` con las sumas calculadas.

## Decisiones y supuestos (confirmar con el usuario)

- Fuente: correo de María (16/12/2026); la reunión fue presencial y no hay transcripción ni Ficha de Levantamiento. Se recomienda a Ventas acompañar siempre los requerimientos con la ficha, para mayor precisión y contexto.
- Propuesta aparte de la de la universidad (DET-087). Habilidades, Educación y sin alianza: supuestos míos, por confirmar. Cliente: «Katy», sin apellido (María lo confirma).
- Horas (estimación mía, por confirmar con Ivana): 12 h para el cerebro de Katy (marca, clientes y academia, 3 h cada capa más 3 h de rutinas y documentación) y 6 h para la persona del equipo (estándar de 6 h por Cerebro Digital). Total 18 h. El nombre de esa persona lo confirma María.
- Edición de los 3 diplomados grabados y avatar: queda como siguiente etapa. Recomiendo proponerlo como módulo aparte, una vez dimensionado (cantidad de horas grabadas, herramienta de avatar y equipo de edición); es respuesta pendiente de Ivana a la pregunta de María. Página web de la academia y agentes del centro de atención, para después.
- Herramienta: Claude (interés de la UBA) con ruta de continuidad en Gemini, por trabajar con Google. Sin VPN ni verificación. Sin tarjetas de licencias: no hay valores verificados.
- Impacto «operacion» (por confirmar con Ivana). Seguimiento 30-60-90 incluido; sin facilidad de pago (regla de Ivana); sin certificado.
- Sin semanas, sesiones ni fechas (§4.23). Modalidad presencial, ida y vuelta desde Caracas (interno).

## Reglas aplicadas (resumen; detalle en plantillas/habilidades-compacto.md, plantillas/deteccion-compacto.md y CLAUDE.md §4.21 a §4.23)

- **Orden = las preguntas del cliente** (Ventas, 2026-10-07): qué hago y para qué · cómo · cómo trabajamos · qué recibo · qué retorno espero · cuánto cuesta · cómo se paga · qué sigue y a quién escribo. La inversión es la antepenúltima.
- **Sin semanas, sesiones ni fechas** (Keiber, 2026-10-08): el calendario, el número de sesiones y su duración se acuerdan en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12). La duración se dice en horas y la ruta, por fases o etapas.
- **Lenguaje del cliente**: sin «proceso base», «Frente A», «S1-S3», «carril» ni «8 de 15 h»; «valor» o «inversión», nunca «precio» ni «costo»; cada cifra dice de qué es y la entiende quien no estuvo en la reunión. Sin repetir información entre slides.
- Sin Metodología ABR ni Equipo facilitador (§4.10a); «Cómo trabajamos» explica los pasos, por qué en ese orden, cómo funciona en la práctica (límites incluidos) y cómo se cuidan los datos.
- El nombre del proyecto (titular de portada) es una frase-objetivo estilo título de tesis, y la propuesta se presenta como proyecto, no como capacitación.
- Los casos de éxito ya logrados solo se citan con fuente documentada del propio cliente (`metodo.ejemplos[].fuente`); la contratación evitada se plantea como probabilidad, nunca como compromiso. El dolor de la portada solo usa hechos que las soluciones del alcance resuelven (`resuelto_por`).
- Retorno esperado (módulo `retorno` de `datos.json`; va antes de la inversión): sin estudios ni citas de la web. En modo método explica cómo se calculará; en modo cifras muestra solo datos del cliente con su tipo (medido, declarado, estimación). La medición se ata a la línea base del arranque y al seguimiento a 30, 60 y 90 días, sin semanas. Datos: `retorno-captura.xlsx` (`scripts/habilidades-retorno-xlsx.py`).
- Montos de inversión, descuento, total: vacíos, los llena ventas.

## Pendientes

- Valor, descuento y total: campos vacíos para Ventas (en REF).
- Apellido de Katy y nombre y cargo de la persona de su equipo.
- Ficha de Levantamiento.
- Confirmar con Ivana horas, impacto, división y alianza, y si la edición de diplomados va aparte.
- Ver si las 3 capas caben en 12 h con los datos reales de sus clientes y su academia.

## Flujo de generación

```bash
python3 scripts/generar-habilidades-compacto.py uba-cai160      # datos.json -> index.html, acroforms.json, programa.md
bash scripts/pdf-habilidades-compacto.sh uba-cai160             # verifica, genera el PDF y ajusta los campos
```
