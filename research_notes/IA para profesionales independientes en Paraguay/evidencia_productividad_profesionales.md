---
tipo: nota-de-investigacion
tema: Evidencia de productividad por profesión
informe: "[[IA para profesionales independientes en Paraguay]]"
created: 2026-12-06
updated: 2026-12-06
tags:
  - investigacion
  - ia
  - paraguay
  - profesionales
---

# Evidencia sobre cómo la IA generativa cambia la productividad de profesionales y trabajadores independientes (freelancers)

Informe: [[IA para profesionales independientes en Paraguay]] · Otras notas: [[perfil_segmento_paraguay|Perfil del segmento en Paraguay]] · [[flujos_y_dolores_por_profesion|Flujos y dolores por profesión]] · [[modelos_negocio_latam|Modelos de negocio en LatAm]]

Notas en español. Fecha de corte: diciembre de 2026. Las cifras se tomaron de resultados de búsqueda y de páginas de fuentes primarias o institucionales. Cuando las fuentes no coinciden, se indica. Los números de encuestas son autodeclarados, salvo que se diga otra cosa. Los ensayos aleatorizados (RCT) y los estudios de campo pesan más.

---

## 1. Efectos de productividad medidos, por profesión

### Takeaway
Los experimentos rigurosos muestran grandes ganancias de **velocidad** (25–40 %, y de hasta +100 % en algunas tareas legales) en tareas de redacción, análisis y documentación, con mejoras de calidad más modestas o desiguales. Las ganancias son mayores en tareas "dentro de la frontera" de la IA y en trabajadores menos experimentados. Fuera de esa frontera, o sin verificación, la IA **empeora** los resultados. En contabilidad y medicina, la evidencia de campo muestra ahorros reales pero acotados: cierre contable 7,5 días más rápido y entre 0 y 10 % menos tiempo de documentación médica en el RCT más grande.

### Cited Findings

