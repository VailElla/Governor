<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <strong>Español</strong> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

<p align="center">
<img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor icon">
</p>

<h1 align="center">Governor</h1>

<p align="center">
Una herramienta de barra de menú que cambia automáticamente los modos de energía de macOS en función del tiempo de inactividad del usuario y el uso promedio de la CPU durante los últimos 15 segundos.
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> Los paquetes v0.2.3 construidos por `script/package_test_release.sh` están marcados como `UNNOTARIZED`. Verifique la fuente y el SHA-256 de cada descarga antes de instalarla manualmente. Estas construcciones utilizan firmas ad hoc y carecen tanto de firma con Developer ID como de notarización de Apple. Gatekeeper bloquea el primer lanzamiento. Apple requiere notarización para aplicaciones con un LaunchDaemon `SMAppService`, por lo que estas construcciones no pueden registrar un Helper raíz persistente. La construcción 7 solicita autorización de administrador la primera vez que habilite el cambio automático en cada proceso Governor. La autorización expira al cerrar, y no aparece ninguna entrada en Login Items.

## Características

- Selecciona automáticamente los modos disponibles entre Baja potencia, Automático y Alta potencia.
- Utiliza el uso promedio de la CPU durante los últimos 15 segundos como base de carga, sin utilizar valores instantáneos.
- Entra en Baja potencia cuando el usuario ha estado inactivo durante mucho tiempo y la carga es baja; vuelve a evaluar de inmediato después de reanudar las operaciones.
- Retorna automáticamente al modo Automático cuando la Alta potencia no está disponible, sin adivinar las capacidades basándose en el nombre del modelo.
- Puedes elegir guardar el brillo de pantalla integrado antes de entrar en Baja potencia, y se restablecerá después de salir, tras un período de espera establecido.
- Los estados activo e inactivo utilizan intervalos de detección separados, con segundos como unidad por defecto; para los estados activo, puedes seleccionar milisegundos, segundos o minutos, mientras que para los estados inactivo, puedes seleccionar milisegundos o segundos.
- En la ventana de configuración, puedes elegir `English` o `中文`. En el primer inicio se usa el inglés, salvo cuando el idioma preferido del sistema es el chino. Esta configuración se guarda tras la selección manual y no será sobrescrita por cambios posteriores en el idioma del sistema.
- En la ventana de configuración, puedes restablecer al instante los valores por defecto de reglas y opciones sin cambiar el estado actual del interruptor de automatización.
- Cuando el sistema detecta que el usuario cambia manualmente el modo en la configuración del sistema u otro software, puede seleccionar en la configuración si desea pausar el control automático.
- Cuando la automatización está desactivada o sale normalmente, el modo anterior al control se restaura una vez que se cumplen las condiciones de seguridad.
- La versión de instalación manual gratuita solicita autorización de administrador una vez por cada proceso Governor cuando se habilita el cambio automático por primera vez; después de la autorización exitosa, no es necesario introducir contraseña para el cambio automático durante esta ejecución, y deja de ser válida después de desactivar el Governor.
- La liberación notariada registra el Helper raíz integrado mediante `SMAppService` en la primera habilitación; una vez que el administrador lo aprueba en "Login Items", el bloqueo/desbloqueo de pantalla, el reinicio de la aplicación al salir y las habilitaciones posteriores ya no requerirán la introducción de la contraseña de administrador.

## Reglas de cambio por defecto

| Escena | Resultado |
|---|---|
| CPU > 60% | Alta potencia; utilizar Automático cuando el entorno actual no lo soporta |
| CPU ≤ 60%, alcanzar el tiempo de inactividad establecido | Baja potencia |
| CPU ≤ 60%, el usuario sigue operando | Automático |
| El usuario cambia manualmente el modo del sistema | Predeterminado: continuar la automatización; cuando se habilita "Pausar la automatización después del cambio manual", pausar y esperar a que el usuario haga clic en "Reanudar la automatización" |
| Permiso, lectura o cambio fallido | Detener la escritura posterior y mostrar el motivo en la barra de menús |

El tiempo de espera por inactividad continua predeterminado es de 5 minutos. Cuando está activo, la detección se realiza por defecto cada 5 segundos; cuando está inactivo, la detección se realiza por defecto cada 1 segundo; el rango del intervalo de detección es de 100 milisegundos a 3600 segundos. La recuperación de brillo está habilitada por defecto, y el tiempo de espera es de 0 milisegundos por defecto; se puede introducir un valor de 0–1000 milisegundos.

## Requisitos del sistema

- macOS 13 o posterior
- Macs que admiten la interfaz de modo de energía `pmset` (el sistema detecta en tiempo real la disponibilidad de Alto Rendimiento)
- Swift 6.2 o posterior (cuando se compila desde código fuente)
- La versión de instalación manual gratuita requiere una cuenta de administrador local para habilitar el cambio automático; se requiere autorización nuevamente cada vez que se vuelve a abrir Governor
- Para habilitar el Helper de root persistente, una aplicación debe estar firmada con Developer ID y notariada por Apple; el administrador solo necesita aprobarla una vez en "Sign-in Items" durante el registro inicial

