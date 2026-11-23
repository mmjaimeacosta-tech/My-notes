---
tags:
  - git
  - java-bootcamp
status: mapeado
---
### Apuntes del día

```dataview
LIST
FROM ""
WHERE contains(file.tags, "git") AND
	contains(file.tags, "daily_note")
SORT file.mtime DESC
```
## ¿Qué es un sistema de control de versiones?

Programa que rastrea los cambios en una colección de archivos, permite acceder al historial de versiones fácilmente y que otros colaboren en el proyecto.
- ver todos los cambios
- incluir mensaje con cada cambio
- recuperar versiones anteriores
- crear ramas donde se puedan hacer cambios experimentales para fusionar a la rama principal despues
- etiquetar version
==🟢***Git*** es un VCS rápido, versátil, altamente escalable, gratuito y de código abierto, es ***distribuido*** lo que significa que el historial se almacena de manera local y sincronizarlos despues cuando haya una conexión a internet.

## Terminología Git

- ==🔵Árbol de trabajo==: conjunto de directorios y archivos anidados que contienen el proyecto que se esta trabajando.
- ==🔵Repo==: almacén de datos, contenido en el directorio .git, donde se mantiene el historial y metadatos del proyecto.
- ==🔵Hash==: Número producido por una función Hash (huella digital) que representa el contenido de un archivo u otro objeto como un número fijo de dígitos. Es una forma con la que Git identifica si un archivo realmente tiene cambios.
- ==🔵Objeto==: Un repo de Git contiene cuatro tipos de objetos:
	- ==🟡blob==: archivo ordinario
	- ==🟡árbol==: directorio; nombres, hashes y permisos
	- ==🟡confirmación==: versión especifica del árbol de trabajo
	- ==🟡etiqueta==: metadatos.
- ==🔵Commit==: crear un objeto de confirmación. Significa que estas comprometiendo los cambios que has realizado para que otros eventualmente los vean.
- ==🔵Branch==: es un apuntador móvil hacia una confirmación de cambios especifica (commit). La rama más reciente se llama *head*, la rama predeterminada es *main ó master*, el jefe de la rama actual se llama *HEAD*, las ramas permiten fusionar los cambios después.
- ==🔵Remote==: un control remoto es una referencia con nombre a otro repo de Git. Cuando clonas un repo Git crea un control remoto llamado *origin* que apunta al repo clonado.
- ==🔵Comandos, subcomandos y opciones ==: Las operaciones de Git funcionan con comandos, como `git push` o `git pull`:
	- `git` es el comando
	- `push`, `pull` son subcomandos.
	Los comandos frecuentemente van acompañados de *opciones* que usan (-) o (--), por ejemplo, `git reset --hard`

## Git y GitHub

- ==🟣Git==: Sistema de Control de Versiones Distribuido
- ==🟣GitHub==: Plataforma en la nube que utiliza Git como tecnología principal, actúa como el repositorio remoto en trabajos colaborativos.

## Flujo de trabajo de Git

==🟡Involucra 3 áreas principales==:
- **==🔵Working directory==**: archivos del proyecto donde se están realizando cambios.
- **==🔵Staging area (index)==**: un área de preparación para agrupar los cambios que desea guardar.
- **==🔵Repository==**: los registros permanentes del historial de desarrollo del proyecto.

![[Pasted image 20261110235003.png]]

# Comandos

- `git --version`: versión instalada
- `git --help`: documentación de ayuda
## Identidad en Git

- `git config --global user.name "name"`: configura nombre de usuario
- `git config --global user.email "max@example.com"`: establece correo para Git y GitHub
- `git config --global --list`: lista de configuración de Git

## Operaciones más comunes

1. `git init`: inicia un nuevo repo para habilitar el control de versiones.
2. `git add`: agrupar los cambios relacionados en *staging area*, en preparación para "comprometerlos" con la historia.
	1. `git add .`: añade todos los archivos del directorio a *staging area*
3. `git commit -m`: guarda ó *commited* los cambios en *staging area* del historial del proyecto, agregando una descripción breve de los cambios realizados.
4. `git status`: estado actual del directorio de trabajo y *staging area*
5. `git checkout`: cambia directorio de trabajo a una versión diferente del historial del repo.

## Git en VS code

![[Pasted image 20261111001002.png]] ![[Pasted image 20261111001459.png]] ![[Pasted image 20261111001528.png]]
en la extensión aparecerán todos los cambios pendientes, con el boton `+` se añade a *staged* y al ingresar el mensaje y presionar el botón de *confirmación* se ejecuta el `git commit -m`

## Explorando el historial de Git

Git mantiene un ==🟡historial completo== del proyecto a través de ==🟡confirmaciones==, cada confirmación contiene:
- **==🔵ID de hash único==**: un identificador único para hacer referencia a el fácilmente en le historial.
- **==🔵Confirmación principal==**: referencia a la confirmación anterior, creando una cadena.
- **==🟡Información del autor==**: quién realizo los cambios.
- **==🟡Marca de tiempo==**: cuándo se aplicaron los cambios.
- **==🟡Mensaje de confirmación==**: descripción de los cambios incluidos en esa conformación.

