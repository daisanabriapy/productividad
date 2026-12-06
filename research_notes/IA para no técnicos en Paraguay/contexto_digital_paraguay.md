---
tipo: nota-de-investigacion
tema: Contexto digital de Paraguay
informe: "[[IA para no técnicos en Paraguay]]"
created: 2026-12-06
updated: 2026-12-06
tags:
  - investigacion
  - ia
  - paraguay
---

# Contexto digital, económico y educativo de Paraguay para la adopción de IA por personas no técnicas

Informe: [[IA para no técnicos en Paraguay]] · Otras notas: [[ecosistema_politicas|Ecosistema y políticas de IA]] · [[evidencia_global_uso_no_tecnico|Evidencia global de uso no técnico]] · [[oportunidades_sectoriales|Oportunidades por sector]]

> Nota metodológica: en esta sesión no se pudieron abrir directamente abc.com.py, ultimahora.com, undp.org, indicelatam.cl, datareportal.com, conatel.gov.py ni imf.org (bloqueados por la red de la sesión). La mayoría de las cifras vienen de resúmenes de búsqueda de esas notas. La única fuente primaria leída en texto completo fue el PDF de Microsoft AI Diffusion Report 2025 H2 (tabla por país verificada). Conviene contrastar las cifras de prensa con los cuadros oficiales del INE, el BCP y la CONATEL antes de publicarlas.

## 1. Conectividad: internet, celular, banda ancha y brecha urbano-rural

### Takeaway
El acceso ya no es el cuello de botella principal: el 85,4% de la población de 10 años y más usó internet en 2025, casi todo por celular (~97%). La brecha rural persiste (unos 12-14 puntos), pero la conectividad móvil es casi universal entre ocupados y jóvenes.

