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

(Se completa al terminar: inscritos, costo por inscrito, respuestas a la pregunta de precio, decisión.)
