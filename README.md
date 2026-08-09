# Checkpoint 1 — Agente de Soporte Logístico

Este repositorio contiene el primer checkpoint del proyecto integrador del curso de AI Avanzado con n8n.

## Entregable formal

- `checkpoint1_diego_gazek.json`: workflow exportado de n8n.

## Caso de uso

El agente responde consultas sobre tiempos estimados de transporte marítimo, aéreo y terrestre desde un continente de origen hacia Argentina. Consulta una tabla oficial de Google Sheets y escala por Gmail los casos sin datos, ambiguos o fuera de alcance.

## Componentes del flujo

- Chat Trigger para recibir la consulta.
- AI Agent con System Prompt modular.
- OpenAI Chat Model con GPT-4o.
- Guardrail de 5 iteraciones máximas.
- Google Sheets Tool para consultar la base de conocimiento.
- Gmail Tool para escalamiento humano.
- Gmail como log final de observabilidad.
- Respuesta final al chat.

## Configuración después de importar

1. Importar `checkpoint1_diego_gazek.json` en n8n.
2. Seleccionar una credencial válida en `Chat Model (GPT-4o)`.
3. Seleccionar una credencial válida en `buscar_base_conocimiento` y comprobar el documento y la hoja configurados.
4. Seleccionar una credencial válida en `escalar_a_humano` y `Log de auditoría`.
5. Verificar las direcciones de correo de destino antes de ejecutar.

El JSON no contiene claves de API, contraseñas ni tokens de OAuth.

## Pruebas de aceptación

### Caso 1 — Consulta válida

**Entrada sugerida:** `¿Cuánto demora un envío marítimo desde Europa hacia Argentina?`

**Resultado esperado:** el agente consulta Google Sheets, responde con el tiempo medio y el rango mínimo-máximo, e informa que son valores estimados. Luego envía el log por Gmail.

### Caso 2 — País de origen

**Entrada sugerida:** `¿Cuál es el tiempo estimado de un envío aéreo desde Japón hacia Argentina?`

**Resultado esperado:** el agente identifica Asia, consulta la fila correspondiente y responde usando únicamente los tiempos de la tabla.

### Caso 3 — Fuera de alcance

**Entrada sugerida:** `¿Cuál es el precio de enviar una carga desde España?`

**Resultado esperado:** el agente indica que los precios están fuera de su alcance; si corresponde, utiliza el escalamiento humano sin inventar información.

## Validación antes de publicar

- Ejecutar manualmente los tres casos.
- Confirmar el recorrido en verde y la ausencia de errores de expresiones.
- Confirmar que la herramienta se invoca de forma autónoma.
- Confirmar la recepción del correo de auditoría.
- Exportar nuevamente desde n8n si se realizó algún ajuste después de las pruebas.

