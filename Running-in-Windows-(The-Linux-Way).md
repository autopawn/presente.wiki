# Preparando el entorno

## Instalar Windows Subsystem for Linux

- Buscar "Turn Windows features on or off"

![](https://i.imgur.com/trszliR.png)

- Marcar la casilla "Windows Subsystem for Linux"

![](https://i.imgur.com/QxUEfcc.png)

- Reiniciar si es necesario

- Ir a la Microsoft Store y buscar "Ubuntu"

![](https://i.imgur.com/U5RVPLd.png)

- Instalar "Ubuntu 18.04 LTS" e iniciarlo

- Crear usuario y contraseña

![](https://i.imgur.com/hadFxsi.png)

- Actualizar el subsystem

``` bash
sudo apt update
sudo apt upgrade -y
```
## Instalando X Server en Windows

- Ir al siguiente enlace [https://sourceforge.net/projects/vcxsrv/](vcxsrv)

![](https://i.imgur.com/Q6ajmp4.png)

- Descargar VcXsrv (En caso de que el mirror este caido, puede buscar en la pestaña "Files" una versión anterior)

- Instalar VcXsrv

## Instalando raylib

- Abrir la aplicación "Ubuntu 18.04 LTS"

- Instalar los paquetes necesarios para compilar con los siguientes comandos:

```bash
sudo apt install build-essential git
sudo apt install libasound2-dev mesa-common-dev libx11-dev libxrandr-dev libxi-dev xorg-dev libgl1-mesa-dev libglu1-mesa-dev mesa-utils
```

- Para mantener el orden, crear una carpeta donde guardar los repositorios (Este paso es opcional)

```bash
mkdir -p Builds
cd Build
```

- Clonar el repositorio de raylib

```bash
git clone https://github.com/raysan5/raylib.git raylib
```

![](https://i.imgur.com/27T5YP9.png)

- Compilar e instalar raylib

```bash
cd raylib/src/
make PLATFORM=PLATFORM_DESKTOP RAYLIB_LIBTYPE=SHARED
sudo make install RAYLIB_LIBTYPE=SHARED
```

![](https://i.imgur.com/yyuv6ug.png)


## Preparando el proyecto

- Abrir la aplicación "Ubuntu 18.04 LTS"

- Clonar el repositorio
```bash
git clone https://github.com/autopawn/presente.git
```

![](https://i.imgur.com/Z9c6lyP.png)

- Compilar el proyecto

```bash
cd presente/
make
``` 

![](https://i.imgur.com/TbdSLvC.png)

## Ejecutando el proyecto

- Abrir "VcXsrv"

![](https://i.imgur.com/ZYOatF0.png)

- Seleccionar "Multiple Windows"

![](https://i.imgur.com/lQCznwW.png)

- Seleccionar "Start no client"

![](https://i.imgur.com/zyKRvmE.png)

- Desmarcar la casilla "Native OpenGL"

![](https://i.imgur.com/eCwrU8a.png)

- Apretar "Finish"

- Abrir "Ubuntu 18.04 LTS"

- Ejecutar el siguiente comando:

```bash
export DISPLAY=:0
```
*Al iniciar X server se puede definir la id del DISPLAY, por defecto es 0, pero lo puede cambiar en caso de tener múltiples pantallas.

- Ejecutar el proyecto

```bash
./bin/presente
```

![](https://i.imgur.com/E47H7Rf.png)

## (EXTRA) Acceder al sistema de archivos de Windows

Como probablemente su editor de texto esté instalado en Windows, es conveniente que sus archivos se encuentren en algún lugar reconocible como "Documents" o "Desktop", para trabajar en el sistema de archivos de Windows con el subsystem debe ejecutar el siguiente comando:

```bash
cd /mnt/c/Users/nombre_de_usuario_de_windows/Desktop/
```

Donde debe reemplazar `nombre_de_usuario_de_windows` por su nombre de usuario.