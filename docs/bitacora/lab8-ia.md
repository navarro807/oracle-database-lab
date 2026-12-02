He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E048

## Entrada 1
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
pero entonces que tengo que hacer? que pide el laboratorio? leelo, osea ahora que hago como sigo?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '22r /tmp/c02.md' docs/bitacora/lab8-respuestas.md
sed -n '20,34p' docs/bitacora/lab8-respuestas.md
grep -n "C02" docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, caso C02, para insertar mis respuestas en docs/bitacora/lab8-respuestas.md y localizar el apartado.
- **Propósito (para qué lo necesitaba):** Meter el texto de las respuestas de C02 justo después de las preguntas del caso y comprobar que quedaba en su sitio.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** grep -n busca la línea donde está el apartado C02. sed -i '22r fichero' inserta el contenido de /tmp/c02.md después de la línea 22 del fichero de respuestas. sed -n '20,34p' muestra solo esas líneas para comprobar el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en docs/bitacora/lab8-respuestas.md, líneas 20 a 34.

## Entrada 2
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
vamos a ver, escuchame, te lo explico yo porque puede ser lioso. EL PROFESOR HA DICHO QUE PODEMOS USAR IA
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte B, caso C02, y la explicación de cada fase.
- **Propósito (para qué lo necesitaba):** Que me explicara qué hace cada fase de C02 y cómo leer el grafo del interbloqueo, como tutor.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Consulta de conceptos, sin código nuevo. Me aclaró que el interbloqueo es un ciclo de esperas, que Oracle deshace solo la sentencia de la víctima y que el orden fijo de bloqueo lo evita.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica

## Entrada 3
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
pero no habras puesto en ningun md que las respuestas y lo otro que no me acuerdo como se llama lo he hecho con IA no? te he dicho que esas cosas no hay que ponerlas, es ruido de datos y no le interesa al profesor
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. Tiempo del DELETE antes/r /tmp/c03.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte B · C03/,/Parte B · C04/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, caso C03, apartado de respuestas en docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar mis respuestas de C03 debajo de la pregunta 2 sin contar líneas, y comprobar que quedaban bien colocadas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea que empieza por "2. Tiempo del DELETE antes" e inserta detrás el contenido de /tmp/c03.md. El segundo sed imprime desde el título de C03 hasta el título de C04 para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en la sección C03 de docs/bitacora/lab8-respuestas.md.

## Entrada 4
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
caso8 C04 observar (pegué la salida completa de esa fase y esperé los siguientes pasos)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. Compara SELECT/r /tmp/c04.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte B · C04/,/Parte B · C09/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, caso C04, apartado de respuestas en docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar mis respuestas de C04 debajo de la pregunta 2 y comprobar que quedaban bien colocadas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea que empieza por "2. Compara SELECT" e inserta detrás el contenido de /tmp/c04.md. El segundo sed imprime desde el título de C04 hasta el de C09 para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en la sección C04 de docs/bitacora/lab8-respuestas.md.

## Entrada 5
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
sed -n '/Parte B · C09/,/^## Parte B · C1/p' docs/bitacora/lab8-respuestas.md (pegué la salida con las preguntas de C09)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. ¿Qué filas cogió el segundo cobrador/r /tmp/c09.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte B · C09/,/^## Parte B · C13/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, caso C09, apartado de respuestas en docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar mis respuestas de C09 debajo de la pregunta 2 y comprobar que quedaban bien colocadas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea que empieza por "2. ¿Qué filas cogió el segundo cobrador" e inserta detrás el contenido de /tmp/c09.md. El segundo sed imprime desde el título de C09 hasta el de C13 para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en la sección C09 de docs/bitacora/lab8-respuestas.md.

