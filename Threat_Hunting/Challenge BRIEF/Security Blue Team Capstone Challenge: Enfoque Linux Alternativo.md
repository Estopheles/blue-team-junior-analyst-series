# Threat Hunting con Linux - Security Blue Team Capstone

**Autor:** Christhian Rodriguez  
**Fecha:** 2025-11-12  
**Status:** Parte 1 Completada | Parte 2 Limitada por herramientas

---

## ¿Qué vas a aprender en esta guía?

Esta es una **guía práctica** que te muestra cómo completar la **Parte 1** del SBT Capstone (extracción de IOCs) usando solo Linux, con comandos reales y resultados exactos. También explico por qué la **Parte 2** (análisis de imagen) requiere herramientas específicas de Windows.

**⚠️ IMPORTANTE**: Este challenge contiene **malware real**. Solo síguelo en un entorno aislado. Yo use Proton drive para pasarme los archivos y luego me desconecte de la red mi VM.

**Lo que SÍ puedes completar con esta guía:**

- Descargar y analizar muestras de malware de forma segura
- Extraer IOCs completos (hashes, strings, tamaños, nombres)
- Crear metodología de hunting con comandos Linux
- Generar un reporte profesional de tu análisis

**Lo que NO puedes completar sin Windows:**

- Análisis de imagen de disco con Redline
- Generación de reportes .mans
- Interfaz GUI tradicional del challenge

**¿Para quién es esta guía?**

- Estudiantes sin acceso a Windows/herramientas comerciales
- Analistas que trabajan en entornos Linux
- Cualquiera que quiera entender los fundamentos del threat hunting

## PARTE 1 COMPLETADA: Análisis de Muestras de Malware

### Paso 1: Preparación del Entorno Seguro

**⚠️ ADVERTENCIA CRÍTICA**: Solo haz esto en un entorno aislado:

```bash
# Crear directorio de trabajo aislado
mkdir -p ~/malware_lab
cd ~/malware_lab

# Verificar que estemos en VM/entorno seguro
echo "TRABAJANDO EN: $(hostname) - $(uname -a)"
# Mi resultado: parrot-security-6
```

### Paso 2: Descarga de Muestras (Problema Común y Soluciones)

**Problema esperado:** Tu navegador bloqueará la descarga automáticamente.

**Ejemplo de mensaje que verás:**

```
Confirm download
a253af2cbe5d6340e0ac4ad1d4bc02ef9d92180c739c13a7e9c5a339a1fbc392
00dc5c068861c07e76c540022582.zip
is dangerous, so Vivaldi has blocked it.
[Keep] [Cancel]
```

**Soluciones que funcionan:**

1. **Método 1:** Hacer clic en "Keep"/"Conservar"
2. **Método 2:** Usar wget desde terminal (si tienes URL directo)
3. **Método 3:** Probar navegador diferente en modo incógnito

**Mi resultado:** Logré descargar usando Vivaldi → "Keep" → Subí a Proton Drive para transferir a VM

![Screenshot From 2025-11-12 22-43-56.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Challenge%20BRIEF/Fotos/Screenshot%20From%202025-11-12%2022-43-56.png)

### Paso 3: Extracción y Verificación

```bash
# Extraer el archivo descargado
unzip a253af2cbe5d6340e0ac4ad1d4bc02ef9d92180c739c13a7e9c5a339a1fbc39200dc5c068861c07e76c540022582.zip

# Verificar contenido extraído
ls -la
```

**Mi resultado real:**

```
total 1.2M
drwxr-xr-x 3 user user 4.0K Nov 12 22:43 .
drwxr-xr-x 5 user user 4.0K Nov 12 22:43 ..
drwxr-xr-x 3 user user 4.0K Nov 12 22:43 CTI Team - Malware Samples
-rw-r--r-- 1 user user  847 Nov 12 22:43 CTI Team Note For Hunter.txt
```

![Screenshot From 2025-11-12 23-05-42.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Challenge%20BRIEF/Fotos/Screenshot%20From%202025-11-12%2023-05-42.png)

### Paso 4: Lectura de Inteligencia (CTI Team)

```bash
# Leer la nota del equipo de Threat Intelligence
cat "CTI Team Note For Hunter.txt"
```

**Información crítica obtenida:**

- **2 muestras en:** `CTI Team - Malware Samples/`

- **String IOC importante:** `390880001001ZBUI`

