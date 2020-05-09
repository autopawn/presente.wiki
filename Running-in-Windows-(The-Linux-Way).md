# Preparando el entorno

## Instalar Windows Subsystem for Linux

- Buscar "Turn Windows features on or off"
![](https://imgur.com/trszliR)

- Marcar la casilla "Windows Subsystem for Linux"
![](https://imgur.com/QxUEfcc)

- Reiniciar si es necesario

- Ir a la Microsoft Store y buscar "Ubuntu"
![](https://imgur.com/U5RVPLd)

- Instalar "Ubuntu 18.04 LTS" e iniciarlo

- Crear usuario y contraseña
![](https://imgur.com/hadFxsi)

- Actualizar el subsystem

``` bash
sudo apt update
sudo apt upgrade -y
```
## Instalando X Server en Windows

- Ir al siguiente enlace [https://sourceforge.net/projects/vcxsrv/](vcxsrv)
![](https://imgur.com/Q6ajmp4)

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
![](https://imgur.com/27T5YP9)

- Compilar e instalar raylib

```bash
cd raylib/src/
make PLATFORM=PLATFORM_DESKTOP RAYLIB_LIBTYPE=SHARED
sudo make install RAYLIB_LIBTYPE=SHARED
```
![](https://imgur.com/yyuv6ug)


## Preparando el proyecto

- Abrir la aplicación "Ubuntu 18.04 LTS"

- Clonar el repositorio
```bash
git clone https://github.com/autopawn/presente.git
```
![](https://imgur.com/Z9c6lyP)

- Compilar el proyecto

```bash
cd presente/
make
``` 
![](https://imgur.com/TbdSLvC)

## Ejecutando el proyecto

- Abrir "VcXsrv"
![](https://imgur.com/ZYOatF0)

- Seleccionar "Multiple Windows"
![](https://imgur.com/lQCznwW)

- Seleccionar "Start no client"
![](https://imgur.com/zyKRvmE)

- Desmarcar la casilla "Native OpenGL"
![](https://imgur.com/eCwrU8a)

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
![](https://imgur.com/E47H7Rf)
