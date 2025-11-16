# Generación de Indicadores de Compromiso (IOCs)

**Autor:** Christhian Rodriguez  **Fecha:** 2025-11-12

## 1. Resumen del Laboratorio (El "Por Qué")

El objetivo de este laboratorio era aprender el flujo de trabajo fundamental de la Respuesta a Incidentes (IR): **identificar** evidencia maliciosa y **catalogarla** para su futura detección.

Lo que creamos fue un **Indicador de Compromiso (IOC)**. La mejor analogía es que un IOC es un "cartel de Se Busca" digital.

Cuando un analista de seguridad (como yo, en este laboratorio) investiga un ciberataque, encontramos la evidencia: los archivos maliciosos, las direcciones IP, etc. Luego, creamos un archivo IOC, que es una "receta" estandarizada que describe esa evidencia.

Este archivo `.ioc` se puede cargar en herramientas de seguridad (como EDRs o SIEMs) para escanear automáticamente toda una red de miles de computadoras y preguntar: "¿Alguien ha visto algo que coincida con este cartel de Se Busca?". Esto nos permite cazar amenazas (*Threat Hunting*) de forma rápida y eficiente.

## 2. Fase 1: Análisis Forense en Linux (El "Cómo")

Mi primer paso fue actuar como el investigador forense. Para esto, utilicé mi VM de Parrot OS (un entorno seguro de Linux) para analizar los cuatro archivos de evidencia proporcionados.

Para recopilar la información necesaria, utilicé las siguientes herramientas de línea de comandos:

- `sha1sum [archivo]`: Para generar el hash criptográfico SHA-1 único de un archivo.

- `md5sum [archivo]`: Para generar el hash MD5.

- `ls -l [archivo]`: Para obtener el tamaño exacto del archivo en bytes (la quinta columna).
  
  ![Screenshot From 2025-11-11 19-05-45.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Indicators%20of%20Compromise%20(IOCs)/Fotos/Screenshot%20From%202025-11-11%2019-05-45.png)

<!--
¡Coloca tu captura de pantalla de la terminal de Linux aquí!
Ej:
-->

### Datos Recopilados:

Después de ejecutar estos comandos en cada archivo, recopilé los siguientes "metadatos":

- **Archivo 1:**
  
  - **Nombre:** `1HIGHLY_MALICIOUS.txt`
  
  - **SHA1:** `1f221ebaee912b351ec703874f3a0aa8a019dfd9`
  
  - **MD5:** `cf49367f7c184ee0a9ec7bc8c1ba907f`
  
  - **Tamaño:** `86` bytes

- **Archivo 2:**
  
  - **Nombre:** `2innocent.pdf`
  
  - **SHA1:** `90ffd2359008d82298821d16b21778c5c39aec36`
  
  - **MD5:** `2942bfabb3d05332b66eb128e0842cff`
  
  - **Tamaño:** `13264` bytes

- **Archivo 3:**
  
  - **Nombre:** `3Stock-Image-PANIC.jpg`
  
  - **SHA1:** `0ecd0e0a47d3a2a9e9a9c835994963f8f20ae191`
  
  - **MD5:** `3136fe5f1e43d07e8b509bbf710f5f31`
  
  - **Tamaño:** `1066208` bytes

- **Archivo 4:**
  
  - **Nombre:** `4sales report july 2019.pdf`
  
  - **SHA1:** `bc371bb75b9cbbec7819292bc3a380df913111be`
  
  - **MD5:** `daa5ffbcc4f371070fb8b17e87b747e6`
  
  - **Tamaño:** `43002` bytes

## 3. Fase 2: Creación del IOC en Windows (La "Herramienta")

Con mi lista de evidencia, reinicié en mi entorno de Windows para usar la herramienta de la industria: **Mandiant IOC Editor (IOCe)**.

El proceso fue el siguiente:

1. **Crear el Contenedor:** Abrí IOCe y creé un nuevo indicador (`File > New > Indicator`).

2. **Establecer la Lógica Principal:** Establecí la lógica principal del indicador en `OR`. Esto es crucial, ya que le dice a la herramienta de escaneo que alerte si encuentra el Archivo 1 **O** el Archivo 2 **O** cualquiera de los otros.

3. **Añadir el Primer `FileItem`:** Hice clic derecho en el `OR` principal y seleccioné `Add > Item > FileItem`. Esto crea un "bloque" para un archivo.
   
   ![IOC1.jpg](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Indicators%20of%20Compromise%20(IOCs)/Fotos/IOC1.jpg)

<!--
¡Coloca tu captura 'image_9c563e.png' aquí!
Comentario: Seleccionando 'FileItem' de la lista de posibles indicadores.
-->