### Cited Findings
- Uso de internet (población de 10+ años) en 2025: 85,4% (EPHC 2025, INE); mujeres 86,8% y hombres 83,9%; Asunción 90,9%. La medición excluye Boquerón, Alto Paraguay y comunidades indígenas — [Agencia IP](https://www.ip.gov.py/ip/2026/05/18/dia-mundial-de-las-telecomunicaciones-mas-del-85-de-la-poblacion-de-10-y-mas-anos-utilizo-internet-en-paraguay/); [Última Hora](https://www.ultimahora.com/mas-del-85-de-la-poblacion-de-10-anos-o-mas-uso-internet-en-el-2025-segun-el-ine)
- Serie histórica: 61,1% en 2017, 77% en 2021-22, 78,1% en 2023 y 81,6% en 2024 (unas 4.017.828 personas) — [ABC Color](https://www.abc.com.py/economia/2025/06/20/cuantas-personas-usan-internet-en-paraguay-y-para-que-esta-es-la-respuesta-del-ine/); [La Nación](https://www.lanacion.com.py/pais_edicion_impresa/2024/06/26/paraguayos-aumentaron-a-781-por-ciento-el-uso-de-internet-en-2023); [Infonegocios](https://infonegocios.com.py/amp/infotecnologia/en-cinco-anos-el-acceso-a-internet-paso-de-49-7-a-77-el-principal-canal-es-el-celular)
- El dato urbano de 2025 sería 88,2% según una fuente secundaria en inglés. No se halló la cifra rural oficial de 2025. Internet Society Pulse muestra 86% urbano frente a 74% rural, sin año claro — [Asunción Times](https://asunciontimes.com/?p=33136); [Internet Society Pulse](https://pulse.internetsociety.org/en/reports/PY)
- El celular es el medio de acceso de alrededor del 96,9-97% de los usuarios de internet, según el INE (el año exacto de la cifra no es claro) — [Agencia IP](https://www.ip.gov.py/ip/?p=586210)
- Cerca del 90% de la población ocupada usó internet (2023-24). Las personas fuera de la fuerza laboral usan menos — [ABC Color](https://www.abc.com.py/opinion/2024/12/01/cerca-del-90-de-ocupados-en-paraguay-utilizo-internet/)
- Móvil (CONATEL, según la prensa): unos 9,1 millones de líneas al cierre de 2025 (más que la población), 71% prepago. Tigo (Telecel/Millicom) lidera con unos 4,2 millones de líneas. Otra nota da 8,09 millones para 2024 (dato en conflicto) — [DPL News](https://dplnews.com/?p=320987); [DPL News](https://dplnews.com/?p=291004)
- Banda ancha fija: 976.622 suscriptores con una velocidad promedio de 217 Mbps (cierre de 2025), frente a 901.711 y 177,1 Mbps en 2024. Fibra y HFC suman el 95% de los accesos fijos — [DPL News](https://dplnews.com/?p=320987); [CONATEL, Informe de Internet Fijo 2019-2024](https://www.conatel.gov.py/wp-content/uploads/2025/12/InformedeInternetFijo2019-2024-elaboradonov2025.pdf)
- En el ILIA 2025, el mejor indicador de Paraguay es la latencia de internet (97/100). El país tuvo una de las mayores subidas regionales en factores habilitantes (+7,17 puntos) — [Infonegocios](https://infonegocios.com.py/nota-principal/paraguay-y-la-ia-indice-regional-muestra-donde-falta-avanzar-en-este-campo-afecta-arribo-de-inversores)
- Network Readiness Index 2025: Paraguay ocupa el puesto 86 de 127 (42,95 puntos). En el subpilar Gobiernos queda en el puesto 106 — [NRI 2025 Paraguay](https://download.networkreadinessindex.org/reports/countries/2025/paraguay.pdf)

### Inferences
- Con unos 976.000 accesos fijos para alrededor de 1,9 a 2 millones de hogares, la mayoría de los hogares (sobre todo rurales) depende solo de datos móviles prepagos. Las herramientas de IA para este público deben funcionar bien en el celular, con poco consumo de datos y, de preferencia, dentro de WhatsApp.
- El acceso físico ya no explica la baja adopción de IA (ver sección 6). La brecha es de uso y de habilidades, no de infraestructura.

### Gaps
- No se obtuvo el porcentaje rural oficial de uso de internet para 2024-2025 (INE EPHC, cuadros por área).
- Faltan datos de GSMA o la UIT sobre penetración de smartphones (frente a líneas) y de la ITU Facts & Figures 2025 para Paraguay.
- No se obtuvieron velocidades medianas móviles (Ookla/Opensignal).

## 2. WhatsApp, redes sociales y pagos digitales como canales principales

### Takeaway
La mensajería instantánea (WhatsApp) es el uso casi universal de internet (alrededor del 98% de los usuarios). Además, Paraguay tuvo un salto fuerte en pagos digitales (QR, transferencias instantáneas y billeteras), lo que demuestra que la población no técnica adopta herramientas digitales cuando estas resuelven un problema cotidiano en el celular.

### Cited Findings
- Usos de internet según el INE: mensajería instantánea 97,8% de los usuarios, redes sociales 84,2% y llamadas 82,6% (el año exacto de la nota no es claro, probablemente EPHC 2023-24) — [Última Hora](https://www.ultimahora.com/whatsapp-es-la-mas-usada-en-el-pais-para-comunicarse); [Hoy](https://www.hoy.com.py/nacionales/2024/06/24/jovenes-son-los-que-mas-usan-internet-desde-el-celular-whatsapp-y-redes-la-preferencia)
- Las transacciones bancarias por internet son minoritarias: 30,9% de los hombres y 27,5% de las mujeres usuarios — [ABC Color](https://www.abc.com.py/economia/2025/06/20/cuantas-personas-usan-internet-en-paraguay-y-para-que-esta-es-la-respuesta-del-ine/)
- Global Findex 2025: el 61% de los adultos tiene cuenta. El Banco Mundial destaca que Paraguay duplicó la inclusión financiera digital — [Banco Mundial, blog](https://blogs.worldbank.org/en/latinamerica/el-camino-de-paraguay-hacia-las-finanzas-digitales-inclusivas--n); [La Nación](https://www.lanacion.com.py/negocios/2025/07/23/paraguay-duplica-la-inclusion-financiera-digital-y-se-corona-campeon-findex-segun-banco-mundial/)
- Billeteras electrónicas: más de 7,6 millones de cuentas a diciembre de 2025, 77% activas. Los alias para transferencias pasaron de 1 millón (dic-2023) a 4,2 millones (dic-2025) — [Banco Mundial, blog](https://blogs.worldbank.org/en/latinamerica/el-camino-de-paraguay-hacia-las-finanzas-digitales-inclusivas--n)
- Pagos instantáneos (SPI/SIP, antes SIPAP): más de 3,8 millones de cuentas a noviembre de 2025. El volumen de pagos instantáneos ya supera al de retiros en cajeros. El SPI concentra el 97,2% de las operaciones del sistema, con 56 millones de transacciones en mayo de 2026 — [Central Banking](https://www.centralbanking.com/es-la/node/7972499); [La Nación](https://www.lanacion.com.py/negocios/2026/04/27/nace-sip-la-evolucion-de-pagos-del-paraguay/)
- QR: más de 180 millones de transacciones en 2025 (Bancard). El QR representa el 55-68% de los pagos electrónicos según el reporte. El QR interoperable del BCP (QR Hub) movió unas 250.000 operaciones y US$ 4 millones en su primer mes de 2026 — [Última Hora](https://www.ultimahora.com/el-metodo-qr-avanza-y-acapara-el-55-de-los-pagos-electronicos); [ABC Color](https://www.abc.com.py/negocios/2026/08/06/paraguay-ultimo-en-facturar-bueno-en-pagar-con-qr-y-ya-prueba-el-qr-hub/); [Infonegocios](https://infonegocios.com.py/default/qr-interoperable-debuta-con-cerca-de-250-000-operaciones-y-us-4-millones-en-su-primer-mes)
- Las billeteras de las telefónicas (Tigo Money, Personal) pierden terreno frente a las transferencias bancarias instantáneas. Tigo Money se conectó al SPI mediante un acuerdo con Bancop — [Última Hora](https://www.ultimahora.com/transferencias-ganan-cada-vez-mas-terreno-y-cae-negocio-de-billeteras); [Última Hora](https://www.ultimahora.com/resaltan-ventajas-de-billeteras-en-sipap)
- Ley 7503 del Sistema Nacional de Pagos (junio de 2025): da al BCP herramientas contra el fraude y las estafas — [Banco Mundial, blog](https://blogs.worldbank.org/en/latinamerica/el-camino-de-paraguay-hacia-las-finanzas-digitales-inclusivas--n)
- Paraguay aparece como "último en facturar" (rezago en facturación electrónica) pese a ser bueno en pagos QR — [ABC Color](https://www.abc.com.py/negocios/2026/08/06/paraguay-ultimo-en-facturar-bueno-en-pagar-con-qr-y-ya-prueba-el-qr-hub/)

### Inferences
- WhatsApp es el canal natural para difundir y usar IA (asistentes como Meta AI dentro de WhatsApp, bots de mipymes, notas de voz). La adopción masiva de QR y transferencias muestra que la población no técnica adopta tecnología si es inmediata, gratuita o barata y está en el celular.
- La experiencia de fraude en los pagos digitales hace probable una desconfianza hacia nuevas herramientas, un factor a considerar en la capacitación sobre IA (estafas con deepfakes y phishing).

### Gaps
- No se obtuvieron cifras del Digital 2025/2026 de DataReportal (usuarios de Facebook, TikTok, Instagram y YouTube) porque el sitio estaba bloqueado.
- No se obtuvieron cifras de usuarios de ueno bank ni de Personal (Billetera Personal).

## 3. Estructura del mercado laboral: informalidad, mipymes y sectores

### Takeaway
Alrededor de 6 de cada 10 ocupados son informales (60-64%, según la fuente) y las mipymes concentran el 70-76% del empleo. El empleo está dominado por servicios y comercio, con una base agropecuaria y una construcción en crecimiento. El usuario típico de IA es un microempresario o trabajador por cuenta propia, sin departamento de TI.

### Cited Findings
- Población ocupada: 3.297.188 personas (EPHC, 4.º trimestre de 2025). El año 2025 cerró con unos 119.000 ocupados más y un desempleo del 3,6% — [Hoy](https://www.hoy.com.py/nacionales/2026/02/20/el-2025-cerro-con-casi-119000-nuevas-personas-con-empleo); [Hoy](https://www.hoy.com.py/nacionales/2026/05/01/radiografia-laboral-hay-32-millones-de-paraguayos-ocupados)
- Informalidad (INE, ocupados no agropecuarios): 62,5% en 2024, alrededor del 60% en 2025 (unos 1,6 millones de personas) y 59,9% en el 1.er trimestre de 2026 (frente a 60,8% en el 1.er trimestre de 2025) — [La Nación](https://www.lanacion.com.py/negocios/2026/05/09/informalidad-laboral-alcanza-el-625-y-exige-reformas-estructurales-advierte-economista/); [ABC Color](https://www.abc.com.py/economia/2025/09/28/formalidad-sube-desde-2022-pero-60-de-ocupados-sigue-en-informalidad/); [La Nación](https://www.lanacion.com.py/negocios/2026/05/31/ine-30000-paraguayos-ingresaron-a-la-formalidad-laboral-en-el-primer-trimestre/)
- La OIT estima la informalidad en 64,3% (2025), entre las cuatro más altas de la región. Solo el 28% de los ocupados aporta a una caja de jubilación — [Última Hora](https://www.ultimahora.com/paraguay-entre-los-cuatro-paises-con-mayor-tasa-de-informalidad-laboral-segun-la-oit); [Última Hora](https://www.ultimahora.com/solo-28-de-ocupados-aportan-a-una-caja); [ABC Color](https://www.abc.com.py/economia/2026/08/03/paraguay-sigue-entre-paises-con-mayor-informalidad-laboral-de-a-latina-y-caribe/)
- Los ocupados no agropecuarios en zonas rurales son los más afectados por la informalidad. El 50% de las empresas formales tiene trabajadores informales — [Última Hora](https://www.ultimahora.com/la-ocupacion-informal-crecio-3-3-y-alcanzo-a-1-522-000-personas); [Última Hora](https://www.ultimahora.com/el-50-de-las-empresas-formales-tienen-trabajadores-informales)
- Las mipymes concentran más del 76% del empleo (INE, 2026) y el 75% en 2024. La Federación de Mipymes estima alrededor del 70% — [ABC Color](https://www.abc.com.py/economia/2026/05/02/micro-pequenas-y-medianas-empresas-concentran-mas-del-76-del-empleo/); [ABC Color](https://www.abc.com.py/economia/2024/11/12/las-mipymes-emplean-al-75-de-la-poblacion-ocupada-en-el-paraguay/)
- El BID ubica a Paraguay en el puesto 17 en calidad del empleo en América Latina y asocia la informalidad con un ecosistema dominado por microempresas — [La Política Online](https://www.lapoliticaonline.com/paraguay/economia-py/informe-del-bid-ubica-a-paraguay-en-el-puesto-17-en-calidad-de-empleo-en-america-latina-9749/)
- Sectores: servicios (incluido el comercio) llegarían al 69% de la ocupación según una lectura amplia (116.513 nuevos puestos). Servicios y comercio en sentido estricto suman el 54-56%. Entre las mujeres ocupadas, el 39% trabaja en servicios comunales, sociales y personales, el 34% en comercio, restaurantes y hoteles y el 8,5% en el sector primario. El 56% de los jóvenes trabaja en servicios — [ABC Color](https://www.abc.com.py/economia/2026/08/01/servicios-consolida-su-liderazgo-en-el-empleo-en-paraguay-116513-nuevos-puestos-y-el-69-de-la-ocupacion-laboral/); [Última Hora](https://www.ultimahora.com/mas-de-8-de-cada-10-mujeres-ocupadas-trabajan-en-el-sector-servicios-en-paraguay); [Última Hora](https://www.ultimahora.com/el-56-de-los-jovenes-paraguayos-se-emplean-en-el-sector-de-los-servicios)
- La construcción aumenta de forma sostenida su participación en la ocupación (Capaco) — [La Nación](https://www.lanacion.com.py/negocios/2025/05/22/participacion-de-la-construccion-en-poblacion-ocupada-registra-crecimiento-sostenido/)
- El PIB creció 7,1% en 2025 según el BCP — [Última Hora](https://www.ultimahora.com/pib-crecio-un-7-1-en-2025-segun-el-bcp)
- El PNUD encuentra una relación entre madurez digital y espíritu emprendedor en las mipymes paraguayas — [PNUD Paraguay](https://www.undp.org/es/paraguay/blog/digitalizacion-y-mipymes-en-paraguay-como-se-relacionan-la-madurez-digital-y-el-espiritu-emprendedor)

### Inferences
- El público objetivo de "IA para no técnicos" es mayoritariamente cuentapropista, microempresa o comercio y servicios informales. Los casos de uso de mayor valor serían ventas y atención por WhatsApp, contenido para redes, cotizaciones y presupuestos, y trámites. Las tareas de oficina corporativa tendrían menos peso.
- La informalidad limita la llegada por canales formales (gremios, SET, IPS). Haría falta llegar por canales comunitarios, cooperativas, billeteras o bancos y redes sociales.

### Gaps
- Faltan la participación porcentual exacta del sector agropecuario y de la maquila (régimen de maquila, unos 30.000 a 40.000 empleos según datos previos no verificados aquí) en el empleo de 2025.
- No hay cifras oficiales actualizadas del número de mipymes (registro del MIC/Vice Ministerio de Mipymes).

## 4. Educación, habilidades digitales y bilingüismo castellano-guaraní

### Takeaway
La escolaridad mejora, pero con una fuerte brecha urbano-rural. Más de la mitad de la población rural usa sobre todo el guaraní en el hogar y el 28-30% de la población lo tiene como lengua predominante. No existe todavía un LLM guaraní de uso general: el proyecto GuaranIA del BID está en ejecución. El soporte comercial del guaraní (y sobre todo del jopará oral) es una barrera real para el segmento rural.

### Cited Findings
- EPHC 2024: alrededor del 30% de las personas de 5 años y más habla principalmente guaraní en el hogar, el 38,6-38,7% combina guaraní y castellano y el 28,5% usa sobre todo castellano. El uso del guaraní en el hogar es del 53,1% en zonas rurales, el 16,3% en zonas urbanas y el 3% en Asunción. El 2,4% habla otras lenguas — [ABC Color](https://www.abc.com.py/nacionales/2025/08/25/ine-3-de-cada-10-paraguayos-solo-habla-guarani/); [La Nación](https://www.lanacion.com.py/pais/2026/08/25/casi-el-28-de-los-paraguayos-habla-solo-en-guarani/); [OEI](https://oei.int/wp-content/uploads/2025/02/es-21022025-dia-de-la-lengua-materna.pdf)
- EPHC 2025: el 27,9% (1.587.817 personas) usa el guaraní como lengua predominante en el hogar y el 30,9% (1.758.352) el castellano. La serie no es directamente comparable con 2024 — [Última Hora](https://www.ultimahora.com/cual-es-el-idioma-que-mas-hablan-los-paraguayos-n3049680); [La Nación](https://www.lanacion.com.py/pais/2026/08/25/casi-el-28-de-los-paraguayos-habla-solo-en-guarani/)
- El jopará (mezcla de guaraní y castellano) está transformando el habla — [Prensa Mercosur](https://prensamercosur.org/2026/08/25/el-guarani-sigue-siendo-una-de-las-grandes-lenguas-del-paraguay-pero-el-jopara-transforma-la-manera-de-hablarla/)
- El ministro de Educación reconoce que no se ha logrado una enseñanza eficaz del guaraní — [ABC Color](https://www.abc.com.py/nacionales/2024/11/18/ministro-de-educacion-sostienen-que-no-se-ha-atinado-a-la-ensenanza-eficaz-del-guarani/)
- Escolaridad: los años promedio de estudio de la población de 15 años y más mejoran de forma sostenida desde 1992, con ventaja femenina y una fuerte brecha urbano-rural (no se obtuvo la cifra exacta) — [ABC Color](https://www.abc.com.py/economia/2026/06/13/paraguay-mejora-escolaridad-con-ventaja-femenina-y-fuerte-brecha-urbano-rural/)
- GuaranIA (BID PR-T1373, aprobado el 3 de diciembre de 2024, en ejecución): busca crear servicios de IA generativa en guaraní para poblaciones rurales y vulnerables. Ajusta modelos fundacionales para seguir instrucciones en guaraní y jopará y publicará el corpus y los modelos bajo licencia GPLv3 — [BID PR-T1373](https://www.iadb.org/es/proyecto/PR-T1373); [Documento del proyecto](https://ewsdata.rightsindevelopment.org/files/documents/73/IADB-PR-T1373.pdf)
- Latam-GPT (CENIA) declara incorporar lenguas no hegemónicas como el guaraní, pero, según una columna de opinión, Paraguay no participa activamente — [Última Hora](https://www.ultimahora.com/chile-un-modelo-de-gobernanza-de-inteligencia-artificial)
- Hay iniciativas académicas: un modelo de IA oral para el guaraní presentado por una investigadora paraguaya en 2026 y asistentes bilingües guaraní-portugués con modelos pequeños (Phi-2, TinyLlama) — [Agencia IP](https://www.ip.gov.py/ip/2026/04/22/paraguaya-presenta-innovadora-ia-que-incorpora-el-guarani-en-congreso-internacional/); [Latinoware/SBC](https://sol.sbc.org.br/index.php/latinoware/article/view/41003)
- Las capacitaciones requeridas por las empresas están relevadas en la Encuesta de Mercado Laboral 2024 (SINAFOCAL) — [SINAFOCAL NT3 ETML2024](https://sinafocal.gov.py/chifurdu/2025/07/NT3_ETML2024_CapacitacionesRequeridas.pdf)
- En el ILIA 2025, Paraguay queda en el grupo "explorador", con debilidades en talento humano e I+D (ver sección 5) — [Infonegocios](https://infonegocios.com.py/nota-principal/paraguay-y-la-ia-indice-regional-muestra-donde-falta-avanzar-en-este-campo-afecta-arribo-de-inversores)

### Inferences
- Para la población urbana bilingüe, el castellano basta para usar ChatGPT, Gemini, Claude o Meta AI. Para el segmento rural guaraní-hablante (más de la mitad de la población rural), la interfaz por voz en guaraní o jopará sería clave, y hoy los modelos comerciales la soportan de forma limitada. Esta afirmación no proviene de una evaluación formal citada aquí.
- Un enfoque de capacitación bilingüe (materiales en jopará, ejemplos locales) tendría ventaja frente a contenidos genéricos en castellano neutro.

### Gaps
- No se encontraron cifras nacionales de habilidades digitales (indicador ODS 4.4.1 de la UIT, competencias de la EPHC) ni resultados PISA recientes (Paraguay participó en PISA-D 2017 y PISA 2022; no se recuperaron los puntajes).
- No se encontró una evaluación cuantitativa del desempeño de GPT, Claude o Gemini en guaraní (benchmarks como AmericasNLP o FLORES existen, pero no se recuperaron aquí).

## 5. Posición de Paraguay en los rankings de IA

### Takeaway
Paraguay está en el tercio inferior regional: puesto 14 de 19 en el ILIA 2025 (unos 31/100, grupo "explorador"), sin estrategia nacional de IA ni ley de IA promulgada. En el índice de Oxford Insights quedó alrededor del puesto 112-115 global (unos 37-40 puntos) en 2023-2024.

### Cited Findings
- ILIA 2025 (CENIA/CEPAL): 31,20/100 (otra fuente da 31,05), puesto 14 de 19, grupo "exploradores" (el nivel más bajo). Supera a Cuba, Bolivia, Guatemala y Honduras, entre otros. Subió +7,17 puntos en factores habilitantes, con la latencia como mejor indicador (97/100). No tiene ley de IA ni estrategia nacional — [ABC Color](https://www.abc.com.py/negocios/2026/07/29/ranking-ia-31100-la-calificacion-de-paraguay-segun-la-cepal/); [Infonegocios](https://infonegocios.com.py/nota-principal/paraguay-y-la-ia-indice-regional-muestra-donde-falta-avanzar-en-este-campo-afecta-arribo-de-inversores); [CEPAL, ILIA 2025](https://www.cepal.org/es/publicaciones/82514-indice-latinoamericano-inteligencia-artificial-ilia-2025); [Fichas de país ILIA 2025](https://indicelatam.cl/wp-content/uploads/2026/03/ILIA-2025.-Fichas-de-pais-y-aspectos-metodologicos.pdf)
- Oxford Insights, Government AI Readiness Index: 2022, puesto 133 de 181; 2023, puesto 115 de 193 con 36,85 puntos; 2024, 39,54 puntos (pilar Gobierno 36,90; puesto estimado 112) — [Oxford Insights 2023](https://oxfordinsights.com/wp-content/uploads/2023/12/2023-Government-AI-Readiness-Index-1.pdf); [Oxford Insights 2024](https://oxfordinsights.com/wp-content/uploads/2024/12/2024-Government-AI-Readiness-Index-2.pdf)
- Para 2025 hay datos en conflicto: el PNUD (AILA Paraguay) reporta 55,29 puntos frente a un promedio global de 52,24 (el índice 2025 cambió de metodología a 6 pilares y 69 indicadores). Un agregador da el puesto 111 de 195 con 36,84 puntos, cifra que parece de una edición anterior — [PNUD AILA Paraguay](https://www.undp.org/sites/g/files/zskgke326/files/2026-07/artificial_intelligence_landscape_assessment_paraguay.pdf); [Nations Inquiry](https://nationsinquiry.com/statistics/ai-readiness)
- PNUD AILA (julio de 2026): Paraguay se encuentra en una etapa "oportunista", en transición hacia una etapa sistemática — [PNUD](https://www.undp.org/es/node/589611)
- IMF AI Preparedness Index (2023, 174 países, escala de 0 a 1): no se pudo recuperar el valor de Paraguay — [FMI, nota metodológica AIPI](https://www.imf.org/external/datamapper/AIPINote.pdf)
- El debate regulatorio de la IA arrancó con foco en protección de datos y soberanía — [BNamericas](https://www.bnamericas.com/en/news/paraguay-kicks-off-ai-regulation-debate-with-focus-on-data-protection-sovereignty)

### Inferences
- Las brechas de Paraguay están en gobernanza, talento e I+D, no en la infraestructura de red. Las iniciativas de alfabetización en IA para no técnicos llenarían un vacío que hoy no cubre una política pública (no hay estrategia nacional).

### Gaps
- Falta el valor exacto del IMF AIPI para Paraguay (imf.org bloqueado en la sesión). Un valor aproximado conocido de memoria no se reporta por no estar verificado.
- Falta confirmar el puntaje y el puesto oficiales de Paraguay en el Oxford Insights 2025.
- Faltan los puntajes por subdimensión del ILIA 2025 (talento, datos, adopción).

## 6. Uso real de IA y ChatGPT en Paraguay

### Takeaway
Las mediciones basadas en telemetría ubican a Paraguay entre los países de menor adopción de IA de Sudamérica: 11,0% de la población en edad laboral en el 2.º semestre de 2025 (Microsoft), frente a 22,5% en Uruguay, 19,6% en Argentina y 17,1% en Brasil. Las encuestas de opinión (73% "usa IA", WIN/ICA) dan cifras mucho más altas y no son comparables.

### Cited Findings
- Microsoft AI Diffusion Report 2025 H2 (porcentaje de la población en edad laboral que usa IA generativa): Paraguay 10,1% (1.er semestre de 2025) y 11,0% (2.º semestre de 2025), +0,9 puntos. Es el país sudamericano más bajo después de Venezuela, Guyana y Surinam (9,0%) — [Microsoft AI Economy Institute, AI Diffusion Report 2025 H2](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/01/Microsoft-AI-Diffusion-Report-2025-H2.pdf) (tabla verificada en el PDF)
  - Comparación regional en el 2.º semestre de 2025: Costa Rica 26,5%, República Dominicana 22,7%, Uruguay 22,5%, Jamaica 22,1%, Colombia 22,0%, Panamá 21,5%, Chile 20,8%, Argentina 19,6%, México 17,8%, Ecuador 17,7%, Brasil 17,1%, El Salvador 16,2%, Guatemala 14,8%, Perú 14,7%, Honduras 13,1%, Bolivia 11,6%, **Paraguay 11,0%**, Nicaragua 10,7%, Venezuela 9,0% — [Microsoft](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/01/Microsoft-AI-Diffusion-Report-2025-H2.pdf)
  - Referencias globales: mundo 16,3% (frente a 15,1% en el 1.er semestre), Norte Global 24,7% y Sur Global 14,1% — [Microsoft](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/01/Microsoft-AI-Diffusion-Report-2025-H2.pdf)
- Un agregador ruso que cita a Microsoft da 12,2% para Paraguay en el 1.er trimestre de 2026 (no verificado en la fuente original) — [Statbase](https://statbase.ru/data/pry-ai-diffusion-index/); [Microsoft, panorama 2026](https://news.microsoft.com/source/latam/noticias-da-microsoft/o-panorama-global-da-adocao-da-ia-em-2026/?lang=pt-br)
- Encuesta WIN (World Independent Network), capítulo Paraguay a cargo de ICA Consultoría: el 73% de los paraguayos usa IA para el trabajo o de forma particular, frente a una media de América Latina del 73% y una media global del 63%. Ubica a Paraguay en el top 10 mundial. Es una autodeclaración en encuesta de opinión, con muestra probablemente urbana y en línea; el informe original no fue verificado — [Última Hora](https://www.ultimahora.com/el-73-de-los-paraguayos-usan-ia-para-trabajo-o-de-forma-particular)
- Consultas ciudadanas del PNUD sobre IA en Paraguay: visiones distintas entre el campo y la ciudad — [PNUD](https://www.undp.org/es/node/466511)
- Hay estudios académicos sobre el uso de IA y ChatGPT entre estudiantes y docentes universitarios paraguayos (2025), con muestras no representativas — [Revista Universidad del Pacífico](https://revistascientificas.upacifico.edu.py/index.php/PublicacionesUP_Sociales/article/download/913/1241/3830); [UHU](https://ariasmontano.uhu.es/entities/publication/f32b9cd8-1f87-44ab-ad5b-8ff14d24f237)
- La 29.ª Encuesta Global de CEO de PwC (capítulo Paraguay 2026) aborda la IA en las empresas grandes — [PwC Paraguay](https://www.pwc.com/py/es/pdfs/29th%20CEO%20Survey%20Capitulo%20Paraguay%202026.pdf)
- La prensa local cubre la prueba gratuita o el plan de bajo costo de ChatGPT en Paraguay (julio de 2026), lo que indica interés del mercado — [Última Hora](https://www.ultimahora.com/como-funciona-la-prueba-gratis-chatgpt-paraguay-n3054821)

### Inferences
- Hay una gran distancia entre el acceso a internet (85%) y el uso de IA (11%): unos 74 puntos de población conectada que no usa IA. Es el mercado potencial para la alfabetización en IA de no técnicos y la brecha más grande en relación con los pares regionales (Paraguay tiene la mitad de la adopción de Uruguay pese a una penetración de internet comparable).
- La discrepancia entre el 73% autodeclarado y el 11% medido sugiere que mucha gente "conoce" o usa la IA de forma incidental (por ejemplo, Meta AI en WhatsApp, filtros, buscadores) sin un uso productivo deliberado. Esta hipótesis debe validarse.

### Gaps
- No se encontraron datos del Anthropic Economic Index para Paraguay, ni de Similarweb (tráfico de chatgpt.com desde PY), ni de Google Trends.
- No hay encuestas representativas a nivel nacional (INE) que pregunten por el uso de IA generativa. La EPHC TIC no incluye ese módulo, según lo hallado.
- No se encontraron datos del uso de IA en mipymes paraguayas (el PNUD AILA podría tenerlos, pero no se pudo abrir).
