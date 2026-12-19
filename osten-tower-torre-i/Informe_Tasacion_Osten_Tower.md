# Tasación Osten Tower, Torre I – informe por unidad
Camila O'Gorman 430, Puerto Madero. Unidades tasadas. Excel: `Tasacion_Osten_Tower_TorreI.xlsx` (fórmulas vivas; parámetro de homogeneizado en `Resumen!B2`).

**Base:** 55 avisos de Zonaprop relevados el 18/12 por otra sesión (con m² cubiertos y exteriores por aviso), más 114 avisos de Argenprop de Puerto Madero (relevados acá, sobre m² cubiertos). Precios de **publicación**, no de cierre. Promedio cierre: sin dato.
**Homogeneizado** = cubierto + exterior (balcón/terraza, siempre semicubierto) × 60%.

## Referencias de USD/m² (avisos "Promedia = Sí")
| Fuente | Avisos | Total prom. / mediana | Cubierto prom. / mediana | Homog. prom. / mediana |
|---|---|---|---|---|
| **Osten Torre I** | 14 de 21 | 5.589 / 5.533 | 8.173 / 8.235 | **6.397 / 6.350** |
| Osten Torre II (en obra, referencia) | 17 de 18 | 6.201 / 6.250 | 7.516 / 7.577 | 6.665 / 6.819 |
| Harbour Tower (**solo dato de referencia, no comparable**) | 25 de 32 | 6.781 / 6.689 | 7.683 / 7.500 | 7.112 / 7.035 |
| Puerto Madero usados, 2 amb | 5 de 6 | 5.837 / 5.593 | 6.267 / 5.772 | 5.997 / 5.772 |
| Zona Argenprop (solo cubierto) | 28 de 114 | – | 5.764 / 5.413 | – |

En Torre I el exterior pesa ~30% del total (47 m² = 33 + 14; 123 m² = 80 + 43; 173 m² = 125 + 48), por eso el USD/m² cubierto (8.200) es muy distinto del total (5.600). Excluidos de Torre I: 2 duplicados probables, 1 con piscina privada (premium), 1 en construcción con posible cesión, 1 de 114 m² a USD 450 k (outlier) y 1 con m² que no cierran.

## P25 UF2 – 173 m² totales, 2 dorm
- **Superficie:** 125 cubiertos + 48 exterior (tipología de Torre I de 173 m² según los avisos) → homogeneizado **153,8 m²**.
- **Comparable directo:** aviso 59925359, piso 23, 173 m² (125 + 48), 2 cocheras, **USD 950.000** = 6.177 USD/m² homog. El de USD 970.000 (58832806) se tomó como duplicado del mismo piso. Es un solo aviso: poca base.
- **Por m² de Torre I:** 153,8 × 6.397 = **USD 984 k** (promedio); × 6.350 = **977 k** (mediana).
- **Tasación anterior 1,00–1,09 M** = 6.502–7.087 USD/m² homog.: queda 2–11% por encima de lo que hoy se publica para esa unidad y 4–14% sobre las dos medidas de Torre I. Podría justificarse con piso/vista (P25 vs piso 23) o cierres que no tengo.
- **Cocheras:** sin confirmar. El comparable tiene 2 incluidas (≈100 mil): sin cochera queda ~850 k; ver sección de cocheras.

## P23 UF5 – 88 m² totales, 1 dorm
- **Superficie:** no hay tipología de 88 m² en los avisos. Supuse 32% de exterior (28 m²) por la tendencia de Torre I (27–35%) → homogeneizado **76,8 m²**. Dato a reemplazar por el real.
- **Referencias cercanas:** 61 m² promedian 6.610 USD/m² homog. (3 avisos) y 114 m² promedian 5.998 (2 avisos). Interpolando, 88 m² quedaría en ~6.300.
- **Valor:** 77,2 × 6.397 = **USD 491 k** (promedio); × 6.350 = **488 k** (mediana).
- **Tasación anterior 550–590 k** = 7.161–7.682 USD/m² homog.: 12–20% por encima de lo publicado en Torre I. Es la unidad con peor base: sin comparable directo y con exterior supuesto.
- **Cocheras:** sin confirmar; el rango sube si trae cochera.

## P20 UF9 – 114 m² totales, 1 dorm + den
- **Superficie:** 77 cubiertos + 37 exterior (tipología de 114 m² en Torre I) → homogeneizado **99,2 m²**.
- **Comparables directos:** 60472681 (piso 18, USD 590.000) y 59639014 (piso 21, USD 600.000), ambos 114 m² (77 + 37), sin cochera = 5.948 y 6.048 USD/m² homog. → **USD 595 k** promedio.
- **Por m² de Torre I:** 99,2 × 6.397 = **USD 635 k**; × 6.350 = **630 k**.
- **Tasación anterior 650–680 k** = 6.552–6.855 USD/m² homog.: 9–14% sobre los comparables directos y 2–8% sobre Torre I. Excluí el aviso de USD 667.500 (69 + 45) por piscina privada.
- **Cocheras:** los comparables directos no las incluyen; si la unidad tiene, suma aparte.