## Construir desde código fuente

Governor es una aplicación de barra de menú SwiftUI gestionada por el Swift Package Manager. Ejecutar el script unificado detendrá el proceso antiguo, compilará, generará `dist/Governor.app`, aplicará firmas de desarrollo ad hoc y lo iniciará; este paquete de aplicación local no es adecuado para subir o distribuir:

```bash
./script/build_and_run.sh
```

Solo construya y valide paquetes de aplicaciones de desarrollo local:

```bash
./script/build_and_run.sh --bundle-only
```

Construir, iniciar y verificar el proceso y la firma:

```bash
./script/build_and_run.sh --verify
```

Modo de depuración y registro:

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

Para garantizar que las preferencias y contenedores de aplicaciones de versiones anteriores de los usuarios se conserven tras la actualización, el ID de paquete del paquete generado sigue utilizando `com.ella.MacPower`; todos los nombres de aplicaciones visibles, nombres binarios y nombres de recursos de lanzamiento son Governor.

Al actualizar desde MacPower, primero cierra la aplicación antigua y mueve `/Applications/MacPower.app` al cubo de reciclaje, luego instala `Governor.app`; no permitas que ambas aplicaciones permanezcan guardadas ni se ejecuten simultáneamente. Governor seguirá leyendo las preferencias existentes.

## Prueba

```bash
./script/run_tests.sh
```

Cobertura de pruebas de las fronteras de decisión, una ventana de CPU de 15 segundos, pausas opcionales tras modificación manual, terminación por fallo, recuperación de modo y brillo, protección contra cambio simultáneo, persistencia del lenguaje, la máquina de estado inicial `SMAppService` de registro, y todas las tablas de permisos `pmset` para el Helper raíz. Las dependencias del sistema se reemplazan por dobles de prueba durante las pruebas; las pruebas no solicitan autorización real del administrador, no ponen la máquina local en modo suspensión, reinician, apagan, se desconectan del sistema o se desconectan de la red, ni registran ni inician el Helper raíz real. El script de lanzamiento verifica el diseño del paquete firmado del demonio, la descompresión y montaje de DMG/ZIP, las firmas y SHA-256.

## Paquete de instalación manual gratuito (NO AUTENTICADO)

Cuando no se tiene membresía en el Apple Developer Program, se puede generar un DMG de arrastrar e instalar y un ZIP de copia de seguridad con `UNNOTARIZED` claramente marcado:

```bash
./script/package_test_release.sh
```

El script se compila en modo Release y aplica firmas ad hoc, lo que confirma que Gatekeeper no lo tratará erróneamente como una distribución confiable; el DMG contiene `Governor.app`, un atajo de instalación de arrastrar y soltar que apunta a `/Applications`, e instrucciones de seguridad. Cuando se habilite por primera vez el cambio automático, macOS solicitará autorización de administrador; dicha autorización se conserva únicamente dentro del proceso Governor actual y debe volver a autorizarse al salir. El resultado de ejemplo en una máquina actual con Apple Silicon es:

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

Primero verifica el SHA-256, luego abre DMG y arrastra `Governor.app` a `Applications`. La primera apertura será bloqueada por macOS; solo cuando confirmes que la fuente de descarga y el valor de verificación son confiables podrás seleccionar "Todavía abierto" en "Ajustes del sistema → Privacidad y seguridad". Esta aprobación manual solo añade una excepción al Mac actual, y no puede sustituir la firma Developer ID ni la certificación de Apple.

Coloca DMG, ZIP y el archivo correspondiente `.sha256` en el mismo directorio y ejecuta:

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256 solo se utiliza para detectar corrupción de transmisión o cambios en archivos y no puede verificar la identidad del publicador. El paquete de instalación manual `UNNOTARIZED` no debe describirse como una versión oficial "firmada", "notariada", "con identidad del desarrollador confiable", "confiable por Gatekeeper" o "ayudante de privilegios registrado". Este puente de autorización de sesión depende de la API obsoleta de Apple, que podría eliminarse en futuras versiones de macOS; no elimine el atributo de cuarentena mediante Terminal ni desactive globalmente Gatekeeper: solo después de verificar la fuente y SHA-256, configure el sistema para crear una excepción "todavía abierta" para esta aplicación.

## Firmar y notarizar la liberación de Helper

`script/package_release.sh` es un paso obligatorio para el Helper persistente v0.2.3, no una procedimiento cosmético opcional. Solo después de que se completen todos los pasos—firma de ID de desarrollador, certificación de Apple, vinculación y verificación de Gatekeeper—`SMAppService` puede registrar el demonio raíz; la aplicación aún puede distribuirse gratis, pero el mantenedor debe poseer estas credenciales de Apple. No constituye una declaración de confianza en el recurso GitHub `UNNOTARIZED`.

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

