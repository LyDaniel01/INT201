# Resumen ejecutivo – Detección de dispositivos USB maliciosos en laboratorios (Proyecto P09)

**Contexto:** Evaluación en el momento de la conexión USB (antes de montar el dispositivo o ejecutar archivos) sobre registros reales de septiembre y octubre de 2026 (`3 800` conexiones depuradas y `327` casos maliciosos confirmados, tras excluir `101` duplicados exactos y `89` pruebas de TI).

---

## Solución recomendada y desempeño

Se recomienda desplegar el modelo **Random Forest (`n_estimators=200`, `class_weight="balanced"`) con umbral de decisión `0.3**` integrado al agente de cada equipo antes de montar el dispositivo:

* **Detección de amenazas (`recall`):** Captura el **82.93 %** de los dispositivos maliciosos en el conjunto de prueba (frente al **67.07 %** con el umbral estándar `0.5`), reduciendo el riesgo de infección en los equipos y la red del laboratorio.
* **Carga operativa para técnicos (`precisión`):** Alcanza una precisión del **78.16 %** (exactitud del **96.53 %**), muy por encima del límite operativo tolerable por la JLC (que más del 50 % de los bloqueos sean innecesarios).
* **Estabilidad:** Mantiene un *recall* promedio de **73.68 %** en validación cruzada estratificada de 5 pliegues, usando únicamente señales disponibles al conectar el USB y excluyendo variables posteriores al incidente (`alerta_edr_posterior` y `equipo_reinstalado`) para evitar fuga de información.

---

## Hallazgos clave sobre las hipótesis de la JLC

* **Fabricantes genéricos o desconocidos (H1 – Se cumple):** El **60.55 %** (`198` de `327`) de los dispositivos maliciosos corresponden a fabricante desconocido (`128`) o genérico (`70`).
* **Emulación de teclado (H2 – No se cumple):** Solo el **27.84 %** (`103` de `370`) de los dispositivos que emulan teclado son maliciosos; existen `267` conexiones legítimas con esta característica (incluidos teclados y dispositivos compuestos).
* **Alerta EDR posterior (H3 – No se cumple):** Ocurre después de la conexión y además presenta falsos negativos (`35` dispositivos maliciosos sin alerta) y falsos positivos (`52` casos seguros con alerta), por lo que no puede sustituir la prevención previa al montaje.
* **Capacidad mayor a 64 GB (H4 – No se cumple):** Entre los dispositivos con capacidad válida (`<= 512` GB), los de más de `64` GB (`128` y `256` GB) registraron **0.00 %** (`0/491`) de casos maliciosos frente al **9.88 %** (`326/3 300`) en capacidades de hasta `64` GB.

---

## Limitaciones y próximos pasos

* **Interpretabilidad para técnicos:** Un ensamble de 200 árboles es menos directo de leer regla por regla que un modelo lineal o árbol simple; conviene complementar el bloqueo automático con un panel que muestre las señales principales del evento (clase, emulación de teclado, fabricante normalizado, capacidad y cantidad de archivos ocultos/ejecutables/autorun).
* **Calidad del dato de origen:** El campo `fabricante` presenta múltiples variantes de escritura y faltantes (`233` registros en el conjunto final), y `capacidad_gb` contiene valores anómalos (`0` GB o valores extremos) que requieren normalización e imputación.
* **Datos adicionales para mejorar:** Incorporar descriptores técnicos de bajo nivel en el momento de la enumeración USB (VID/PID reales del firmware, descriptores de interfaz HID/USB, firma digital o hash de metadatos y perfil de uso/horario del laboratorio) permitiría distinguir mejor ataques BadUSB sofisticados y reducir aún más los falsos negativos.

---