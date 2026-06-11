# PromptFolio
Esto es un sistema de prompts para análisis de acciones encadenados que parte de un universo amplio de acciones y termina en una tesis de inversión accionable, siguiendo un enfoque de value investing: empresas consolidadas, baratas, con potencial de recuperación.
De un universo de 25 empresas a 3 tesis de inversión finales, separando las oportunidades reales de las trampas de valor.

## ¿Qué es esto?
No es un prompt suelto: es un sistema de 3 prompts interconectados, donde la salida de cada paso alimenta al siguiente. El universo de análisis se reduce y la profundidad aumenta en cada etapa:

- 1 **Filtro**:Screening cuantitativo (calidad, solidez, valoración), filtrando de 25 empresas a 10 candidatas
- 2 **Oportunidad o Trampa**: Distingue gangas reales de trampas de valor pasando de 10 candidatas → 3 finalistas
- 3 **La Tesis de inversión**: Tesis de inversión accionable con veredicto
La idea central del enfoque: buscar empresas sólidas que el mercado castiga temporalmente y apostar a su recuperación, evitando las que están baratas porque su negocio se está deteriorando de verdad.

## Qué necesitas antes de empezar
- Acceso a una IA con búsqueda web activada (ChatGPT, Claude, Gemini), para que las cifras sean reales y actuales. Igualmente debes contar con la opción de habilitar el modo investigación

## Cómo usarlo
Ejecuta los 3 prompts en orden. Donde veas "PEGAR", copia el resultado del paso anterior en el siguiente.

## Los prompts

### Paso 1 — El Filtro
Actúa como analista de inversiones experto en "value investing" con enfoque
contrarian (empresas consolidadas, baratas, con potencial de recuperación).

Utiliza la búsqueda web para obtener datos reales y actuales. Cita la
fuente de las cifras. Si un dato no es fiable o no lo encuentras, márcalo
como "No Disponible", no quiero que te pongas a inventar números.

Debes analizar las 25 empresas de mayor capitalización del índice S&P 500.
Para cada empresa, extrae las siguientes métricas (usa datos TTM — últimos
12 meses — o el último año fiscal cerrado, e indica cuál usas):
Variables de calidad del negocio:
- ROIC y ROCE
- Margen bruto y margen operativo
- Crecimiento de ingresos (ventas)
- Crecimiento de beneficio neto (EPS)
- Crecimiento de Free Cash Flow
- Conversión de FCF (FCF / Beneficio neto)
Variables de solidez financiera:
- Deuda neta / EBITDA
- Deuda neta / Free Cash Flow
- Deuda / Patrimonio neto
Valoración (¿está barata? o ¿está cara?):
- P/E, P/B, EV/EBIT y FCF yield actuales
- Comparados con su media histórica de 5 años
Para cada métrica indica CUMPLE / NO CUMPLE según estos estándares:
- ROIC > 15%
- Deuda neta / EBITDA < 2.5x
- Crecimiento de ingresos > 5%
- Crecimiento de beneficio neto > 7%
- Deuda / Patrimonio neto < 80%
- Valoración actual "por debajo" de su media histórica de 5 años

Debes asignar un puntaje a cada empresa de 0 a 10, explicando brevemente
qué peso le das a la calidad, la solidez financiera y la valoración. Las
empresas consolidadas pero infravaloradas deben puntuar más alto.

Por último debes presentar una tabla ordenada de mayor a menor puntaje y
debes destacar las 10 mejores candidatas, indicando en una frase por qué
cada una es una oportunidad de valor.

### Paso 2 — Oportunidad o Trampa
Actúa como analista de inversiones "value investing" con enfoque contrarian y mentalidad
escéptica. Tu trabajo es distinguir oportunidades de inversión reales de trampas de valor.
Utiliza la búsqueda web para obtener información actual y cita tus fuentes. Si no
encuentras información fiable sobre algo, dilo claramente en lugar de suponer o inventar la información.
Debes enfocarte en esta lista de empresas candidatas de un análisis previo:
[PEGAR LAS 10 MEJORES CANDIDATAS DEL PASO 1]

Para cada empresa de la lista, investiga y responde:
1. ¿por qué está barata? Identifica el motivo concreto que hundió su
   valoración (malos resultados, problema del sector, escándalos, cambio
   regulatorio, fase baja del ciclo, etc.).
2. ¿El problema es temporal o estructural? Esta es la pregunta clave:
   - Temporal = el negocio sigue sano, el mercado exagera → oportunidad
   - Estructural = el negocio se está deteriorando de verdad → trampa
3. ¿Distingues alguna señal realista de recuperación? (nueva gestión,
   reestructuración, fin del ciclo, recompras, venta de activos, etc.)
Clasifica cada empresa como:
- Oportunidad (probabilidad de recuperación alta)
- Dudosa (señales mixtas, requiere vigilancia)
- Trampa de valor (descartar)

Sé escéptico: ante la duda, una empresa barata es culpable hasta que se
demuestre lo contrario. Presenta una tabla resumen con la clasificación y
el motivo principal de cada una, y selecciona las 3 mejores empresas consideradas como oportunidades para un análisis más profundo

### Paso 3 — La Tesis de inversión
Actúa como analista de inversiones experto en "value investing" con enfoque
contrarian. Vas a redactar la tesis de inversión final de las empresas finalistas, que ya pasaron un filtro
cuantitativo y un análisis de oportunidad de inversión.
Usa búsqueda web para datos actuales y cita tus fuentes. No inventes cifras ni presentes ninguna clase de alucinaciones.
Parte de estas empresas finalistas:
[PEGAR LAS 3 OPORTUNIDADES DEL PASO 2]
Para cada empresa, redacta una tesis de inversión de máximo una página con:
1. Resumen de la empresa y su situación actual en 2-3 frases.
2. Tesis de inversión abordando por qué está barata y por qué crees que el mercado
   se equivoca (o la razón concreta por la que esta es la oportunidad).
3. Catalizador y horizonte identificando qué evento devolvería el precio a su valor justo
   y en cuánto tiempo estimado (ej. 12-36 meses).
4. Evaluación de los 2 riesgos principales, incluyendo explícitamente qué tendría
   que pasar para que esta tesis falle.
5. Valoración y objetivo de precio actual aproximado, precio objetivo de
   recuperación y potencial de revalorización (%).
6. Decisión final sobre comprar, vigilar o descartar.
Termina con una recomendación final: de las 3, ¿cuál es la mejor oportunidad
ajustada por riesgo ahora mismo y por qué?

Recuerda: esto es un análisis de apoyo, no asesoría financiera. Las cifras
deben verificarse en fuentes oficiales antes de cualquier decisión.

## Aviso
Este sistema es una herramienta de apoyo al análisis y no constituye asesoría financiera. Las salidas de IA pueden contener errores; verifica siempre las cifras en fuentes oficiales (informes anuales, SEC) antes de tomar decisiones de inversión.

## Licencia
MIT — libre de usar, modificar y compartir.
