# Resumen de funciones y decisiones — Nivi

**Nivi** es un asistente conversacional enfocado exclusivamente en **mascotas** (hábitos, alimentación, cuidados y datos curiosos). Para garantizar un uso responsable, seguro y escalable antes de publicarlo, se tomaron las siguientes decisiones:

## 1. Uso por varios usuarios (Arquitectura y sesiones)
- **Sesiones independientes:** El historial de cada conversación se maneja por sesión individual en el navegador, de modo que múltiples personas pueden interactuar con el asistente al mismo tiempo sin que se crucen ni se mezclen sus mensajes.
- **Protección de credenciales:** La conexión con OpenRouter (`nvidia/nemotron-3-ultra-550b-a55b:free`) se realiza a través de una **Supabase Edge Function** en el backend, guardando la clave en un secreto de entorno (`OPENROUTER_API_KEY`). Esto evita exponer la API Key en el navegador, impide que terceros la roben y protege la cuota de uso para todos los usuarios.

## 2. Aviso de que se está usando IA (Transparencia)
- En la pantalla principal se incluyó una etiqueta visible y permanente debajo del saludo que advierte explícitamente que **Nivi es una IA y puede equivocarse**, aclarando además que **sus respuestas no reemplazan el diagnóstico ni la consulta con un médico veterinario**.
- En la vista previa del maquetado se reforzó con un enlace directo para escalar a un veterinario humano.

## 3. Medidas para evitar datos inventados (Control de alucinaciones)
- **Restricción temática estricta (*System Prompt*):** El asistente está configurado en el backend para responder únicamente preguntas relacionadas con mascotas (y ciencia solo si está ligada a ellas). Cualquier otro tema se rechaza de forma amable con un mensaje predefinido.
- **Prohibición de fuentes falsas:** Como los modelos gratuitos no tienen búsqueda web en tiempo real, se eliminó la obligación de citar enlaces o estudios y se instruyó explícitamente al modelo a **no inventar URLs, referencias bibliográficas ni nombres de estudios**.
- **Límites médicos y honestidad:** Ante dudas sobre dosis, diagnósticos graves o datos sobre los cuales no tiene certeza, el asistente debe admitir que no puede confirmarlos y remitir al usuario a un veterinario.