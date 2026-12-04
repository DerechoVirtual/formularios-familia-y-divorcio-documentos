---
name: indice
description: "Índice de los 51 formularios de Familia: separación, divorcio y medidas — Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Familia: separación, divorcio y medidas — Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos: índice de formularios

> Plugin `formularios-familia-y-divorcio-documentos` · 51 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las crisis matrimoniales: separación y divorcio de mutuo acuerdo o contencioso, nulidad matrimonial, convenio regulador, medidas provisionales y definitivas y su modificación, pensión compensatoria, uso de la vivienda familiar y su ejecución, con especialidades forales. Los asuntos de los hijos y la economía familiar tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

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

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-familia-y-divorcio-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-familia-y-divorcio`: Demandas y solicitudes I
- `formularios-familia-y-divorcio-demandas-2`: Demandas y solicitudes II
- `formularios-familia-y-divorcio-demandas-3`: Demandas y solicitudes III
- `formularios-familia-y-divorcio-demandas-4`: Demandas y solicitudes IV
- `formularios-familia-y-divorcio-contestaciones-y-recursos`: Contestaciones y oposiciones y Recursos
- `formularios-familia-y-divorcio-tramite`: Escritos de trámite

### Contratos, pactos y cláusulas (15)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0011 | Convenio regulador que recoge un acuerdo alcanzado en mediación | `convenio-regulador-recoge-acuerdo-alcanzado-mediacion-civ-0011` |
| CIV-0184 | Contrato de mediación con acuerdos sobre los efectos del divorcio | `contrato-mediacion-acuerdos-sobre-efectos-divorcio-civ-0184` |
| CIV-0215 | Convenio regulador de un matrimonio mixto entre español y extranjero | `convenio-regulador-matrimonio-mixto-entre-espanol-civ-0215` |
| CIV-0269 | Convenio regulador de divorcio según el Derecho civil de Cataluña | `convenio-regulador-divorcio-segun-derecho-civil-civ-0269` |
| CIV-0277 | Convenio regulador con hijos menores y guarda y custodia exclusiva (propuesta) | `convenio-regulador-hijos-menores-guarda-custodia-civ-0277` |
| CIV-0283 | Convenio regulador de separación según el Derecho civil de Cataluña | `convenio-regulador-separacion-segun-derecho-civil-civ-0283` |
| CIV-0357 | Convenio regulador de separación de hecho en escritura con hijos menores y custodia exclusiva | `convenio-regulador-separacion-hecho-escritura-hijos-civ-0357` |
| CIV-0362 | Convenio regulador de separación con régimen de comunicación de los hijos con los abuelos | `convenio-regulador-separacion-regimen-comunicacion-civ-0362` |
| CIV-0363 | Contrato de resarcimiento de gastos por incumplimiento de promesa de matrimonio | `contrato-resarcimiento-gastos-incumplimiento-promesa-civ-0363` |
| CIV-2199 | Convenio regulador de separación con custodia exclusiva y régimen de visitas | `convenio-regulador-separacion-custodia-exclusiva-civ-2199` |
| CIV-2200 | Convenio regulador de divorcio tras una separación matrimonial previa | `convenio-regulador-divorcio-tras-separacion-civ-2200` |
| CIV-2201 | Convenio regulador de las medidas sobre un hijo no matrimonial | `convenio-regulador-medidas-sobre-hijo-no-matrimonial-civ-2201` |
| CIV-2202 | Convenio regulador para la separación de los cónyuges | `convenio-regulador-separacion-conyuges-civ-2202` |
| CIV-2293 | Convenio regulador de divorcio con hijo muy pequeño y custodia prevista si enferma el custodio | `convenio-regulador-divorcio-hijo-muy-pequeno-custodia-civ-2293` |
| CIV-2298 | Convenio regulador de separación con hijos menores que fija una pensión compensatoria | `convenio-regulador-separacion-hijos-menores-fija-civ-2298` |
### Estatutos, actas, certificaciones y escrituras (14)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0010 | Acta final de mediación con acuerdo en la ejecución de medidas definitivas de un proceso matrimonial | `acta-final-mediacion-acuerdo-ejecucion-medidas-civ-0010` |
| CIV-0029 | Acta final de mediación familiar con acuerdo sobre la pensión compensatoria | `acta-final-mediacion-familiar-acuerdo-sobre-pension-civ-0029` |
| CIV-0081 | Acta notarial de notificación de ruptura y requerimiento para dejar sin efecto la escritura de unión | `acta-notarial-notificacion-ruptura-requerimiento-dejar-civ-0081` |
| CIV-0130 | Escritura de poder especial entre cónyuges para vender un bien ganancial | `escritura-poder-especial-entre-conyuges-vender-bien-civ-0130` |
| CIV-0180 | Escritura de poder especial para contraer matrimonio | `escritura-poder-especial-contraer-matrimonio-civ-0180` |
| CIV-0182 | Escritura de revocación de poder especial para contraer matrimonio | `escritura-revocacion-poder-especial-contraer-matrimonio-civ-0182` |
| CIV-0213 | Acta notarial sobre la vivienda a efectos de reagrupación familiar | `acta-notarial-sobre-vivienda-efectos-reagrupacion-civ-0213` |
| CIV-0220 | Escritura de poder y consentimiento recíprocos entre cónyuges | `escritura-poder-consentimiento-reciprocos-entre-civ-0220` |
| CIV-0222 | Escritura de poder para contraer matrimonio por representante | `escritura-poder-contraer-matrimonio-representante-civ-0222` |
| CIV-0226 | Escritura de disposición de la vivienda privativa que es la habitual del matrimonio | `escritura-disposicion-vivienda-privativa-es-habitual-civ-0226` |
| CIV-0354 | Certificación de la sentencia de nulidad dictada por el tribunal eclesiástico | `certificacion-sentencia-nulidad-dictada-tribunal-civ-0354` |
| CIV-2203 | Escritura por la que un cónyuge vende al otro un bien ganancial o privativo | `escritura-conyuge-vende-otro-bien-ganancial-privativo-civ-2203` |
| CIV-2296 | Escritura de compraventa entre cónyuges de vivienda privativa y ganancial tras la liquidación | `escritura-compraventa-entre-conyuges-vivienda-civ-2296` |
| CIV-2305 | Escritura por la que un cónyuge revoca al otro el poder general de administración y disposición | `escritura-conyuge-revoca-otro-poder-general-civ-2305` |
### Comunicaciones, requerimientos y cartas (22)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0026 | Burofax comunicando un cambio de domicilio | `burofax-comunicando-cambio-domicilio-civ-0026` |
| CIV-0050 | Solicitud de lanzamiento del ocupante en precario de la vivienda familiar tras separación o divorcio | `solicitud-lanzamiento-ocupante-precario-vivienda-civ-0050` |
| CIV-0058 | Solicitud de dispensa pontificia de matrimonio rato y no consumado | `solicitud-dispensa-pontificia-matrimonio-rato-no-civ-0058` |
| CIV-0060 | Solicitud de patrocinio gratuito en un proceso de nulidad matrimonial | `solicitud-patrocinio-gratuito-proceso-nulidad-civ-0060` |
| CIV-0063 | Solicitud de dispensa in favorem fidei para disolver un matrimonio canónico con persona no bautizada | `solicitud-dispensa-in-favorem-fidei-disolver-civ-0063` |
| CIV-0100 | Solicitud de conversión del proceso de separación en divorcio tras la Ley 15 de 2005 | `solicitud-conversion-proceso-separacion-divorcio-tras-civ-0100` |
| CIV-0129 | Solicitud de informe del equipo psicosocial en el divorcio | `solicitud-informe-equipo-psicosocial-divorcio-civ-0129` |
| CIV-0248 | Solicitud de dispensa del impedimento matrimonial de parentesco | `solicitud-dispensa-impedimento-matrimonial-parentesco-civ-0248` |
| CIV-0249 | Solicitud de dispensa de impedimento una vez celebrado el matrimonio | `solicitud-dispensa-impedimento-vez-celebrado-matrimonio-civ-0249` |
| CIV-0271 | Solicitud de extender la inscripción marginal de sentencia de divorcio de otro Estado de la UE | `solicitud-extender-inscripcion-marginal-sentencia-civ-0271` |
| CIV-0285 | Solicitud de actualización de las pensiones fijadas judicialmente | `solicitud-actualizacion-pensiones-fijadas-judicialmente-civ-0285` |
| CIV-0288 | Solicitud de autorización para retirar de la vivienda familiar bienes de uso personal | `solicitud-autorizacion-retirar-vivienda-familiar-civ-0288` |
| CIV-0291 | Solicitud del cónyuge que dejó la vivienda por orden judicial de recuperar sus bienes personales | `solicitud-conyuge-dejo-vivienda-orden-judicial-civ-0291` |
| CIV-0292 | Solicitud de actualizar pensiones pidiendo oficio a la entidad pagadora para certificar los ingresos | `solicitud-actualizar-pensiones-pidiendo-oficio-entidad-civ-0292` |
| CIV-0293 | Solicitud de lanzamiento de la vivienda familiar en proceso matrimonial | `solicitud-lanzamiento-vivienda-familiar-proceso-civ-0293` |
| CIV-0295 | Solicitud de pago de lo embargado, con ampliación automática a nuevos vencimientos de pensiones | `solicitud-pago-lo-embargado-ampliacion-automatica-civ-0295` |
| CIV-0300 | Solicitud conjunta de los cónyuges de suspender el proceso para acudir a mediación | `solicitud-conjunta-conyuges-suspender-proceso-acudir-civ-0300` |
| CIV-0306 | Solicitud al tribunal civil de remitir al eclesiástico certificación del auto de medidas | `solicitud-tribunal-civil-remitir-eclesiastico-civ-0306` |
| CIV-0335 | Solicitud de ampliar las medidas de garantía del embargo a nuevos vencimientos de pensiones | `solicitud-ampliar-medidas-garantia-embargo-nuevos-civ-0335` |
| CIV-0339 | Solicitud conjunta de pasar la separación o divorcio contencioso a procedimiento de mutuo acuerdo | `solicitud-conjunta-pasar-separacion-divorcio-civ-0339` |
| CIV-2235 | Carta al arrendador que comunica la subrogación del cónyuge al que se atribuyó la vivienda familiar | `carta-arrendador-comunica-subrogacion-conyuge-atribuyo-civ-2235` |
| CIV-2238 | Solicitud sin abogado ni procurador de medidas previas a la nulidad, separación o divorcio | `solicitud-sin-abogado-ni-procurador-medidas-previas-civ-2238` |
