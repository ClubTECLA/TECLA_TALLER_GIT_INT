# Guía visual de Markdown

Markdown permite dar formato a texto sin escribir código complejo. Se usa en GitHub en archivos como `README.md`, en comentarios y en Pull Requests.

En cada apartado se muestra la sintaxis y, debajo, el resultado que produce.

## 1. Encabezados

Se escribe de uno a seis símbolos `#`, seguidos de un espacio. Cuantos más símbolos se usan, menor es el nivel del encabezado.

```md
# Encabezado de nivel 1
## Encabezado de nivel 2
### Encabezado de nivel 3
#### Encabezado de nivel 4
##### Encabezado de nivel 5
###### Encabezado de nivel 6
```

Así se ven:

# Encabezado de nivel 1

## Encabezado de nivel 2

### Encabezado de nivel 3

#### Encabezado de nivel 4

##### Encabezado de nivel 5

###### Encabezado de nivel 6

## 2. Párrafos y saltos de línea

Para separar párrafos, se deja una línea en blanco.

```md
Este es el primer párrafo.

Este es el segundo párrafo.
```

Este es el primer párrafo.

Este es el segundo párrafo.

## 3. Formato de texto

```md
**Texto en negrita**

*Texto en cursiva*

~~Texto tachado~~

***Texto en negrita y cursiva***
```

**Texto en negrita**

*Texto en cursiva*

~~Texto tachado~~

***Texto en negrita y cursiva***

## 4. Listas

### Lista con viñetas

Se usa un guion, un asterisco o un signo más al inicio de cada elemento.

```md
- Primer elemento
- Segundo elemento
  - Elemento anidado
```

- Primer elemento
- Segundo elemento
  - Elemento anidado

### Lista numerada

```md
1. Primer paso
2. Segundo paso
3. Tercer paso
```

1. Primer paso
2. Segundo paso
3. Tercer paso

### Lista de tareas

```md
- [x] Tarea completada
- [ ] Tarea pendiente
```

- [x] Tarea completada
- [ ] Tarea pendiente

## 5. Enlaces e imágenes

Para crear un enlace, el texto visible va entre corchetes y la dirección entre paréntesis.

```md
[Documentación de GitHub](https://docs.github.com/es)
```

[Documentación de GitHub](https://docs.github.com/es)

Para mostrar una imagen, se agrega `!` antes del texto alternativo. La ruta debe indicar dónde está guardada la imagen.

```md
![Descripción de la imagen](imagenes/ejemplo.png)
```

La descripción explica la imagen y ayuda a quienes usan lectores de pantalla. Hay que reemplazar la ruta de ejemplo por la ubicación real del archivo.

## 6. Código

Para mostrar un comando dentro de una oración, se usan comillas invertidas:

```md
Usar `git status` para revisar los cambios.
```

Usar `git status` para revisar los cambios.

Para mostrar varias líneas, se usan tres comillas invertidas al inicio y al final. Se puede escribir el nombre del lenguaje después de las primeras tres comillas para resaltar su sintaxis.

````md
```bash
git status
git add README.md
git commit -m "docs: actualiza el README"
```
````

Así se ve:

```bash
git status
git add README.md
git commit -m "docs: actualiza el README"
```

## 7. Citas

El símbolo `>` al inicio de una línea crea una cita.

```md
> Revisar los cambios antes de publicarlos.
```

> Revisar los cambios antes de publicarlos.

## 8. Tablas

Las barras verticales separan las columnas. La fila con guiones separa los encabezados del contenido.

```md
| Comando | Para qué sirve |
|---|---|
| `git status` | Muestra el estado de los archivos |
| `git add` | Prepara archivos para el próximo commit |
```

| Comando | Para qué sirve |
|---|---|
| `git status` | Muestra el estado de los archivos |
| `git add` | Prepara archivos para el próximo commit |

## 9. Línea divisoria

Tres guiones en una línea separada crean una división visual.

```md
---
```

---

## 10. Mostrar caracteres especiales

Para mostrar literalmente un carácter que Markdown interpreta como formato, se puede escribir una barra invertida antes.

```md
\*Esto no se muestra en cursiva\*
```

\*Esto no se muestra en cursiva\*

## Ejemplo de README

El archivo `README.md` presenta el proyecto y ayuda a quienes visitan el repositorio a entender de qué trata y cómo empezar.

# Taller de Git y GitHub

Guía breve y ejercicios para practicar el trabajo colaborativo con Git y GitHub.

## Objetivo

Aprender a guardar cambios, trabajar con ramas y proponer modificaciones mediante Pull Requests.

## Contenido

- Conceptos básicos de Git y GitHub
- Comandos básicos
- Ramas, push y Pull Requests
- Ejercicios de práctica

## Requisitos

- Una cuenta de GitHub
- Git instalado para seguir los ejemplos de terminal
- GitHub Desktop es opcional

## Cómo empezar

1. Clonar o descargar este repositorio.
2. Abrir la carpeta del proyecto.
3. Seguir las instrucciones del taller.

## Recursos

- [Documentación de GitHub](https://docs.github.com/es)
- [Libro Pro Git en español](https://git-scm.com/book/es/v2)

## Más información

- [Sintaxis básica de Markdown en GitHub](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Acerca de los README](https://docs.github.com/es/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