## Entrada 6
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
caso8 C14 observar y sed -n '/Parte B · C14/,/^## /p' docs/bitacora/lab8-respuestas.md (pegué las dos salidas, con las preguntas de C14)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. ¿Qué error dio el UPDATE dentro de READ ONLY/r /tmp/c14.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte B · C14/,/^## Parte C/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, caso C14, apartado de respuestas en docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar mis respuestas de C14 debajo de la pregunta 2 y comprobar que quedaban bien colocadas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea que empieza por "2. ¿Qué error dio el UPDATE dentro de READ ONLY" e inserta detrás el contenido de /tmp/c14.md. El segundo sed imprime desde el título de C14 hasta el de la Parte C para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en la sección C14 de docs/bitacora/lab8-respuestas.md.

## Entrada 7
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
caso8 C05 observar y sed -n '/Parte C · C05/,/^## Parte C · C/p' docs/bitacora/lab8-respuestas.md (pegué las dos salidas, con las preguntas de C05)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. ¿Quién sufre el error y quién lo provoca/r /tmp/c05.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte C · C05/,/^## Parte C · C06/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, caso C05, apartado de respuestas en docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar mis respuestas de C05 debajo de la pregunta 2 y comprobar que quedaban bien colocadas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea que empieza por "2. ¿Quién sufre el error y quién lo provoca" e inserta detrás el contenido de /tmp/c05.md. El segundo sed imprime desde el título de C05 hasta el de C06 para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en la sección C05 de docs/bitacora/lab8-respuestas.md.

## Entrada 8
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
caso8 C06 observar y sed -n '/Parte C · C06/,/^## Parte C · C12/p' docs/bitacora/lab8-respuestas.md (pegué las dos salidas, con las preguntas de C06)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. ¿Qué pasaría con la atomicidad si partieras/r /tmp/c06.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte C · C06/,/^## Parte C · C12/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, caso C06, apartado de respuestas en docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar mis respuestas de C06 debajo de la pregunta 2 y comprobar que quedaban bien colocadas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea que empieza por "2. ¿Qué pasaría con la atomicidad si partieras" e inserta detrás el contenido de /tmp/c06.md. El segundo sed imprime desde el título de C06 hasta el de C12 para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en la sección C06 de docs/bitacora/lab8-respuestas.md.

## Entrada 9
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
caso8 C12 observar y sed -n '/Parte C · C12/,/^## Parte C · C15/p' docs/bitacora/lab8-respuestas.md (pegué las dos salidas, con las preguntas de C12)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. ¿Qué parte hace el roll forward/r /tmp/c12.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte C · C12/,/^## Parte C · C15/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, caso C12, apartado de respuestas en docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar mis respuestas de C12 debajo de la pregunta 2 y comprobar que quedaban bien colocadas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea que empieza por "2. ¿Qué parte hace el roll forward" e inserta detrás el contenido de /tmp/c12.md. El segundo sed imprime desde el título de C12 hasta el de C15 para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no genera evidencia con cabecera, porque solo edita un texto. El resultado se ve en la sección C12 de docs/bitacora/lab8-respuestas.md.

## Entrada 10
- **Herramienta:** Perplexity
- **Prompt (literal, copiado tal cual):**
```text
caso8 C15 observar y sed -n '/Parte C · C15/,/^## Parte D/p' docs/bitacora/lab8-respuestas.md (pegué las dos salidas, con las preguntas de C15)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '/^2\. Redo generado por la carga en la tabla temporal/r /tmp/c15.md' docs/bitacora/lab8-respuestas.md
sed -n '/Parte C · C15/,/^## Parte D/p' docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, caso C15, docs/bitacora/lab8-respuestas.md.
- **Propósito (para qué lo necesitaba):** Insertar el apartado de C15 en el archivo de respuestas y comprobar su colocación.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer sed busca la línea de la pregunta 2 de C15 e inserta detrás el contenido de /tmp/c15.md. El segundo imprime desde el título de C15 hasta el de la Parte D para ver el resultado.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/20261202T192021Z_C15_observar.txt
