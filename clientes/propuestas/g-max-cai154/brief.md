# Brief · G-MAX · Servicio de Habilidades (CAI-154)

> Generado por `scripts/generar-habilidades-compacto.py` la primera vez (no se sobrescribe después, salvo el bloque marcado como automático). Completar a mano lo que falte; los datos del deck viven en `datos.json`.

## Datos administrativos

- **Cliente**: G-MAX
- **Slug**: `g-max-cai154`
- **División Intezia**: `educacion`
- **Servicio (§4.1a)**: `habilidades`
- **Alianza**: `no`
- **Tipo de documento**: categoría de catálogo Capacitación In-Company (`CAI-154`), presentada al cliente como **propuesta de proyecto**; formato compacto de 8 slides (con hoja de inversión (campos de monto vacíos para ventas))
- **Eje temático**: Reconstruir con IA el inventario que G-MAX perdió en Odoo, a partir de la información manual que conserva, hasta tener un saldo confiable por producto para cargar como inventario inicial
<!--auto:inicio-->
- **Alcance**: 5 entregables en 5 bloques · 28 h de trabajo · sin seguimiento
- **Orden de las slides**: 1 Portada · 2 Alcance · 3 Ruta · 4 Cómo trabajamos · 5 Entregables · 6 Retorno · 7 Inversión · 8 Próximos pasos
- **Asesora comercial que ve el cliente (última slide)**: María Iribarren, Directora comercial · miribarren@intezia.com · +58 414 0570056
<!--auto:fin-->
- **Estado**: `Borrador`
- **Insumos (CLAUDE.md §4.23)**: Ficha de Levantamiento + transcripción de la reunión con el cliente (indicar la fecha de cada una y qué se tomó de cada una). Si se contradicen, manda la transcripción; el resumen o correo de la asesora no define la estructura de la propuesta.
- **fecha_arranque_deseada**: (preguntar; se usa en el kickoff, no en la propuesta: la propuesta no lleva fechas, semanas ni sesiones)
- **resultados_esperados**: (preguntar; sin esta respuesta no se agrega ROI, no se inventa)

## Origen y fuente

- **Origen**: Solicitud de G-MAX a Intezia por la pérdida de la data de inventario; levantamiento de David (2 h en la clínica) y su estimación de horas: 20 h para la etapa 1 y 8 h para el cierre
- **Fuente del insumo**: Solicitud de G-MAX y estimación de horas del consultor; sin ficha de levantamiento
- Las tablas completas (solución, horas C/T/A, fase) están en `programa.md`, generado desde `datos.json` con las sumas calculadas.

## Decisiones y supuestos (confirmar con el usuario)

- Insumo: la solicitud de G-MAX (pérdida de la data de inventario en Odoo; solo queda información manual) y el resumen de David tras 2 h de levantamiento en la clínica. Sin transcripción ni ficha de levantamiento a la mano: si algo contradice la transcripción, manda la transcripción (§4.23).
- Horas: 28 h en total, según la estimación de David: etapa 1 de 20 h (5 h órdenes de compra contra Odoo, 4 h códigos y maestro, 8 h inventario teórico, 3 h hoja de conteo) y cierre de 8 h tras el conteo físico. Se mapean a las 3 fases: F1 = 9 h, F2 = 11 h, F3 = 8 h.
- Fechas fuera del deck (§6 «Ruta»): David ofreció a G-MAX un avance de la etapa 1 para el viernes 18 de diciembre de 2026 y el inventario final con corte al 31 de diciembre, para cargarlo como inventario inicial del 1 de enero de 2027. Van al kickoff y al correo de envío, no a las láminas.
- Nombres de personas del cliente (Tecnología, compras, la contacta) no se exponen en el deck: se habla de roles.
- Sin garantía 30-60-90, `seguimiento.tipo = ninguno`: es un proyecto de 28 h de reconstrucción y la estimación de David no la incluye. Confirmar con Ivana. Sin facilidad de pago (regla permanente).
- Valor por parte: dos cajas (etapa 1 y etapa de cierre) para que Ventas cotice cada una por separado, porque la de cierre depende de que la clínica termine el conteo; la suma sale sola. Educación y sin alianza son supuestos míos: confirmar.
- Retorno en modo método y enfoque de impacto «operación» (la reconstrucción no habla de personas): confirmar con Ivana. El deck no promete tiempos recuperados ni cifras de la clínica.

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

- Valor, descuento y total (y valor de cada parte): campos vacíos para Ventas.
- Confirmar con David que «con IA» describe la herramienta que usará (la estimación dice «archivo de existencias en Excel»).
- Confirmar con Tecnología si Intezia tendrá algún acceso a Odoo o solo recibe archivos; el deck dice que se trabaja con los archivos que entrega Tecnología.
- Confirmar con María Iribarren si el correo y el teléfono de la última slide siguen vigentes.
- Avisar a la clínica que la fecha del avance (18 de diciembre) depende de recibir las existencias y las órdenes a tiempo.

## Flujo de generación

```bash
python3 scripts/generar-habilidades-compacto.py g-max-cai154      # datos.json -> index.html, acroforms.json, programa.md
bash scripts/pdf-habilidades-compacto.sh g-max-cai154             # verifica, genera el PDF y ajusta los campos
```
