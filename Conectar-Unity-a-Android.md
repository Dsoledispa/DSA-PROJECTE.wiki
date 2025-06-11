### Primero exportamos el proyecto unity como una libreria
En unity, desplegamos File, y clickamos a Build Profiles
Seleccionamos como plataforma a Android. Nos aseguramos que marquemos la casilla de Export Project.
Cerramos la pestaña.
Desplegamos Edit, y clickamos Ploject Settings
Entramos al menu que esta a la izquierda, a Player, dentro de Settings for Android, desplegamos Other Settings
En application Entry Point
Desmarcamos GameActivity y marcamos Activity, cerramos y volvemos a Build Profiles
Le damos a export, a una carpeta vacia.
Dentro de esa carpeta se habran generado dos carpetas, shared y unityLibrary
copiamos esas dos carpetas en ANDROID-PROYECTO, a mismo nivel que app, build, gradle, etc...

Tener actualizado el gradle a la ultima version, yo he usado gradle version 8.11.1 y apg dependency 8.9.0

Empezamos a configurar en Android
En settings.gradle, ponemos lo siguiente
```
include ':app', ':unityLibrary'
project(':unityLibrary').projectDir = new File(rootProject.projectDir, 'unityLibrary')
```
En el build.gradle (ANDROID-PROYECTO)

```
allprojects {
    repositories {
        google()
        jcenter()
        flatDir {
            dirs 'libs'
        }
    }
}

```
En build.gradle (:app)
```
implementation project(':unityLibrary')
minSdkVersion 23

```
Sync Project with Gradle Files
Petara, pero ya tenemos acceso al build.gradle de unityLibrary en android
En este fichero, antes de android {}
```
def unityStreamingAssets = ""
apply from: file("$rootDir/shared/keepUnitySymbols.gradle")

```

