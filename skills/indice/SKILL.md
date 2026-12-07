---
name: indice
description: "Índice de los 40 formularios (parte 3 de 8) de escritos procesales civiles (demanda, contestación, prueba, vista, recusación, encabezamientos). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Escritos procesales civiles: índice de formularios (parte 3 de 8)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-proceso-civil-espana-parte-3:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 3 de 8** de «Escritos del proceso civil (LO 1/2025) · España». Aquí están: Contestaciones, oposiciones y alegaciones (parte), Solicitudes y expedientes (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-proceso-civil-espana` (Demandas, interposiciones y peticiones iniciales, Recursos e impugnaciones (parte)); `modelos-proceso-civil-espana-parte-2` (Recursos e impugnaciones (parte), Contestaciones, oposiciones y alegaciones (parte)); `modelos-proceso-civil-espana-parte-4` (Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-5` (Solicitudes y expedientes (parte), Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-6` (Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-7` (Escritos de trámite (parte), Actos y resoluciones de la Administración o del órgano judicial, Contratos, escrituras y documentos (parte)); `modelos-proceso-civil-espana-parte-8` (Contratos, escrituras y documentos (parte), Comunicaciones, requerimientos y reclamaciones, Otros). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Contestaciones, oposiciones y alegaciones (20)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 993 | Alegaciones complementarias y de aclaración | 2013 | `alegaciones-complementarias-aclaracion-993` |
| 995 | Alegar demanda o contestación defectuosa en la audiencia previa | 2013 | `alegar-demanda-contestacion-defectuosa-audiencia-previa-995` |
| 996 | Excepciones procesales alegadas en la audiencia previa del ordinario | 2013 | `excepciones-procesales-alegadas-audiencia-previa-996` |
| 1043 | Alegaciones del demandante sobre cuestiones procesales | 2013 | `alegaciones-demandante-sobre-cuestiones-procesales-1043` |
| 1046 | Alegaciones a la oposición: modelo general | 2013 | `alegaciones-oposicion-modelo-general-1046` |
| 1069 | Alegaciones sobre la competencia del Tribunal Supremo en la admisión | 2013 | `alegaciones-sobre-competencia-tribunal-supremo-admision-1069` |
| 1085 | Oposición a la impugnación del reconocimiento de justicia gratuita | 2013 | `oposicion-impugnacion-reconocimiento-justicia-gratuita-1085` |
| 1092 | Alegaciones sobre la acumulación de procesos | 2013 | `alegaciones-sobre-acumulacion-procesos-1092` |
| 1124 | Oponerse a la recusación de jueces y magistrados: modelo general | 2013 | `oponerse-recusacion-jueces-magistrados-modelo-general-1124` |
| 1143 | Contestación del propietario a la comunidad: abuso de derecho | 2013 | `contestacion-propietario-comunidad-abuso-derecho-1143` |
| 1204 | Alegaciones a la solicitud de suspensión | 2013 | `alegaciones-solicitud-suspension-1204` |
| 1261 | Contestar a la denegación de prórroga | 2013 | `contestar-denegacion-prorroga-1261` |
| 1283 | Contestación al requerimiento para liquidar impuestos | 2013 | `contestacion-requerimiento-liquidar-impuestos-1283` |
| 1333 | Contestación a demanda de impugnación de acuerdo lesivo o perjudicial | 2013 | `contestacion-demanda-impugnacion-acuerdo-lesivo-1333` |
| 1343 | Contestación a demanda de impugnación de acuerdo contrario a la ley o los estatutos | 2013 | `contestacion-demanda-impugnacion-acuerdo-contrario-ley-1343` |
| 1397 | Contestación del propietario que construyó en zona común | 2013 | `contestacion-propietario-construyo-zona-comun-1397` |
| 1461 | Contestación a la demanda con excepción de cosa juzgada | 2014 | `contestacion-demanda-excepcion-cosa-juzgada-1461` |
| 1479 | Contestación a demanda arbitral por falta de validez del convenio | 2014 | `contestacion-demanda-arbitral-falta-validez-convenio-1479` |
| 1481 | Contestación a demanda arbitral sobre el fondo | 2014 | `contestacion-demanda-arbitral-sobre-fondo-1481` |
| 1491 | Contestación a la reconvención en arbitraje de consumo | 2014 | `contestacion-reconvencion-arbitraje-consumo-1491` |

## Solicitudes y expedientes (20)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 2 | Proposición de prueba y citación de testigos o peritos a la vista del juicio verbal | 2026 | `proposicion-prueba-citacion-testigos-peritos-vista-2` |
| 45 | Solicitar la celebración de la vista por videoconferencia | 2024 | `solicitar-celebracion-vista-videoconferencia-45` |
| 54 | Solicitud de amparo al colegio de la abogacía por un letrado | 2023 | `solicitud-amparo-colegio-abogacia-letrado-54` |
| 134 | Determinación de la cantidad líquida de una sentencia con reserva de liquidación | 2022 | `determinacion-cantidad-liquida-sentencia-reserva-134` |
| 162 | Deducción de testimonios en un procedimiento civil | 2021 | `deduccion-testimonios-procedimiento-civil-162` |
| 265 | Averiguación de domicilio | 2020 | `averiguacion-domicilio-265` |
| 267 | Solicitud del certificado de eficiencia energética del edificio | 2020 | `solicitud-certificado-eficiencia-energetica-edificio-267` |
| 308 | Solicitud de actuación civil urgente durante el estado de alarma por coronavirus | 2020 | `solicitud-actuacion-civil-urgente-durante-estado-alarma-308` |
| 319 | Citación del demandado por edictos | 2020 | `citacion-demandado-edictos-319` |
| 401 | Suspensión del procedimiento por solicitud de justicia gratuita ante el LAJ | 2019 | `suspension-procedimiento-solicitud-justicia-gratuita-401` |
| 411 | Solicitud de declaración de mejor fortuna a la Comisión de Asistencia Jurídica Gratuita | 2018 | `solicitud-declaracion-mejor-fortuna-comision-asistencia-411` |
| 413 | Notificación al vendedor de la demanda de evicción | 2018 | `notificacion-vendedor-demanda-eviccion-413` |
| 476 | Nombramiento de traductor | 2017 | `nombramiento-traductor-476` |
| 494 | Impulso procesal en el proceso declarativo | 2017 | `impulso-procesal-proceso-declarativo-494` |
| 628 | Reconocimiento en España de sentencia rusa (Convenio España-URSS de 1990) | 2016 | `reconocimiento-espana-sentencia-rusa-convenio-espana-628` |
| 643 | Certificación del art. 15 del Convenio de La Haya de 1980 | 2015 | `certificacion-art-15-convenio-haya-1980-643` |
| 680 | Citación judicial de testigos a la comparecencia | 2015 | `citacion-judicial-testigos-comparecencia-680` |
| 686 | Nombramiento de tercer perito | 2015 | `nombramiento-tercer-perito-686` |
| 689 | Revocación o cese de nombramientos | 2015 | `revocacion-cese-nombramientos-689` |
| 690 | Exhibición de libros de quienes deben llevar contabilidad | 2015 | `exhibicion-libros-quienes-deben-llevar-contabilidad-690` |
