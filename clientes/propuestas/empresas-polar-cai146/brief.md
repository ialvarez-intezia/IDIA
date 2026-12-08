# Brief · Empresas Polar · Servicio de Habilidades (CAI-146)

> Generado por `scripts/generar-habilidades-compacto.py` la primera vez (no se sobrescribe después, salvo el bloque marcado como automático). Completar a mano lo que falte; los datos del deck viven en `datos.json`.

## Datos administrativos

- **Cliente**: Empresas Polar
- **Slug**: `empresas-polar-cai146`
- **División Intezia**: `educacion`
- **Servicio (§4.1a)**: `habilidades`
- **Alianza**: `no`
- **Tipo de documento**: categoría de catálogo Capacitación In-Company (`CAI-146`), presentada al cliente como **propuesta de proyecto**; formato compacto de 8 slides (con hoja de inversión (campos de monto vacíos para ventas))
- **Eje temático**: Formar a 7 personas del equipo de tecnología de Empresas Polar como administradores de n8n, con integraciones a SAP, Google Cloud y Google Workspace, y como replicadores de lo aprendido en otros grupos de la empresa
<!--auto:inicio-->
- **Alcance**: 12 entregables en 6 módulos · 24 h de trabajo · seguimiento a 30, 60 y 90 días
- **Orden de las slides**: 1 Portada · 2 Alcance · 3 Ruta · 4 Cómo trabajamos · 5 Entregables · 6 Retorno · 7 Inversión · 8 Próximos pasos
- **Asesora comercial que ve el cliente (última slide)**: María Iribarren, Directora comercial · miribarren@intezia.com · +58 414 0570056
<!--auto:fin-->
- **Estado**: `Borrador`
- **Insumos (CLAUDE.md §4.23)**: Ficha de Levantamiento + transcripción de la reunión con el cliente (indicar la fecha de cada una y qué se tomó de cada una). Si se contradicen, manda la transcripción; el resumen o correo de la asesora no define la estructura de la propuesta.
- **fecha_arranque_deseada**: (preguntar; se usa en el kickoff, no en la propuesta: la propuesta no lleva fechas, semanas ni sesiones)
- **resultados_esperados**: (preguntar; sin esta respuesta no se agrega ROI, no se inventa)

## Origen y fuente

- **Origen**: Transcripción de la reunión con Empresas Polar del 08/12/2026 (equipo de tecnología y formación) e instrucciones de Keiber Quintana: 24 h como base, sobre las 12 h que se mencionaron en la reunión como media de referencia
- **Fuente del insumo**: Transcripción de la reunión del 08/12/2026; sin ficha de levantamiento
- Las tablas completas (solución, horas C/T/A, fase) están en `programa.md`, generado desde `datos.json` con las sumas calculadas.

## Decisiones y supuestos (confirmar con el usuario)

- Insumo: transcripción de la reunión del 08/12/2026 (María Iribarren, Keiber Quintana, el equipo de tecnología y formación de Empresas Polar); sin ficha de levantamiento. Si algo contradice la transcripción, manda la transcripción (§4.23). Las etiquetas de hablante son poco fiables: las cifras (7 personas, 2 h diarias) se atribuyeron por contexto.
- Horas: **24 h como base**, decisión de Keiber (08/12/2026): sobre las 12 h que María mencionó como media de referencia de un proyecto de automatización. 6 módulos de 4 h con 2 entregables de 2 h cada uno. El cliente propuso unas 2 h por jornada; cómo se reparten las horas y las jornadas va al kickoff (§4.23), no al deck.
- Alcance técnico: administración de n8n e integraciones con SAP (el sistema de gestión), Google Cloud y Google Workspace, como lo pidió el cliente. Los flujos de práctica son los 3 a 5 que el equipo ya tiene (de muchos pasos); se traen al kickoff y Intezia lleva la propuesta de cada uno. Los módulos 3 y 4 dependen de los accesos y de la versión de SAP.
- Presencial en las instalaciones, como pidió el cliente; si n8n no está instalado a tiempo, Intezia dispone un acceso solo para la formación (ofrecido por María en la reunión).
- Material: presentaciones, cuaderno de práctica y ebook, en formato reutilizable en la plataforma de formación de la empresa; se ofreció en la reunión y se incluyó como entregable transversal. Las cápsulas de video no se prometen: confirmar con Ivana.
- Seguimiento 30-60-90 incluido por ser estándar de Habilidades y por lo dicho en la reunión; certificado de asistencia de INTEZIA, no universitario. Sin facilidad de pago (regla permanente). Impacto «operacion» es supuesto mío (equipo técnico, sin hablar de personas): confirmar con Ivana. Educación y sin alianza son supuestos míos.
- Fuera de esta propuesta: la formación de usuarios avanzados de otras áreas (100 a 200 personas, segundo proyecto que el cliente ve para más adelante) y el despliegue masivo en su plataforma de formación. No va en el deck: el arranque en la segunda semana de enero (Intezia vuelve el 11 de enero) ni las 2 h diarias.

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

- Valor, descuento y total: campos vacíos para Ventas.
- Aval universitario (doble certificación): María lo consulta con los aliados y avisa a Cristina; puede subir la tarifa y demorar el inicio. No va en el deck.
- Versión de SAP y modalidad de n8n (nube o servidor propio): sin ellos, el módulo 4 queda genérico.
- Confirmar con Ivana el enfoque de impacto, las cápsulas de video y las 24 h.
- Confirmar los 7 participantes y los 3 a 5 flujos de práctica en el kickoff.
- Confirmar con María si el correo y el teléfono de la última slide siguen vigentes (tomados de la memoria del sistema).
- Educación y sin alianza son supuestos míos: confirmar.

## Flujo de generación

```bash
python3 scripts/generar-habilidades-compacto.py empresas-polar-cai146      # datos.json -> index.html, acroforms.json, programa.md
bash scripts/pdf-habilidades-compacto.sh empresas-polar-cai146             # verifica, genera el PDF y ajusta los campos
```
