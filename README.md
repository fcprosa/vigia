# Vigía

Prototipo personal. Daniel Camacho Rosa.

## Problema

Las cuentas anuales de un grupo describen su perímetro a fecha de cierre; meses después, el BORME inscribe cambios de socio único y de administradores que el expediente KYB no ve. Vigía cruza ambas fuentes y propone revisar el expediente cuando no coinciden.

## Caso

PDF: [caso-logista.pdf](caso-logista.pdf) (2 páginas).

Grupo Logista Integral, S.A. Cuentas consolidadas ESEF, cierre 2025-09-30, fuente CNMV.

1. **Compañía de Distribución Integral de Publicaciones Logista, S.L.U.** El anexo (bloque 82) la recoge al 100 %. El BORME de 25/05/2026 (anuncio 247916) cambia la denominación a AQUITANIA PUBLICACIONES SL. El BORME de 26/05/2026 (anuncio 250237) inscribe socio único BOYACA SL.
2. **Logista Regional de Publicaciones, S.A.U.** El anexo la recoge al 100 % indirecto. El BORME de 21/05/2026 (anuncio 240686) inscribe socio único COMPAÑIA DE DISTRIBUCION INTEGRAL DE PUBLICACIONES, sociedad del perímetro: reorganización interna.

Cada línea del PDF cita el bloque ESEF o el anuncio BORME, con enlace al BOE. Los nombres de personas físicas están omitidos.

## Vídeo

[video-caso-logista.mp4](video-caso-logista.mp4) — menos de 2 minutos: cuentas → caso → propuesta de revisar expediente.

## Números

Medidos el 20/12/2026 sobre la demo local, consulta a la base tras reconstruir el BORME en caché:

| Métrica | Valor |
|---|---|
| Participadas con nombre verificado | 50 |
| Campos verificados | 226 |
| Campos no verificados | 0 |
| PROPIEDAD_CAMBIADA | 2 |
| COHERENTE | 13 |

Cronómetro sobre 10 participadas, con ESEF y BORME ya descargados: revisión manual 15,8 s (volcado + lectura); Vigía 10 s (fichas + lectura). No es el tiempo de un analista que busca cada PDF en el BOE.

## Límites

- Solo se ve el socio único: el BORME no publica accionistas de SL con varios socios.
- No se sabe quién está por encima de una sociedad sin accionistas públicos (hace falta RCTIR / RETIR / base notarial con credencial).
- El BORME cargado cubre Madrid, Navarra, Almería y Zaragoza.
- Uno de los dos casos es reorganización interna del perímetro.
- Un cambio de órgano de administración sin cambio de socio único puede quedar como coherente.
- La máquina propone revisar el expediente. La decisión es del analista.

## Capturas

1. [01-caso-boyaca.png](capturas/01-caso-boyaca.png)
2. [02-anuncio-borme.png](capturas/02-anuncio-borme.png)
3. [03-propuesta-revision.png](capturas/03-propuesta-revision.png)

Prototipo personal. Daniel Camacho Rosa.
