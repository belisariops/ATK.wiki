## Introducción

Este proyecto usa Box2D con LibGDX, el cual viene dentro de Gradle.

## Dependencias

* Git
* Android SDK
* Java SE 8

## Instrucciones de instalación de dependencias

Para instalar el proyecto se requiere tener Android SDK (https://developer.android.com/studio/index.html#downloads).

Al descargarlo, se requiere seleccionar

Android SDK Build-tools Rev. 23.0.1
Android 6.0 (API 23) > SDK Platform
Finalmente, se requiere crear un archivo `local.properties` en la carpeta `root` del proyecto, con el siguiente contenido: `sdk.dir=/opt/android-sdk`

*Nota:* Cambiar `/opt/android-sdk/` por el lugar donde fue instalado Android SDK.

## Clone del proyecto

1. Crear una carpeta donde se hará el desarrollo del proyecto.
2. En consola, ir hacia la carpeta creada.
3. Ejecutar el comando: `git init`
4. Ejecutar el comando: `git remote add origin https://github.com/belisariops/ATK`
5. Ejecutar el comando: `git pull origin master`

## Importación del proyecto (Eclipse IDE)

En el Workspace elegido, importar el proyecto como Gradle Project. El proceso es (casi) automático, por lo que solo hay que hacer Next hasta que Eclipse descargue los JAR de Gradle.

## Configuración del proyecto (Eclipse IDE)

Para poder correr DesktopLauncher.java donde aparece el main del proyecto, se debe ir a Run > Run Configurations, y en la sección Arguments hay que poner un Working Directory distinto, para este caso, `$ROOT_DE_ATK/android/assets`.
