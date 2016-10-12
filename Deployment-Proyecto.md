## Introducción

Este proyecto usa Box2D con LibGDX, el cual viene dentro de Gradle.

## Dependencias

* Git
* Android SDK
* Java SE 8

## Instrucciones de instalación de dependencias

Para instalar el proyecto se requiere tener Android SDK (https://developer.android.com/studio/index.html#downloads).

Al descargarlo, se requiere seleccionar

* Android SDK Build-tools Rev. 23.0.1
* Android 6.0 (API 23) > SDK Platform

*Nota:* Desactivar todos los demás.

## Descarga del proyecto

1. Crear una carpeta donde se hará el desarrollo del proyecto.
2. En consola, ir hacia la carpeta creada.
3. Ejecutar el comando: `git init`
4. Ejecutar el comando: `git remote add origin https://github.com/belisariops/ATK`
5. Ejecutar el comando: `git pull origin master`

## Configuración del proyecto (Eclipse IDE)

Antes de intentar correr el proyecto, se requiere crear un archivo `local.properties` en la carpeta `root` que tendrá el proyecto, con el siguiente contenido: `sdk.dir=/opt/android-sdk`

*Nota:* Cambiar `/opt/android-sdk/` por el lugar donde fue instalado Android SDK.

## Importación del proyecto (Eclipse IDE)

1. En el Workspace elegido, importar el proyecto como Gradle Project.
2. Hacer `Next` a la pantalla de bienvenida, y escribir el *root* del proyecto. 

Ej.: Project root directory = `/home/user/workspace/ATK`

3. Hacer `Next` > `Next` hasta que Gradle descargue los paquetes y habilite el botón de `Finish`.
4. Hacer click en `Finish`.

## Ejecución del proyecto (Eclipse IDE)

1. En el sub-proyecto `ATK-Desktop` ir a `src` > `cl.makinolas.atk.desktop` > `DesktopLauncher.java`.
2. Intentar correrlo con `Click Derecho` > `Run as` > `Java Application` (va a fallar, pero creará un Launcher)
3. Volver a hacer `Click Derecho` > `Run as` , pero aquí ingresar a `Run Configurations`.
4. En el `DesktopLauncher` creado, en la sección Arguments hay que poner un Working Directory distinto, para este caso, `$ROOT_DE_ATK/android/assets`.
