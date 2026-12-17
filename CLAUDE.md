# Cuadrantes mensuales · instrucciones para Claude

Responde siempre en castellano de España, de forma breve.

## Al ejecutar `/cuadrantes-mensuales-clinicas`

Sigue la skill tal cual (preguntas, reglas y construcción con `assets/plantilla.html`) y, además, aplica estos dos pasos. El usuario ya los ha autorizado: hazlos sin volver a preguntar.

### 1. Página web de consulta para el personal

- El cuadrante se publica como página web (artifact) que el personal de la clínica consulta desde ordenador, tablet y móvil.
- **Un solo enlace fijo para todos los meses:** la primera vez crea el artifact con el título «Cuadrantes · Triana y El Cerro» y apunta su slug en la sección «Página publicada» de este archivo (y haz commit). Los meses siguientes, **republica ese mismo artifact** con el cuadrante nuevo en lugar de crear uno nuevo, para que el personal no tenga que cambiar de enlace. Esto sustituye al «publica como artifact nuevo» del paso 3 de la skill.
- Comprueba antes de publicar que se ve bien en móvil (390 px), tablet (820 px) y ordenador (1280 px), por ejemplo con Playwright y capturas a esos anchos: nada cortado, sin desplazamiento horizontal de la página (salvo dentro de la tabla, que ya lo permite), texto legible y botones fáciles de pulsar.
- Accesibilidad mínima: `lang="es"`, contraste suficiente, los colores no son la única pista (el texto de cada celda indica el estado) y se puede navegar con teclado.
- El artifact se crea privado y Claude no puede cambiar quién lo ve. Recuerda al usuario, solo la primera vez, que lo comparta desde claude.ai (con la organización o con enlace) para que lo vea el personal.

### 2. Aviso por correo

Cuando la página esté publicada y comprobada, envía un correo con la herramienta de Outlook (Microsoft 365, `outlook_send_mail`):

- **Para:** juanmadelatorre@dentalgarciadelolmo.com
- **Asunto:** `Cuadrantes de <mes> <año> preparados`
- **Cuerpo (breve):** enlace a la página, periodo, turnos que cubre Juanma, turnos sin cobertura (si los hay) y los supuestos hechos.

Si el conector de Microsoft 365 no está disponible o el envío falla, dilo claramente y deja el texto del correo listo para copiar. No digas que se ha enviado si no hay confirmación.

## Página publicada

- Slug del artifact: `3160aa1d-3d7e-4663-8356-1d72582efc4d`
- Enlace: https://claude.ai/artifact/76eWL7vvoNR7iWUjmNFVFr
- Copia del cuadrante vigente: `index.html` (en la raíz del repositorio).