## Resumen
| Unidad | Tasación anterior | Rango por publicación (comparable directo → promedio Torre I) | Firmeza |
|---|---|---|---|
| P25 UF2 | 1,00–1,09 M | 950 k → 984 k | Media (1 comparable directo) |
| P23 UF5 | 550–590 k | ~485–491 k | Baja (sin comparable, exterior supuesto) |
| P20 UF9 | 650–680 k | 595 k → 635 k | Media (2 comparables directos) |

## Efecto de las cocheras (USD 50.000 cada una, a confirmar)
El Excel tiene el parámetro `Resumen!B3` (50.000). Descuenta ese valor por cochera de cada aviso y calcula el USD/m² "sin cochera". Es un valor de referencia del usuario; el aviso 56297118 también ofrece la cochera aparte a 50 mil, pero conviene confirmarlo con avisos de cocheras sueltas de la zona.

| Referencia (homog., sin cochera) | Promedio | Mediana |
|---|---|---|
| Osten Torre I | 6.029 | 5.904 |
| Osten Torre II | 6.472 | 6.361 |
| PM usados 2 amb | 5.321 | 4.982 |

Valor de cada unidad **sin cochera** (si trae cochera(s), sumar 50 mil por cada una):
| Unidad | Promedio Torre I | Mediana Torre I | Comparable directo sin cochera |
|---|---|---|---|
| P25 UF2 | 927 k | 908 k | 850 k (950 k − 2 cocheras) = 5.527 USD/m² homog. |
| P23 UF5 | 463 k | 453 k | sin comparable |
| P20 UF9 | 598 k | 586 k | 595 k (sin cochera en el aviso) |

Con las cocheras descontadas, P25 baja de ~984 k a ~927 k y P23 de ~491 k a ~463 k: la brecha contra la tasación anterior (que no sé si incluye cocheras) se agranda. P20 casi no cambia porque sus comparables directos no tienen cochera. Antes de cerrar un rango hay que confirmar si cada unidad trae cochera(s) y si la tasación anterior las incluía.

## Comparación por piso (misma torre, piso y tamaño más cercanos)
Hoja `Por piso (Torre I)` del Excel. De los 21 avisos de Torre I, **solo 9 informan el piso**; hay que completar el piso de los demás (está en cada ficha de Zonaprop) para afinar. USD/m² homogeneizado, sin cochera (50 mil c/u):

| Piso | m² | USD/m² sin cochera | Aviso |
|---|---|---|---|
| 25 | 47 | 7.548 | 58737132 (duplicado probable) |
| 23 | 173 | 5.527 | 59925359 (2 cocheras) |
| 22 | 61 | 6.367 / 6.723 / 6.742 | 60435369, 60741340, 60740766 |
| 21 | 114 | 6.048 | 59639014 |
| 18 | 114 | 5.948 | 60472681 |
| 10 | 123 | 5.860 | 60138530 (1 cochera) |

**Gradiente por piso:** el único par comparable (114 m², piso 18 vs 21) da +1,7% en 3 pisos, ≈0,56% por piso. Es un supuesto con una sola observación (parámetro editable en la hoja).

| Unidad | Piso | Comparable más cercano | Valor sin cochera | Con 1 cochera | Con 2 cocheras | Tasación anterior |
|---|---|---|---|---|---|---|
| P25 UF2 | 25 | 59925359: 173 m², piso 23 → 5.527/m², ajustado a piso 25 = 5.589 | **~860 k** | ~910 k | ~960 k | 1,00–1,09 M |
| P20 UF9 | 20 | 59639014 (piso 21, 6.048) y 60472681 (piso 18, 5.948), mismo tamaño | **~597 k** | ~647 k | ~697 k | 650–680 k |
| P23 UF5 | 23 | sin aviso de ~88 m²; interpolado entre 61 m² (piso 22) y 114 m² (pisos 18–21) = 6.298 | **~484 k** | ~534 k | ~584 k | 550–590 k |

- Lo que cambia respecto de la comparación general: con piso y tamaño iguales, la tasación anterior de **P20 (650–680 k) coincide con una unidad que trae 1 cochera** (647 k), y la de **P25 (1,00–1,09 M) queda cerca de la unidad con 2 cocheras** (960 k) pero ~4–14% arriba. **P23 (550–590 k) solo se justifica con 2 cocheras** (584 k).
- Entonces la pregunta clave es cuántas cocheras tiene cada unidad y si la tasación anterior las incluía.
- No sé qué hizo Duet ni con qué criterio; si me pasás su tasación o su método, la cruzo con esta.

## Barrido por franja de piso
Hojas `Por franja de piso` y `Base por piso` del Excel (fórmulas sobre los avisos "Promedia = Sí", sin duplicados probables ni usados de PM). USD/m² homogeneizado con exterior al 60% y al 40%; "sin cochera" descuenta 50 mil por cochera incluida.

