# Discos de 2026

Buscador de los discos que aparecen en 80 listas de fin de año de 2026 (recopiladas entre el 11 y el 19 de diciembre): españolas (incluidos los finalistas del Premio Ruido), latinoamericanas, internacionales, rankings de influencers de YouTube («Influencer») y notas de usuarios de Rate Your Music («Comunidad»).
Filtra por artista/disco/sello, estilo, ámbito (España, Latinoamérica, Internacional), medio y fecha de publicación (mes o rango de días), y ordena por consenso, nº de listas, fecha o artista.

- `index.html`: la app (HTML + JS sin dependencias, sin build). Ábrela directamente en el navegador.
- `data.js`: los datos (`FUENTES` y `DISCOS`). Para añadir una lista, añade la fuente y su par `[id, puesto]` en cada disco.

Datos recopilados el 11 de diciembre de 2026. Varias listas solo se pudieron leer en parte; las fechas sin verificar aparecen como tales.
Consenso: cada aparición suma 1 punto + hasta 1 más según el puesto relativo en la lista.

## Album of the Year por estilo

`aoty.js` define `window.AOTY`: para 16 estilos, los discos de 2026 con mejor nota media de la crítica (`c`) y de los usuarios (`us`) en albumoftheyear.org, a 11 de diciembre de 2026. Cada fila: `a` artista, `t` título, `sc` nota 0–100 (o null), `r` nº de reseñas o votos, `p` puesto en la página de AOTY, `x` nota. La app muestra estas notas en la sección «Lo más valorado por estilo», en las fichas de los discos que coinciden y en el orden «Nota en Album of the Year». No suman en la puntuación de consenso.
