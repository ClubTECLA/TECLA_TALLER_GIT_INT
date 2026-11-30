# Guía visual de Markdown

Markdown es una forma sencilla de dar formato a texto. En GitHub se usa, por ejemplo, en archivos `.md`, como `README.md`, y en comentarios de Pull Requests.

En cada ejemplo se muestra primero la sintaxis y luego cómo se ve al aplicarla.

## 1. Encabezados

Se escribe de uno a seis símbolos `#`, seguidos de un espacio. Cuantos más símbolos, menor es el nivel del encabezado.

```md
# Título principal
## Sección
### Subsección
#### Apartado
```

Así se ven:

# Título principal de ejemplo

## Sección de ejemplo

### Subsección de ejemplo

#### Apartado de ejemplo

## 2. Párrafos y saltos de línea

Para separar párrafos, se deja una línea en blanco entre ellos.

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

En un enlace, el texto visible va entre corchetes y la dirección entre paréntesis.

```md
[Documentación de GitHub](https://docs.github.com/es)
```

[Documentación de GitHub](https://docs.github.com/es)

Para agregar una imagen se escribe una descripción entre corchetes y la ruta o dirección de la imagen entre paréntesis. El signo `!` indica que se trata de una imagen.

```md
![Descripción de la imagen](imagenes/ejemplo.png)
```

La descripción ayuda a explicar la imagen y es útil para lectores de pantalla.

## 6. Código

Para mostrar un comando o fragmento de código dentro de una oración, se usan comillas invertidas:

```md
Usar `git status` para revisar los cambios.
```

Usar `git status` para revisar los cambios.

Para mostrar varias líneas, se usan tres comillas invertidas antes y después del bloque. Se puede indicar el lenguaje para resaltar la sintaxis:

````md
```bash
git status
git add README.md
git commit -m "docs: actualiza el README"
```