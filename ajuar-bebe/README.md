# Ajuarito: validación de la app de ajuar del bebé

Ficha: [Seedbox #67](https://github.com/fguzman01/seedbox/issues/67) (viabilidad 7,3/10; referente:
Enxovaly, Brasil, ~US$ 8k al mes verificados). «Ajuarito» es un nombre provisorio.

## Plan (antes de empezar)

- **Hipótesis:** padres primerizos de habla hispana dejan su correo, y dicen que pagarían, por una app
  que les arma el ajuar por talla y comparte la lista de regalos sin repetidos.
- **Canal:** anuncios pagados de Meta (Instagram y Facebook) a embarazadas de México y Chile, 22 a 38
  años. **Sin decidir:** Felipe evalúa si pone el presupuesto (~US$ 50–100 en 7 días). Sin anuncios,
  la landing se puede compartir a mano, pero esas inscripciones no cuentan para el umbral.
- **Umbral (pasa si):** ≥ 100 correos a menos de US$ 1 cada uno, con al menos un 30 % que responde «Sí»
  a la pregunta de precio. Si no pasa, ❌ y no se construye.
- **Fechas:** se fijan el día que se encienden los anuncios.

### Prueba de humo (decidida el 2026-12-07, antes de ver resultados)

Felipe decidió empezar con 2 días en vez de 7, para gastar poco antes de comprometer el resto.

- **Campaña:** «Ajuarito validación», tráfico, optimizada a visitas a la página de destino. Un solo
  anuncio (versión A de `anuncios/textos.md`, link con `utm_content=a`), sin mejoras ni imágenes de IA.
- **Público:** México y Chile, mujeres de 22 a 38, intereses Fiestas premamá y Graco, con «Sugerir un
  público» de Meta activado.
- **Presupuesto:** CLP 9.000 diarios, del 2026-12-07 al 2026-12-09: tope CLP 18.000 (~US$ 19).
- **Qué se mide:** inscritos en Tally con `utm_content=a` ÷ monto gastado que muestra Meta.
- **Regla al terminar los 2 días:**
  - menos de US$ 1 por inscrito → se completan los 7 días y se aplica el umbral de arriba;
  - más de US$ 3 por inscrito → se para y se revisa la landing o el anuncio antes de gastar más;
  - entre US$ 1 y 3 → se conversa con los números (una opción es probar otra imagen).
- **Lo que esta prueba no decide:** con 2 días no se llega a 100 correos, así que no es el veredicto ✅/❌.

## Formulario de Tally (lo crea Felipe)

Formulario «Ajuarito · lista de espera», con estas preguntas:

1. Tu correo (obligatoria)
2. ¿Para cuándo esperas a tu bebé? (mes y año; opción «Ya nació»)
3. ¿En qué país vives? (México, Chile, Colombia, Argentina, Perú, España, Otro)
4. Si cuesta menos de US$ 15 al año, ¿la pagarías? (Sí / Quizás / No)
5. Campos ocultos: `utm_source`, `utm_campaign`, `utm_content` (dicen de qué anuncio llegó cada persona)

Al publicarlo, su link es `https://tally.so/r/<ID>`: con ese `<ID>` se reemplaza `TALLY_FORM_ID` en
`index.html`.

## Publicación

En Railway (en línea desde el 2026-12-07), como servicio propio con la carpeta `ajuar-bebe/` como raíz (`Dockerfile` con nginx), en
`https://ajuarito.up.railway.app`. Antes se publicaba con GitHub Pages; se cambió para que el link no
muestre el usuario de GitHub ni el nombre del repo.

## Píxel de Meta

Se agrega en el `<head>` de `index.html` sólo si se encienden los anuncios.

## Resultado

**Prueba de humo, pausada el 2026-12-08 antes de terminar los 2 días** (decisión de Felipe):

- **Gasto:** ~CLP 2.862 (~US$ 3) al momento de la última lectura; el monto final exacto está en Meta.
- **Meta:** 129 visitas a la página de destino, a CLP 22 cada una (~US$ 0,02).
- **Tally (24 h):** 46 visitas al formulario desde Meta, duración media de la visita 2 s, **0 inscritos**
  (la única respuesta es la de prueba de Felipe). La mayoría desde Instagram en Android, casi todo Chile.
- **Chequeo técnico:** Felipe abrió la landing dentro del navegador de Instagram: carga y el formulario
  envía bien. No es un error.
- **Lectura:** con el umbral de 1 de cada 43 visitantes (US$ 1 por inscrito), ver 0 de 129 tiene una
  probabilidad de ~5 %. Las visitas fueron baratas pero de paso: entran y salen en segundos.
- **Decisión:** pendiente. Opciones: ❌ y cerrar la idea, o un último intento con un formulario de Meta
  dentro de Instagram (sin landing) con el mismo presupuesto chico.
