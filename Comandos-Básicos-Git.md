# Cómo insertar tu nombre en tu espacio de trabajo Git

Usando la consola debes ir a `$ATK` y verificar si está o no tu nombre puesto con el comando `git config --global user.name`. Si no devuelve nada, es porque no está, y debes hacer el comando

`git config --global user.name "usuario_de_github"`

*Nota:* Cambia "usuario_de_github" por tu usuario, obviamente.

# Cómo insertar tu e-mail en tu espacio de trabajo Git

Usando la consola debes ir a `$ATK` y verificar si está o no tu e-mail puesto con el comando `git config --global user.email`. Si no devuelve nada, es porque no está, y debes hacer el comando

`git config --global user.name "usuario@email.com"`

*Nota:* Cambia "usuario@email.com" por el e-mail **principal** de GitHub.

# Cómo crear una nueva branch

Primero verifica que en la rama actual no existan cambios, usando el comando `git status`.
Si los hay, commitea los cambios. 

En caso de no haber cambios, verifica si estás en la *branch* a partir de la cual quieres crear otra, y usar `git checkout -b nombre_de_la_nueva_branch`.

Ej.: Si ejecutas en la rama *master* el comando `git checkout -b hola`, se creará una nueva *branch* llamada *hola* la cual es rama de *master*.

# Cómo subir tus cambios a GitHub

Primero verifica si existen cambios con el comando `git status`, sigue con el comando `git add -A`. (Esto agrega todos los cambios. Si quieres agregar un cambio específico y no los otros, usa `git add rutadelarchivo`).

Una vez que se agregaron los cambios, usa el comando `git commit -m "mensaje del commit"`.

Finalmente, para subir "físicamente" los cambios, usa el comando `git push origin nombrebranchactual`.

# Cómo unir cambios de una *branch* local a *master*

## Caso fácil

Si es que lo permite, usar la herramienta de la página de GitHub para unir cambios a *master*.

## Caso difícil

Si no lo permite debes seguir los siguientes pasos. 

Primero, verificar con `git status` si no existen cambios. Después, moverse a la rama a la cual se quieren subir los cambios (por ejemplo, `git checkout master`). Una vez en ella, actualizar la rama para ver si otras personas subieron cambios con `git pull origin master`.

Una vez que la rama este actualizada, usa `git pull origin nombredelabranchquequieresmoverloscambios`. 

*Nota:* En este caso pueden haber conflictos, los cuales deben ser revisados a mano en el código que automaticamente te agrega GitHub. 

Una vez revisados los cambios, volver al paso para subir los cambios. Una vez que se commiteen, los cambios que se quedarán son los establecidos en el código del que esta mergeando. Una vez completado el *push* los cambios estarán en GitHub.

Recuerden actualizar con `git pull origin master` la *branch* que fue mergeada.
