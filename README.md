# Junal Chowdhury Gomez

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/junal-chowdhury-g/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:chowdhurygomezjunaljohir@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/JunalChowdhuryG)
[![Alura](https://custom-icon-badges.demolab.com/badge/Alura-001332?logo=alura-white&logoColor=fff)](https://app.aluracursos.com/user/chowdhurygomezjunaljohir)
[![Microsoft](https://img.shields.io/badge/Microsoft-1e2c4d?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/es-es/users/junalchowdhuryg/)

---

Estudiante de Ciencias de la Computación en la **Universidad Nacional de Ingeniería, Perú**.
Me enfoco en **ingeniería de software**, **sistemas distribuidos** y **DataOps**.
Construyo proyectos que van más allá del tutorial: algoritmos reales, resiliencia ante fallos
y observabilidad, con resultados medidos y limitaciones documentadas.

---

## Proyectos de portafolio

### Chronos-Stream — Motor de deduplicación e idempotencia en tiempo real

> Sidecar que detecta y filtra mensajes duplicados entre el broker (Kafka / RabbitMQ) y la
> lógica de negocio, con Bloom Filter y ventanas deslizantes sobre Redis.
> **2 105 msg/s · p50 1.7 ms · p99 5.1 ms** (100 000 mensajes, 4 productores concurrentes).

**Qué resuelve:** la entrega garantizada implica duplicados (reintentos, ACK perdidos,
reinicios). Consultar una base de datos por cada mensaje hace crecer la latencia. Chronos-Stream
combina un Bloom Filter y una ventana exacta en Redis, con Lua atómico, para decidirlo
en milisegundos.

**Ingeniería destacada:**
- Bloom Filter con m y k óptimos sobre bitmap de Redis: O(k), 17.1 MiB para 10 millones de IDs
- Scripts Lua atómicos: un solo ID pasa aunque compitan varios productores, sin locks distribuidos
- Ventanas deslizantes con FSM de 6 estados y limpieza asíncrona con virtual threads
- Circuit breaker (Resilience4j), modo degradado y reconciliación al recuperar Redis
- 9 métricas Prometheus, dashboard de Grafana y logs JSON opcionales
- 47 tests (unitarios, property-based, integración y caos) con 72 % de cobertura de instrucciones
- Dos optimizaciones guiadas por mediciones: de 201 a 2 105 msg/s

**Stack:** Java 21 · Spring Boot 3 · Redis 7 · Kafka · RabbitMQ · Resilience4j · Docker · Prometheus · Grafana · Testcontainers

[![Repositorio](https://img.shields.io/badge/Ver%20repositorio-181717?style=flat&logo=github&logoColor=white)](https://github.com/JunalChowdhuryG/Chronos-Stream)
[![Demo](https://img.shields.io/badge/Demo%20interactiva-0f766e?style=flat&logo=githubpages&logoColor=white)](https://junalchowdhuryg.github.io/Chronos-Stream/)

---

### StreamForge — Motor de pipelines de datos con linaje, calidad y reanudación

> Ejecuta pipelines definidos en YAML como un DAG, evalúa reglas de calidad antes de escribir,
> registra el linaje campo a campo y reanuda desde checkpoints sin repetir lo que ya terminó.
> **1.1 M filas/s (CSV a CSV) · reanudación en 51 ms frente a 327 ms desde cero (−84 %)**
> (medido con datos en memoria en Windows 11, Core i5-12500H).

**Qué resuelve:** los pipelines degradan su calidad en silencio (un campo pasa del 2 % al 40 % de
nulos sin que nadie lo note) y, cuando fallan en el último paso, la única opción suele ser
repetirlo todo. StreamForge detiene el pipeline si la calidad cae bajo un umbral y reanuda
solo lo necesario.

**Ingeniería destacada:**
- DAG con ordenamiento topológico de Kahn por niveles; los pasos independientes corren en paralelo con hilos virtuales
- Máquinas de estados del pipeline y de los pasos con transiciones validadas
- Reglas de calidad (NOT_NULL, RANGE, UNIQUE, REGEX, FRESHNESS) que pueden abortar el paso antes de escribir, con reporte HTML; detección exacta de las anomalías inyectadas (1 000 de 1 000 y 2 000 de 2 000)
- Linaje a nivel de campo, con consulta de impacto y de origen por API REST
- Checkpoints por paso: la reanudación solo salta lo que ningún paso pendiente necesita (14 de 16 pasos saltados)
- Conectores CSV, JSON, PostgreSQL (UPSERT, parámetros enlazados) y Kafka
- 103 tests (unitarios, property-based, integración y 6 de caos) en CI, 11 métricas Prometheus y dashboard de Grafana

**Stack:** Java 21 · Spring Boot 3 · PostgreSQL 16 · Flyway · Kafka · Docker · Prometheus · Grafana · Testcontainers · jqwik

[![Repositorio](https://img.shields.io/badge/Ver%20repositorio-181717?style=flat&logo=github&logoColor=white)](https://github.com/JunalChowdhuryG/Stream-Forge)
[![Demo](https://img.shields.io/badge/Demo%20interactiva-0f766e?style=flat&logo=githubpages&logoColor=white)](https://junalchowdhuryg.github.io/Stream-Forge/)

---
### VentasDW — Data Warehouse de ventas con ETL incremental, SCD2 y API OLAP

> Plataforma de datos de extremo a extremo: ETL incremental e idempotente hacia un esquema estrella
> en PostgreSQL, historia de cambios (SCD tipo 2), calidad de datos verificable y una API OLAP
> (drill-down, pivot, page) con caché, dashboards y alertas.
> **Unas 290 mil líneas cargadas en ~36 s · consultas OLAP con p95 < 500 ms sobre 273 mil hechos ·
> 100 % de los errores inyectados detectados** (datos sintéticos de 2 años, en Docker).

**Qué resuelve:** cuando cambia un dato maestro (un producto pasa de categoría) los reportes
históricos suelen reescribirse, y la calidad de los datos casi nunca se prueba. VentasDW conserva
la historia con SCD tipo 2, carga solo lo que cambió y demuestra su calidad comparando los errores
sembrados a propósito contra los que el ETL detecta.

**Ingeniería destacada:**
- Esquema estrella con claves sustitutas, particionado por año y agregados materializados; la API solo los usa cuando el resultado es idéntico al de la tabla de hechos (comprobado con pruebas)
- ETL en SQL por conjuntos y en una sola transacción: carga inicial, incremental (watermark con solape) y total; repetirlo no cambia nada
- SCD tipo 2 con restricción de exclusión en PostgreSQL que impide versiones solapadas; cada venta enlaza la versión vigente en su fecha
- 14 reglas de calidad (rechazar, corregir, advertir) validadas con errores inyectados: lo inyectado coincide con lo detectado en todas
- API OLAP con SQL generado desde una lista blanca del cubo (valores como parámetros) y caché en Redis que se invalida sola con cada carga del ETL
- Observabilidad como código: 4 dashboards de Grafana y 6 alertas de Prometheus probadas con promtool
- Una optimización guiada por mediciones: el conteo de pedidos distintos bajó de ~900 a ~165 ms
- 62 pruebas con Testcontainers, CI en GitHub Actions, respaldo y restauración del DWH y 9 decisiones de arquitectura documentadas (ADR)

**Stack:** Java 21 · Spring Boot 4 · PostgreSQL 16 · Redis · Flyway · Docker · Prometheus · Grafana · Testcontainers

[![Repositorio](https://img.shields.io/badge/Ver%20repositorio-181717?style=flat&logo=github&logoColor=white)](https://github.com/JunalChowdhuryG/ventas-data-warehouse)

---

## Tecnologias

**Lenguajes**

![Java](https://img.shields.io/badge/Java-%23ED8B00.svg?logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**Frameworks y herramientas**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apache-maven&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apache-kafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Bases de datos**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoft-sql-server&logoColor=white)

**Patrones y arquitecturas**

![Microservicios](https://img.shields.io/badge/Microservicios-333?style=flat)
![Sistemas distribuidos](https://img.shields.io/badge/Sistemas%20distribuidos-333?style=flat)
![DataOps](https://img.shields.io/badge/DataOps-333?style=flat)
![DDD](https://img.shields.io/badge/DDD-333?style=flat)

---

## Educacion y certificaciones

- **Universidad Nacional de Ingenieria, Lima Peru**
  -  Ciencias de la Computacion (en curso)

- **Oracle Next Education (ONE) G7 — Alura + Oracle**
  -  Java · Spring Boot · SQL · Oracle Cloud Infrastructure [Ver certificado](https://app.aluracursos.com/program/certificate/9824475c-66b1-40d3-bddd-3ca67990e750)

---

## Estadisticas

| ![Stats](https://github-readme-stats.vercel.app/api?username=JunalChowdhuryG&show_icons=true&theme=tokyonight&hide_border=true) | ![Streak](https://github-readme-streak-stats.herokuapp.com/?user=JunalChowdhuryG&theme=tokyonight&hide_border=true) |
| --- | --- |
| ![Langs](https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=JunalChowdhuryG&layout=compact&langs_count=8&theme=tokyonight&hide_border=true) |  |
