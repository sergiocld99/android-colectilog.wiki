Welcome to the android-colectilog wiki!

# Troubleshoot

## Creating tests
* No instrumentation registered or AndroidJUnit4::class not found
> 1. Import testImplementation "org.robolectric:robolectric:4.10.3"
> 2. Replace AndroidJUnit4::class with RobolectricTestRunner::class

* Cannot download robolectric
> Add URL in settings.gradle: maven { url 'https://oss.sonatype.org/content/repositories/snapshots' }

* Configuration cache state could not be cached
> Cambiar en gradle.properties: org.gradle.unsafe.configuration-cache=true

* No se puede encontrar la implementación de la base de datos de test
> Usar la misma clase de database que en debug/release, no crear una nueva que sea exclusiva de los tests, ya que no la encuentra en Java ni Kotlin.

Nada de esas estupideces de actualizar Gradle y que se rompen otras cosas ajenas al test