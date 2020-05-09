# Preparando el entorno

## Instalar Windows Subsystem for Linux

- Buscar "Turn Windows features on or off"
![](https://i.imgur.com/trszliR.png =320x180)

- Marcar la casilla "Windows Subsystem for Linux"
![](https://i.imgur.com/QxUEfcc.png =320x180)

- Reiniciar si es necesario

- Ir a la Microsoft Store y buscar "Ubuntu"
![](https://i.imgur.com/U5RVPLd.png =320x180)

- Instalar "Ubuntu 18.04 LTS" e iniciarlo

- Crear usuario y contraseña
![](https://i.imgur.com/hadFxsi.png =320x180)

- Actualizar el subsystem

``` bash
sudo apt update
sudo apt upgrade -y
```
## Instalando X Server en Windows

- Ir al siguiente enlace [https://sourceforge.net/projects/vcxsrv/](vcxsrv)
![](https://i.imgur.com/Q6ajmp4.png =320x180)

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
![](https://i.imgur.com/27T5YP9.png =320x180)

- Compilar e instalar raylib

```bash
cd raylib/src/
make PLATFORM=PLATFORM_DESKTOP RAYLIB_LIBTYPE=SHARED
sudo make install RAYLIB_LIBTYPE=SHARED
```
![](https://i.imgur.com/yyuv6ug.png =320x180)


## Preparando el proyecto

- Abrir la aplicación "Ubuntu 18.04 LTS"

- Clonar el repositorio
```bash
git clone https://github.com/autopawn/presente.git
```
![](https://i.imgur.com/Z9c6lyP.png =320x180)

- Compilar el proyecto

```bash
cd presente/
make
``` 
![](https://i.imgur.com/TbdSLvC.png =320x180)

## Ejecutando el proyecto

- Abrir "VcXsrv"
![](https://i.imgur.com/ZYOatF0.png =320x180)

- Seleccionar "Multiple Windows"
![](https://i.imgur.com/lQCznwW.png =320x180)

- Seleccionar "Start no client"
![](https://i.imgur.com/zyKRvmE.png =320x180)

- Desmarcar la casilla "Native OpenGL"
![](https://i.imgur.com/eCwrU8a.png =320x180)

- Apretar "Finish"

- Abrir "Ubuntu 18.04 LTS"

- Ejecutar el siguiente comando:

```bash
export DISPLAY=:0
```
*Al iniciar X server se puede definir el número del DISPLAY, por defecto es 0, pero lo puede cambiar en caso de tener multiples pantallas.

- Ejecutar el proyecto

```bash
./bin/presente
```
![](https://i.imgur.com/E47H7Rf.png =320x180)
