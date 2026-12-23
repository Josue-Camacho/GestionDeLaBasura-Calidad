# Gestión de la Basura: práctica de calidad con SonarQube

Práctica de la materia **Gestión de Calidad de Sistemas (SIS-312)**, Universidad Católica Boliviana. Tomamos una aplicación web existente, la analizamos con **SonarQube** y corregimos los problemas encontrados, cada uno con su número y la mayoría en su propia rama y pull request.

La aplicación permite consultar horarios de recolección de basura, registrar usuarios y enviar reportes. El [proyecto original](https://github.com/luis-ag23/GestionDeLaBasura) es de otro equipo; este repositorio es un fork para la práctica.

## Qué se corrigió

| Tipo de problema | Ejemplos | Corrección |
|---|---|---|
| Accesibilidad | ISS-015, ISS-019, ISS-036 | Contraste de textos y botones, y etiquetas en los campos del formulario de reportes |
| Accesibilidad | ISS-012 | Se quitó la recarga automática de `index.html` |
| Manejo de errores | ISS-022, ISS-023 | Se conserva la causa original del error al consultar usuarios |
| Seguridad | ISS-037, ISS-038 | La contraseña de la base ya no está en `db.js`, y CORS solo acepta el origen configurado |
| Mantenibilidad | ISS-020, ISS-024, ISS-031 | Comparaciones directas con `undefined`, *optional chaining* y llamadas repetidas unificadas |
| Pruebas | ISS-001 | Se corrigió una verificación en las pruebas |

El detalle de cada corrección está en los [pull requests cerrados](https://github.com/Josue-Camacho/GestionDeLaBasura-Calidad/pulls?q=is%3Apr+is%3Amerged).

**Equipo de la práctica:** [Josue Camacho](https://github.com/Josue-Camacho), [Gabriel Claros](https://github.com/GabrielClarosGarcia) y Juan Mateo Soruco.

## Tecnologías

- **Calidad:** SonarQube Community Build, SonarScanner, Jest y GitHub Actions
- **Aplicación:** JavaScript, Node.js, Express y PostgreSQL
- **Organización:** Git, GitHub y Trello

## Ejecutar las pruebas

Con Node.js 20 o superior:

```bash
npm ci
npm run test-once
```

Las pruebas unitarias no necesitan base de datos. `horarios.integration.test.js` y `pgHorarioRepository.test.js` sí se conectan a PostgreSQL, así que fallan si no defines las variables `DB_*`. Los nombres están en `.env.example`.

## Ejecutar el análisis

Con SonarQube corriendo en `http://localhost:9000` y un token propio:

```bash
sonar-scanner -Dsonar.host.url=http://localhost:9000 -Dsonar.token=TU_TOKEN
```

En PowerShell, pon cada opción entre comillas:

```powershell
sonar-scanner -D"sonar.host.url=http://localhost:9000" -D"sonar.token=TU_TOKEN"
```

La configuración está en `sonar-project.properties`.