4. **Establecer la Lógica del `FileItem`:** Establecí la lógica de este `FileItem` en `AND`. Esto le dice a la herramienta que todas las condiciones *dentro* de este bloque deben ser verdaderas (el nombre DEBE ser "X" **Y** el MD5 DEBE ser "Y", etc.).

5. **Poblar el `FileItem`:** Añadí las propiedades `FileName`, `FileSize`, `FileMD5` y `FileSha1sum` y pegué los datos de mi **Archivo 1**.

<!--
¡Coloca tu captura 'image_9cbc1c.png' aquí!
Comentario: El primer indicador ('1HIGHLY_MALICIOUS.txt') completamente configurado.
-->

6. **Repetir para los demás archivos:** Repetí los pasos 3-5 para los otros tres archivos, creando un nuevo bloque `FileItem (AND)` para cada uno y poblándolo con los datos correspondientes.
   
   ![photo_2025-11-12_12-44-34.jpg](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Indicators%20of%20Compromise%20(IOCs)/Fotos/photo_2025-11-12_12-44-34.jpg)

<!--
¡Coloca tu captura 'image_9cc722.png' aquí!
Comentario: La estructura lógica 'OR' -> 'AND' creada para los cuatro archivos, lista para ser rellenada.
-->

7. **Resultado Final y Guardado:** Una vez que los cuatro bloques `FileItem` estaban completos y rellenados con sus respectivos datos, el IOC estaba listo. Lo guardé como un archivo `.ioc`.

<!--
¡Coloca tu captura 'image_9cd1c6.png' aquí!
Comentario: El archivo IOC final y completo, con los cuatro indicadores anidados bajo la lógica 'OR' principal.
-->

![photo_2025-11-12_12-54-26.jpg](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Indicators%20of%20Compromise%20(IOCs)/Fotos/photo_2025-11-12_12-54-26.jpg)

## 4. Respuestas del Cuestionario

Aquí están las respuestas al cuestionario del laboratorio, basadas en el trabajo realizado.

### **File Beginning With “1”**

1. **What is the SHA1 hash value of this file?** `1f221ebaee912b351ec703874f3a0aa8a019dfd9`

2. **What is the MD5 hash value of this file?** `cf49367f7c184ee0a9ec7bc8c1ba907f`

3. **What is the file size (in bytes, with no separators such as “,”) of this file?** `86`

4. **What is the full file name (and extension) of this file?** `1HIGHLY_MALICIOUS.txt`

### **File Beginning With “2”**

1. **What is the SHA1 hash value of this file?** `90ffd2359008d82298821d16b21778c5c39aec36`

2. **What is the MD5 hash value of this file?** `2942bfabb3d05332b66eb128e0842cff`

3. **What is the file size (in bytes, with no separators such as “,”) of this file?** `13264`

4. **What is the full file name (and extension) of this file?** `2innocent.pdf`

### **File Beginning With “3”**

1. **What is the SHA1 hash value of this file?** `0ecd0e0a47d3a2a9e9a9c835994963f8f20ae191`

2. **What is the MD5 hash value of this file?** `3136fe5f1e43d07e8b509bbf710f5f31`

3. **What is the file size (in bytes, with no separators such as “,”) of this file?** `1066208`

4. **What is the full file name (and extension) of this file?** `3Stock-Image-PANIC.jpg`

### **File Beginning With “4”**

1. **What is the SHA1 hash value of this file?** `bc371bb75b9cbbec7819292bc3a380df913111be`

2. **What is the MD5 hash value of this file?** `daa5ffbcc4f371070fb8b17e87b747e6`

3. **What is the file size (in bytes, with no separators such as “,”) of this file?** `43002`

4. **What is the full file name (and extension) of this file?** `4sales report july 2019.pdf`

### **Additional Questions**

1. **In IOCe, when trying to add new IOC values, what is the first property available under the Network heading? (Similar to how we selected FileItem properties)** Network DNS

2. **In IOCe, there are option to add values from email, Snort, and Task Items, true or false?** `True` 

3. **What does IOC stand for?** `Indicator of Compromise` (Indicador de Compromiso).

4. **Which of the following are examples of IOCs? (Choose any that apply)** (Basado en los ejemplos comunes, las respuestas correctas incluirían):
   
   Email Sending Address
   
   IP Address
   
   File Name
   
   File Hash
   
   String
   
   Website URL
   
   ![Screenshot From 2025-11-12 16-46-46.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Indicators%20of%20Compromise%20(IOCs)/Fotos/Screenshot%20From%202025-11-12%2016-46-46.png)
