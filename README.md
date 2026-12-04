# Familia: separación, divorcio y medidas — Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

> Plugin `formularios-familia-y-divorcio-documentos` · **51 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para las crisis matrimoniales: separación y divorcio de mutuo acuerdo o contencioso, nulidad matrimonial, convenio regulador, medidas provisionales y definitivas y su modificación, pensión compensatoria, uso de la vivienda familiar y su ejecución, con especialidades forales. Los asuntos de los hijos y la economía familiar tienen sus propios plugins.

Esta parte reúne: **Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-familia-y-divorcio-documentos:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-familia-y-divorcio-documentos
/plugin install formularios-familia-y-divorcio-documentos@formularios-familia-y-divorcio-documentos
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-familia-y-divorcio-documentos`.

## Otras partes de esta colección

Los formularios de «Familia: separación, divorcio y medidas» están repartidos en varios plugins. Instala los que necesites:

- [formularios-familia-y-divorcio](https://github.com/DerechoVirtual/formularios-familia-y-divorcio): Demandas y solicitudes I
- [formularios-familia-y-divorcio-demandas-2](https://github.com/DerechoVirtual/formularios-familia-y-divorcio-demandas-2): Demandas y solicitudes II
- [formularios-familia-y-divorcio-demandas-3](https://github.com/DerechoVirtual/formularios-familia-y-divorcio-demandas-3): Demandas y solicitudes III
- [formularios-familia-y-divorcio-demandas-4](https://github.com/DerechoVirtual/formularios-familia-y-divorcio-demandas-4): Demandas y solicitudes IV
- [formularios-familia-y-divorcio-contestaciones-y-recursos](https://github.com/DerechoVirtual/formularios-familia-y-divorcio-contestaciones-y-recursos): Contestaciones y oposiciones y Recursos
- [formularios-familia-y-divorcio-tramite](https://github.com/DerechoVirtual/formularios-familia-y-divorcio-tramite): Escritos de trámite

## Formularios

Este plugin trae 51 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-familia-y-divorcio-documentos:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
