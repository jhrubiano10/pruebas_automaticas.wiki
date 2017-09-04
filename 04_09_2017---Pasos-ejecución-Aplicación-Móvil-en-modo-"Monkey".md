# Pasos ejecución móvil en modo Monkey

Para la ejecución de la aplicación móvil en modo "Monkey" se ha llevado a cabo los siguientes pasos:

1. Instalación de [Android Studio].
2. Instalación de [Genymotion]
3. Instalación de [VirtualBox]


## Configuración Android Debug Bridge (adb)

Una vez instalado Android Studio y seleccionado las versiones de Android deseadas, es necesario la configuración de adb, ya que a través de este comando se hará la ejecución de las pruebas en modo "monkey"

![sdk](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/android_sdk.png?raw=true)

Para tener acceso a las herramientas de [adb] se deberá configurar el archivo ```.bash_profile``` más de como hacer este proceso en el siguiente enlace: https://stackoverflow.com/a/37946348 

![adb](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/ejemplo_bash_nano.png?raw=true)

* **Importante encontrarse en la carpeta raíz al editar este archivo**
* **Una vez hecho el cambio es necesario reiniciar la terminal o abrir otra para que los cambios surtan efecto**

Una vez editado el archivo ```.bash_profile``` es posible acceder al comando adb (en nuestro caso fue necesario dirigirnos al directorio donde se encuentra, se puede saber la ubicación con el comando ```which```)

## VirtualBox

Para la ejecución de Genymotion es necesario tener instalado VirtualBox, si éste no se encuentra Genymotion arrojará un error, más sobre este error y su solución en este enlace: https://stackoverflow.com/questions/31364475/genymotion-error-unable-to-load-virtualbox-engine-on-yosemite-virtualbox-ins

## Instalación y configuración de Genymotion

Para esta herramienta es necesario al creación de una cuenta, en este caso para uso personal, una vez descargada la aplicación se deberá descargar la versión del sistema operativo con el cual se desea trabajar

![gebymotion](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/gebymotion_devices.png?raw=true)

## Verificación de dispositivos en adb

Una vez descargado la versión del sistema operativo deseado (Android) se verifica si éste ya se encuentra en los dispositivos disponibles en adb, a través del comando ```adb devices```

![devices](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/adb_devices.png?raw=true)

## Instalación de la APK en el emulador (Genymotion)

Para la ejecución de la prueba, se ha instalado el apk de la aplicación a probar, se puede instalar arrastrando y soltando la apk al emulador o a través de consola, más sobre este proceso en este enlace: https://www.genymotion.com/help/on-demand/tutorial/install-app/

## Obtención del nombre del paquete de la apk.

Si no se conoce el nombre del paquete de la aplicación, es posible obtener ésta a través del comando [appt] (Android Asset Packaging Tool)

![namePackage](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/nombre_paquete.png?raw=true)

Más información de este pasó en el siguiente enlace: http://adventuresinqa.com/2014/04/01/how-to-stress-test-your-android-app-with-monkey/

## Ejecución de la prueba.

Una vez realizado estos pasos es posible la ejecución de la prueba, a través del comando:

```
adb shell monkey -p <nombre_paquete> -v 1000 --ignore-crashes > log.txt
```

### Ejemplo testing monkey aplicación Loop Habit Tracker

![testingmonkey](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/monkey_android_habits.gif?raw=true)

El siguiente comando se ha utilizado para ejecutar las pruebas en la aplicación [Loop Habit Tracker]

```
adb shell monkey -p org.isoron.uhabits -v 10000 --ignore-crashes > log.txt

```

Siendo ```org.isoron.uhabits``` el nombre del paquete obtenido a través de appt.

En una de las ejecuciones la aplicación dejó de ejecutar, por lo que se hizo necesario asociar la opción ```-ignore-crashes```

![errortesting](https://github.com/jhrubiano10/pruebas_automaticas/blob/master/images/error_monkey_apk.png?raw=true)


Más información sobre las opciones de ejecución en el siguiente enlace: https://developer.android.com/studio/test/monkey.html



[Android Studio]:https://developer.android.com/studio/index.html?hl=es-419
[Genymotion]:https://www.genymotion.com/
[VirtualBox]:https://www.virtualbox.org/wiki/Downloads
[adb]:https://developer.android.com/studio/command-line/adb.html?hl=es-419 
[appt]:https://developer.android.com/studio/build/index.html
[Loop Habit Tracker]:https://github.com/jhrubiano10/pruebas_automaticas/wiki/28-08-2017-%22Loop-Habit-Tracker%22-Native-App-check
