**Diktyon**

Período analizado: 1 al 31 de octubre de 2026

------------------------------------------------------------------------

# Resumen

- **Lo más importante del mes: los desbloqueos temporales siguen ahí.**
  Los sitios que empezaron a abrirse a mediados de septiembre no se
  volvieron a cerrar del todo en octubre. Medios como americateve.com
  (85 % de pruebas exitosas en OONI) y www.univision.com (92 %) se
  pudieron abrir casi siempre desde Cuba.

- **Pero no es una apertura general.** Martí Noticias sigue bloqueado
  con frecuencia, y herramientas de privacidad y comunicación como
  secure.avaaz.org, support.delta.chat, anon.inf.tu-dresden.de o
  megaproxy.com siguen prácticamente cerradas.

- **El bloqueo parece hecho "a medida".** Un mismo sitio puede abrir o
  no según se escriba con o sin "www", y las pruebas del equipo indican
  que también puede cambiar según se navegue por Nauta Hogar o por datos
  móviles.

- **La velocidad, en cambio, sigue igual que siempre.** La mediana de
  descarga fue de 3,8 Mbps, con una latencia de 142 ms y un DNS lento
  (211 ms), con un pico fuerte el 21 y 22 de octubre. Cuba sigue fuera
  del índice global de Ookla, igual que en el informe del segundo
  trimestre de 2026.

# 1. Desbloqueos temporales de sitios censurados

Es la novedad más relevante de este periodo. Por primera vez en mucho
tiempo, varios sitios que llevaban años bloqueados en Cuba se pudieron
abrir de nuevo, aunque de forma intermitente. En este capítulo contamos
qué se observó en septiembre, cómo evolucionó la situación en octubre y
qué se puede (y qué no se puede) concluir de los datos.

## Qué pasó en septiembre

A mediados de septiembre de 2026, usuarios y miembros del equipo
empezaron a notar que algunos sitios censurados desde hacía tiempo
volvían a cargar, a veces tanto por HTTP como por HTTPS. No se trataba
de un sitio aislado: la lista incluye medios de comunicación,
organizaciones de derechos humanos, herramientas de comunicación,
servicios de privacidad y religión.

