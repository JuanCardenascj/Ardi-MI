# Changelog
Todos los cambios notables de este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/),
y este proyecto se adhiere al [Versionado Semántico](https://semver.org/lang/es/).

## [Unreleased]
### Added
- (Aquí puedes poner lo que te falta para la entrega final, como el segundo servicio de CI)

## [2.1.0] - 2026-12-01
### Changed
- **Seguridad:** Se reemplazó la contraseña en texto plano del `Jenkinsfile` por el uso de `withCredentials` de Jenkins.
- **Trazabilidad:** Se agregó etiquetado de imágenes con `docker tag` usando el número de build (`BUILD_NUMBER`) en el pipeline.

## [2.0.0] - 2026-11-21
### Added
- Pipeline de Integración Continua con Jenkins (`Jenkinsfile`).
- Prueba de comunicación automatizada entre la API y PostgreSQL dentro del pipeline.
- Configuración de disparo automático mediante Poll SCM.
- Documentación completa en `README.md`.

## [1.0.0] - 2026-11-10
### Added
- Contenerización de la API (Python/FastAPI) y Base de Datos (PostgreSQL) con Docker.
- Orquestación con `docker-compose.yml` y red interna.
- Pipeline de CI inicial con GitHub Actions.