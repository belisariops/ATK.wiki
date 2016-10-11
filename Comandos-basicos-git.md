
# Como crear una nueva branch

Primero verificar que en la rama actual no existan cambios git status, si los hay commitear los cambios. En caso de no haber cambios verificar estar en la branch en la cual se quiere hacer una branch y usar git checkout -b nombredelanuevabranch

Por ejemplo, si ejecutas en master git checkout -b hola, se creará una nueva branch llamada hola la cual es rama de master.



#Como subir tus cambios a github

Primero verificar si existen cambios con git status, sigue con el siguiente comando git add -A esto agrega todos los cambios, si quieres agregar un cambio especifico y no los otros se usa git add rutadelarchivo.

Una vez que se agregaron los cambios se usará git commit -m "mensaje del commit", una vez ejecutada ese comando se usará git push origin nombrebranchactual para subir los cambios a github.

#Como unir cambios de una branch local a master

##Caso fácil

Si es que lo permite usar la herramienta de la página de github para unir cambios a master.

##Caso difícil

Si no lo permite debes seguir los siguientes pasos. Primero verificar con git status si no existen cambios. Posteriormente moverse a la rama a la cual se quieren subir los cambios por ejemplo git checkout master, una vez en ella actualizar la rama para ver si otras personas subieron cambios git pull origin master.

Una vez que la rama este actualiazada sigue usar git pull origin nombredelabranchquequieresmoverloscambios, en este caso pueden haber conflictos estos deben ser revisados a mano en el código que automaticamente te agrega github. Una vez revisados los cambios, volver al paso para subir los cambios. Una vez que se commiteen los cambios que se quedarán son los establecidos en el código del que esta mergeando. Una vez completado el push los cambios estarán en github.

Recuerden que actualizen con git pull origin master la branch que fue mergeada.