La Tabla 1 recoge los 16 dominios en los que se detectó el cambio,
clasificados con las mismas
[[categorías]{.underline}](https://github.com/diktyoncuba/public/blob/main/censored_web_sites/2024/septiembre/websites.csv)
que usa Diktyon en su lista pública de sitios censurados, documentados
para cada uno en septiembre de 2024.

| Dominio | Categoría |
| --- | --- |
| americateve.com | Sitios de noticias |
| martinoticias.com | Sitios de noticias |
| univision.com | Sitios de noticias |
| gatopardo.com | Sitios de noticias |
| nieman.harvard.edu | Sitios de noticias |
| icj.org | Sitios de Derechos Humanos |
| victimsofcommunism.org | Sitios de Derechos Humanos |
| secure.avaaz.org | Activismo |
| support.delta.chat | Herramientas de comunicación |
| mailchat.pl | Herramientas de comunicación |
| nine.testrun.org | Herramientas de comunicación |
| chika.aangat.lahat.computer | Herramientas de comunicación |
| anon.inf.tu-dresden.de | Herramientas de elusión y anonimización |
| megaproxy.com | Herramientas de elusión y anonimización |
| apretaste.com | Motores de búsqueda |
| shavei.org | Religión |

Tabla 1. Sitios en los que se observó un desbloqueo temporal a partir de
septiembre de 2026. Categoría de la lista de sitios censurados de
Diktyon (septiembre de 2024).

Este cambio afectó a varios sitios a la vez, lo que parece un ajuste en
el sistema de filtrado, más que problemas técnicos de cada página. Aun
así, eso no prueba que alguien haya decidido levantar la censura. De
hecho, ya entre el 18 y el 21 de septiembre las mediciones de OONI
mostraban diferencias claras: americateve.com y www.univision.com abrían
casi siempre, mientras que martinoticias.com alternaba entre accesos y
bloqueos confirmados (Imagen 1).

![](media/image2.png){width="6.729166666666667in"
height="3.1930588363954504in"}

Imagen 1. Prueba Web Connectivity de martinoticias.com desde Cuba,
10--21 de septiembre de 2026. Fuente: OONI Explorer.

## Qué pasó en octubre

Para saber si el desbloqueo se mantenía, revisamos todas las mediciones
de OONI hechas desde Cuba durante octubre para estos 16 dominios. La
Imagen 2 y la Tabla 2 muestran el resultado. Cuando la versión con "www"
y la versión sin "www" se comportan de forma muy distinta, aparecen por
separado, porque OONI las mide como sitios diferentes.

![ooni_oct.png](media/image1.png){width="6.3in" height="4.9in"}

Imagen 2. Resultado de las mediciones OONI por dominio desde Cuba, 1--31
de octubre de 2026 (n = número de mediciones). Elaboración propia con
datos de la API de OONI.

| Dominio | Med. | OK | Anom. | Conf. | Fallo | % OK | Lectura |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| americateve.com | 138 | 117 | 20 | 0 | 1 | 85 % | Mayormente accesible; sin bloqueos confirmados |
| martinoticias.com | 140 | 33 | 14 | 27 | 66 | 24 % | Bloqueo confirmado persistente; acceso parcial |
| www.martinoticias.com | 140 | 52 | 8 | 31 | 49 | 37 % | Bloqueo confirmado persistente; acceso parcial |
| univision.com | 140 | 44 | 50 | 19 | 27 | 31 % | Mixto: accesos, anomalías y bloqueos confirmados |
| www.univision.com | 137 | 126 | 8 | 0 | 3 | 92 % | Mayormente accesible |
| apretaste.com | 132 | 47 | 18 | 27 | 40 | 36 % | Mixto, con bloqueos confirmados |
| www.apretaste.com | 132 | 130 | 0 | 0 | 2 | 98 % | Accesible |
| gatopardo.com | 140 | 71 | 64 | 0 | 5 | 51 % | Acceso parcial; anomalías frecuentes |
| icj.org | 17 | 11 | 0 | 0 | 6 | 65 % | Mayormente accesible |
| www.icj.org | 17 | 17 | 0 | 0 | 0 | 100 % | Accesible |
| mailchat.pl | 15 | 13 | 1 | 0 | 1 | 87 % | Mayormente accesible |
| nieman.harvard.edu | 17 | 15 | 0 | 0 | 2 | 88 % | Mayormente accesible |
| nine.testrun.org | 15 | 10 | 1 | 0 | 4 | 67 % | Mayormente accesible |
| shavei.org | 16 | 12 | 0 | 0 | 4 | 75 % | Mayormente accesible |
| www.shavei.org | 17 | 16 | 0 | 0 | 1 | 94 % | Accesible |
| chika.aangat.lahat.computer | 15 | 11 | 0 | 0 | 4 | 73 % | Mayormente accesible |
| victimsofcommunism.org | 17 | 0 | 17 | 0 | 0 | 0 % | Sin accesos exitosos; solo anomalías |
| www.victimsofcommunism.org | 16 | 9 | 7 | 0 | 0 | 56 % | Acceso parcial; anomalías frecuentes |
| megaproxy.com | 15 | 1 | 13 | 0 | 1 | 7 % | Prácticamente inaccesible; anomalías |
| secure.avaaz.org | 15 | 0 | 11 | 2 | 2 | 0 % | Sin accesos exitosos; indicios de bloqueo |
| support.delta.chat | 15 | 0 | 10 | 3 | 2 | 0 % | Sin accesos exitosos; indicios de bloqueo |
| anon.inf.tu-dresden.de | 19 | 0 | 7 | 3 | 9 | 0 % | Sin accesos exitosos; indicios de bloqueo |

Tabla 2. Prueba Web Connectivity de OONI desde Cuba, 1--31 de octubre de
2026. "Med.": mediciones; "Anom." (anomalía): posible interferencia;
"Conf." (confirmado): bloqueo verificado por OONI; "Fallo": medición que
no pudo completarse. Fuente: API de OONI.

**Medios de comunicación.** americateve.com y www.univision.com se
pudieron abrir casi siempre y sin bloqueos confirmados. Martí Noticias
es la gran excepción: entre sus dos versiones sumó 58 bloqueos
confirmados en 280 pruebas y solo abrió entre el 24 % y el 37 % de las
veces. Curiosamente, univision.com (sin "www"), que en la segunda
quincena de septiembre no abrió ni una sola vez, llegó al 31 % de
pruebas exitosas en octubre, aunque todavía con 19 bloqueos confirmados.

**Organizaciones y otros contenidos.** icj.org, nieman.harvard.edu,
shavei.org, mailchat.pl y nine.testrun.org se pudieron abrir la mayor
parte del tiempo, aunque hay pocas mediciones para estos sitios (entre
14 y 17 por versión). gatopardo.com abrió en la mitad de las pruebas y
en casi todas las demás mostró anomalías. victimsofcommunism.org no
abrió nunca en su versión sin "www", mientras que con "www" lo hizo en
el 56 % de los casos.

**Privacidad, elusión de bloqueos y comunicación.** Aquí es donde menos
se nota el supuesto desbloqueo. secure.avaaz.org, support.delta.chat y
anon.inf.tu-dresden.de no abrieron ni una vez en octubre y registraron
bloqueos confirmados. megaproxy.com abrió en una sola prueba de 15, y su
versión con "www", que en septiembre había abierto en 14 de 25 pruebas,
cayó a 1 de 15. El caso de apretaste.com es llamativo: con "www" abrió
en el 98 % de las pruebas, pero sin "www" acumuló 27 bloqueos
confirmados.

La Tabla 3 compara la segunda quincena de septiembre con octubre para
los dominios en los que el cambio fue más notable.

| Dominio | 15--30 sep: OK | Conf. | Octubre: OK | Conf. |
| --- | ---: | ---: | ---: | ---: |
| americateve.com | 109/143 (76 %) | 0 | 117/138 (85 %) | 0 |
| martinoticias.com | 26/139 (19 %) | 37 | 33/140 (24 %) | 27 |
| www.martinoticias.com | 37/140 (26 %) | 27 | 52/140 (37 %) | 31 |
| univision.com | 0/141 (0 %) | 0 | 44/140 (31 %) | 19 |
| www.univision.com | 125/139 (90 %) | 0 | 126/137 (92 %) | 0 |
| apretaste.com | 37/137 (27 %) | 21 | 47/132 (36 %) | 27 |
| www.megaproxy.com | 14/25 (56 %) | 6 | 1/15 (7 %) | 0 |
| support.delta.chat | 3/26 (12 %) | 6 | 0/15 (0 %) | 3 |
| secure.avaaz.org | 0/30 (0 %) | 6 | 0/15 (0 %) | 2 |

Tabla 3. Comparación entre la segunda quincena de septiembre y octubre
de 2026 para dominios seleccionados. Fuente: API de OONI.

## Diferencias según la red

En las pruebas de campo de septiembre, algunos sitios abrían desde una
conexión ADSL (Nauta Hogar) pero seguían bloqueados desde los datos
móviles; martinoticias.com fue el ejemplo más claro. Las mediciones de
OONI de octubre no permiten confirmarlo, porque todas proceden de la red
de ETECSA (AS27725), que agrupa ambos tipos de conexión sin
distinguirlos. Que un mismo dominio combine accesos exitosos y bloqueos
confirmados encaja con la idea de un filtrado distinto según la red,
pero no basta para demostrarlo.

# 2. Velocidad y calidad de la conexión

Mientras el acceso a algunos sitios cambió, la velocidad no. Octubre
repitió el patrón que venimos registrando en informes anteriores: una
conexión lenta, con tiempos de respuesta altos y bastante irregular, sin
señales de mejora ni de empeoramiento sostenido. La mediana de descarga
se quedó en 3,8 Mbps, la latencia en 142 ms y la respuesta DNS en 211
ms. Y, como en el segundo trimestre de 2026, Cuba sigue sin aparecer en
el índice global de Ookla, lo que dificulta compararla con otros países.

## Cuba en el Speedtest Global Index de Ookla

Cuba sigue sin aparecer en el Speedtest Global Index de Ookla, igual que
en el informe del segundo trimestre de 2026. Desde junio de 2024, Ookla
solo incluye un país si sus datos son lo bastante precisos: toma un
trimestre móvil y exige que el intervalo de confianza del 95 % quede
dentro de un ±5 % de la mediana de descarga. Ookla no explica qué es
exactamente lo que deja fuera a Cuba.

## Indicadores de Cloudflare Radar (IQI)

El Internet Quality Index (IQI) de Cloudflare estima cómo se comporta la
conexión en un uso normal, parecido a navegar por la web, a partir de
pruebas que hacen los propios usuarios. Los resultados se dan en
percentiles: la mediana (p50) es el valor típico, y entre el percentil
25 y el 75 está la mitad central de las mediciones.

| Indicador (octubre de 2026) | Percentil 25 | Mediana | Percentil 75 |
| --- | ---: | ---: | ---: |
| Velocidad estimada de descarga | 3,0 Mbps | 3,8 Mbps | 4,9 Mbps |
| Latencia de ida y vuelta | 118 ms | 142 ms | 187 ms |
| Tiempo de respuesta DNS | 132 ms | 211 ms | 307 ms |

Tabla 4. Resumen de indicadores IQI para Cuba. Fuente: Cloudflare Radar.

![speed.png](media/image3.png)

Imagen 3. Velocidad estimada de descarga (Mbps), 1--31 de octubre de
2026. Fuente: Cloudflare Radar.

**Velocidad de descarga.** El valor típico fue de 3,8 Mbps, y la mitad
de las mediciones quedó entre 3,0 y 4,9 Mbps. Hubo subidas puntuales (la
más visible, el 21 y 22 de octubre, superó los 8 Mbps), pero en conjunto
el mes no muestra una tendencia ni hacia arriba ni hacia abajo.

![lat.png](media/image5.png)

Imagen 4. Latencia estimada de ida y vuelta (ms), 1--31 de octubre de
2026. Fuente: Cloudflare Radar.

**Latencia.** El valor típico fue de 142 ms (entre 118 y 187 ms para la
mitad central). Los tiempos suben y bajan con frecuencia durante todo el
mes. Con estos niveles, las videollamadas, los juegos en línea y otros
servicios en tiempo real pueden ir con retraso perceptible, aunque la
gráfica por sí sola no permite saber a qué se deben las variaciones.

![dns.png](media/image4.png)

Imagen 5. Tiempo estimado de respuesta DNS (ms), 1--31 de octubre de
2026. Fuente: Cloudflare Radar.

**Respuesta DNS.** El valor típico fue de 211 ms (entre 132 y 307 ms).
Lo más llamativo es el pico del 21 y 22 de octubre, cuando la mediana
pasó de 600 ms. En la práctica, un DNS lento hace que las páginas tarden
más en empezar a cargar, porque el primer paso para abrir cualquier
sitio es traducir su nombre a una dirección. No es posible saber, solo
con la gráfica, qué provocó ese pico.

En pocas palabras, octubre dejó una conexión lenta, con latencia y DNS
altos y poco estables, en la misma línea que los meses anteriores.
Conviene recordar que estas cifras reflejan lo que mide el IQI y no son
una evaluación completa de todas las conexiones del país.

# 3. Conclusiones

- **Desbloqueos temporales:** el cambio de septiembre no se revirtió en
  octubre, pero tampoco se extendió. Se nota sobre todo en algunos
  medios y sitios de contenido general, mientras que los servicios de
  privacidad, de elusión de bloqueos y de mensajería siguen mayormente
  cerrados, y Martí Noticias continúa bloqueado con frecuencia.

- **Qué tipo de cambio es:** los datos apuntan a un ajuste selectivo de
  las reglas de filtrado, que distingue por dominio, por la forma de
  escribirlo (con o sin "www") y, posiblemente, por tipo de red. No
  permiten afirmar que exista una política para levantar la censura.

- **Conectividad:** la calidad del servicio sigue siendo baja (3,8 Mbps
  de mediana), con latencia y DNS elevados y un episodio de DNS
  especialmente lento el 21 y 22 de octubre. El comportamiento se
  mantiene respecto a informes anteriores.

- **Visibilidad internacional:** Cuba sigue fuera del índice de Ookla,
  lo que limita la comparación con otros países.

# Fuentes

Cloudflare Radar, Internet Quality Index para Cuba:
[[radar.cloudflare.com/cu]{.underline}](https://radar.cloudflare.com/cu)

Ookla, Speedtest Global Index:
[[speedtest.net/global-index]{.underline}](https://www.speedtest.net/global-index)

OONI Explorer, americateve.com (10--22 sep 2026):
[[explorer.ooni.org]{.underline}](https://explorer.ooni.org/es/search?since=2026-09-10&until=2026-09-22&failure=true&domain=americateve.com&probe_cc=CU)

OONI Explorer, martinoticias.com (10--22 sep 2026):
[[explorer.ooni.org]{.underline}](https://explorer.ooni.org/es/search?since=2026-09-10&until=2026-09-22&failure=true&domain=martinoticias.com&probe_cc=CU)

OONI Explorer, www.univision.com (10--23 sep 2026):
[[explorer.ooni.org]{.underline}](https://explorer.ooni.org/es/search?since=2026-09-10&until=2026-09-23&failure=false&domain=www.univision.com&probe_cc=CU)

Diktyon, lista de sitios web censurados en Cuba (septiembre de 2024):
[[github.com/diktyoncuba]{.underline}](https://github.com/diktyoncuba/public/blob/main/censored_web_sites/2024/septiembre/websites.csv)
