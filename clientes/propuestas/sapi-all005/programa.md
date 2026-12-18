# Programa interno · Servicio Autónomo de la Propiedad Intelectual (SAPI) · Servicio de Detección, Habilidades y Políticas (ALL-005)

> Documento interno (no se muestra al cliente). **Generado** por `scripts/generar-habilidades-compacto.py` desde `datos.json` (formato de Detección, `plantillas/deteccion-compacto.md`): no editar a mano.
> Fuente del insumo: Correo de Jean Iovino (16/12/2026) y respuestas de Keiber Quintana (17/12/2026); sin transcripción de la reunión.

## 1. Horas (internas: el deck solo dice las de levantamiento, en global)

| Etapa | Horas | En el deck |
|---|---|---|
| Arranque | 0 | sin horas |
| Nivelación | 6 | sin horas ni grupos |
| Levantamiento | 32 | «32 horas», sin reparto por área |
| **Total de referencia para cotizar** | **38** | no se muestra |

Sin semanas ni sesiones en la propuesta (Keiber, 2026-10-08): el número de sesiones, su duración, los grupos de la nivelación y el calendario se acuerdan en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12). Las horas de levantamiento se reparten según lo que necesite cada departamento.

## 2. Qué se audita

- **Áreas (como las nombra el cliente)**: Todas las áreas del SAPI.
- **Foco**: Partimos de cómo trabaja hoy cada área y de cuánto tarda en sus procesos: es el punto de partida que se compara al final.
- **Para qué**: Ver la operación real (Cómo trabaja hoy cada área y cuánto tarda en sus procesos.); Medir antes y después (Un punto de partida medido, para comparar el mismo proceso cuando el equipo ya use la IA.); Invertir con criterio (Cuántas licencias de Gemini conviene tener y para qué puestos.); Gobernar el uso (Reglas internas claras para usar la IA y cuidar la información de la institución.).
- **Logros inmediatos**: se realizan cuando el proceso o el área lo permite; la propuesta no dice cuántos (Ivana, 2026-11-13). Un proceso de mucho esfuerzo pasa al mapa.

## 3. Ruta por etapas (slide 3)

1. **Arranque**: Alcance, responsables y calendario con la dirección. Los líderes se nivelan en IA.
2. **Levantamiento**: Área por área, con su líder y quien trabaja. Se mide cuánto tarda cada proceso. · 32 horas de levantamiento, repartidas según lo que necesite cada departamento.
3. **Priorización**: Intezia cruza lo levantado y arma el Mapa de Calor con el punto de partida.
4. **Formación**: Todo el equipo se forma en Gemini y, en paralelo, se redacta la política de IA.
5. **Seguimiento**: A los 30, 60 y 90 días se miden de nuevo los mismos procesos y se comparan.
6. **Informe Final**: Antes y después, licencias recomendadas y hoja de ruta, presentados a la dirección.

## 4. Entregables (slide 5)

- Al arrancar · **Alcance y calendario**: Acordados con la dirección: responsable de cada área y orden de las auditorías.
- En el levantamiento · **Logros inmediatos**: Construidos con el equipo de cada área y en uso desde el primer día, cuando el proceso o el área lo permite.
- Al cierre · **Mapa de Calor y punto de partida**: Las oportunidades en un solo mapa, con el tiempo actual de cada proceso para comparar al final.
- Al cierre · **Formación en Gemini para todos**: 8 horas para cada una de las 250 personas, con práctica sobre su trabajo real.
- Al cierre · **Política de uso de IA**: Diagnóstico de madurez, manual de políticas, matriz de riesgos, marco de gobernanza y Brújula IA.
- Al cierre · **Informe Final y hoja de ruta**: El antes y el después de los procesos medidos, las licencias de Gemini que conviene tener y qué sigue.
- Caja editable «Para todo el proyecto»: Ficha de levantamiento de cada departamento; Presentación del Informe Final a la dirección.
- Caja editable «Valor inmediato»: Logros inmediatos en uso antes de cerrar; Equipo formado y política de uso aprobada; Datos medidos para decidir las licencias.

## 5. Fuera de alcance

- Licencias de Gemini: no están en la inversión; el Informe Final dice cuántas hacen falta y las contrata el SAPI.
- Cambios en los sistemas del SAPI: el levantamiento no los modifica.
- Construcción de soluciones por proceso: se cotiza aparte con los resultados del Informe Final.

## 6. Supuestos a confirmar