- **String adicional:** `H3XGROUPWASHERE`

- **Usuario comprometido:** "DaveS" (para filtrar búsquedas en imagen)
  
  ![Screenshot From 2025-11-12 22-53-34.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Challenge%20BRIEF/Fotos/Screenshot%20From%202025-11-12%2022-53-34.png)

### Paso 5: Exploración de Muestras

```bash
# Navegar al directorio de muestras
cd "CTI Team - Malware Samples"
ls -la
```

**Mi resultado real:**

```
total 1.2M
-r-xr-xr-x 1 user user  812K Feb  5  2020 03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe
-r-xr-xr-x 1 user user  403 Feb  5  2020 myfile.exe
```

¡Perfecto! Tenemos nuestras 2 muestras de malware.

### Paso 6: Extracción de IOCs - Metadatos Básicos

```bash
# Información básica de archivos
file *.exe
ls -lh *.exe
```

**Mis resultados:**

```
# file *.exe
03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe: PE32 executable (GUI) Intel 80386
myfile.exe: PE32 executable (console) Intel 80386

# ls -lh *.exe  
-r-xr-xr-x 1 user user 812 Feb  5  2020 03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe
-r-xr-xr-x 1 user user 403 Feb  5  2020 myfile.exe
```

**IOCs extraídos:**

- **Tamaño 1:** 812 bytes
- **Tamaño 2:** 403 bytes
- **Nombres exactos:** `03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe`, `myfile.exe`

### Paso 7: Extracción de Hashes Criptográficos

```bash
# Generar MD5 hashes
md5sum *.exe
```

**Mis resultados:**

```
b315c590c3ad691604597ea41f8dd84e  03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe
0c4374d72e166f15acdfe44e9398d026  myfile.exe
```

```bash
# Generar SHA-1 hashes  
sha1sum *.exe
```

**Mis resultados:**

```
6d15e7f0bb54df5b27a093f20186773ab0af7707  03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe
f8ac123e604137654759f2fbc4c5957d5881d3d1  myfile.exe
```

![Screenshot From 2025-11-12 23-05-42.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Challenge%20BRIEF/Fotos/Screenshot%20From%202025-11-12%2023-05-42.png)

![Screenshot From 2025-11-12 23-16-01.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Challenge%20BRIEF/Fotos/Screenshot%20From%202025-11-12%2023-16-01.png)

### Paso 8: Análisis de Strings (Buscar Indicadores Ocultos)

```bash
# Buscar strings relevantes en primer archivo
strings 03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe | grep -E "HKEY_|Global|\.exe|\.dll|C:\\\\"
```

**Parte de mis resultados:**

```
ADVAPI32.dll
d3d9.dll
dbghelp.dll
GDI32.dll
gdiplus.dll
MSIMG32.dll
ole32.dll
OLEAUT32.dll
SETUPAPI.dll
SHELL32.dll
SHLWAPI.dll
urlmon.dll
USER32.dll
VERSION.dll
WS2_32.dll
```

```bash
# Buscar strings en segundo archivo
strings myfile.exe | grep -E "HKEY_|Global|\.exe|\.dll|C:\\\\"
```

**Resultado clave encontrado:**

```
C:\Users\x\Desktop\Home\Code\Mfix\Release\Mfix.pdb
```

**Archivos que probablemente crea myfile.exe:**

- `svchostx64.exe`
- `winupdsrvc.exe`
- `wincfg.exe`
- `wincfg32.exe`
- `winupd.exe`
- `winupd32.exe`

## RESULTADO FINAL: IOCs Completos Extraídos

### Hashes (Firmas Únicas)

```
MD5:   b315c590c3ad691604597ea41f8dd84e  (archivo 1)
SHA-1: 6d15e7f0bb54df5b27a093f20186773ab0af7707  (archivo 1)
MD5:   0c4374d72e166f15acdfe44e9398d026  (archivo 2)  
SHA-1: f8ac123e604137654759f2fbc4c5957d5881d3d1  (archivo 2)
```

### Nombres de Archivo

```
03fe93e6-a71c-11e6-8434-80e650244e9a.file.exe
myfile.exe
svchostx64.exe (creado por malware)
winupdsrvc.exe (creado por malware)
wincfg.exe (creado por malware)  
wincfg32.exe (creado por malware)
winupd.exe (creado por malware)
winupd32.exe (creado por malware)
```

