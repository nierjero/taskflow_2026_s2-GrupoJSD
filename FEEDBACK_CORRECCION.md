# Feedback de corrección — Equipo 10 (2026-11-17)

Testing y Calidad de Software 2026. Integrantes según los commits: nierjero, StephUCU/StephSP, Diego.s y Daniel.

## Cómo leer estas notas

- Cada nota es de una tarea, sobre 100, y se desglosa por ítem en la columna "Desglose".
- Las tareas por equipo valen en total 43,50 puntos del curso. Con lo calificado hasta ahora aportan **19,83 de 100**, y el promedio ponderado de esas tareas es 60.
- **Esto es una etapa parcial.** El **proyecto final corregido vale 50 puntos (el 50 % de la nota final)** y se califica después de que arreglen lo señalado más abajo. Las tareas individuales (6,50 puntos) se llevan aparte.
- Faltan por calificar: Taller de refinamiento (no figura en el repo) y Presentación (pendiente de entrega). La nota de Performance es provisoria: no se pudo correr k6, las métricas son las declaradas.
- El pipeline y el informe de una página están en la rama `agregar-ci` (PR #6, sin mergear).

## Notas por tarea

| Tarea | Nota (sobre 100) | Desglose |
|---|---|---|
| Taller de refinamiento | pendiente | Pendiente de entrega: no figura en el repo; se buscó en las 6 ramas (`.md` y `.txt`) y en el README. Si lo entregaron por otro lado, hay que avisar. |
| Integration + cobertura + refactor (código pestilente + Ej. 1 de clase 7) | 45 | **Smells y refactor 10/50:** no hay listado de smells ni refactors; solo comentarios de una línea en el código (clave JWT hardcodeada, SQL sin parametrizar, errores crudos, hash en el seed, DELETE sin verificar membresía). **Cobertura 35/50:** ramas 40,57 % y líneas 66,29 % en `main` (corrido), pero el umbral no está configurado en `server/jest.config.js` (-15). |
| Postman + Supertest, caza de bugs | 70 | **Supertest 45/50:** `auth.test.ts` (2 hallazgos nuevos) e `ids.test.ts` con AAA, status, cuerpo y casos negativos; 18 de 18 pasan en `main` (corrido). Son pocos. **Reportes de bug 25/50:** 2 reportes en descripciones de PR (#1 y #2), no son GitHub issues; al #2 le faltan entorno y reproducibilidad, y al #1 título, severidad, entorno y reproducibilidad. Postman no se cuenta. |
| ADR | 42 | **Component Object 0/33,3:** no existe `components/` y el ADR no lo menciona. **Framework Playwright 22/33,3:** hay config, fixtures y datos por API en `server/tests/e2e/`, pero ningún Page Object. **ADR 20/33,3:** contexto, decisión y consecuencias, con casi nada de alternativas descartadas ni costos. |
| E2E + bugs | 13 | **Tests 12,5/50:** 13 tests corridos con Chromium (10 pasan y 3 fallan; los 5 de axe pasan). Casos por historia, contando los compartidos: US-12: 1, US-15: 1 (el mismo caso), US-14: 1 (asigna al crear la tarea; a confirmar si cuenta), US-16: 0. **Bugs 0/50:** no hay GitHub issues ni reportes de bugs de E2E; el test de proyecto con nombre vacío encontró un bug real (responde 201 en vez de 400) que no se reportó. |
| Performance (k6: tabla seed chica vs grande + issue) | 73 | **Tabla 33,3/33,3:** `informe_k6/reporte_performance.md` (p95 22,86 ms vs 20,5 s y 19,44 s). **Hipótesis 20/33,3:** genérica, no identifica qué crece con los datos. **Issue 20/33,3:** está dentro del `.md`, no es un GitHub issue; faltan severidad y reproducibilidad y cita el umbral p(95)<1000 en vez de 500. Métricas declaradas, no verificadas: no se corrió k6. |
| Seguridad + accesibilidad (ZAP, axe-core, CVSS) | 60 | **ZAP 12/25:** pruebas manuales y `npm audit`, sin ZAP (parcial). **axe-core 25/25:** test en Playwright y fix en `TaskDetailPage.tsx`; corrí los 5 tests de axe y pasan. **CVSS 8/25:** solo etiquetas critical/high, sin vector ni número. **User stories de remediación 15/25:** solo la de accesibilidad; falta la de seguridad. |
| Pipeline (`ci.yml` y job de E2E) | 97 | **`ci.yml` 50/50:** 5 jobs independientes con cache de npm y ESLint instalado, en `agregar-ci` (PR #6 sin mergear). Builds verdes en local y en GitHub; lint (3 errores de código reales), tests (defectos de US-16) y cobertura (67,08 % de líneas, umbral 70) en rojo. Los runs de Actions sí se ejecutan. **Job de E2E 47/50:** falta (opcional, -3). |
| Presentación | pendiente | Pendiente: todavía no la hicieron. |
| Informe de una página | 80 | **Recomendación explícita (no liberar) 25/25 y una sola página 25/25** (419 palabras, estimado), en `docs/testing/etapa3-metricas/informe-metricas.md` de `agregar-ci`. **Tabla de métricas 15/25:** las métricas están en viñetas, no en tabla. **Números 15/25:** US-16 (8 tests, 2 pasan y 6 fallan en UTC-3) coincide; la cobertura citada (53,16 % y 22,54 %) es de correr un solo archivo y la suite completa da 67,08 % y 42,21 %. |
| **Total (tareas por equipo calificadas)** | **60** (promedio ponderado) | Aportan **19,83 puntos** de los 43,50 posibles de las tareas por equipo (peso calificado 65,8 de 87,0). Faltan el Taller de refinamiento y la Presentación. |

## Sugerencias de arreglo

Notas en escala 0-100. Los "GitHub issues" son los tickets de la pestaña Issues del repo.

### E2E + bugs (hasta unos 85 puntos de la tarea)
- **Faltan casos de las historias pedidas:** hoy hay 1 caso de US-12, 1 de US-15 (el mismo), 1 de US-14 y ninguno de US-16. Escribir al menos 3 por historia (feliz, error y borde), por ejemplo: US-16 guardar una fecha, rechazar `15/09/2026` y quitar el vencimiento con `null`. Hasta 37,5 puntos.
- **Bugs como GitHub issues:** abrir un GitHub issue por cada bug con título, criterio violado (citando la spec), entorno, pasos, esperado/obtenido, reproducibilidad, evidencia y severidad. Empezar por el proyecto con nombre vacío (`POST /api/projects` con `name: ''` devuelve 201 y la spec pide 400). Hasta 50 puntos.
- **Test "login exitoso":** afirma que `project-list` es visible, pero un usuario nuevo no tiene proyectos y el `<ul>` vacío cuenta como oculto. Usar `toBeAttached()` o afirmar un encabezado de la pantalla.

### ADR (hasta unos 40 puntos de la tarea)
- **Component Object y Page Objects sin implementar:** crear `e2e/components/TaskCard.ts` y Page Objects (`BoardPage`, `TaskDetailPage`) con los `data-testid` existentes, y refactorizar un spec para usarlos. Hasta 44 puntos entre los dos ítems.
- **ADR:** agregar las alternativas descartadas con sus costos (por ejemplo, probar todo por UI) y decidir de forma explícita sobre POM y COM. Hasta 13 puntos.

### Integration + cobertura + refactor (hasta unos 55 puntos de la tarea)
- **Smells sin listado ni refactor:** crear `CODE_SMELLS.md` con smell, dónde estaba, refactor aplicado y commit. Hacer al menos un refactor que preserve el comportamiento, con un test de caracterización previo (por ejemplo, mover la clave JWT de `server/src/middleware/auth.ts` a `process.env`). Hasta 40 puntos.
- **Umbral de cobertura:** agregar `coverageThreshold: { global: { lines: 70, branches: 40 } }` a `server/jest.config.js`. Hoy las líneas están en 66,29 %: sumar tests de `tasks.service.ts` y `tasks.controller.ts`. Hasta 15 puntos.

### Postman + Supertest (hasta unos 30 puntos de la tarea)
- **Reportes de bug incompletos:** abrir los hallazgos de los PR #1 y #2 como GitHub issues y completar título, entorno, reproducibilidad ("x de y veces") y severidad. Hasta 25 puntos.
- Sumar más hallazgos con su test; hoy hay solo dos. Hasta 5 puntos.

### Seguridad + accesibilidad (hasta unos 40 puntos de la tarea)
- **Falta OWASP ZAP:** baseline scan contra el frontend local, exportar el HTML a `docs/` y cruzar sus hallazgos con los manuales. Hasta 13 puntos.
- **Falta CVSS:** calcular vector y puntaje (CVSS 3.1, first.org/cvss/calculator/3.1) de SEC-01 a SEC-03. CVSS es el estándar que da a cada vulnerabilidad un puntaje de 0 a 10 según un vector de métricas. Hasta 17 puntos.
- **Falta la user story de seguridad:** escribir una de remediación para SEC-03 (un usuario ajeno puede modificar y borrar tareas) con criterios de aceptación. Hasta 10 puntos.

### Performance (hasta unos 27 puntos de la tarea)
- **Hipótesis genérica:** leer `listByProject` en `server/src/modules/tasks/tasks.controller.ts`. `limit` y `offset` se calculan pero no llegan a la consulta, y dentro del bucle se hace una consulta por tarea para el asignado y otra para contar comentarios (N+1: una consulta extra por cada fila). Anotarlo en el reporte. Hasta 13 puntos.
- **Issue:** abrirlo en GitHub (no dejarlo en el `.md`), con severidad, reproducibilidad y el umbral correcto (`p(95)<500`). Hasta 14 puntos.

### Informe de una página (hasta 20 puntos)
- Pasar las métricas a una tabla (métrica, valor, qué decisión cambia), incluyendo las etapas del pipeline en verde.
- Usar la cobertura de la suite completa (67,08 % de líneas y 42,21 % de ramas) en lugar de la de un solo archivo.

### Pipeline
- **Job de E2E (opcional):** checkout, setup-node con cache, `npm ci`, `npx prisma generate` (en `server`), `npx playwright install --with-deps chromium` y `npm run test:e2e`, subiendo el reporte como artefacto. 3 puntos.
- **Lint rojo:** tipar `c` y `body` en `comments.service.ts` y quitar el `catch (e)` sin usar.
- **Mergear el PR #6** a `main`.

### Pendientes de entrega
- Taller de refinamiento: no figura en el repo.
- Presentación: pendiente de entrega.

## Segunda ronda de corrección: proyecto corregido (2026-12-17)

### Nota: 67,9 / 100, que aporta 33,95 de los 50 puntos del proyecto

Aplicaron el feedback de Integration, ADR y Seguridad, pero no el de E2E, Postman, Performance, Pipeline ni Informe, y no hicieron Pact.

Verificado sobre `origin/main` (`2be3116`):

- Lint: `main` no tiene configuración de ESLint; con la de `agregar-ci` siguen los 4 errores.
- `tsc`: el client compila; el server tiene 1 error en `taskflow.spec.ts:81` (`createTask` sin `assigneeEmail`).
- `npm test`: 127/127, igual con `TZ=UTC` y con `TZ=America/Montevideo`.
- `npm run test:coverage`: 92,74 % líneas y 74,27 % ramas, con `coverageThreshold` 70/40.
- E2E Playwright: 13/13 con UTC y con UTC-3; son los mismos 13 tests de la primera ronda, sin casos de US-16.
- `CODE_SMELLS.md`: los refactors S1 a S3 tienen tests de caracterización, pero los 6 hashes citados no existen en el repo (los commits reales son `b45a912`, `915f8ab`, `3de74f1`, `e6b3833`, `825ae1e` y `9a059fb`).
- CVSS 6,5, 5,3 y 8,1: correctos al recalcularlos.
- ZAP: al volver a correrlo da 7 URL, 3 medias, 4 bajas, 2 informativas y 60 PASS, como documentan; el HTML y el JSON no están en el repo.
- k6: con la seed chica, p95 de 10,53 ms; con la grande y 20 VUs, 4 s. Se confirma que no cumple 500 ms; el script sigue con `p(95)<1000`.
- Matriz de trazabilidad: 124 criterios, todos en NOT RUN.
- GitHub: no hay ningún issue; los PR #6 (CI) y #10 siguen abiertos; los 6 runs de Actions son de `agregar-ci` y fallan; `main` no tiene workflow.
- Corrigieron tres bugs de la app con tests de regresión: inyección SQL (`e6b3833`), SEC-03 (`a7b30c4`) y proyecto con nombre vacío (`f9080b9`): +3 puntos extra.

| Componente | Ronda 1 | Ahora |
|---|---|---|
| Integration + cobertura + refactor | 45 | 95 |
| Postman + Supertest | 70 | 75 |
| ADR | 42 | 88 |
| E2E + bugs | 13 | 15 |
| Performance | 73 | 73 |
| Seguridad + accesibilidad | 60 | 92 |
| Pipeline | 97 | 97 |
| Informe de una página | 80 | 80 |
| Pact (Rúbrica C) | — | 0 |
| Extra (bugs corregidos con tests de regresión) | — | +3 |
| **Total** | **60 / 100** (sin Pact, que todavía no se pedía) | **67,9 / 100** |

### Por qué no llega a 100

- **Integration:** los hashes de `CODE_SMELLS.md` no existen en el repo, y el documento sigue diciendo que S6 (SEC-03) está sin corregir.
- **Postman + Supertest:** los hallazgos de los PR #1 y #2 siguen sin ser GitHub issues y sin entorno, reproducibilidad ni severidad.
- **ADR:** `LoginPage`, `openTask()` y `addComment()` no los usa ningún test, el test de comentarios sigue con `getByTestId` sueltos y `taskflow.spec.ts` no compila con `tsc`.
- **E2E:** siguen los mismos 13 tests (ninguno de US-16 y uno por historia) y no hay ningún bug reportado como GitHub issue.
- **Performance:** el reporte no cambió: la hipótesis sigue siendo genérica (el N+1 solo está en `CODE_SMELLS.md`), el issue no está en GitHub y el script usa `p(95)<1000`.
- **Seguridad:** el HTML y el JSON de ZAP no están en el repo, los hallazgos de ZAP no se cruzan con los manuales y `CVSS.md` da SEC-03 como pendiente aunque ya está corregido.
- **Pipeline:** el PR #6 sigue sin mergear, con los 4 errores de lint y sin job de E2E.
- **Informe:** no cambió (sigue en `agregar-ci`, con las métricas en viñetas y la cobertura de un solo archivo), y la matriz de trazabilidad no tiene ningún resultado de ejecución.
- **Pact:** no existe en ninguna rama.

### Cómo se calcula la nota

(95 × 10,6 + 75 × 5,3 + 88 × 5,3 + 15 × 10,6 + 73 × 5,3 + 92 × 5,3 + 97 × 10,6 + 80 × 12,8 + 0 × 10,6) ÷ 76,4 = 64,9, más 3 de extra = **67,9**; aporte: 67,9 × 50 ÷ 100 = **33,95**.