- Pedido de Keiber Quintana (17/12/2026): una sola propuesta completa, código ALL-005, división Educación (provisional, la ajusta con María), todos los servicios en un solo proyecto, sin montos (los cotiza María con la propuesta). El código ALL- identifica los planes integrales de 4 servicios (§4.1b); este combina 3, así que `meta.json` queda con servicio `deteccion` (§4.1a), como ALL-004. Formato de Detección con el rótulo «Servicio de Detección, Habilidades y Políticas».
- Insumo: el correo de Jean Iovino del 16/12/2026 con el resumen de la reunión con el director del SAPI. No hay ficha ni transcripción (§4.23 pide ambas): las cifras son las que Jean dio y los supuestos de dimensionamiento son suyos. Los 400 trabajadores son dato del cliente; los 250 son un número de trabajo de Jean que el cliente debe confirmar.
- Áreas: el SAPI no ha entregado su organigrama, así que el alcance dice «Todas las áreas del SAPI» (§4.22: las áreas van como las nombra el cliente; aquí no hay nombres). Las 32 h de levantamiento salen de 4 h por área (lineamiento de empresa/politicas-comerciales.md) con el supuesto de 8 áreas de Jean. Si el organigrama trae más áreas o departamentos, las horas se recalculan. Nivelación de líderes: 6 h internas (referencia del Tabulador), no se muestran.
- Gemini: Keiber (17/12/2026) pidió nombrarlo porque es lo que tiene el cliente, sin confirmarlo con el cliente. No se afirma que el SAPI ya lo use o lo haya contratado (§4.11): las licencias quedan fuera de la inversión y el Informe Final recomienda cuántas.
- Medición: el «antes» se recoge en el levantamiento (lo que cuentan los líderes más lo que Intezia recoge en la detección, por decisión de Keiber) y el «después» dentro del seguimiento 30-60-90 de Habilidades. Cada dato se rotula medido o declarado (§4.17). Sin cifras de retorno: el cliente no dio volúmenes ni tiempos (§4.21), modo método.
- Habilidades: 250 personas en nivel Fundamentals, 8 h por persona. Los grupos (10 de 25 en el supuesto de Jean) no se muestran: se acuerdan en el kickoff (§4.23). El tabulador pide un colchón de horas extra cuando el mismo contenido se dicta a varios grupos; queda para María en la cotización.
- Políticas: se cotiza por entregable, no por horas; los entregables son los de `empresa/tipos-de-documento.md §0.1`. Se construye en paralelo con Habilidades y siempre después de detectar (Keiber, 17/12/2026). Sin horas en la propuesta.
- Retorno: modo método, sin estudios ni cifras externas. Impacto «operación», elegido por mí, por confirmar con Ivana.
- Valor por servicio (`inversion.partes`): tres cajas vacías (Detección, Habilidades, Políticas) porque cada servicio se cotiza con una base distinta; la regla pide confirmar con Ivana si se usa. Sin facilidad de pago (regla de Ivana del 17/11/2026); los montos los pone María en Adobe Reader.
- Confidencialidad: Jean pidió que esto quede entre cuatro personas. El deck no menciona al SAIME, a Hendrick Perdomo ni a ninguna fase futura que no esté en la reunión.

## 7. Cómo trabajamos (slide 4)

**Por qué en este orden:** Primero se nivela a los líderes y se levanta cada departamento por separado, para medir el punto de partida. Con la foto completa se forma a todo el equipo y se redacta la política en paralelo. Al final se repite la medición y se contrasta con ese punto de partida.

- **Entrevistamos**: Al líder de cada departamento y a su mano derecha.
- **Mapeamos**: Procesos, tiempos, herramientas y cuellos de botella del día a día.
- **Construimos**: Un logro inmediato en el momento, cuando el proceso lo permite.
- **Priorizamos**: Cada oportunidad por impacto, esfuerzo y riesgo.

- En la práctica, **Sin tarea previa**: Los líderes no preparan nada antes: todo se levanta en la conversación.
- En la práctica, **Un espacio por departamento**: Nadie espera mientras otra área expone sus procesos.
- En la práctica, **Sin forzar soluciones**: Si un proceso exige mucho esfuerzo, no se resuelve en el momento: pasa al Mapa de Calor con su prioridad.
- Datos: Cuidamos la información del SAPI: nada confidencial, como expedientes de trámites o datos de solicitantes, entra a la IA sin su visto bueno.
- Quién construye: Intezia levanta, forma y redacta junto a cada líder. El área de tecnología del SAPI autoriza los accesos y la dirección aprueba la política.

**Logística:** modalidad: Presencial en el SAPI o virtual, según cada área; se acuerda en la reunión de arranque. · participantes: Líder y mano derecha por departamento; 250 personas en la formación; la dirección en la política. · ritmo: Las jornadas se agendan sin frenar la operación diaria de cada área. · arranque: La fecha la fija la dirección del SAPI al confirmar la propuesta..

## 8. Retorno esperado (slide 6)

Modo **metodo**. La slide no cita estudios ni referencias de la web ni promete retorno.

Pasos del método: Volumen; Tiempo de hoy; Tiempo después; Horas recuperadas; Prioridad.

## 9. Impacto (cuadro de «Lo que se llevan», slide 5)

Enfoque decidido con Ivana: **operacion**. El impacto es de tiempo, calidad, servicio o ventas; no toca a las personas.

> El SAPI ve cuánto tarda hoy cada proceso y cuánto cambia cuando su equipo ya usa la IA con reglas claras. Con esas cifras medidas, decide con datos cómo seguir.

## 10. Próximos pasos (slide 8)

Asesora comercial que ve el cliente: María Iribarren, Directora comercial · miribarren@intezia.com · +58 414 0570056.

