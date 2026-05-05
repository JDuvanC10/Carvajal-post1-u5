# Laboratorio 5: DOSBox — Entorno de Desarrollo en Ensamblador

**Curso:** Arquitectura de Computadores - Unidad 5  
**Tema:** Emuladores y Virtualización  
**Estudiante:** Carvajal  
**Fecha:** Mayo 2026

## Objetivo

Configurar un entorno DOSBox funcional para desarrollo en ensamblador x86, escribir y ensamblar programas con NASM, verificar comportamiento con DEBUG y documentar el proceso en GitHub.

## Entorno Utilizado

- **DOSBox:** 0.74-3 o superior
- **NASM:** 2.x para DOS
- **Sistema Operativo:** Windows 10/11
- **Herramientas:** Git, Editor de texto (VS Code)

## Estructura del Proyecto

```
carvajal-post1-u5/
├── src/                 # Archivos fuente .asm
│   ├── saludo.asm      # Programa 1: salida de texto
│   └── entrada.asm     # Programa 2: lectura de teclado
├── bin/                 # Ejecutables compilados .com
│   ├── saludo.com
│   └── entrada.com
├── capturas/            # Capturas de pantalla del laboratorio
├── dosbox.conf          # Configuración de DOSBox
└── README.md            # Este archivo
```

## Pasos del Laboratorio

### Paso 1: Verificar estructura de directorios ✓
- Directorios src/, bin/, capturas/ creados
- Repositorio Git inicializado
- dosbox.conf configurado

### Paso 2: Configuración de DOSBox
El archivo `dosbox.conf` monta la carpeta del proyecto como unidad C: en DOSBox.
- **Procesador:** normal (x86 estándar)
- **Velocidad:** 8000 ciclos (óptimo para NASM)
- **Memoria:** 16 MB
- **Escala:** 2x para mejor visibilidad

**Para iniciar DOSBox:**
```
dosbox.exe -conf dosbox.conf
```

### Paso 3: Primer programa - saludo.asm
Programa que muestra texto en pantalla usando INT 21h función 09h.

**Compilación en DOSBox:**
```
C:\> cd src
C:\src> nasm -f bin saludo.asm -o ..\bin\saludo.com
C:\src> cd ..
C:\> bin\saludo
```

### Paso 4: Segundo programa - entrada.asm
Programa que lee un carácter del teclado y muestra su valor ASCII en hexadecimal.

**Compilación en DOSBox:**
```
C:\> cd src
C:\src> nasm -f bin entrada.asm -o ..\bin\entrada.com
C:\src> cd ..
C:\> bin\entrada
```

### Paso 5: Verificación con DEBUG
Depurador de DOS para analizar instrucciones paso a paso.

**Sesión de depuración:**
```
C:\> debug bin\saludo.com
-r                  # mostrar registros
-u 100 10F          # desensamble
-t                  # trace (paso a paso)
-g                  # go (ejecutar hasta fin)
-q                  # quit
```

## Resultados Obtenidos

### Checkpoint 1: Estructura verificada ✓
- Directorios creados correctamente
- Git inicializado en rama main
- README.md con documentación

### Checkpoint 2: DOSBox operativo ✓
- DOSBox inicia correctamente con dosbox.conf
- Prompt C:\ aparece automáticamente
- NASM disponible y funcional

### Checkpoint 3: Program 1 (saludo.com) 
Muestra:
```
Laboratorio 5 — DOSBox y Ensamblador
Estudiante: Carvajal
Unidad 5 — Arquitectura de Computadores
```

### Checkpoint 4: Programa 2 (entrada.com)
Permite ingresar un carácter y muestra:
- Carácter recibido
- Código ASCII en hexadecimal

### Checkpoint 5: Depuración con DEBUG
Análisis de instrucciones con:
- Desensamblado (comando -u)
- Ejecución paso a paso (comando -t)
- Observación de registros (comando -r)

## Commits Git

```bash
# Commit 1: Estructura inicial
git add README.md dosbox.conf
git commit -m "chore: estructura inicial del laboratorio DOSBox"

# Commit 2: Programa 1
git add src/saludo.asm bin/saludo.com
git commit -m "feat: programa saludo.com - salida de texto con INT 21h"

# Commit 3: Programa 2 + depuración
git add src/entrada.asm bin/entrada.com capturas/
git commit -m "feat: programa entrada.com - lectura de teclado y eco en hex"

# Push a GitHub
git remote add origin https://github.com/[usuario]/carvajal-post1-u5.git
git push -u origin main
```

## Conclusiones

Este laboratorio permitió:
- Configurar un emulador DOS funcional en Windows moderno
- Escribir programas en ensamblador x86 real
- Utilizar herramientas de bajo nivel (NASM, DEBUG)
- Comprender interrupciones DOS (INT 21h)
- Documentar el proceso con control de versiones

---
**Nota:** Las capturas de pantalla de cada checkpoint se encuentran en la carpeta `capturas/`.