Este proceso opcional consistirá en crear y verificar el ID del equipo, presentar la notarización, vincular documentos y realizar la evaluación de Gatekeeper, y posteriormente generar:

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

El archivo SHA-256 se utiliza únicamente para comprobaciones de integridad de transmisión y no puede probar la identidad del editor. Para el proceso de mantenimiento detallado, consulte [RELEASING.md](RELEASING.md).

## Permisos y límites de seguridad

El Governor, solo en el lado del cliente, realiza consultas fijas de solo lectura `pmset -g`. La versión de instalación manual gratuita, tras que el usuario habilite explícitamente el cambio automático, utiliza un puente de autorización de nivel de sesión para administradores para ejecutar la tabla de permisos de enumeración para la ruta fija `/usr/bin/pmset`; no acepta shells, rutas ejecutables, entornos, comandos arbitrarios ni parámetros, y termina la autorización al finalizar el proceso. Esta ruta compatible utiliza la API obsoleta de Apple y solo puede utilizarse como una solución de instalación manual claramente marcada.

En la versión firmada con Developer ID y notariada, solo el siguiente componente puede cambiar los ajustes de potencia: un Helper raíz registrado mediante `SMAppService`. El Helper expone solo un método XPC, cuyo argumento son tres enumersos enteros que representan fuente de potencia, modo y estilo de control; genera su propia tabla de licencias fija, limpia el entorno del subproceso, no tiene shell, rutas, entorno, comandos ni ningún registro de parámetros; las solicitudes y respuestas utilizan la lista de permisos `NSSecureCoding`.

Cuando se habilita la restauración de brillo, esta función se aplica únicamente a la pantalla integrada dentro del sistema y analiza dinámicamente la interfaz de brillo `DisplayServices` de macOS dentro del proceso local; no requiere privilegios de administrador. Cuando la interfaz no está disponible o la pantalla no la admite, ignora de forma segura la operación, sin afectar el cambio de modo de energía.

Para la aplicación oficial y el Helper, el uso bidireccional de XPC requiere firma de código: el demonio acepta conexiones solo al identificador de aplicación y al ID de equipo especificados, y la aplicación se conecta solo al servicio Mach del identificador y el ID de equipo del Helper especificados. Cuando se habilita explícitamente por primera vez y si el demonio no está registrado, la aplicación llama a `SMAppService.register()` solo una vez; cuando se requiere aprobación, la automatización se detiene y se proporciona "Abrir ajustes de inicio de sesión"—la contraseña del administrador nunca se volverá a solicitar durante el temporizador, la repetición tras fallo, el bloqueo/desbloqueo de pantalla o el reinicio de la aplicación.

## Limitaciones conocidas

- Solo admite macOS 13 y versiones posteriores.
- `dist/Governor.app` construido a partir de código fuente, y la instalación manual gratuita de archivos DMG y ZIP son paquetes ad hoc que no están verificados por Apple y requieren el permiso manual del usuario para la primera apertura; no pueden registrar el Helper raíz `SMAppService`, pero pueden solicitar autorización de administrador cuando el cambio automático esté activado por primera vez en cada proceso.
- High Power es opcional solo cuando el sistema realmente informa soporte.
- La recuperación de brillo actualmente solo cubre pantallas integradas; el brillo DDC/CI para pantallas externas no está cubierto en la versión inicial.
- La versión inicial carece de reglas de porcentaje de batería, reglas por aplicación, planes programados, notificaciones, funciones de aprendizaje o una interfaz de diagnóstico avanzada.
- Las aplicaciones de la barra de menú utilizan la política de activación `.accessory`; no muestran iconos de Dock ni la ventana principal.

## Estructura del proyecto

```text
Sources/Governor/               Aplicación de la barra de menús, servicios e interfaz
Sources/GovernorCore/           Lógica de automatización y coordinación
Sources/GovernorHelperSupport/  Contrato XPC y comandos pmset permitidos para root
Sources/GovernorPowerHelper/    Servicio XPC de root limitado a los comandos permitidos
Tests/                          Pruebas del núcleo y los servicios
Resources/                      Icono de la aplicación
script/                         Compilación, pruebas y empaquetado
VERSION                         Versión, número de compilación y etiqueta
RELEASING.md                    Instalación manual y notarización opcional
```

## Versión

- Versión actual: `0.2.3` (compilación `7`)
- Etiqueta de lanzamiento: `v0.2.3`
- Nombre de la versión: **Corrección de ayuda al pasar el cursor sobre ajustes**

## Licencia de Código Abierto

Este proyecto es de código abierto bajo la [Licencia MIT](LICENSE).
