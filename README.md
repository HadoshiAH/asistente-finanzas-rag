# Asistente de Finanzas Personales con RAG Dual

Asistente que responde preguntas en lenguaje natural sobre ingresos, gastos y presupuesto. Traduce cada pregunta a SQL para obtener las cifras exactas y las complementa con una recomendación basada en documentos, con su fuente.

## Cómo funciona

```mermaid
flowchart LR
    A[Pregunta] --> B{¿Clave válida?}
    B -- No --> X[Consulta bloqueada]
    B -- Sí --> C[Qwen genera el SQL]
    C -- Fuera de dominio --> X
    C --> D[(SQLite)]
    D -- Error --> C
    D --> E[Tabla de cifras]
    E --> F[Búsqueda en FAISS]
    F --> G[Recomendación con fuente]
```

- **Datos estructurados:** Text-to-SQL sobre SQLite, con un esquema de estrella y una vista de presupuesto. Si la consulta falla, el modelo la corrige, con un máximo de 3 intentos.
- **Documentos:** búsqueda semántica con FAISS sobre 14 archivos DOCX y TXT.
- **Cifras sin intervención del LLM:** Python da formato a los resultados de SQL, para que el modelo no altere los montos.

## Modelos

| Uso | Modelo |
| :--- | :--- |
| Generación de SQL y recomendaciones | `Qwen/Qwen2.5-Coder-32B-Instruct` |
| Embeddings | `intfloat/multilingual-e5-small` |
| Evaluación con RAGAS | `meta-llama/Llama-3.3-70B-Instruct` |

## Resultados

La evaluación mide los datos extraídos de SQL. Las recomendaciones no se califican.

| Medida | Resultado |
| :--- | :--- |
| Consultas SQL correctas | 9 de 9 |
| Bloqueos correctos | 2 de 2 |
| Estabilidad | 11 de 11 en 3 repeticiones |
| Faithfulness (RAGAS) | 0.88 (8 de 9 mediciones válidas) |
| Answer relevancy (RAGAS) | 0.84 |

La exactitud se comprueba en Python contra respuestas escritas a mano. Las notas de RAGAS las asigna un LLM y pueden variar entre ejecuciones aunque las cifras sean las mismas.

## Instalación

Requiere Python 3.11 y un [token de Hugging Face](https://huggingface.co/settings/tokens) con permiso para usar *Inference Providers*.

1. Descarga o clona este repositorio y abre una terminal en su carpeta.
2. Crea el entorno e instala las dependencias (PowerShell):

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Copia `.env.example` como `.env` y escribe tu token en `HF_TOKEN`.
4. Abre `PROYECTO_SISTEMA_RAG.ipynb`, selecciona el entorno `.venv` y ejecuta todas las celdas.

## Estructura

```
├── PROYECTO_SISTEMA_RAG.ipynb   # Sistema completo y evaluación
├── archivos/                    # Documentos de consulta, generados por el notebook
├── requirements.txt
└── .env.example
```

## Limitaciones

- La evaluación usa 11 preguntas, las mismas con las que se ajustó el sistema, y 10 transacciones de diciembre de 2026.
- Las preguntas sobre "este mes" dependen de la fecha de ejecución: fuera de diciembre de 2026 no encontrarán datos.
- La clave de acceso es demostrativa: está escrita en el código y se envía al modelo.
- El SQL generado se ejecuta sin una restricción técnica de solo lectura.
- Las preguntas y los resultados se envían a proveedores externos de inferencia. No se recomienda usar datos financieros reales.
