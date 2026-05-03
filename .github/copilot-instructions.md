# Forza Tech v3 - GitHub Copilot Instructions

Estas instrucciones definen el contexto operativo para GitHub Copilot en este repositorio. Todo contenido generado debe respetar el stack, las reglas de arquitectura y los controles de seguridad de Forza Tech v3.

## Stack Tecnologico Oficial

- Backend: .NET 8 con C#, MediatR y Entity Framework Core.
- Frontend: Angular o React, segun el producto.
- Bases de datos: PostgreSQL para persistencia transaccional y ClickHouse para analitica/eventos.
- Mensajeria y orquestacion: NATS para eventos y Temporal para workflows de larga duracion.

## Patrones y Arquitectura Obligatorios

- Aplicar Clean Architecture en servicios y modulos.
- Usar CQRS con MediatR para separar comandos y consultas.
- Implementar Repository Pattern para el acceso a datos cuando aplique.
- Mantener principios SOLID en componentes, servicios y casos de uso.
- Disenar APIs con enfoque API-First antes de implementar integraciones.

## Seguridad y Cumplimiento

- Cumplir OWASP Top 10 en validaciones, autenticacion, autorizacion y manejo de datos.
- Almacenar secretos solo en Vault o el mecanismo corporativo equivalente.
- TLS es obligatorio en todas las comunicaciones entre componentes y hacia clientes.
- Nunca incluir credenciales, tokens, cadenas de conexion ni secretos en codigo, ejemplos o prompts.

## Reglas para Generacion con IA

- Todo codigo generado por IA requiere revision humana antes de integrarse.
- Todo cambio generado por IA debe pasar analisis automatico en Codacy.
- Claude se usa prioritariamente para documentacion, analisis y arquitectura.
- GitHub Copilot se usa prioritariamente para generacion y asistencia de codigo.
- No incluir credenciales ni informacion sensible en prompts enviados a herramientas de IA.

## Directrices de Implementacion

- Favorecer endpoints pequenos, explicitos y versionados.
- Modelar contratos claros entre API, mensajeria y workers.
- Mantener separacion entre dominio, aplicacion, infraestructura y presentacion.
- Documentar decisiones tecnicas relevantes en ARCHITECTURE.md cuando afecten el servicio.
- Preferir nombres consistentes en ingles para codigo y artefactos tecnicos.

## Expectativas para Copilot

Cuando generes codigo, pruebas o documentacion en este repositorio:

1. Respeta el stack Forza Tech v3 y sus patrones obligatorios.
2. Prioriza seguridad, mantenibilidad y claridad arquitectonica.
3. Evita soluciones acopladas o que violen Clean Architecture.
4. No propongas almacenar secretos en variables hardcodeadas ni en archivos fuente.
5. Si una decision no esta definida, documenta el supuesto de forma explicita.