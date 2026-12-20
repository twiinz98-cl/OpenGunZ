# Código fuente de Open GunZ

Este es el repositorio del código fuente de Open GunZ (juego *GunZ: The Duel*). Fue bifurcado (*forked*) desde el código fuente de Refined GunZ ([https://github.com/Asunaya/RefinedGunz](https://github.com/Asunaya/RefinedGunz)) y actualizado por los desarrolladores del servidor privado International GunZ ([http://igunz.net](http://igunz.net)).

# Compilar el código fuente por primera vez

## Windows:

Requisitos:

* GCC x64 Windows: [http://tdm-gcc.tdragon.net/download](http://tdm-gcc.tdragon.net/download)
* CMake 3.7 o superior: Descarga la última versión desde [https://cmake.org/download/](https://cmake.org/download/) en "Binary distributions". En el instalador, selecciona "Add CMake to the system PATH for all users" (*Agregar CMake al PATH del sistema para todos los usuarios*). [Imagen aquí](https://i.imgur.com/rQHLXX8.png).
* Instala Visual Studio 2022 Community edition (https://visualstudio.microsoft.com/downloads/)
* En el instalador, selecciona **Desarrollo para el escritorio con C++** (*Desktop development with C++*).
* En los detalles de instalación a la derecha, selecciona la opción: *C++ MFC for latest v142 build tools (x86 & x64)*.
* Selecciona *Componentes individuales* (*Individual components*) en la barra superior y busca *C++ Windows XP Support for VS 2017 (v141) tools [Depreciated]*.
* OPENSSL: Descarga e instala en `C:\OpenSSL-Win32` desde [aquí](https://mega.nz/#!jLQWAQBJ!nT3v1FDHO80ikOmzsBZrImUpyh5ozE9mYnxdGXDDKWA).
* Cuando pregunte a dónde copiar las DLL de OpenSSL (*copy OpenSSL DLLs to*), elige "The Windows system directory" (*El directorio del sistema de Windows*).
* Luego descarga los archivos de OpenSSL para vs2017 desde [aquí](https://mega.nz/#!HfwCkIJa!UYvC9Sv2S24PFwHYEzWfrHevISTf1AmD9LuEMI8Yhco).
* Borra todo lo que haya en `C:\OpenSSL-Win32` y reemplázalo con los archivos de vs2017.


* Descarga Zlib: Desde [aquí](https://mega.nz/#!LepTgbTT!AHdYH0Kil1jxaINwhbm5uh7VtjKtcx6vMz6WZVHpCOU) y extráelo en tu sistema en `C:\Program Files (x86)\zlib`.

Para compilar, ejecuta `build-win32-VS2019.bat` en la carpeta del código fuente. Espera hasta que diga *"Build succeeded"*, posiblemente con algunas advertencias (*warnings*) en amarillo.
Los archivos compilados se encontrarán en `ogz-source\build\win32` y `ogz-source\install`.

### Opcional: Quitar la advertencia MSB8051 durante la compilación

Advertencia MSB8051: *Support for targeting Windows XP is deprecated and will not be present in future releases of Visual Studio.*

Para desactivar la advertencia, abre:

`C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\VC\VCTargets\Platforms\Win32\PlatformToolsets\v141_xp\Toolset.targets`

Reemplaza:  `<VCMessage Code="MSB8051" Condition="'$(XPDeprecationWarning)' != 'false'" Type="Warning"/>`

Por:        `<VCMessage Code="MSB8051" Condition="'$(XPDeprecationWarning)' == 'false'" Type="Warning"/>`

## Linux:

Requisitos:

* Instala los siguientes paquetes:
* `sudo apt install cmake`
* `sudo apt install zlib1g-dev`
* `sudo apt install build-essential checkinstall zlib1g-dev -y`
* `sudo apt-get install -y libsodium-dev`
* `sudo apt-get install libssl-dev`
* `sudo apt-get install libsqlite3-dev`
* `sudo apt-get install libasio-dev`
* `sudo apt-get install libcurl4-openssl-dev`
* `sudo apt-get install libsystemd-dev`



Para compilar, ejecuta `build-linux.sh` en la carpeta del código fuente.

Si usas Windows Subsystem for Linux (WSL) y el código fuente está en algún lugar dentro de `/mnt/c`, durante la compilación podrían aparecer mensajes indicando que faltan algunos paquetes. Si todo está bien configurado, debería compilar sin problemas. Para evitar esos mensajes por completo, compila desde algún directorio dentro de WSL, por ejemplo: `/opt/igunz/source`.

# Iniciar el cliente de prueba local por primera vez

Requisitos:

* Descarga los archivos del servidor y del cliente:
* [Archivos del cliente](https://github.com/open-gunz/client)
* [Archivos del servidor](https://github.com/open-gunz/server)


* Reemplaza `GunZ.exe` y `MatchServer.exe` en sus respectivas carpetas de cliente/servidor; puedes compilarlos tú mismo como se describe arriba o descargar los ejecutables [aquí](https://github.com/open-gunz/ogz-source/releases).
* Cambia la IP a `127.0.0.1` en el archivo de configuración -> `C:\Users\[usuario]\Documents\Open GunZ\config.xml`.
* En la carpeta del servidor, asegúrate de que `server.ini` tenga estos valores:
* `FREELOGINIP`, `KEEPERIP` y `DBAgentIP` configurados en `127.0.0.1`.


* Inicia `MatchServer.exe` desde la carpeta del servidor.
* Ejecuta `GunZ.exe` desde la carpeta del cliente (**NO USES** `Launcher.exe`, ya que hará *downgrade* a lo que esté subido en la web para parchar).
* También puedes ejecutar `GunZ.exe` en Linux usando Wine. Por ahora todo parece funcionar, pero el renderizado de texto está roto y es ilegible.
* Registra una cuenta de prueba dentro del cliente e inicia sesión.

# Contacto

Puedes publicar cualquier problema (*issue*) en la sección de *Issues*.

También puedes contactarnos en nuestro Discord mediante [este enlace](https://discord.gg/CWjzsu5).

# Créditos

[Crawly](https://github.com/Asunaya) (https://github.com/Asunaya/RefinedGunz)

[SuhBruh](https://github.com/suhbruh) (https://igunz.net)

[Michael Steshenko](https://github.com/Michael-Steshenko) ([https://igunz.net](https://igunz.net))

ThievingSix ([https://igunz.net](https://igunz.net))