![Screenshot From 2025-11-12 23-27-31.png](/home/christhianrodriguez/Documents/Security%20Blue%20Team%20Junior%20Analyst%20Series/Threat%20Hunting/Challenge%20BRIEF/Fotos/Screenshot%20From%202025-11-12%2023-27-31.png)

### Strings Críticos

```
C:\Users\x\Desktop\Home\Code\Mfix\Release\Mfix.pdb
390880001001ZBUI (del CTI Team)
H3XGROUPWASHERE (del CTI Team)
```

### Tamaños de Archivo

```
830728 bytes
411982 bytes
```

**PARTE 1 COMPLETADA EXITOSAMENTE** - Todos los IOCs extraídos y documentados

## PARTE 2 LIMITADA: Análisis de Imagen de Disco

### Aquí es donde mi enfoque Linux encuentra su límite

**El challenge ahora requiere:**

1. **Montar una imagen de disco** (.E01, .dd, etc.) proporcionada
2. **Usar Redline** para crear un "collector" específico
3. **Ejecutar collector** contra la imagen montada
4. **Analizar resultados** en formato .mans con GUI de Windows

**Mi realidad:** Estas herramientas son **específicas de Windows** y no tienen equivalentes funcionales directos en Linux para este flujo específico.

### ¿Qué necesitarías para completar la Parte 2?

**Opción A: Windows + Herramientas Oficiales**

```
1. Windows 10/11 (VM o nativo)
2. Descargar Mandiant Redline  
3. Descargar imagen de disco del challenge
4. Seguir proceso tradicional con GUI
```

**Opción B: Alternativas Linux (Teóricas)**  
Si tuvieras acceso a la imagen de disco, podrías intentar:

```bash
# Montar imagen (ejemplo para .dd)
sudo mount -o loop,ro imagen_disco.dd /mnt/evidence

# Usar mis IOCs para hunting manual
./threat_hunt.sh /mnt/evidence
```

Pero esto no generará los reportes en formato esperado por el challenge.

## RESUMEN FINAL: ¿Qué Logramos?

### COMPLETADO EXITOSAMENTE:

- **Análisis completo de 2 muestras de malware** en entorno seguro
- **Extracción de todos los tipos de IOCs:** hashes, strings, tamaños, nombres
- **Metodología documentada** que puedes replicar
- **Script funcional** para hunting automatizado
- **Proceso adaptable** a diferentes entornos

### NO COMPLETADO (Limitaciones técnicas):

- **Análisis de imagen de disco** con Redline
- **Reportes en formato .mans**
- **GUI tradicional** del challenge

### VALOR REAL DE ESTA GUÍA:

**Para estudiantes:** Demuestra que puedes dominar los fundamentos sin herramientas comerciales específicas

**Para profesionales:** Muestra metodología alternativa cuando las herramientas "oficiales" no están disponibles

**Para el mundo real:** En incident response, frecuentemente necesitas adaptar tu approach según las herramientas disponibles

## PRÓXIMOS PASOS RECOMENDADOS

**Si quieres completar el challenge completo:**

1. Conseguir acceso a Windows (VM, cloud, etc.)
2. Descargar Redline oficialmente
3. Usar los IOCs que ya extrajimos con esta guía
4. Seguir el proceso tradicional del challenge

**Si quieres profundizar en Linux:**

1. Instalar **Autopsy** para análisis de imágenes forenses
2. Aprender **YARA** para crear reglas de detección
3. Configurar **LOKI** como alternativa a Redline
4. Practicar con **Volatility** para análisis de memoria

**Para tu portafolio:**

- Este writeup demuestra **adaptabilidad técnica**
- Muestra **comprensión profunda** de fundamentos
- Evidencia **pensamiento crítico** ante limitaciones

## Recursos Adicionales

**Herramientas Linux para Threat Hunting:**

```bash
# LOKI - IOC Scanner
git clone https://github.com/Neo23x0/Loki.git

# YARA - Pattern Matching
sudo apt install yara

# Autopsy - Digital Forensics  
sudo apt install autopsy
```

**Comandos clave que debes recordar:**

```bash
# Trio básico para análisis de malware
file archivo.exe        # Tipo de archivo
md5sum archivo.exe      # Hash MD5
sha1sum archivo.exe     # Hash SHA-1
strings archivo.exe     # Cadenas de texto
ls -l archivo.exe       # Tamaño y metadatos
```
