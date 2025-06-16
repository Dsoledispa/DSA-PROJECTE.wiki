### Primero exportamos el proyecto unity como una libreria
En unity, desplegamos File, y clickamos a Build Profiles
Seleccionamos como plataforma a Android. Nos aseguramos que marquemos la casilla de Export Project.
Cerramos la pestaña.
Desplegamos Edit, y clickamos Ploject Settings
Entramos al menu que esta a la izquierda, a Player, dentro de Settings for Android, desplegamos Other Settings
En application Entry Point
Desmarcamos GameActivity y marcamos Activity,
en Configuration/Target Architectures marcamos las tres casillas, cerramos y volvemos a Build Profiles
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
A este punto se deberia haber compilado el gradle con exito
Ahora en el AndroidManifest de app
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    package="dsa.upc.edu.listapp">

    <!-- Permiso necesario para las llamadas HTTP -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:allowBackup="true"
        android:usesCleartextTraffic="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:extractNativeLibs="true"
        android:theme="@style/AppTheme">

        <!-- Splash como actividad inicial -->
        <activity
            android:name=".SplashActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".LoginActivity"
            android:exported="true" />

        <activity
            android:name=".StoreActivity"
            android:exported="true" />

        <activity
            android:name=".RegisterActivity"
            android:exported="true" />

        <activity
            android:name=".SectionActivity"
            android:exported="true" />

        <activity
            android:name=".PerfilActivity"
            android:exported="true" />

        <activity
            android:name=".PartidasMenuActivity"
            android:exported="true" />

        <activity
            android:name=".CarritoActivity"
            android:exported="true" />

        <activity
            android:name=".InventarioActivity"
            android:exported="true" />

        <activity
            android:name=".RandomActivity"
            android:exported="true" />

        <activity
            android:name=".PartidaActivity"
            android:exported="true" />

        <activity
            android:name=".VideoActivity"
            android:exported="true" />

        <activity
            android:name=".FaqActivity"
            android:exported="false" />

        <activity
            android:name=".ReportDenunciaActivity"
            android:exported="false" />

        <activity
            android:name=".DenunciaListActivity"
            android:exported="false" />

        <activity
            android:name=".ConsultasActivity"
            android:label="Consultas"
            android:exported="true"
            android:parentActivityName=".PartidasMenuActivity">
            <meta-data
                android:name="android.support.PARENT_ACTIVITY"
                android:value=".PartidasMenuActivity" />
        </activity>

        <activity
            android:name="com.unity3d.player.UnityPlayerActivity"
            android:configChanges="orientation|screenSize|screenLayout|keyboardHidden"
            android:hardwareAccelerated="true"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
            android:screenOrientation="landscape"
            android:exported="true"
            tools:replace="android:configChanges,android:hardwareAccelerated,android:theme,android:screenOrientation" />

    </application>

</manifest>

```
Creo el boton de partida y lo conecto en PartidaActivity
```
LinearLayout btnJuego = findViewById(R.id.btnJuego);
// Configurar clicl listerer para Juego
            btnJuego.setOnClickListener(v -> {
                Intent intent = new Intent(PartidaActivity.this, UnityPlayerActivity.class);
                startActivity(intent);
            });
```