`HEAD`: etiqueta especial que indica su ==🔵posición actual== en el historial del proyecto.
![[Pasted image 20261111003553.png]]

## Comandos importantes para ver el historial

- `git log`: mostrar una historia detallada del proyecto.
	- `git log --all`: muestra todos los logs
	- `git log --oneline`: muestra una confirmación por línea, pero con menos detalles.
	- `git log --graph`: muestra un diagrama visual.
- `git checkout <commit ID>`: mover a un punto diferente en el historial, (modifica archivos en tu directorio de trabajo).
	- `git checkout main`: regresa al ultimo *commit* en *main*.

## Comparación de cambios

Git utiliza símbolos u colores para mostrar los cambios
- ==🟢+ en verde indica las líneas que se agregarón==
- ==🔴- en rojo las líneas eliminadas==
- Nota: comandos para cambiar de colores:
	- `git config --global color.diff.old yellow
	- `git config --global color.diff.new blue`

## Comandos importantes para la comparación de cambios

- `git diff`: muestra diferencias entre estados de desarrollo.
	- `git diff --staged`: diferencias entre área de preparación y commit previo
	- `git diff HEAD-1`: diferencias entre la confirmación actual y la confirmación anterior

## Branches

Las ramas (==🟡Branches==) en Git son como etiquetas a commits especificos, esto ==🟡permite trabajar en una versión dependiente sin influir en la original.==
### Conceptos clave

- ==🔵Main Branch==: versión funcional confiable y la primera rama.
- ==🔵Feature Branch==: un espacio aislado y seguro para desarrollar sin afectar la versión confiable.
- ==🔵Merging==: Combinación de cambios de diferentes ramas.

### ¿Cómo se combinan las ramas?

- **Fast-forward merge**: mueva los nuevos commits de la rama secundara a la rama principal.
	- ![[Pasted image 20261116155951.png|250]]
- **Merge commit**: aplica los cambios como una única confirmación nueva en la rama principal. Deja la rama secundaría en la red para trazabilidad.
	- ![[Pasted image 20261116162057.png|252]]
- **Squash merge**: combina múltiples _commits_ (confirmaciones) de una rama de desarrollo en un **único commit** al momento de integrarlos a la rama principal
	- ![[Pasted image 20261117231409.png|270]]


### Comandos mas importantes

- `git branch my-new-feature`: Iniciar una branch desde la branch actual.
- `git checkout my-new-feature`: Cambie su directorio de trabajo a una versión diferente del historial del repo.
- `git merge`: Aplicar los commits de una branch a otra branch. ==(Deafault: Fast Foward merge)==
	- `git merge --no-ff <branch>`: Este comando fusiona la rama especificada en la rama actual, pero siempre genera una confirmación de fusión (incluso si se trata de una fusión con avance rápido). Esto resulta útil para documentar todas las fusiones que tienen lugar en tu repositorio.
- `git switch`: Simplifica la gestión de remas. Cambie a una branch especifica. El árbol de trabajo y el índice son actualizado para que coincida con la branch. Todos los nuevo commits se agregaran a esta branch.

### commit to a branch VS code

![[Pasted image 20261122142904.png|505]]
![[Pasted image 20261122152355.png|507]]
![[Pasted image 20261122152426.png|523]]

## Paginas Wiki en GitHub

Son paginas en los repos publicos que permiten documentar un proyecto de manera eficiente.
## Colaboración

### Flujo de trabajo típico
1. Copie un repositorio a su maquina local (`git clone <url>`)
2. Crea ramas y desarrolla nuevas funciones
3. Publique sus cambios en un repositorio remoto, en un lugar donde los demas puedan acceder (pushing)
4. Otros desarrolladores deciden si le gustan tus cambios. Si es así, se fusionan al proyecto (pulling)
5. Además, puedes pedir de forma proactiva a otro desarrollador que integre tus cambios en su copia  (pull request)

![[Pasted image 20261122180034.png|897]]

## Issues

GitHub issues se utiliza para dar seguimiento de ideas, comentarios, tareas o errores. Los issues se pueden crear de varias maneras:
- Desde un repositorio
- Un elemento en una lista de tareas
- Un comentario en un problema o pull request
- una línea de código específica
- Una consulta de URL

### Creando un issue desde un repo

![[Pasted image 20261122223016.png|727]]
![[Pasted image 20261122223121.png|732]]
- Agregar datos de issue
- Utilice etiquetas, menciones y reacciones para gestionar la colaboración.

## Discusiones

Las discusiones están diseñadas para conversaciones que no están necesariamente vinculadas al código—, como preguntas y respuestas, ideas o comentarios generales.

### Habilitar discusiones en repo

![[Pasted image 20261122223356.png|468]]

![[Pasted image 20261122223404.png]]

- Se pueden seleccionar distintas categorias de discusiones