**Abogados**
- Choi, Monahan y Schwarcz (2024), "Lawyering in the Age of AI", fue el primer RCT sobre IA y análisis jurídico (GPT-4, estudiantes de Derecho de Minnesota). GPT-4 mejoró la calidad del análisis solo "levemente y de forma inconsistente", pero produjo **aumentos grandes y consistentes de velocidad** — [SSRN](https://papers.ssrn.com/abstract=4626276); [Minnesota Law Review](https://scholarship.law.umn.edu/minnlrev/vol109/iss1/3)
- Schwarcz, Manning et al. (2025), "AI-Powered Lawyering", es un RCT con 137 estudiantes avanzados de Minnesota y Michigan. Compara una herramienta jurídica con RAG (Vincent AI, de vLex), un modelo de razonamiento (OpenAI o1-preview) y un grupo sin IA. Ganancias de productividad: **~38 % a 115 % con Vincent** y **~34 % a 140 % con o1-preview**, mayores en redactar cartas persuasivas y analizar demandas. o1-preview mejoró la profundidad analítica. Vincent no introdujo más alucinaciones que el grupo sin IA, mientras que o1-preview sí introdujo algunas. Una versión previa del working paper reportaba ganancias de 50–130 %. No verifiqué qué cifras usa la versión final publicada (Journal of Law & Empirical Analysis, 2026) — [Berkeley PDF](https://www.law.berkeley.edu/wp-content/uploads/archive/2025/12/AI-Powered-Lawyering.pdf); [U. Michigan repo](https://repository.law.umich.edu/pub_law_archive/772); [Marginal Revolution resumen](https://marginalrevolution.com/marginalrevolution/2025/03/new-results-on-ai-and-lawyer-productivity.html); [SAGE](https://journals.sagepub.com/doi/10.1177/2755323X261427048)

**Contadores / auditores**
- Choi (Stanford GSB) y Xie (MIT Sloan) (2025), "Human and AI in Accounting: Early Evidence from the Field", combina una encuesta panel a 277 contadores con datos de campo de 79 firmas pequeñas y medianas que usan software contable con IA. Entre los adoptantes encontró **+55 % de clientes atendidos por semana**, **~8,5 % del tiempo** reasignado de la carga de datos a comunicación con clientes y control de calidad, **+12 % de granularidad del libro mayor** y **7,5 días menos en el cierre mensual** — [Stanford GSB working paper](https://www.gsb.stanford.edu/index%2Ephp/faculty-research/working-papers/human-ai-accounting-early-evidence-field); [MIT Sloan](https://mitsloan.mit.edu/ideas-made-to-matter/how-generative-ai-can-make-accountants-more-productive)
- Los contadores senior obtienen más beneficio porque intervienen más cuando la IA muestra baja confianza. Un riesgo es que los contadores siguen las sugerencias de la IA aun en categorías inciertas. El uso se concentra en teneduría de libros, y auditoría, estrategia fiscal y valuación están "en gran medida intactas" — [Stanford GSB Insights](https://gsb.stanford.edu/insights/ai-reshaping-accounting-jobs-doing-boring-stuff); [Stanford News](https://news.stanford.edu/stories/2025/06/ai-accounting-bookkeeping-benefits-jobs)
- Advertencia: es un working paper temprano con datos de la base de clientes de un solo proveedor de software, así que los tamaños de efecto son preliminares — [Stanford GSB Insights](https://gsb.stanford.edu/insights/ai-reshaping-accounting-jobs-doing-boring-stuff)

**Médicos (escribas ambientales de IA)**
- RCT de UCLA (NEJM AI) con 238 médicos ambulatorios de 14 especialidades, asignados a DAX Copilot, Nabla o atención habitual (nov. 2024 – ene. 2025). **Nabla redujo el tiempo en la nota ~9,5 %** frente al control (IC95 −17,2 % a −1,8 %; p=0,02). **DAX no mostró cambio significativo.** Hubo posibles mejoras en burnout y carga laboral, que deben confirmarse. Los médicos reportaron que las notas contenían "ocasionalmente" imprecisiones clínicamente significativas, sobre todo omisiones y errores de pronombres. Fue un solo centro académico durante un período corto — [PubMed](https://pubmed.ncbi.nlm.nih.gov/41497288/); [UCLA Health](https://www.uclahealth.org/news/release/ucla-study-finds-ai-scribes-may-reduce-documentation-time)
- Afshar et al. (NEJM AI 2025;2(12)): ensayo stepped-wedge de 24 semanas con 66 profesionales. El tiempo de documentación disminuyó, y la calidad de las notas y la exactitud de la facturación diagnóstica se mantuvieron o mejoraron. Hay discrepancia menor sobre si se publicó en NEJM o NEJM AI — [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12858090); [PubMed 41037268](https://pubmed.ncbi.nlm.nih.gov/41037268/)
- Existe un ensayo registrado con un escriba ambiental brasileño (Voa Health) en consultorios ambulatorios, relevante como herramienta en portugués o español de la región — [ClinicalTrials.gov NCT07302906](https://clinicaltrials.gov/study/NCT07302906)

**Consultores (BCG)**
- Dell'Acqua et al. (2023), "Navigating the Jagged Technological Frontier", con 758 consultores de BCG y GPT-4. En tareas dentro de la frontera: **+12,2 % de tareas completadas, 25,1 % más rápido y ~40 % más calidad**. Algunos resúmenes dan 38 % (GPT-4 solo) y 42,5 % (con guía de prompts). En una tarea **fuera de la frontera**, los que usaron IA tuvieron **19 puntos porcentuales menos** de probabilidad de dar la respuesta correcta — [SSRN/MIT PDF](https://mitsloan.mit.edu/sites/default/files/2023-10/SSRN-id4573321.pdf); [HBS Working Knowledge](https://www.library.hbs.edu/working-knowledge/humans-vs-machines-untangling-the-tasks-ai-can-and-cant-handle); [Axios](https://www.axios.com/2023/09/29/ai-mistakes-consulting-bcg-study?stream=science)

**Redactores / marketing / profesionales con tareas de escritura**
- Noy y Zhang, *Science* (julio 2023): 453 profesionales universitarios (marketers, redactores de propuestas, consultores, analistas de datos, RR.HH., gerentes) y ChatGPT-3.5. **El tiempo bajó 40 % y la calidad subió 18 %**, según evaluadores ciegos de la misma ocupación. **La desigualdad bajó**, porque los peores en la primera tarea mejoraron más. Limitación: las tareas no exigían exactitud factual ni contexto de cliente — [MIT News](https://news.mit.edu/2023/study-finds-chatgpt-boosts-worker-productivity-writing-0714); [paper PDF](https://economics.mit.edu/sites/default/files/inline-files/Noy_Zhang_1_0.pdf)

**Atención al cliente (referencia transversal)**
- Brynjolfsson, Li y Raymond, *QJE* 2025, con 5.179 agentes de soporte: **+14 % de casos resueltos por hora** en promedio y **+34 % en novatos o menos calificados**, con impacto mínimo en expertos. La IA transmite las prácticas de los mejores trabajadores — [NBER w31161](https://www.nber.org/papers/w31161); [QJE PDF](https://economics.mit.edu/sites/default/files/2026-11/GenerativeAIatWork_qjae044.pdf)

**Traductores**
- Encuesta de la Society of Authors (Reino Unido, abril 2024; 787 miembros): **36 % de los traductores ya perdió trabajo** por IA generativa, **43 % reportó menos ingresos** y 77 % espera efectos negativos futuros. Es autodeclarado y proviene de un gremio — [The Next Web](https://thenextweb.com/news/translators-losing-work-ai-machine-translation); [Book Business](https://www.bookbusinessmag.com/aggregatedcontent/survey-finds-generative-ai-proving-major-threat-to-the-work-of-translators/)
- Frey y Llanos-Paredes (2025), con datos de EE. UU.: las regiones con mayor adopción de Google Translate muestran efectos negativos en el empleo y los salarios de traductores. Los autores prevén que la demanda de habilidades bilingües seguirá cayendo — [CEPR/VoxEU](https://cepr.org/index%2ephp/voxeu/columns/lost-translation-ais-impact-translators-and-foreign-language-skills)
- Estudio 2026 de 216 traductores freelance del Reino Unido: calidad laboral mayormente negativa y fuerte insatisfacción con ingresos y perspectivas — [White Rose eprints (Penet et al. 2026)](https://eprints.whiterose.ac.uk/id/eprint/237630/1/Penet%20et%20al.%202026.pdf)
- La traducción literaria resiste más que la comercial, según testimonios. Es anecdótico — [The Next Web](https://thenextweb.com/news/translators-losing-work-ai-machine-translation)

**Arquitectos**
- RIBA AI Report 2025: las prácticas de arquitectura del Reino Unido que usan IA pasaron de **41 % (2024) a 59 % (2025)**. 67 % teme más riesgo de imitación de su obra — [RIBA](https://www.riba.org/knowledge-and-resources/knowledge-landing-page/second-riba-ai-report-shows-surge-in-usage-among-uk-architects)
- RIBA 2026: **74 %** usa IA en la mayoría de los proyectos, y 59 % cree que la IA llevará a reducciones de personal en la profesión — [RIBA AI report 2026 PDF](https://www.riba.org/media/3f2bcutw/riba-ai-report-2026-aug.pdf); [RIBA news](https://www.riba.org/news/ai-adoption-reaches-tipping-point-across-uk-architecture/)

**Psicólogos**
- APA Practitioner Pulse Survey 2025 (1.742 psicólogos, sept. 2025): **56 % usó IA al menos una vez** en 12 meses (29 % en 2024), **29 % la usa mensualmente** (11 % en 2024) y 8 % a diario. El uso clínico es bajo: 8 % para apoyo al diagnóstico y 5 % para chatbots con pacientes. Las preocupaciones también aumentaron. La tasa de respuesta fue 6,6 % — [APA press release](https://www.apa.org/news/press/releases/2025/12/psychologists-ai-use-concerns); [APA report](https://www.apa.org/pubs/reports/practitioner/2025/ai-practice-management)

**Docentes**
- Gallup–Walton Family Foundation 2025 (2.232 docentes públicos de EE. UU.): quienes usan IA semanalmente **estiman ahorrar 5,9 h/semana** (~6 semanas por año escolar) y quienes la usan mensualmente, 2,9 h. Solo ~3 de cada 10 la usan semanalmente y solo 19 % trabaja en escuelas con política de IA. Las escuelas con política tienen un dividendo promedio mayor: 2,3 vs. 1,7 h por docente — [Gallup](https://news.gallup.com/poll/691967/three-teachers-weekly-saving-six-weeks-year.aspx); [Walton Family Foundation](https://www.waltonfamilyfoundation.org/learning/six-weeks-a-year-how-ai-gives-teachers-time-back)

**Distribución por ocupación (uso real de un modelo)**
- Anthropic Economic Index (enero 2026, datos de ago.–nov. 2025): en Claude.ai la aumentación (52 %) volvió a superar a la automatización (45 %). Las tareas de computación y matemáticas son 37,2 % de las conversaciones. ~36 % de las ocupaciones tiene uso de IA en al menos un cuarto de sus tareas y ~4 % en tres cuartos. El uso es mayor en ocupaciones de salario medio-alto. El informe inicial (2025) daba 57 % aumentación y 43 % automatización — [Anthropic Economic Index enero 2026](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report); [Anthropic Economic Index original](https://www.anthropic.com/news/the-anthropic-economic-index)

### Inferences
- El patrón común es velocidad alta, calidad variable y nivelación hacia arriba de los menos experimentados (Noy & Zhang, Brynjolfsson, BCG). Para un profesional paraguayo joven o de práctica pequeña, la IA sirve como "mentor de bolsillo" que acorta la curva de experiencia, pero no reemplaza la verificación.
- Las herramientas verticales con RAG sobre fuentes jurídicas (tipo Vincent/vLex) parecen dar ganancias similares a modelos generales con menos alucinaciones. En Paraguay importa si esas herramientas cubren jurisprudencia y legislación paraguaya; si no, el abogado debe verificar todas las citas.
- En medicina, la evidencia rigurosa sobre escribas es más modesta que el marketing de los proveedores: entre 0 y ~10 % del tiempo de nota en el RCT más grande. Además, los escribas evaluados funcionan en inglés y están integrados a historias clínicas electrónicas de EE. UU. La transferibilidad a consultorios paraguayos (español o jopará, sin historia clínica electrónica integrada) es incierta.
- Traducción es la profesión con evidencia más clara de pérdida de ingresos. Para traductores paraguayos (español–inglés–portugués–guaraní), el valor se desplaza a la poseditación, la traducción jurada o certificada, la traducción literaria y las lenguas con pocos recursos como el guaraní, donde los modelos son más débiles. Esto último es inferencia, no verificado con estudios.

### Gaps
- No encontré RCT específicos para diseñadores gráficos, ingenieros civiles o arquitectos que midan tiempo ahorrado. Solo hay encuestas de adopción (RIBA).
- No encontré cifras públicas verificadas de productividad de Harvey o CoCounsel en firmas reales. Los datos disponibles provienen sobre todo del marketing de los proveedores.
- No hay estudios de productividad con IA realizados en Paraguay ni, en general, en América Latina hispanohablante en estas profesiones.
- No verifiqué la cifra (citada en fuente secundaria) de un estudio de Microsoft de julio 2025 que ubicaría a traductores e intérpretes como la ocupación más expuesta (98 % de solapamiento).

---

## 2. Impacto en los mercados freelance (Upwork / Fiverr)

### Takeaway
Los estudios académicos encuentran caídas de demanda e ingresos en tareas sustituibles: escritura, traducción, imágenes y algo de programación simple, con −2 % de contratos y −5,2 % de ingresos para escritores en Upwork. Los propios reportes de Upwork muestran fuerte crecimiento y primas salariales en trabajo relacionado con IA y en servicios profesionales "aumentados por IA". El mercado se polariza: la producción de contenido genérico se abarata y el trabajo complejo con IA se paga más.

### Cited Findings
- Hui, Reshef y Zhou (*Organization Science* 2024, vol. 35(6)), con datos de Upwork tras ChatGPT (nov. 2022) y los modelos de imagen (DALL-E 2 / Midjourney). En ocupaciones de escritura, los **trabajos mensuales cayeron 2 %** y los **ingresos mensuales 5,2 %**. Hubo efectos similares en imagen. Hay evidencia sugerente de que **los freelancers top fueron más afectados**: por cada 1 % más de ingresos pasados, −0,5 % de oportunidades y −1,7 % de ingreso mensual. Son efectos de corto plazo — [arXiv](https://arxiv.org/html/2308.05201v3); [WashU Olin](https://olin.washu.edu/about/news-and-media/news/2023/08/study-ai-tools-cause-a-decline-in-freelance-work-and-incomeat-least-in-the-short-run.php); [INFORMS](https://www.informs.org/News-Room/INFORMS-Releases/News-Releases/Generative-AI-Is-Upending-Freelance-Work-Even-Top-Performers-Aren-t-Safe); [Brookings](https://www.brookings.edu/articles/is-generative-ai-a-job-killer-evidence-from-the-freelance-market)
- Demirci, Hannane y Zhu (*Management Science* 2025), "Who Is AI Replacing?", usan publicaciones de empleo de una gran plataforma global. La demanda cayó en tareas donde la IA sustituye bien: escritura, desarrollo de software y web, e imagen. El trabajo más manual se vio menos afectado. Las caídas se profundizaron a lo largo de los nueve meses analizados y la demanda no se recuperó en ese período — [INFORMS](https://pubsonline.informs.org/doi/suppl/10.1287/mnsc.2024.05420); [Imperial College](https://www.imperial.ac.uk/business-school/ib-knowledge/technology/how-ai-affecting-freelance-jobs); [Fast Company](https://www.fastcompany.com/91146246/is-ai-killing-freelance-jobs)
- Upwork (datos propios, 2025): los ingresos freelance en trabajos de IA subieron **25 % interanual** y los freelancers de IA ganan **>40 % más por hora** que en trabajo no-IA. El volumen bruto de servicios de trabajo relacionado con IA creció **60 % en 2024**. El modelado de IA generativa y la anotación de datos crecieron hasta **220 %** interanual. Quienes tienen ≥25 % de su trabajo en programación ganan **11 % más** por el mismo trabajo que en nov. 2022. Entre los clientes, 66 % confía mucho en trabajo de freelancers que usan IA, frente a 26 % en trabajo entregado solo por IA — [Upwork Research](https://upwork.com/research/ai-impact-work-categories); [Upwork blog](https://www.upwork.com/blog/busting-ai-job-replacement-myths-on-upwork); [Axios](https://www.axios.com/2025/06/30/ai-job-vibe-coding-upwork)
- Upwork Future Workforce Index 2026: en IA generativa y producción creativa, los **contratos subieron 90 %** pero los **ingresos por contrato bajaron 13 %**. En servicios profesionales aumentados por IA, los contratos crecieron **72 %** y los **ingresos subieron 22 %**. Casi 9 de cada 10 freelancers dicen que la IA impacta positivamente su trabajo y 42 % dice que los ayudó a especializarse en un nicho — [Upwork FWI 2026](https://www.upwork.com/research/research-future-workforce-index-2026); [Upwork investors](https://investors.upwork.com/news-releases/news-release-details/upworks-future-workforce-index-2026-how-ai-redefining-value-work)
- Advertencia: los datos de Upwork son del propio interesado y usan bases de comparación distintas entre informes — [Upwork Research](https://upwork.com/research/ai-impact-work-categories)

### Inferences
- **Pierden:** redacción genérica (artículos SEO, descripciones de producto), traducción comercial estándar, imágenes o ilustración de bajo costo y codificación web simple. **Ganan:** integración y automatización con IA, anotación y evaluación de datos para entrenamiento de modelos, programación con IA ("vibe coding" supervisado) y servicios profesionales complejos donde la IA es insumo y el cliente paga por criterio y responsabilidad.
- Para Paraguay, con bajo costo de vida, buena zona horaria respecto de EE. UU. y fluidez en español, la estrategia más defendible es especializarse en un nicho y vender "experto + IA". Competir en precio en tareas de commodity es la categoría con precios a la baja (−13 % por contrato en contenido creativo con IA). La anotación y evaluación de datos en español o guaraní es una oportunidad plausible, a validar.
- Que los freelancers top fueran más afectados (Hui et al.) sugiere que la ventaja histórica de "calidad de redacción" se erosiona. Lo diferencial pasa a ser el conocimiento de dominio y la relación con el cliente.

### Gaps
- No encontré informes de Fiverr con cifras verificables sobre categorías de IA en esta ronda.
- No hay datos específicos de freelancers paraguayos o latinoamericanos en estas plataformas.
- No hay evidencia de largo plazo (>2 años) con diseño causal sobre precios.

---

## 3. Herramientas que usan (y pagan) los profesionales y tasas de adopción

### Takeaway
La adopción se disparó entre 2024 y 2026: en abogados de prácticas pequeñas en EE. UU. pasó de ~19 % (2024) a ~70 % (2025); en médicos, de 38 % (2023) a 66 % (2024) y 81 % (2026); en firmas contables, de 9 % a 41 % (global). En prácticas pequeñas domina la **IA generalista de consumo (ChatGPT)** por sobre las herramientas verticales. Los profesionales esperan ahorrar ~5 h/semana (dato autodeclarado).

### Cited Findings
- **Thomson Reuters Future of Professionals 2025:** los profesionales esperan que la IA les ahorre **~5 h/semana** en el próximo año (~240 h/año; 4 h en 2024). TR estima ~US$19.000 de valor anual por usuario. 53 % dice que su firma ya obtiene al menos un beneficio, solo 22 % tiene una estrategia de IA visible, 50 % está preocupado por la exactitud y 45 % por el presupuesto. Las cifras son proyecciones, no ahorros medidos — [Thomson Reuters](https://www.thomsonreuters.com/en-us/posts/technology/future-of-professionals-2025/); [Lawyers Weekly](https://www.lawyersweekly.com.au/biglaw/42623-ai-to-free-up-240-hours-per-year-for-lawyers-report-says)
- **TR 2024:** predecía 4 h/semana en un año y 12 h/semana a 5 años (2029) — [TR press release 2024](https://www.thomsonreuters.com/en/press-releases/2024/july/ai-set-to-save-professionals-12-hours-per-week-by-2029.html)
- TR (junio 2025): las firmas con estrategia de IA tienen el doble de probabilidad de ver crecimiento de ingresos impulsado por IA — [Thomson Reuters](https://thomsonreuters.com/en/press-releases/2025/june/the-ai-adoption-reality-check-firms-with-ai-strategies-are-twice-as-likely-to-see-ai-driven-revenue-growth-those-without-risk-falling-behind)
- **Clio Legal Trends 2025 (solos y firmas pequeñas):** 72 % de abogados solos y 67 % de firmas pequeñas usan IA. Otra página de Clio da 71 % y 75 %, una discrepancia no resuelta. Las herramientas más usadas son la **IA genérica tipo ChatGPT** (57 % solos / 54 % pequeñas) y las plataformas de investigación jurídica (54 % / 56 %). En 2024 la cifra era 19 % en firmas medianas y pequeñas. Las firmas pequeñas quedan rezagadas respecto de las grandes en usar IA para crecer ingresos — [Clio highlights](https://www.clio.com/blog/solo-small-law-firms-highlights-2025-legal-trends/); [Canadian Lawyer](https://canadianlawyermag.com/news/general/solos-and-small-firms-lag-with-ai-adoption-clio-report/392441); [Clio press](https://www.clio.com/en-au/about/press/legal-trends-solo-small-law-firms-2025/)
- **AMA:** 66 % de los médicos usó IA en 2024 (38 % en 2023; N=1.183). En la práctica privada fue 64 % y entre los empleados, 72 %. La encuesta AMA 2026 da **81 %** (~1.700 médicos) — [AMA 2 de cada 3](https://www.ama-assn.org/practice-management/digital-health/2-3-physicians-are-using-health-ai-78-2023); [AMA >80 %](https://ama-assn.org/practice-management/digital-health/more-80-physicians-use-ai-professionally-ama-survey); [AMA por entorno](https://ama-assn.org/practice-management/digital-health/ready-health-ai-it-may-depend-your-practice-setting)
- **Wolters Kluwer Future Ready Accountant 2025** (2.768 profesionales de impuestos y contabilidad, Q2 2025): la adopción de IA en firmas pasó de **9 % (2024) a 41 % (2025)**. 72 % la usa al menos semanalmente y 35 % a diario. En EE. UU., 70 % la usa semanalmente para investigación fiscal, resumen de documentos y flujos de trabajo. Una edición previa daba 27 % de uso de IA generativa y solo un cuarto de firmas con política de IA — [Wolters Kluwer](https://www.wolterskluwer.com/en/expert-insights/future-ready-accountant-report-2025-key-findings); [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/10/09/accounting-firms-are-choosing-transformation-over-tactics-wolters-kluwer-report-says/170677/); [CFO Brew](https://www.cfobrew.com/stories/2025/10/09/accountants-see-genai-reshaping-the-profession-but-are-slow-to-adopt-it)
- **Psicólogos (APA 2025):** 56 % usó IA en el año y 29 % mensualmente (ver sección 1) — [APA](https://www.apa.org/news/press/releases/2025/12/psychologists-ai-use-concerns)
- **Docentes:** ~3 de cada 10 usan IA semanalmente (Gallup 2025) — [Gallup](https://news.gallup.com/poll/691967/three-teachers-weekly-saving-six-weeks-year.aspx)
- **Arquitectos:** 59 % (2025) y 74 % (2026) de las prácticas del Reino Unido usan IA — [RIBA](https://www.riba.org/news/ai-adoption-reaches-tipping-point-across-uk-architecture/)
- Herramientas verticales con evidencia académica: Vincent AI (vLex) en derecho; DAX Copilot (Microsoft/Nuance) y Nabla como escribas médicos — [Berkeley PDF](https://www.law.berkeley.edu/wp-content/uploads/archive/2025/12/AI-Powered-Lawyering.pdf); [PubMed](https://pubmed.ncbi.nlm.nih.gov/41497288/)

### Inferences
- Como en las prácticas pequeñas de EE. UU. predominan los asistentes generales, para Paraguay el punto de entrada realista es un asistente general pago (ChatGPT, Claude, Gemini o Copilot), más herramientas como NotebookLM o Perplexity para trabajar con documentos propios y fuentes citadas. Las suites verticales en dólares (Harvey, CoCounsel) probablemente sean inaccesibles en precio y tengan poca cobertura del derecho paraguayo. Esto es inferencia, no verificado.
- La brecha entre "usa IA" y "tiene estrategia o política" (22 % en TR; un cuarto de firmas con política en WK; 19 % de escuelas) indica una oportunidad de servicios de capacitación y de implementación de políticas para estudios pequeños en Paraguay.

### Gaps
- No encontré encuestas comparables (AICPA, Clio u otras) de Paraguay ni de América Latina hispanohablante. Tampoco datos de colegios profesionales paraguayos.
- No verifiqué en esta ronda los precios actuales (dic. 2026) de los planes de ChatGPT, Claude, Gemini, Copilot y Perplexity ni de las herramientas verticales. El redactor no debe usar precios sin verificarlos.
- No encontré datos de uso de Perplexity o NotebookLM específicos por profesión.
- No encontré la encuesta AICPA específica sobre IA.

---

## 4. Riesgos: confidencialidad, alucinaciones, responsabilidad, descualificación y ética

### Takeaway
El riesgo más documentado y costoso es **presentar citas alucinadas ante tribunales**: ~712 decisiones judiciales en el mundo a dic. 2025, 90 % de ellas de 2025, con multas crecientes. Los marcos éticos (ABA 512) no crean reglas nuevas pero exigen competencia, confidencialidad (con consentimiento informado en ciertos casos), supervisión y honorarios razonables. Hay evidencia inicial, discutida, de **descualificación** (deskilling) por depender de la IA. En Paraguay, la Corte Suprema ya aprobó una política de IA para el Poder Judicial.

### Cited Findings
- **Alucinaciones en tribunales:** la base de datos de Damien Charlotin registraba ~**712 decisiones** sobre contenido alucinado en tribunales del mundo a dic. 2025, ~90 % de 2025. En diciembre se agregaban 5–6 casos por día. A mediados de 2025 eran 120 casos: 10 de 2023, 37 de 2024 y 73 en cinco meses de 2025. Las sanciones típicas eran de US$1.500–5.000 pero suben, con un caso de US$59.500 combinados contra una firma y su socio. Muchos casos son de litigantes sin abogado, pero crecen los de abogados — [Bloomberg Law](https://news.bloomberglaw.com/litigation/ai-faked-cases-become-core-issue-irritating-overworked-judges); [Yahoo/Business Insider](https://www.yahoo.com/news/ai-hallucinations-court-documents-growing-103301810.html)
- **ABA Formal Opinion 512** (29 jul. 2024): aplica las Model Rules existentes. La Regla 1.6 (confidencialidad) se extiende al uso de IA generativa. Puede requerirse **consentimiento informado** del cliente, sobre todo con herramientas "autoentrenables" que podrían exponer información, y no alcanza con una cláusula estándar en la carta de encargo. La Regla 1.5 exige honorarios razonables. El abogado debe entender razonablemente la tecnología sin ser experto — [Texto (MN LPRB)](https://lprb.mncourts.gov/Pages/Formal%20Opinion%20512%20-%20Generative%20Artificial%20Intelligence%20Tools.pdf); [ABA Business Law Today](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-october/aba-ethics-opinion-generative-ai-offers-useful-framework/); [LawNext](https://www.lawnext.com/2024/07/in-first-ethics-ruling-on-gen-ai-aba-says-lawyers-must-have-reasonable-understanding-of-the-technology-but-need-not-become-experts.html)
- **Guía regional en español:** el Colegio Público de la Abogacía de la Capital Federal (Argentina) publicó una "Guía para el uso de IA para abogados" (2025), práctica y favorable a integrar la IA en la profesión — [CPACF PDF](https://www.cpacf.org.ar/uploads/files/com/11072515_GuíaparaelusodeInteligenciaArtificialparaAbogados.pdf)
- **Paraguay:** la Corte Suprema de Justicia aprobó la Resolución N° 12.677, una política para el uso de sistemas de IA en el Poder Judicial con pautas obligatorias de uso ético, responsable, transparente y supervisado. Pone en el centro la protección de datos personales y de la información confidencial y trata a la IA como herramienta de apoyo bajo control humano. Está dirigida a magistrados y funcionarios, no a abogados particulares. La fecha de adopción no es clara en las fuentes (2025 o 2026) — [Poder Judicial PY](https://www.pj.gov.py/notas/29655-corte-suprema-de-justicia-aprobo-politica-para-el-uso-de-sistemas-de-inteligencia-artificial-en-el-poder-judicial); [Palabras del Derecho](https://www.palabrasdelderecho.com.ar/articulo/6677/Paraguay-aprobaron-reglas-para-la-utilizacion-de-Inteligencia-Artificial-en-el-Poder-Judicial-)
- **Paraguay, secreto profesional:** Última Hora (2026) analiza la tensión entre IA y secreto profesional y menciona un fallo según el cual las interacciones abogado–IA pueden estar protegidas por el secreto si se mantiene una expectativa razonable de confidencialidad. No verifiqué la jurisdicción del fallo — [Última Hora](https://www.ultimahora.com/el-uso-de-la-inteligencia-artificial-vs-secreto-profesional-una-relacion-que-promete-ser-compleja)
- La CSJ de Paraguay realizó capacitaciones sobre IA para relatores y funcionarios — [PJ PY](https://www.pj.gov.py/notas/28901-taller-sobre-inteligencia-artificial-dirigido-a-relatores-y-funcionarios-del-despacho-del-ministro-victor-rios); [PJ PY](https://www.pj.gov.py/notas/27948-jornada-de-capacitacion-sobre-uso-de-ia-en-el-servicio-de-justicia)
- **Descualificación (medicina):** un estudio observacional multicéntrico en Polonia (*Lancet Gastroenterology & Hepatology*, oct. 2025) encontró que en colonoscopias sin IA, la tasa de detección de adenomas de 19 endoscopistas experimentados bajó de **28,4 % a 22,4 %** tras exponerse a la IA (−6 pp). Es retrospectivo, algunos autores tienen conflictos de interés con el fabricante y un estudio noruego posterior (no verificado) no replicó el efecto — [Warwick repository](https://wrap.warwick.ac.uk/id/eprint/191005)
- **Sobreconfianza:** en el estudio BCG, fuera de la frontera la IA redujo 19 pp la probabilidad de respuesta correcta — [Axios](https://www.axios.com/2023/09/29/ai-mistakes-consulting-bcg-study?stream=science). Los contadores siguen las sugerencias de la IA aun cuando son inciertas — [Stanford GSB](https://gsb.stanford.edu/insights/ai-reshaping-accounting-jobs-doing-boring-stuff)
- **Errores en notas médicas:** los escribas producen "ocasionalmente" imprecisiones clínicamente significativas (omisiones, pronombres) — [UCLA Health](https://www.uclahealth.org/news/release/ucla-study-finds-ai-scribes-may-reduce-documentation-time)
- **Preocupaciones profesionales:** 50 % de los profesionales (TR 2025) se preocupa por la exactitud — [Thomson Reuters](https://www.thomsonreuters.com/en-us/posts/technology/future-of-professionals-2025/). La APA reporta más preocupación entre psicólogos en 2025 — [APA infographic](https://www.apa.org/pubs/reports/practitioner/2025/infographic-ai-concerns). 67 % de los arquitectos teme la imitación de su obra — [RIBA](https://www.riba.org/knowledge-and-resources/knowledge-landing-page/second-riba-ai-report-shows-surge-in-usage-among-uk-architects)

### Inferences
- Para abogados paraguayos, la regla práctica derivada de ABA 512 y de los casos de sanciones es: no cargar datos identificables de clientes en versiones gratuitas o de consumo que entrenen con los datos; usar planes con exclusión de entrenamiento o anonimizar; verificar cada cita contra fuentes oficiales (por ejemplo, las bases de jurisprudencia del Poder Judicial); y documentar el uso. Las mismas lógicas aplican al secreto médico, al secreto profesional del contador y escribano y a la confidencialidad del psicólogo.
- El riesgo de alucinación probablemente es mayor para el derecho paraguayo que para el estadounidense, porque hay menos datos de entrenamiento. Esto es inferencia plausible, no medida.
- La descualificación afecta sobre todo a los juniors que se forman con IA desde el inicio. Conviene alternar trabajo con y sin IA.

### Gaps
- No encontré una guía del Colegio de Abogados del Paraguay ni de otros colegios profesionales paraguayos (médicos, contadores, psicólogos) sobre IA.
- No verifiqué cómo se aplica la Ley de protección de datos personales de Paraguay (si está vigente) al uso de IA en la nube.
- No encontré casos de sanciones por alucinaciones en tribunales paraguayos.

---

## 5. Casos de uso de mayor retorno para profesionales independientes y estudios pequeños

### Takeaway
Las estimaciones disponibles convergen en **~4–6 h/semana** ahorradas para usuarios frecuentes (TR: 5 h; docentes semanales: 5,9 h), siempre autodeclaradas. Los mayores retornos medidos están en: (1) primeros borradores de textos profesionales (−40 % de tiempo), (2) análisis o resumen de documentos y redacción persuasiva en derecho (+34 % a +140 % de productividad), (3) teneduría y conciliación contable (cierre 7,5 días más rápido, +55 % de clientes atendidos), (4) documentación clínica (0–10 % menos tiempo de nota) y (5) preparación de clases y materiales.

### Cited Findings
- Redacción profesional (correos, informes, propuestas): −40 % de tiempo y +18 % de calidad — [MIT News (Noy & Zhang)](https://news.mit.edu/2023/study-finds-chatgpt-boosts-worker-productivity-writing-0714)
- Abogados: las mayores ganancias están en redactar cartas persuasivas y analizar demandas — [Berkeley PDF](https://www.law.berkeley.edu/wp-content/uploads/archive/2025/12/AI-Powered-Lawyering.pdf). Gran aumento de velocidad con GPT-4 — [SSRN](https://papers.ssrn.com/abstract=4626276)
- Contadores: carga de datos y categorización de transacciones automatizadas con más clientes atendidos por contador; el tiempo liberado va a comunicación con clientes y control de calidad — [MIT Sloan](https://mitsloan.mit.edu/ideas-made-to-matter/how-generative-ai-can-make-accountants-more-productive). Investigación fiscal y resumen de documentos son los usos semanales más comunes en firmas de EE. UU. — [Wolters Kluwer](https://www.wolterskluwer.com/en/expert-insights/future-ready-accountant-report-2025-key-findings)
- Médicos: escribas ambientales con −9,5 % (Nabla) a 0 % (DAX) de tiempo en nota y posibles mejoras de burnout — [PubMed](https://pubmed.ncbi.nlm.nih.gov/41497288/)
- Docentes: 5,9 h/semana para usuarios semanales frente a 2,9 h para mensuales; la frecuencia de uso duplica el beneficio — [Gallup](https://news.gallup.com/poll/691967/three-teachers-weekly-saving-six-weeks-year.aspx); [Walton](https://www.waltonfamilyfoundation.org/learning/six-weeks-a-year-how-ai-gives-teachers-time-back)
- Profesionales en general: 5 h/semana esperadas, unas 240 h/año — [Thomson Reuters](https://www.thomsonreuters.com/en-us/posts/technology/future-of-professionals-2025/)
- Freelancers: el trabajo "aumentado por IA" en servicios profesionales sube ingresos 22 % y la especialización en nichos se facilita (42 %) — [Upwork FWI 2026](https://www.upwork.com/research/research-future-workforce-index-2026)

### Inferences
- **Cálculo ilustrativo para Paraguay (inferencia):** si un profesional independiente ahorra ~5 h/semana (TR) y una suscripción general cuesta del orden de decenas de dólares por mes (precio no verificado en esta ronda), el retorno es positivo aun con honorarios horarios bajos. El punto de equilibrio está en recuperar 1–2 horas facturables al mes. Hay que recalcular con precios verificados y honorarios locales.
- **Prioridad de casos de uso para un solo profesional o estudio pequeño paraguayo:** (a) primeros borradores de escritos, contratos, informes y correos a clientes; (b) resumen y análisis de expedientes o documentos largos con herramientas que citan la fuente (tipo NotebookLM); (c) atención y seguimiento a clientes (plantillas, WhatsApp); (d) contabilidad: categorización, conciliación y preparación de reportes; (e) marketing propio (redes sociales, sitio web) a bajo costo; (f) traducción de documentos y comunicación con clientes del exterior para captar demanda internacional.
- Los beneficios son mayores para profesionales con menos experiencia y para tareas "dentro de la frontera", y requieren uso frecuente: los usuarios semanales ahorran el doble que los mensuales. La capacitación práctica y la adopción de hábitos importan más que la herramienta.

### Gaps
- No hay mediciones de tiempo ahorrado por semana específicas de profesionales solos con diseño causal. Las cifras de horas por semana son autodeclaradas o proyecciones.
- No encontré estimaciones de ROI en español ni para mercados de bajos ingresos.
- No verifiqué los precios actuales de las herramientas, necesarios para calcular el ROI en guaraníes.
