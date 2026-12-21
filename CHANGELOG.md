# Changelog

Las notas de cada versión publicada van en una sección `## X.Y.Z`.

## Sin publicar

## 0.1.0

Primera versión del cliente web de Arturia.

- Inicio y cierre de sesión con Amazon Cognito mediante el flujo de código de autorización con PKCE.
- Chat en los ámbitos Personal y Laboral, cada uno con su historial.
- Respuestas en streaming mediante Server-Sent Events, con reanudación, respaldo por snapshot y cancelación.
- Renderizado seguro de un subconjunto de Markdown en las respuestas.
- Temas Saber (claro), Saber Alter (oscuro) y del sistema.
- Configuración en tiempo de ejecución mediante `/config.json` y modo fixtures sin backend.
