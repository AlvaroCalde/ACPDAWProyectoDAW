# GIT Y GITHUB - GUÍA COMPLETA

## Índice

- [1. Introducción](#1-introducción)
- [2. Git - Instalación y Configuración](#2-git---instalación-y-configuración)
  - [2.1 ¿Qué es Git?](#21-qué-es-git)
  - [2.2 Instalación](#22-instalación)
  - [2.3 Configuración inicial](#23-configuración-inicial)
  - [2.4 Verificación](#24-verificación)
- [3. Conceptos Fundamentales](#3-conceptos-fundamentales)
  - [3.1 Repositorio](#31-repositorio)
  - [3.2 Área de staging](#32-área-de-staging)
  - [3.3 Commit](#33-commit)
  - [3.4 Ramas](#34-ramas)
  - [3.5 Remoto](#35-remoto)
- [4. Buenas Prácticas](#4-buenas-prácticas)
  - [4.1 Archivo .gitignore](#41-archivo-gitignore)
  - [4.2 Mensajes de commit](#42-mensajes-de-commit)
  - [4.3 Estrategias de branching](#43-estrategias-de-branching)
- [5. Gestión de Repositorio - Terminal](#5-gestión-de-repositorio---terminal)
  - [5.1 Inicializar o clonar repositorio](#51-inicializar-o-clonar-repositorio)
  - [5.2 Estado e historial](#52-estado-e-historial)
  - [5.3 Añadir cambios y hacer commit](#53-añadir-cambios-y-hacer-commit)
  - [5.4 Trabajar con ramas](#54-trabajar-con-ramas)
  - [5.5 Fusionar ramas (merge)](#55-fusionar-ramas-merge)
  - [5.6 Gestionar conflictos](#56-gestionar-conflictos)
  - [5.7 Conectar con remoto](#57-conectar-con-remoto)
  - [5.8 Sincronizar cambios (push/pull/fetch)](#58-sincronizar-cambios-pushpullfetch)
  - [5.9 Deshacer cambios](#59-deshacer-cambios)
  - [5.10 Etiquetas (tags)](#510-etiquetas-tags)
  - [5.11 Comandos avanzados](#511-comandos-avanzados)
- [6. Gestión de Repositorio - NetBeans](#6-gestión-de-repositorio---netbeans)
  - [6.1 Inicializar o clonar repositorio](#61-inicializar-o-clonar-repositorio)
  - [6.2 Estado e historial](#62-estado-e-historial)
  - [6.3 Añadir cambios y hacer commit](#63-añadir-cambios-y-hacer-commit)
  - [6.4 Trabajar con ramas](#64-trabajar-con-ramas)
  - [6.5 Fusionar ramas (merge)](#65-fusionar-ramas-merge)
  - [6.6 Gestionar conflictos](#66-gestionar-conflictos)
  - [6.7 Conectar con remoto](#67-conectar-con-remoto)
  - [6.8 Sincronizar cambios](#68-sincronizar-cambios)
  - [6.9 Deshacer cambios](#69-deshacer-cambios)
  - [6.10 Etiquetas (tags)](#610-etiquetas-tags)
- [7. GitHub - Plataforma y Colaboración](#7-github---plataforma-y-colaboración)
  - [7.1 ¿Qué es GitHub?](#71-qué-es-github)
  - [7.2 Crear un repositorio](#72-crear-un-repositorio)
  - [7.3 Autenticación SSH](#73-autenticación-ssh)
  - [7.4 Releases y Tags](#74-releases-y-tags)
  - [7.5 Colaboración](#75-colaboración)
    - [7.5.1 Añadir colaboradores](#751-añadir-colaboradores)
    - [7.5.2 Pull Requests](#752-pull-requests)
    - [7.5.3 Protección de ramas](#753-protección-de-ramas)
  - [7.6 Borrar un repositorio](#76-borrar-un-repositorio)
- [8. Flujos de Trabajo Completos](#8-flujos-de-trabajo-completos)
  - [8.1 Proyecto nuevo (local → GitHub)](#81-proyecto-nuevo-local--github)
  - [8.2 Proyecto existente (GitHub → local)](#82-proyecto-existente-github--local)
  - [8.3 Desarrollo con ramas](#83-desarrollo-con-ramas)
  - [8.4 Preparar una release](#84-preparar-una-release)

---

## 1. Introducción

**Git** es un sistema de control de versiones distribuido, libre y de código abierto, diseñado para registrar las modificaciones realizadas en el código fuente a lo largo del desarrollo de software. Facilita el almacenamiento del registro histórico, el trabajo simultáneo mediante ramas, la cooperación entre distintos programadores y la restauración a estados previos sin perder la trazabilidad.

**GitHub** constituye un servicio en la nube destinado al alojamiento de repositorios Git. Simplifica el trabajo en equipo, la inspección de código y la administración de proyectos, empleándose tanto en entornos locales como junto a plataformas como GitHub o GitLab para el control de repositorios.

---

## 2. Git - Instalación y Configuración

### 2.1 ¿Qué es Git?

Git funciona como una herramienta de control de versiones que ofrece las siguientes capacidades:
- Registrar modificaciones y estructurar el desarrollo de proyectos de manera ordenada
- Desarrollar tareas simultáneas mediante el uso de ramas
- Cooperar con otros integrantes del equipo de desarrollo
- Restaurar el proyecto a estados anteriores
- Generar ramas y retroceder a puntos previos manteniendo intacto el historial

### 2.2 Instalación

**Descargar:**
Dirígete a la web oficial de Git: https://git-scm.com/downloads

Pulsa sobre **Windows** y obtén el paquete compatible con la arquitectura de tu ordenador, pudiendo elegir entre la edición de escritorio o la portátil. Al seleccionar el enlace correspondiente, el archivo comenzará a bajarse de inmediato.

<!-- Captura sugerida: página de descarga de Git mostrando las opciones de Windows -->

**Proceso de instalación (Windows):**

1. Inicia el archivo instalador que acabas de descargar
2. Acepta las condiciones de la licencia y avanza siguiendo la configuración sugerida
3. **Carpeta de instalación:** Mantén la ruta predeterminada → Next
4. **Select Components:** Conserva los componentes marcados por defecto → Next
5. **Start Menu Folder:** Deja la carpeta sugerida sin cambios → Next
6. **Editor por defecto:** Escoge el editor de código que desees emplear; resulta aconsejable marcar **Use NotePad as Git's default editor** o **Visual Studio Code** → Next

<!-- Captura sugerida: ventana del instalador mostrando la selección del editor por defecto -->

7. **Name of the initial branch:** Marca la opción "Override the default branch name for new repositories" e introduce `master` (será la denominación asignada automáticamente al crear cualquier repositorio nuevo) → Next

<!-- Captura sugerida: ventana del instalador para configurar el nombre de la rama inicial -->

8. **PATH environment:** Es aconsejable optar por `Git from the command line and also from 3rd-party software` → Next
9. **SSH executable:** Mantén la configuración predeterminada (Use bundled OpenSSH) → Next
10. **HTTPS transport backend:** Conserva la opción por defecto para emplear la biblioteca nativa de Windows → Next
11. **Line ending conversions:** Mantén el ajuste predeterminado → Next
12. **Terminal emulator:** Marca `Use Windows' default console window` → Next
13. Para las pantallas restantes, conserva los parámetros establecidos por defecto → Next hasta alcanzar **Install**
14. Pulsa sobre **Install** para iniciar la copia de archivos
15. Concluye el asistente presionando **Finish**

<!-- Captura sugerida: ventana final del instalador mostrando la instalación completada -->

### 2.3 Configuración inicial

Antes de comenzar a operar con Git, resulta indispensable definir tu identidad (nombre y correo electrónico), ya que esta información quedará vinculada a cada commit que registres.

Inicia **Git Bash** desde el menú de Windows, el **Símbolo del sistema (CMD)**, **PowerShell** o cualquier **terminal** e introduce los siguientes comandos:
```bash
git config --global user.name "Tu Nombre Completo"
git config --global user.email "tu.email@ejemplo.com"
```

**Opcional - Configurar editor:**
```bash
git config --global core.editor "nombre_editor"
```

### 2.4 Verificación

Para comprobar que la instalación de Git se ha completado con éxito, abre una nueva consola y ejecuta:
```bash
git --version
```

La salida debería mostrar una línea similar a esta:
```
git version 2.47.1.windows.1
```

Para revisar los parámetros configurados:
```bash
git config --list
```

Asegúrate de que tanto `user.name` como `user.email` reflejen los valores correctos.

---

## 3. Conceptos Fundamentales

### 3.1 Repositorio
Directorio que alberga tanto los archivos de tu proyecto como su registro histórico completo (almacenado en la carpeta oculta `.git`).

### 3.2 Área de staging
Espacio intermedio donde se agrupan y preparan las modificaciones antes de confirmarlas definitivamente; contiene exactamente aquellos archivos listos para incluirse en el próximo commit.

### 3.3 Commit
Captura o punto de guardado del estado del proyecto en un instante determinado, acompañado de una descripción que detalla las alteraciones efectuadas.

### 3.4 Ramas
Flujos de trabajo paralelos e independientes que posibilitan desarrollar funcionalidades sin alterar el código de la línea principal.

### 3.5 Remoto
Copia del repositorio almacenada en un servidor externo accesible en red (como GitHub o GitLab).

---

## 4. Buenas Prácticas

### 4.1 Archivo .gitignore

**¿Qué es?**  
Se trata de un fichero de texto cuya función es especificar a Git qué archivos o directorios deben excluirse del seguimiento y evitar su subida a GitHub.

**Ubicación:** Raíz del proyecto

**¿Cómo crearlo?**  
Se genera un archivo denominado `.gitignore` en cuyo interior se enumeran las rutas, nombres o patrones de aquellos elementos que deseamos omitir.

**Ejemplo de contenido:**
```gitignore
# Dependencias
node_modules/
vendor/

# Archivos de sistema
.DS_Store
Thumbs.db

# Configuración local
.env
config.local.php

# Archivos temporales
*.log
*.tmp
```

Al revisar el árbol de archivos en tu entorno de desarrollo (IDE), notarás que los elementos incluidos en el `.gitignore` aparecen atenuados en color gris, señalando que Git los omite.

<!-- Captura sugerida: explorador de archivos mostrando archivos en gris después de añadir .gitignore -->

**Nota importante:** Este fichero debe ubicarse obligatoriamente en el directorio raíz del proyecto.

---

### 4.2 Mensajes de commit

Es aconsejable adoptar la convención definida en [Commits Convencionales](https://www.conventionalcommits.org/es/v1.0.0/).

**Estructura:**
```
<tipo>(<ámbito>): <descripción>

[cuerpo opcional]

[notas de pie opcionales]
```

**Reglas importantes:**

1. **Usar lenguaje imperativo**: Redacta los mensajes como si fueran órdenes o acciones que transforman el proyecto, en lugar de acciones pasadas (por ejemplo: "Add feature" en vez de "Added feature")
2. **NO usar punto final**: La línea inicial actúa como el titular del commit y, siguiendo las normas de estilo de titulares periodísticos, nunca debe cerrarse con un punto
3. **NI puntos suspensivos**: Dado que funcionan como directrices concretas, los mensajes han de ser precisos e inequívocos, evitando dejar ambigüedades a futuros lectores
4. **Usar como máximo unos 50 caracteres**: Si necesitas extenderte demasiado para resumir el cambio, probablemente el commit abarque demasiadas tareas; conviene fragmentarlo en varios commits más pequeños
5. **Línea en blanco entre título y cuerpo**: Cuando se requiera una aclaración adicional, esta debe ir en el cuerpo del commit tras un salto de línea, detallando el qué y el porqué del cambio, pero omitiendo el cómo (ya que el código mismo evidencia la implementación)
6. **Usar prefijos para mejor legibilidad**: Emplea el formato `<tipo>(<scope>): <descripción>`
   - El *scope* (ámbito) resulta opcional y permite delimitar el módulo, componente o área concreta del sistema que ha sido modificada

**Tipos de commit más comunes:**

| Tipo | Uso |
|------|-----|
| `feat` | Incorpora una nueva funcionalidad al proyecto |
| `fix` | Soluciona un fallo o defecto en el código |
| `refactor` | Reestructura el código sin alterar su comportamiento (renombrar variables, funciones, etc.) |
| `docs` | Actualiza o añade información en la documentación |
| `style` | Ajusta aspectos visuales o de formato (espacios, tabulaciones) sin repercutir en la lógica |
| `perf` | Introduce optimizaciones destinadas a mejorar el rendimiento |
| `build` | Modifica procesos de compilación, despliegue o gestión de dependencias |
| `test` | Incorpora pruebas nuevas o corrige las ya existentes |
| `ci` | Altera archivos o scripts de integración continua |

**Breaking Changes:**  
Cuando una modificación rompe la compatibilidad hacia atrás (como suprimir o renombrar métodos, alterar parámetros requeridos, etc.), debe añadirse un signo de exclamación `!` justo antes de los dos puntos.

Asimismo, en el cuerpo del mensaje conviene incluir la etiqueta `BREAKING CHANGE:` detallando con precisión qué elementos han dejado de ser compatibles.

**Ejemplos correctos:**
```bash
feat(auth): add Google OAuth login
fix(api): resolve null pointer exception in user endpoint
docs(readme): update installation instructions
refactor(utils): extract validation logic to separate module
```

---

### 4.3 Estrategias de branching

**Ramas principales:**
- `master` o `main`: Alberga el código estable destinado a producción
- `develop` o `developer`: Concentra el trabajo de desarrollo en curso

**Ramas de características (feature branches):**
- `feature/nombre-funcionalidad`
- Se ramifican partiendo de `develop`
- Se reintegran nuevamente sobre `develop` al finalizar

**Estrategias de merge:**

Habitualmente se emplean para integrar los avances de la rama de desarrollo en la rama principal.

- **Merge con `--no-ff` (no fast-forward)**: Genera un commit específico de fusión → **Usar para fusionar develop → master**. De este modo, la rama principal incorpora únicamente un punto de consolidación final sin ensuciar su historial con todos los commits intermedios de desarrollo.

- **Merge con `--ff` (fast-forward)**: Desplaza el puntero de la rama sin generar un commit adicional → **Usar para fusionar master → develop**. Así se consigue que ambas ramas queden alineadas en exactamente el mismo estado.

---

## 5. Gestión de Repositorio - Terminal

### 5.1 Inicializar o clonar repositorio

**Inicializar nuevo repositorio:**

Cuando dispones de un proyecto local y deseas comenzar a gestionar sus versiones:
```bash
cd /ruta/al/proyecto
git init
```

Este comando generará un subdirectorio oculto `.git` encargado de almacenar toda la estructura y metadatos del control de versiones.

**Clonar repositorio existente:**

Si el proyecto ya reside en GitHub y necesitas descargarlo en un equipo:
```bash
git clone https://github.com/usuario/repositorio.git

# O especificar directorio:
git clone https://github.com/usuario/repositorio.git nombre-carpeta
```

Si omites el nombre de destino, Git creará automáticamente una carpeta homónima al repositorio remoto; si indicas una ruta personalizada, dicha carpeta debe encontrarse vacía.

---

### 5.2 Estado e historial

**Ver estado actual:**

Para consultar la situación actual del directorio de trabajo (archivos alterados, elementos sin seguimiento y ficheros listos en staging):
```bash
git status
```

**Ver historial de commits:**

Para inspeccionar el registro cronológico de commits junto con su identificador hash, autoría, fecha y descripción:
```bash
git log
git log --oneline          # Versión compacta (una línea por commit)
git log --graph --oneline  # Con gráfico de ramas (recomendado)
```

Resulta posible combinar modificadores como `--oneline` para resumir cada registro en un único renglón o `--graph` para visualizar la topología de bifurcaciones; usar ambos conjuntamente mejora notablemente la lectura.

**Ver cambios en archivos:**

Para examinar línea a línea qué contenido se ha agregado o suprimido respecto al último estado guardado:
```bash
git diff                   # Cambios no staged
git diff --staged          # Cambios en staging
git diff archivo.txt       # Cambios en archivo específico
```

Por defecto, `git diff` enseña las modificaciones pendientes de pasar al área de preparación; si deseas auditar lo que ya está preparado para el commit, añade el parámetro `--staged`.

---

### 5.3 Añadir cambios y hacer commit

**Añadir al staging:**

Para trasladar las modificaciones al área de preparación:
```bash
git add archivo.txt        # Archivo específico
git add .                  # Todos los cambios del directorio actual
```

**Quitar del staging (mantener cambios):**

Para retirar archivos del área de preparación conservando intactas las ediciones realizadas en ellos:
```bash
git reset archivo.txt
git reset .
```

**Deshacer cambios (volver al último commit):**

Para descartar las modificaciones locales y restaurar el fichero al estado exacto del último commit:
```bash
git restore archivo.txt
git restore .
```

**Hacer commit:**

Para registrar definitivamente los cambios preparados junto con su mensaje explicativo:
```bash
# Con mensaje simple
git commit -m "feat: add user authentication"
```

Si requieres redactar un cuerpo explicativo más extenso:
```bash
git commit
# Se abre un editor de texto:
# 1. Pulsar 'i' para escribir
# 2. Primera línea: título
# 3. Línea en blanco
# 4. Resto: cuerpo (explicación del qué y por qué)
# 5. Pulsar 'Esc' → escribir ':wq' → Enter
```

---

### 5.4 Trabajar con ramas

**Ver ramas:**

Para listar las ramas existentes en el proyecto:
```bash
git branch           # Ramas locales (la rama actual aparece con *)
git branch -a        # Todas las ramas (incluye remotas)
```

**Crear rama:**

Para dar de alta una nueva bifurcación:
```bash
git branch nombre-rama
```

Ten en cuenta que esta instrucción únicamente crea la rama, pero mantiene activo tu espacio de trabajo en la rama actual.

**Cambiar de rama:**

Para posicionarte en otra rama distinta:
```bash
git checkout nombre-rama

# Crear y cambiar en un solo paso:
git checkout -b nombre-rama
```

**Eliminar rama:**

Para suprimir una rama que ya no necesites:
```bash
git branch -d nombre-rama    # Solo se borra si todos sus cambios están incluidos en otra rama
git branch -D nombre-rama    # Forzar borrado aunque tenga cambios no integrados
```

---

### 5.5 Fusionar ramas (merge)

**Merge básico:**

Para integrar el contenido de otra rama dentro de tu rama activa:
```bash
# Cambiarse a la rama que RECIBE los cambios
git checkout master

# Traer los cambios remotos (recomendado)
git pull origin master

# Fusionar otra rama
git merge nombre-rama
```

Debes situarte siempre en la rama destino que **absorberá** las modificaciones de la rama origen indicada.

Cuando Git logra combinar ambas líneas sin divergencias incompatibles, ejecuta la integración automáticamente avanzando el puntero.

**Merge sin fast-forward (recomendado para master):**

Si deseas garantizar la creación explícita de un commit de fusión en cualquier circunstancia:
```bash
git checkout master
git pull origin master
git merge developerVG --no-ff -m "Merge branch 'developerVG' into master"
git push origin master
```

Si prefieres redactar un cuerpo detallado en el mensaje de fusión, omite el parámetro `-m "mensaje"` para abrir el editor de texto habitual.

**Merge con fast-forward (recomendado para develop):**
```bash
git checkout developerVG
git pull origin master
git merge master --ff
git push origin developerVG
```

---

### 5.6 Gestionar conflictos

Cuando dos ramas modifican las mismas secciones de código y Git no puede resolver la mezcla por sí solo, surge un conflicto, dejando los ficheros afectados marcados para su revisión manual.

**Para resolver los conflictos:**

1. Identifica qué ficheros presentan colisiones ejecutando `git status`
2. Abre cada archivo afectado y localiza los delimitadores `<<<<<<<`, `=======` y `>>>>>>>`
```
<<<<<<< HEAD
Contenido de la rama actual
=======
Contenido de la rama que se está fusionando
>>>>>>> nombre-rama
```

3. Edita el código conservando la versión definitiva deseada y asegúrate de borrar todas las marcas de conflicto
4. Guarda los cambios en el editor y regístralos en staging mediante `git add <archivo o '.'>`
5. Concluye el proceso de fusión ejecutando `git commit -m "mensaje"` (o simplemente `git commit` para usar el mensaje predeterminado)

---

### 5.7 Conectar con remoto

**Añadir remoto:**

Para vincular tu proyecto local con un servidor remoto:
```bash
git remote add origin https://github.com/usuario/repo.git
```

Por convención universal, se asigna el alias "origin" al repositorio remoto principal, estableciendo así el puente entre tu equipo y plataformas como GitHub.

**Ver remotos configurados:**

Para listar las conexiones remotas definidas actualmente:
```bash
git remote -v
```

Este comando imprime tanto los alias como las direcciones URL de lectura y escritura vinculadas.

**Eliminar remoto:**

Para desvincular un repositorio remoto:
```bash
git remote remove origin
```

Esta acción elimina únicamente la referencia remota en tu configuración local.

**Cambiar URL del remoto:**
```bash
git remote set-url origin https://github.com/usuario/nuevo-repo.git
```

---

### 5.8 Sincronizar cambios (push/pull/fetch)

**Subir cambios (push):**

Para enviar tus commits locales hacia el servidor remoto:
```bash
git push origin nombre-rama
git push origin master
```

**Descargar y fusionar (pull):**

Para obtener las actualizaciones del servidor y combinarlas inmediatamente con tu rama local:
```bash
git pull origin nombre-rama
git pull  # Usa la rama configurada por defecto
```

En la práctica, `git pull` descarga las novedades de la rama remota asociada y ejecuta una fusión automática sobre tu espacio de trabajo.

**Solo descargar sin fusionar (fetch):**

Si prefieres bajar las actualizaciones remotas para revisarlas antes de integrarlas:
```bash
git fetch origin
git fetch  # Todas las ramas
```

Mediante `git fetch` se actualizan las referencias y commits del servidor en tu repositorio local sin alterar tus archivos ni tu rama activa.

**Diferencia:**
- `fetch`: Obtiene los datos del remoto, pero NO modifica tu código local
- `pull`: Obtiene los datos del remoto Y los integra en tu rama (equivale a fetch + merge)

**Opción force:**

El modificador `--force` permite imponer cambios sobrescribiendo estados previos:
- Aplicado a `push`, reemplaza el historial remoto con tu copia local
- Aplicado a `pull`, fuerza la sustitución de tus cambios locales por el contenido remoto
- Aplicado a `fetch`, obliga a sobrescribir las referencias locales del remoto con la información más reciente
```bash
git push --force  # ⚠️ Usar con precaución
```

---

### 5.9 Deshacer cambios

**Deshacer último commit (mantener cambios):**

Para anular el último commit registrado localmente conservando las modificaciones en tus archivos:
```bash
git reset --soft HEAD~1
```

Tus ediciones permanecerán intactas y listas en el área de preparación.

**Deshacer último commit (borrar cambios):**

Para revertir el último commit y descartar por completo cualquier modificación asociada en el código:
```bash
git reset --hard HEAD~1
```

**Deshacer varios commits:**
```bash
git reset --soft HEAD~3  # Últimos 3 commits
```

**Volver a un commit específico:**
```bash
git reset --hard abc1234  # Hash del commit
```

**Si el commit ya se ha subido al remoto:**

Puedes revertir el estado localmente con las instrucciones anteriores y posteriormente forzar la subida para reescribir el historial remoto:
```bash
git reset --hard abc1234
git push --force
```

⚠️ **Advertencia:** Esta operación altera el historial compartido y puede generar problemas a otros colaboradores que ya hubieran descargado esos commits; empléala con extrema cautela.

---

### 5.10 Etiquetas (tags)

**Crear etiqueta simple:**

Para asignar una marca ligera a un commit determinado sin adjuntar metadatos adicionales:
```bash
git tag nombre-etiqueta
git tag v1.0.0
```

**Crear etiqueta anotada (recomendado):**

Para generar una etiqueta completa que almacena autoría, fecha y un mensaje descriptivo:
```bash
git tag -a nombre-etiqueta -m "mensaje"
git tag -a v1.0.0 -m "Release version 1.0.0"
```

**Ver etiquetas:**

Para consultar el listado de etiquetas creadas en el proyecto:
```bash
git tag
```

**Subir etiquetas:**

Para publicar una o varias etiquetas en el repositorio remoto:
```bash
git push origin nombre-etiqueta
git push origin v1.0.0

# Subir todas las etiquetas existentes:
git push origin --tags
```

**Borrar etiquetas:**

Para eliminar una etiqueta de tu entorno local:
```bash
git tag -d nombre-etiqueta
git tag -d v1.0.0
```

Para suprimirla también del servidor remoto:
```bash
git push origin --delete nombre-etiqueta
git push origin --delete v1.0.0
```

---

### 5.11 Comandos avanzados

**Remover archivo del seguimiento de Git:**

La instrucción `git rm` suprime un fichero tanto del sistema de archivos local como del índice de Git, dejando lista su eliminación para el siguiente commit. De este modo, unifica el borrado físico con la preparación en staging (`git add`).

**Uso básico:**
```bash
git rm nombre_archivo              # Elimina un archivo del proyecto y lo marca para ser eliminado en el siguiente commit
git rm archivo1 archivo2           # Elimina varios archivos a la vez
git rm -r nombre_directorio        # Elimina un directorio completo y todo su contenido
```

**Opciones útiles:**

Si deseas que Git deje de rastrear un fichero sin eliminarlo físicamente de tu disco duro:
```bash
git rm --cached nombre_archivo     # Elimina el archivo del índice pero lo conserva en tu directorio de trabajo
```

Así el documento permanece en tu carpeta local, pero pasa a ser ignorado por el control de versiones.

Para obligar el borrado aunque existan modificaciones pendientes sin guardar:
```bash
git rm --force nombre_archivo      # Fuerza la eliminación
git rm -f nombre_archivo           # Forma corta
```

Empléalo con cuidado, ya que supone la pérdida irreversible de los cambios no confirmados.

**Borrar proyecto y/o seguimiento:**

Si necesitas eliminar el proyecto por completo, basta con localizar su carpeta desde el explorador de Windows y borrarla.

<!-- Captura sugerida: explorador de archivos de Windows mostrando la carpeta del proyecto -->

Por el contrario, si únicamente quieres desvincular el control de versiones conservando los archivos del proyecto, elimina el subdirectorio oculto `.git`.

**Nota:** Si no visualizas la carpeta `.git` en Windows 11, abre el explorador de archivos, accede al menú superior y selecciona Ver > Mostrar > Elementos ocultos.

---

## 6. Gestión de Repositorio - NetBeans

### 6.1 Inicializar o clonar repositorio

**Inicializar:**

Si cuentas con un desarrollo local y quieres integrarlo bajo control de versiones desde el IDE:

1. Carga el proyecto dentro de NetBeans
2. Navega al menú superior **Team** → **Git** → **Initialize Repository**
3. Verifica la ruta de la carpeta raíz del proyecto
4. NetBeans configurará automáticamente el entorno Git

<!-- Captura sugerida: menú Team > Git > Initialize Repository en NetBeans -->

Este asistente creará la carpeta oculta `.git` donde se registrará todo el historial de cambios.

**Clonar:**

Si deseas importar un repositorio alojado en GitHub hacia tu equipo mediante NetBeans:

1. Obtén el enlace URL del repositorio en GitHub
2. Abre NetBeans y dirígete a **Team** → **Git** → **Clone**
3. Introduce la URL copiada en el campo correspondiente
4. Define el directorio local donde se guardará la copia
5. Presiona **Next** y finaliza pulsando **Finish**
6. Acepta el cuadro de diálogo si deseas abrir el proyecto recién descargado

<!-- Captura sugerida: ventana de clonado de Git en NetBeans mostrando el campo de URL -->

---

### 6.2 Estado e historial

**Ver cambios:**

NetBeans identifica visualmente el estado de cada fichero mediante un código de colores en el árbol del proyecto:
- **Azul**: Archivos modificados
- **Verde**: Archivos nuevos
- **Gris**: Archivos ignorados (en `.gitignore`)
- **Rojo**: Archivos en conflicto

<!-- Captura sugerida: explorador de proyectos de NetBeans mostrando archivos con diferentes colores -->

Para inspeccionar las alteraciones concretas dentro de un fichero:
1. Haz clic derecho sobre el archivo deseado
2. Elige la opción **Git** → **Diff**
3. Se desplegará una comparativa en paralelo resaltando las líneas añadidas y borradas

<!-- Captura sugerida: ventana de diff en NetBeans mostrando cambios lado a lado -->

**Ver historial:**

Para consultar la cronología de commits realizados:
1. Accede al menú **Team** → **Git** → **Show History**
2. Alternativamente, haz clic derecho sobre la raíz del proyecto → **Git** → **Show History**
3. Se abrirá una pestaña detallando cada registro junto con su autor y fecha

<!-- Captura sugerida: ventana de historial de Git en NetBeans -->

---

### 6.3 Añadir cambios y hacer commit

**Añadir al staging:**

Por defecto, NetBeans incluye automáticamente todos los ficheros editados al preparar una confirmación, aunque permite filtrar qué elementos subir:

1. Dirígete a **Team** → **Git** → **Commit**
2. En el cuadro de diálogo emergente aparecerá el listado de archivos alterados
3. Activa o desactiva las casillas de verificación según los ficheros que desees incluir

<!-- Captura sugerida: ventana de commit en NetBeans mostrando la lista de archivos -->

**Hacer commit:**

1. Abre la ventana mediante **Team** → **Git** → **Commit**
2. Redacta la descripción en el recuadro **Commit Message** respetando las normas de estilo recomendadas
3. Si requieres añadir detalles adicionales, escríbelos en las líneas inferiores
4. Presiona el botón **Commit** para confirmar

<!-- Captura sugerida: ventana de commit en NetBeans con el campo de mensaje -->

**Nota:** Para estructurar un mensaje con cuerpo explicativo, redacta el titular en el primer renglón, deja una línea vacía de separación y desarrolla el resto del texto a continuación.

---

### 6.4 Trabajar con ramas

**Ver ramas:**

Para consultar el listado de bifurcaciones del proyecto:
1. Navega hacia **Team** → **Git** → **Branch/Tag** → **Manage Branches**
2. Se mostrará un panel con todas las ramas disponibles tanto en local como en remoto

<!-- Captura sugerida: ventana de gestión de ramas en NetBeans -->

**Crear rama:**

Para abrir una nueva línea de desarrollo:
1. Accede a **Team** → **Git** → **Branch/Tag** → **Create Branch**
2. Asigna un nombre identificativo a la nueva rama
3. Indica el punto de origen (rama o commit base)
4. Activa la casilla **Checkout Branch** si deseas situarte en ella automáticamente al crearla
5. Pulsa **Create**

<!-- Captura sugerida: ventana de creación de rama en NetBeans -->

**Cambiar de rama:**

Para saltar de una rama a otra:
1. Dirígete a **Team** → **Git** → **Branch/Tag** → **Switch to Branch**
2. Elige en el desplegable la rama de destino
3. Presiona **Switch**

<!-- Captura sugerida: ventana de cambio de rama en NetBeans -->

**Eliminar rama:**

Para borrar una rama existente:
1. Abre **Team** → **Git** → **Branch/Tag** → **Manage Branches**
2. Localiza la rama que deseas suprimir
3. Haz clic derecho sobre ella → **Delete Branch**
4. Acepta el aviso de confirmación

---

### 6.5 Fusionar ramas (merge)

**Merge básico:**

Para integrar los cambios de una rama secundaria dentro de tu rama activa:

1. Verifica que te encuentras posicionado en la rama que RECIBIRÁ las modificaciones (mediante **Switch to Branch**)
2. Abre **Team** → **Git** → **Branch/Tag** → **Merge Revision**
3. Escoge la rama origen que deseas incorporar
4. Haz clic en **Merge**

<!-- Captura sugerida: ventana de merge en NetBeans mostrando la selección de rama -->

Si no existen colisiones de código, NetBeans completará la fusión de forma automática.

**Nota sobre estrategias de merge:**

De manera predeterminada, NetBeans aplica fusiones de tipo *fast-forward* siempre que resulte viable. Si necesitas forzar la creación de un commit de fusión (`--no-ff`), conviene ejecutar la instrucción desde la consola:
```bash
git merge nombre-rama --no-ff -m "Merge branch 'nombre-rama'"
```

---

### 6.6 Gestionar conflictos

**Cuando hay conflicto:**

En caso de existir ediciones incompatibles entre ramas, el explorador de NetBeans resaltará en color rojo los archivos afectados.

**Para resolver conflictos:**

1. Haz clic derecho sobre el fichero marcado en rojo
2. Escoge **Git** → **Resolve Conflicts**
3. Se desplegará una interfaz visual dividida en tres columnas:
   - Panel izquierdo: tu versión
   - Panel derecho: versión de la otra rama
   - Panel central: resultado final

<!-- Captura sugerida: ventana de resolución de conflictos en NetBeans mostrando los tres paneles -->

4. Para solucionar cada discrepancia, puedes optar por:
   - Pulsar **Accept** (icono de flecha) en cualquiera de los laterales para incorporar ese bloque
   - Modificar directamente el código en el panel central
5. Tras solventar todas las diferencias, presiona **OK**
6. NetBeans marcará el archivo como resuelto y lo añadirá al staging
7. Realiza un commit final para cerrar el proceso de fusión

---

### 6.7 Conectar con remoto

**Añadir remoto:**

Para enlazar tu proyecto en NetBeans con un servidor remoto:

1. Selecciona **Team** → **Git** → **Remote** → **Push to Upstream**
2. Al no existir conexión previa, el asistente solicitará la dirección del repositorio remoto
3. Introduce la URL de GitHub (ejemplo: `https://github.com/usuario/repo.git`)
4. Facilita tus credenciales de acceso si el sistema las requiere
5. NetBeans guardará esta configuración asignándole automáticamente el alias "origin"

<!-- Captura sugerida: ventana de configuración de remoto en NetBeans -->

**Ver remotos:**

Para revisar las conexiones remotas asociadas al proyecto:
1. Navega hacia **Team** → **Git** → **Remote** → **Manage Remotes**
2. Se listarán todos los remotos configurados junto con sus direcciones URL

**Eliminar remoto:**

Para suprimir una conexión remota:
1. Accede a **Team** → **Git** → **Remote** → **Manage Remotes**
2. Marca el remoto que deseas desvincular
3. Presiona **Remove**

---

### 6.8 Sincronizar cambios

**Push (subir cambios):**

Para publicar tus commits locales en el servidor remoto:

1. Dirígete a **Team** → **Git** → **Remote** → **Push to Upstream**
2. El IDE enviará los registros pendientes de la rama activa
3. Si se trata de una rama recién creada en local, NetBeans pedirá confirmación para generarla también en el remoto

<!-- Captura sugerida: ventana de push en NetBeans -->

**Pull (descargar y fusionar):**

Para traer las actualizaciones del servidor e integrarlas en tu copia de trabajo:

1. Selecciona **Team** → **Git** → **Remote** → **Pull from Upstream**
2. NetBeans bajará los commits nuevos y los combinará con tu rama actual
3. En caso de surgir conflictos, el entorno te notificará para que los resuelvas manualmente

<!-- Captura sugerida: ventana de pull en NetBeans -->

**Fetch (solo descargar):**

Para obtener la información más reciente del servidor sin alterar tus archivos locales:

1. Haz clic en **Team** → **Git** → **Remote** → **Fetch from Upstream**
2. Se actualizarán únicamente las referencias remotas en segundo plano
3. Podrás inspeccionar las novedades y decidir el momento oportuno para fusionarlas

---

### 6.9 Deshacer cambios

**Deshacer cambios en un archivo (antes de commit):**

Para descartar las ediciones realizadas en un fichero y devolverlo al estado del último commit:

1. Haz clic derecho sobre el archivo alterado
2. Elige **Git** → **Revert Modifications**
3. Confirma la operación en el cuadro de diálogo

<!-- Captura sugerida: menú contextual de Git en NetBeans mostrando Revert Modifications -->

**Deshacer último commit:**

Dado que NetBeans carece de una herramienta visual específica para ejecutar `git reset`, resulta necesario recurrir a la terminal cuando se desea revertir commits ya confirmados:
```bash
git reset --soft HEAD~1  # Mantener cambios
git reset --hard HEAD~1  # Borrar cambios
```

---

### 6.10 Etiquetas (tags)

**Crear etiqueta:**

Para etiquetar un punto concreto del historial desde el IDE:

1. Navega hacia **Team** → **Git** → **Branch/Tag** → **Create Tag**
2. Introduce el identificador de la etiqueta (por ejemplo: `v1.0.0`)
3. Si lo deseas, añade una nota descriptiva
4. Presiona **Create**

<!-- Captura sugerida: ventana de creación de etiqueta en NetBeans -->

**Ver etiquetas:**

Para listar las etiquetas registradas en el repositorio:
1. Abre **Team** → **Git** → **Branch/Tag** → **Manage Branches**
2. Selecciona la pestaña **Tags**
3. Se desplegará el catálogo completo de etiquetas

**Subir etiquetas:**

Para enviar una etiqueta determinada hacia GitHub:
1. Accede a **Team** → **Git** → **Remote** → **Push to Upstream**
2. Despliega la sección **Advanced Options** dentro del asistente
3. Activa la casilla **Push Tags**
4. Finaliza pulsando **Push**

<!-- Captura sugerida: ventana de push en NetBeans con la opción de Push Tags -->

Si prefieres publicar todas las etiquetas simultáneamente, emplea la terminal:
```bash
git push origin --tags
```

**Borrar etiqueta:**

Para eliminar una etiqueta de tu copia local:
1. Dirígete a **Team** → **Git** → **Branch/Tag** → **Manage Branches**
2. Ve a la pestaña **Tags**
3. Haz clic derecho sobre la etiqueta deseada → **Delete Tag**

Para suprimirla también del servidor remoto, ejecuta desde consola:
```bash
git push origin --delete nombre-etiqueta
```

---

## 7. GitHub - Plataforma y Colaboración

### 7.1 ¿Qué es GitHub?

GitHub funciona como un servicio web diseñado para el alojamiento de proyectos gestionados con Git, ofreciendo herramientas clave como:
- Almacenamiento y administración centralizada de repositorios Git
- Trabajo colaborativo entre múltiples desarrolladores
- Revisión y auditoría de código mediante Pull Requests
- Planificación y seguimiento de tareas mediante Issues y Projects
- Automatización de flujos de trabajo con CI/CD (GitHub Actions)
- Creación de documentación técnica mediante wikis integradas
- Publicación y control de versiones mediante releases y tags

---

### 7.2 Crear un repositorio

Para dar de alta un nuevo repositorio en la plataforma:

1. Accede a https://github.com e inicia sesión
2. Pulsa sobre el símbolo `+` ubicado en la barra superior derecha
3. Elige **New repository**

<!-- Captura sugerida: menú desplegable mostrando la opción New repository -->

4. Completa los parámetros de configuración:
   - **Repository name:** Indica el nombre identificador del proyecto
   - **Description:** (opcional) Añade un breve resumen sobre su propósito
   - **Public / Private:** Define si será de acceso abierto o restringido
   - **Add a README file:** (opcional) Actívalo si deseas generar un documento inicial de presentación
   - **Add .gitignore:** (opcional) Escoge una plantilla predefinida acorde a tu lenguaje de programación
   - **Choose a license:** (opcional) Selecciona el tipo de licencia de distribución

<!-- Captura sugerida: formulario de creación de repositorio mostrando todas las opciones -->

5. Finaliza pulsando **Create repository**

Si creaste el repositorio completamente vacío (sin README), la plataforma te mostrará una guía rápida con comandos para:
- Iniciar un proyecto desde cero en tu terminal
- Vincular y subir un repositorio ya existente en tu equipo

**Opciones después de crear:**

Al tratarse de un espacio vacío, GitHub te facilitará la dirección URL necesaria para:
- **Opción A:** Clonar el repositorio en tu ordenador y comenzar el desarrollo
- **Opción B:** Enlazar un proyecto local previo con este servidor remoto

<!-- Captura sugerida: página de GitHub después de crear un repositorio vacío mostrando las instrucciones -->

---

### 7.3 Autenticación SSH

El protocolo SSH mediante pares de claves criptográficas permite autenticar tu equipo frente a GitHub de forma segura, evitando tener que introducir credenciales manualmente en cada operación de sincronización.

**Documentación oficial:**  
https://docs.github.com/es/authentication/connecting-to-github-with-ssh

**Pasos básicos:**

1. **Generar clave SSH:**

Abre tu terminal o Git Bash e introduce la siguiente orden:
```bash
ssh-keygen -t ed25519 -C "tu.email@ejemplo.com"
```

Presiona Enter para confirmar la ruta de guardado predeterminada y, si lo deseas, establece una frase de contraseña (*passphrase*) adicional.

2. **Copiar la clave pública:**
```bash
# En Windows (Git Bash):
cat ~/.ssh/id_ed25519.pub | clip

# En macOS:
pbcopy < ~/.ssh/id_ed25519.pub

# En Linux:
cat ~/.ssh/id_ed25519.pub
# Copia el contenido manualmente
```

3. **Añadir la clave a GitHub:**

- Accede a GitHub → **Settings** (dentro de tu perfil de usuario)
- En la columna izquierda, selecciona **SSH and GPG keys**
- Presiona el botón **New SSH key**
- Pega el contenido copiado dentro del recuadro **Key**
- Asigna un nombre identificativo en **Title** (ejemplo: "Mi portátil")
- Confirma pulsando **Add SSH key**

<!-- Captura sugerida: página de GitHub SSH keys mostrando el botón New SSH key -->

4. **Probar la conexión:**
```bash
ssh -T git@github.com
```

La consola responderá con un aviso de bienvenida similar a: `Hi usuario! You've successfully authenticated...`

5. **Usar URL SSH en repositorios:**

Desde este momento, emplea direcciones en formato SSH en lugar de HTTPS:
```bash
git remote set-url origin git@github.com:usuario/repo.git
```

O bien al descargar proyectos nuevos:
```bash
git clone git@github.com:usuario/repo.git
```

---

### 7.4 Releases y Tags

**¿Qué son?**

- **Tag:** Referencia estática asociada a un commit concreto que señala un hito relevante en el desarrollo (habitualmente una versión)
- **Release:** Publicación oficial vinculada a un tag que empaqueta el código fuente junto con notas de lanzamiento, documentación y binarios descargables

A través de los releases, cualquier usuario puede obtener el estado exacto del software en una versión determinada y consultar el registro de novedades incorporadas.

**Crear Release desde GitHub:**

1. Accede a la página principal de tu repositorio en GitHub
2. Localiza y pulsa sobre **Releases** en el panel lateral derecho

<!-- Captura sugerida: barra lateral de GitHub mostrando el enlace a Releases -->

3. Selecciona **Draft a new release**

<!-- Captura sugerida: página de Releases mostrando el botón Draft a new release -->

4. Rellena los datos del lanzamiento:
   - **Choose a tag:** Escoge una etiqueta ya existente o escribe una nueva para crearla al vuelo (por ejemplo: `v1.0.0`)
   - **Target:** Define la rama sobre la que se aplicará (habitualmente `master`)
   - **Release title:** Asigna un encabezado descriptivo (ejemplo: `v1.0.0 - Initial Release`)
   - **Description:** Redacta el listado de cambios (*changelog*) detallando las mejoras y correcciones respecto a entregas previas

Ejemplo de descripción:
```markdown
## Features
- Add user authentication
- Add dashboard page

## Bug Fixes
- Fix null pointer in login form

## Breaking Changes
- Remove support for Internet Explorer
```

   - **Attach binaries:** (opcional) Adjunta archivos compilados o comprimidos como .zip, .tar.gz o instaladores

5. Pulsa **Publish release** para hacerlo público

Tras su publicación, la entrega quedará visible en el apartado Releases, permitiendo a los visitantes:
- Consultar el historial de cambios
- Descargar el código fuente empaquetado de esa versión
- Obtener los archivos binarios adjuntos

<!-- Captura sugerida: página de Releases mostrando un release publicado con su información -->

---

### 7.5 Colaboración

#### 7.5.1 Añadir colaboradores

**Para repositorios públicos:**
- Cualquier usuario de la plataforma puede bifurcar (*fork*) el proyecto y proponer mejoras mediante Pull Requests
- Únicamente debes agregar colaboradores directos si deseas otorgarles permisos de escritura directa (*push*)

**Para repositorios privados:**

Para autorizar a otros usuarios a realizar cambios directos sobre el repositorio:

1. Entra en tu repositorio en GitHub
2. Selecciona la pestaña **Settings**

<!-- Captura sugerida: barra superior del repositorio mostrando el botón Settings -->

3. En el menú lateral izquierdo, entra en **Collaborators** o **Manage access**
4. Pulsa sobre **Add people**
5. Localiza al usuario introduciendo su alias de GitHub o correo electrónico
6. Envía la solicitud de invitación

<!-- Captura sugerida: página de Collaborators mostrando el botón Add people -->

7. El destinatario recibirá una notificación por correo y tendrá que aceptarla

En cuanto acepte, dispondrá de privilegios para:
- Clonar el proyecto en su equipo
- Generar nuevas ramas
- Subir commits directamente (*push*)
- Crear y gestionar Pull Requests

---

#### 7.5.2 Pull Requests

**¿Qué es un Pull Request?**

Un Pull Request (PR) constituye una petición formal para integrar las modificaciones de una rama dentro de otra, facilitando:
- La auditoría del código antes de su fusión definitiva
- La inserción de anotaciones y sugerencias línea por línea
- La solicitud de ajustes o correcciones
- El debate técnico sobre la solución implementada
- La validación o rechazo de los cambios propuestos

**Flujo de trabajo con Pull Requests:**

1. **Colaborador crea una rama y desarrolla:**
```bash
git checkout -b feature/nueva-funcionalidad
# Hacer cambios...
git add .
git commit -m "feat: add new feature"
git push origin feature/nueva-funcionalidad
```

2. **Abrir Pull Request en GitHub:**

- Accede al repositorio en GitHub
- Aparecerá un aviso destacado: **"feature/nueva-funcionalidad had recent pushes"** acompañado del botón **Compare & pull request**
- Presiona **Compare & pull request**

<!-- Captura sugerida: banner en GitHub mostrando el botón Compare & pull request -->

- Configura los detalles de la petición:
  - **Base:** Rama destino que absorberá los cambios (ejemplo: `master` o `develop`)
  - **Compare:** Rama origen que contiene las novedades (ejemplo: `feature/nueva-funcionalidad`)
  - **Title:** Encabezado breve y claro
  - **Description:** Resumen detallado de lo implementado
  - **Reviewers:** (opcional) Designa a los compañeros encargados de auditar el código
  - **Assignees:** (opcional) Indica quiénes son los responsables de la tarea
  - **Labels:** (opcional) Clasifica el PR mediante etiquetas temáticas

<!-- Captura sugerida: formulario de creación de Pull Request -->

- Pulsa **Create pull request**

3. **Revisión del código:**

Quienes revisan la propuesta pueden:
- Inspeccionar cada archivo modificado dentro de la pestaña **Files changed**
- Añadir observaciones sobre líneas de código concretas
- Publicar valoraciones generales
- Validar la propuesta o exigir modificaciones

<!-- Captura sugerida: pestaña Files changed mostrando la vista de diff con comentarios -->

Opciones de revisión:
- **Comment:** Publicar anotaciones sin emitir un veredicto formal
- **Approve:** Dar el visto bueno para su integración
- **Request changes:** Exigir correcciones antes de permitir la fusión

4. **Realizar cambios si es necesario:**

En caso de que se soliciten ajustes, el autor debe trabajar sobre su misma rama:
```bash
# Hacer las correcciones en la misma rama
git add .
git commit -m "fix: address review comments"
git push origin feature/nueva-funcionalidad
```

Al subir los commits, el Pull Request abierto se actualizará automáticamente con las correcciones.

5. **Fusionar el Pull Request:**

Tras recibir la aprobación correspondiente:
- Presiona **Merge pull request**
- Selecciona la modalidad de integración:
  - **Create a merge commit:** Genera un commit explícito de unión (recomendado)
  - **Squash and merge:** Agrupa todos los commits de la rama en uno único
  - **Rebase and merge:** Reaplica los commits de forma lineal uno tras otro
- Pulsa **Confirm merge**

<!-- Captura sugerida: botones de merge en el Pull Request -->

6. **Borrar rama (opcional):**

Una vez completada la fusión, GitHub habilitará un botón para eliminar la rama temporal; es aconsejable borrarla para mantener ordenado el repositorio.

---

#### 7.5.3 Protección de ramas

**¿Por qué proteger ramas?**

Establecer reglas de protección resulta fundamental para evitar:
- Subidas directas (*push*) sin control sobre ramas críticas (como `master`)
- Eliminaciones accidentales de ramas principales
- Integraciones de código sin auditoría previa

Asimismo, garantiza:
- Que toda modificación se canalice obligatoriamente a través de Pull Requests
- Que el código sea validado por otros miembros antes de fusionarse
- Que se superen las pruebas automatizadas (CI/CD) pertinentes

**Configurar protección de ramas:**

1. Entra en tu repositorio en GitHub
2. Accede a **Settings**
3. Selecciona **Branches** en el menú lateral izquierdo

<!-- Captura sugerida: menú lateral de Settings mostrando la opción Branches -->

4. Dentro del bloque **Branch protection rules**, pulsa **Add rule** o **Add branch protection rule**

<!-- Captura sugerida: sección Branch protection rules mostrando el botón Add rule -->

5. Define los parámetros de la regla:

   - **Branch name pattern:** Introduce `master` (o la denominación de tu rama principal)
   
   De este modo, las restricciones afectarán a toda rama que cumpla con dicho patrón.

   - **Opciones recomendadas:**
   
     ✅ **Require a pull request before merging**  
     Resulta imprescindible para forzar que todo cambio pase por un Pull Request.
     
     - ✅ **Require approvals:** Define el número mínimo de aprobaciones necesarias (1 o superior)
     
     ✅ **Require status checks to pass before merging** (si usas CI/CD)  
     Exige que las comprobaciones automáticas finalicen con éxito antes de habilitar la fusión.
     
     ✅ **Require linear history** (opcional, recomendado)  
     Preserva una cronología limpia evitando fusiones innecesarias.
     
     🗙 **Allow force pushes** → Dejar DESMARCADO  
     Impide que se reescriba el historial de la rama.
     
     🗙 **Allow deletions** → Dejar DESMARCADO  
     Bloquea cualquier intento de borrado accidental de la rama.
     
     🗙 **Do not allow bypassing the above settings** → Déjalo sin marcar si deseas permitir que los administradores omitan estas restricciones en emergencias, o actívalo para aplicarlas sin excepciones a todo el equipo.

<!-- Captura sugerida: opciones de protección de rama mostrando las casillas marcadas -->

6. Guarda la configuración pulsando **Create** o **Save changes**

**Flujo de trabajo con ramas protegidas:**

Con estas reglas activas, la dinámica de trabajo cambia:

1. Ningún colaborador podrá realizar *push* directamente sobre `master`
2. El procedimiento obligatorio será:
   - Crear una rama secundaria
   - Implementar los cambios en dicha rama
   - Subir la rama al servidor remoto
   - Iniciar un Pull Request
   - Aguardar la revisión y aprobación correspondiente
3. Únicamente tras la validación podrá un administrador integrar los cambios en `master`

**Ejemplo de flujo:**
```bash
# Colaborador crea rama
git checkout -b feature/login
# Desarrolla...
git add .
git commit -m "feat: add login form"
git push origin feature/login
# Abre Pull Request en GitHub
# Espera aprobación
# Administrador hace merge desde GitHub
```

Este mecanismo blinda la rama de producción frente a errores no revisados.

---

### 7.6 Borrar un repositorio

⚠️ **Advertencia:** Este procedimiento es definitivo e irreversible; una vez eliminado el repositorio, no podrá recuperarse.

**Pasos para borrar un repositorio:**

1. Accede al repositorio que deseas eliminar en GitHub
2. Entra en la pestaña **Settings**

<!-- Captura sugerida: barra superior del repositorio mostrando el botón Settings -->

3. Desplázate hasta el final de la página para localizar el bloque **Danger Zone**
4. Pulsa el botón **Delete this repository**

<!-- Captura sugerida: sección Danger Zone mostrando el botón Delete this repository -->

5. Se desplegará un aviso de seguridad; lee detenidamente las consecuencias.

<!-- Captura sugerida: primera ventana de confirmación de borrado -->

6. En el siguiente paso deberás teclear manualmente la ruta completa del proyecto: `usuario/nombre-repositorio`

<!-- Captura sugerida: ventana pidiendo escribir el nombre del repositorio -->

7. Presiona **I understand the consequences, delete this repository**

8. El sistema solicitará verificar tu identidad:
   - Si cuentas con autenticación en dos pasos (2FA), introduce el código temporal generado por tu aplicación (Google Authenticator, Authy, etc.)
   - En caso contrario, escribe tu contraseña habitual de GitHub

<!-- Captura sugerida: ventana de autenticación solicitando código 2FA o contraseña -->

9. Superada la verificación, el proyecto será eliminado de forma permanente

10. Volverás automáticamente a la portada de GitHub con un mensaje confirmando el borrado

<!-- Captura sugerida: mensaje de confirmación de borrado en la página principal -->

**Nota:** Las copias locales que pudieras tener almacenadas en tu disco duro NO se eliminan con este proceso y seguirán disponibles en tu equipo hasta que las borres manualmente.

---

## 8. Flujos de Trabajo Completos

### 8.1 Proyecto nuevo (local → GitHub)

**Escenario:** Dispones de un desarrollo en tu ordenador y deseas publicarlo en GitHub.

**Pasos:**

1. **Inicializar Git en el proyecto:**

Sitúate en el directorio raíz del proyecto desde la terminal y ejecuta:
```bash
git init
```

2. **Crear archivo .gitignore (si es necesario):**

Genera un fichero `.gitignore` en la carpeta principal especificando los archivos o directorios que deben omitirse.

3. **Hacer el primer commit:**
```bash
git add .
git commit -m "feat: initial commit"
```

4. **Crear repositorio en GitHub:**

Accede a GitHub y genera un repositorio nuevo (consulta la [sección 7.2](#72-crear-un-repositorio)), asegurándote de NO marcar las casillas "Add a README file" ni ".gitignore" para evitar conflictos con tus archivos locales.

5. **Conectar con el remoto:**

Obtén la dirección URL del repositorio recién creado y vincúlalo mediante:
```bash
git remote add origin https://github.com/usuario/nombre-repo.git
```

O bien empleando la ruta SSH:
```bash
git remote add origin git@github.com:usuario/nombre-repo.git
```

6. **Subir el código:**
```bash
git push -u origin master
```

El parámetro `-u` vincula `origin master` como rama remota predeterminada, permitiendo que en adelante baste con ejecutar `git push`.

7. **Verificar en GitHub:**

Recarga la web de tu repositorio en GitHub para comprobar que toda la estructura de archivos se ha subido correctamente.

---

### 8.2 Proyecto existente (GitHub → local)

**Escenario:** Necesitas descargar en tu equipo un proyecto ya alojado en GitHub para comenzar a trabajar en él.

**Pasos:**

1. **Copiar URL del repositorio:**

Abre el proyecto en GitHub y copia su enlace de clonación (en formato HTTPS o SSH).

2. **Clonar el repositorio:**

Desde la terminal, ubícate en la carpeta donde desees alojar el proyecto y lanza:
```bash
git clone https://github.com/usuario/nombre-repo.git
```

O utilizando SSH:
```bash
git clone git@github.com:usuario/nombre-repo.git
```

Si quieres asignarle un nombre de carpeta diferente al original, añádelo al final:
```bash
git clone https://github.com/usuario/nombre-repo.git mi-proyecto
```

3. **Entrar en la carpeta del proyecto:**
```bash
cd nombre-repo
```

4. **Verificar el estado:**
```bash
git status
```

5. **Listo para trabajar:**

El entorno ya está operativo; si vas a iniciar una línea de desarrollo propia, crea una rama nueva:
```bash
git checkout -b develop
```

En caso de que la rama `develop` ya exista en el servidor, simplemente cámbiate a ella:
```bash
git checkout develop
```

---

### 8.3 Desarrollo con ramas

**Escenario:** Deseas implementar una nueva característica manteniendo aislada e intacta la rama principal.

**Flujo recomendado:**

**Estructura de ramas:**
- `master`: Código en producción (estable)
- `develop` o `developer`: Desarrollo activo
- `feature/nombre`: Ramas para funcionalidades específicas

**Pasos:**

1. **Crear rama de desarrollo (si no existe):**
```bash
git checkout -b develop
git push origin develop
```

2. **Para cada nueva funcionalidad:**

Sitúate en `develop` y asegúrate de tener su última versión:
```bash
git checkout develop
git pull origin develop
```

Genera una rama específica para la nueva tarea:
```bash
git checkout -b feature/login
```

3. **Desarrollar la funcionalidad:**
```bash
# Hacer cambios en el código...
git add .
git commit -m "feat(auth): add login form"

# Más cambios...
git add .
git commit -m "feat(auth): add validation"
```

4. **Subir la rama:**
```bash
git push origin feature/login
```

5. **Abrir Pull Request en GitHub:**

Dirígete a GitHub y crea un Pull Request apuntando desde `feature/login` hacia `develop` (consulta la [sección 7.5.2](#752-pull-requests)).

6. **Después de la aprobación, fusionar en develop:**
```bash
git checkout develop
git pull origin develop  # Asegurarse de tener los últimos cambios
git merge feature/login --no-ff -m "Merge feature/login into develop"
git push origin develop
```

7. **Borrar la rama feature (opcional):**
```bash
git branch -d feature/login
git push origin --delete feature/login
```

8. **Cuando esté listo para producción:**

Integra los avances de `develop` sobre `master`:
```bash
# Fusionar develop → master (con commit de merge)
git checkout master
git pull origin master
git merge develop --no-ff -m "Release v1.1.0"
git push origin master

# Fusionar master → develop (fast-forward para mantener sincronización)
git checkout develop
git merge master --ff
git push origin develop
```

Mediante esta estrategia, ambas ramas quedan alineadas al mismo nivel, conservando en `master` únicamente los hitos de cada versión y manteniendo en `develop` el detalle completo del desarrollo.

---

### 8.4 Preparar una release

**Escenario:** Has concluido el ciclo de desarrollo de una versión y quieres publicarla formalmente.

**Pasos:**

1. **Asegurarse de que master está actualizado:**
```bash
git checkout master
git pull origin master
```

2. **Crear tag anotado:**
```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

3. **Subir el tag:**
```bash
git push origin v1.0.0
```

O bien envía todas las etiquetas acumuladas:
```bash
git push origin --tags
```

4. **Crear Release en GitHub:**

Accede a GitHub y genera la publicación oficial vinculada a dicha etiqueta (consulta la [sección 7.4](#74-releases-y-tags)):

- Navega hasta **Releases** → **Draft a new release**
- Elige la etiqueta `v1.0.0`
- Define el título: `v1.0.0 - Initial Release`
- Detalla el listado de cambios (*changelog*) en el cuerpo descriptivo
- Pulsa para publicar el release

5. **Actualizar develop con los cambios de master:**
```bash
git checkout develop
git merge master --ff
git push origin develop
```

Con este paso garantizas que `develop` quede perfectamente sincronizada con `master` tras el lanzamiento.