| Edificio | Piso | Avisos | 60% prom. / med. | 40% prom. / med. | 60% sin cochera prom. / med. |
|---|---|---|---|---|---|
| Osten I | 1–11 | 1 | 6.333 / 6.333 | 6.893 / 6.893 | 5.860 / 5.860 |
| Osten I | 12–19 | 1 | 5.948 / 5.948 | 6.427 / 6.427 | 5.948 / 5.948 |
| Osten I | 20+ | 5 | 6.411 / 6.367 | 6.895 / 6.855 | 6.281 / 6.367 |
| Osten I | sin piso | 7 | 6.460 / 6.522 | 6.964 / 7.099 | 5.884 / 5.577 |
| Osten II | 1–11 | 3 | 6.124 / 6.290 | 6.409 / 6.528 | 6.124 / 6.290 |
| Osten II | 20+ | 5 | 7.393 / 7.219 | 7.659 / 7.449 | 7.076 / 7.219 |
| Osten II | sin piso | 9 | 6.441 / 6.701 | 6.691 / 6.989 | 6.252 / 6.186 |

- Pocos avisos por franja: es orientativo. En Torre I, 20+ casi no tiene 3 ambientes (solo piso 21 y 23); el resto son monoambientes, que publican más caro por m².
- La franja 20+ de Torre I (6.411 prom.) queda por encima de las franjas bajas (5.948 y 6.333, un aviso cada una): hay prima por altura, pero con 1 aviso en las franjas bajas no se puede medir bien.
- Mi cuadro excluye el monoambiente de piso 25 (duplicado probable); la otra sesión lo incluyó y le da 6.600 de promedio en 20+.
- **Cocheras (dato de la otra sesión, no verificado):** un aviso de Osten II vende la cochera aparte a USD 50.000; en Argenprop hay 17 cocheras sueltas en Puerto Madero (19/12) con promedio 39.900 y mediana 38.000, y las de edificios nuevos están más arriba (47.000 en Torres Art María y Camila O'Gorman; 58.000 en SLS). Rango sugerido para Osten: 45–55 mil.

## Torre I vs Torre II por franja de piso
Hoja `Torre I vs Torre II` del Excel (fórmulas sobre `Base por piso`). USD/m² homogeneizado; diferencia = Torre II − Torre I.

| Franja | Avisos I / II | Promedio 60% (I → II) | Dif. | Mediana 60% (I → II) | Dif. | Promedio 40% (I → II) | Prom. 60% sin cochera (I → II) |
|---|---|---|---|---|---|---|---|
| 1–11 | 1 / 3 | 6.333 → 6.124 | −208 (−3,3%) | 6.333 → 6.290 | −43 (−0,7%) | 6.893 → 6.409 | 5.860 → 6.124 |
| 12–19 | 1 / 0 | 5.948 → s/d | – | – | – | 6.427 → s/d | 5.948 → s/d |
| **20+** | **5 / 5** | **6.411 → 7.393** | **+981 (+15,3%)** | **6.367 → 7.219** | **+852 (+13,4%)** | 6.895 → 7.659 (+11,1%) | 6.281 → 7.076 (+12,7%) |
| sin piso | 7 / 9 | 6.460 → 6.441 | −19 (−0,3%) | 6.522 → 6.701 | +179 (+2,7%) | 6.964 → 6.691 | 5.884 → 6.252 |
| Todos | 14 / 17 | 6.397 → 6.665 | +268 (+4,2%) | 6.350 → 6.819 | +470 (+7,4%) | 6.896 → 6.926 (+0,4%) | 6.029 → 6.472 (+7,4%) |

- En pisos altos (20+) Torre II publica ~13–15% más caro por m² que Torre I al 60%, y ~9–11% al 40%. En pisos bajos y sin piso, casi no hay diferencia.
- Torre II es **en pozo** (entrega prevista dic-2028); Torre I está **en construcción avanzada y empieza a entregarse en 2027**. Ninguna de las dos está entregada: son precios de unidades a entregar, y Torre I es más cercana a la entrega.
- Hay **pocos avisos por franja** (1 en Torre I para 1–11 y 12–19). Además la franja 20+ de Torre II incluye 3 y 4 ambientes y la de Torre I es mayormente monoambientes: parte de la brecha es mezcla de tipologías.
- Harbour Tower (32 avisos de Zonaprop, 19/12) figura como **dato de referencia** en su hoja del Excel y en `datos/`, pero **no se usa como comparable** ni entra en esta comparación ni en la de pisos (criterio del usuario). Referencia: homog. 60% prom. 7.112 / med. 7.035; pisos 20+ prom. 8.012 / med. 7.930 (cálculo de la otra sesión, no verificado).

## Limitaciones
- Los 55 avisos de Zonaprop los relevó otra sesión; no los verifiqué uno por uno, y 6 no traen link. Zonaprop me bloqueó las fichas con un desafío de Cloudflare.
- Duplicados probables (58737132, 60500117, 58832806) quedaron en "No" para no contarlos dos veces; si son unidades distintas, el promedio cambia poco.
- RE/MAX (403) y MercadoLibre (verificación de cuenta) no se pudieron leer. GNV Group desarrolla y vende Osten Tower I y II; sus sitios no publican precios.
- Son precios pedidos; el cierre suele quedar por debajo.
