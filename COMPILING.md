# Compilar ares v147 desde source en Ubuntu/Debian

Instrucciones para compilar ares v147 desde el tarball oficial en distribuciones basadas en Debian/Ubuntu.

## Requisitos

### Dependencias de compilacion

```bash
sudo apt install build-essential cmake pkg-config curl git clang ninja-build ccache \
  libgtk-3-dev libcanberra-gtk3-module libgl-dev \
  libasound2-dev libao-dev libopenal-dev libpulse-dev libudev-dev libsdl2-dev
```

### Compilador recomendado

- **Clang 14+** (recomendado, mas rapido que GCC para ares)
- GCC 12+ funciona como alternativa

### Sistema de build

- **CMake 3.28+**
- **Ninja** (recomendado sobre Make por velocidad)

## Compilacion

### 1. Descargar source oficial

```bash
cd /tmp
mkdir ares-build && cd ares-build
curl -L -o ares-source.tar.gz \
  https://github.com/ares-emulator/ares/releases/download/v147/ares-source.tar.gz
tar xzf ares-source.tar.gz
```

### 2. Configurar con CMake

```bash
mkdir build && cd build
cmake .. -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_INSTALL_PREFIX=/usr/local
```

Esto detecta automaticamente todas las dependencias y habilita los cores disponibles (SNES, NES, GBA, N64, Mega Drive, etc.).

### 3. Compilar

```bash
# Usar todos los cores (compilacion rapida, alto uso de CPU)
cmake --build . --parallel $(nproc)

# O limitar a 25% de CPU (2 cores de 8)
nice -n 19 cmake --build . --parallel 2
```

La compilacion genera ~360 targets y tarda entre 3-10 minutos segun el hardware.

### 4. Instalar

```bash
sudo cmake --install . --prefix /usr/local
```

Esto instala:
- `/usr/local/bin/ares` -- Binario
- `/usr/local/share/ares/Shaders/` -- Shaders slang
- `/usr/local/share/ares/Database/` -- Bases de datos
- `/usr/local/share/applications/ares.desktop` -- Lanzador
- `/usr/local/share/icons/` -- Icono

### 5. Verificar

```bash
ares
```

Si ves "Failed to load librashader", los shaders no funcionaran hasta instalar librashader (ver README.md).

## Construir el .deb manualmente

Si quieres generar el paquete `.deb` tu mismo:

### 1. Compilar con prefix /usr (no /usr/local)

```bash
cd /tmp/ares-build/build
cmake .. -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_INSTALL_PREFIX=/usr
cmake --build . --parallel $(nproc)
```

### 2. Crear estructura del paquete

```bash
PKG=/tmp/ares-emulator_147-1_amd64
mkdir -p $PKG/DEBIAN
mkdir -p $PKG/usr/share/doc/ares-emulator

# Instalar al directorio del paquete
cmake --install . --prefix $PKG/usr
```

### 3. Crear DEBIAN/control

```bash
cat > $PKG/DEBIAN/control << 'EOF'
Package: ares-emulator
Version: 147-1
Architecture: amd64
Section: games
Priority: optional
Maintainer: Tu Nombre <tu@email.com>
Homepage: https://ares-emu.net
Depends: libgtk-3-0 (>= 3.24) | libgtk-3-0t64 (>= 3.24), libsdl2-2.0-0 (>= 2.0.14), libgl1, libasound2 (>= 1.0.16) | libasound2t64 (>= 1.0.16), libpulse0 (>= 0.99.1), libopenal1 (>= 1.14), libao4 (>= 1.1.0), libudev1 (>= 183), libcairo2 (>= 1.2.4), libgdk-pixbuf-2.0-0 (>= 2.22.0), libglib2.0-0 (>= 2.12.0) | libglib2.0-0t64 (>= 2.12.0), libpango-1.0-0 (>= 1.14.0), libstdc++6 (>= 6), libx11-6, libxext6, libxrandr2 (>= 2:1.2.99.3), libxv1, libc6 (>= 2.31), libgcc-s1 (>= 3.3.1)
Suggests: librashader
Description: Accurate multi-system emulator - successor to bsnes/higan
 ares is a cross-platform, open source, multi-system emulator focusing
 on accuracy and preservation.
EOF
```

### 4. Crear copyright

```bash
cat > $PKG/usr/share/doc/ares-emulator/copyright << 'EOF'
Format: https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/
Upstream-Name: ares
Source: https://github.com/ares-emulator/ares
License: ISC
EOF
```

### 5. Generar el .deb

```bash
dpkg-deb --build --root-owner-group $PKG
```

El paquete queda en `/tmp/ares-emulator_147-1_amd64.deb` (~45 MB).

## Limpieza

```bash
rm -rf /tmp/ares-build
```

## Troubleshooting

### CMake no encuentra dependencias

```bash
# Verificar que estan instaladas
dpkg -l | grep -E "libgtk-3-dev|libgl-dev|libsdl2-dev"
```

### Error "Failed to load librashader"

ares funciona sin librashader, pero los shaders estaran deshabilitados. Ver instrucciones de instalacion en README.md.

### Segfault al abrir en Wayland

Asegurate de tener XWayland habilitado (default en KDE Plasma). ares usa GTK3 que puede necesitar XWayland.

```bash
# Forzar backend X11 si hay problemas
GDK_BACKEND=x11 ares
```

### Lanzar ares desde una terminal sin acceso al display (SSH, scripts, cron)

Si intentas ejecutar `ares` desde una terminal remota o un script que no hereda las variables de sesion grafica, veras errores como "Authorization required" o segfault. Necesitas exportar las variables del display activo:

```bash
# Encontrar las variables de tu sesion grafica activa
cat /proc/$(pgrep -u $USER plasmashell | head -1)/environ 2>/dev/null | tr '\0' '\n' | grep -E "DISPLAY|XAUTHORITY|WAYLAND"

# Ejemplo tipico en KDE Plasma con Wayland:
export DISPLAY=:1
export XAUTHORITY=/run/user/$(id -u)/xauth_XXXXXX  # el nombre exacto varia por sesion
export WAYLAND_DISPLAY=wayland-0

ares
```

Nota: el archivo `xauth_*` cambia con cada inicio de sesion. Siempre consultalo desde un proceso activo de tu escritorio.

### Doble instalacion: compilado manual + .deb

Si compilaste ares manualmente (se instala en `/usr/local/`) y luego instalas el `.deb` (se instala en `/usr/`), tendras dos binarios. El de `/usr/local/bin/ares` tiene prioridad en el PATH.

Para limpiar la instalacion manual antes de usar el .deb:

```bash
sudo rm -f /usr/local/bin/ares /usr/local/bin/sourcery
sudo rm -rf /usr/local/share/ares
sudo rm -f /usr/local/share/applications/ares.desktop
sudo rm -f /usr/local/share/icons/hicolor/256x256/apps/ares.png
```

Para verificar cual binario esta activo:

```bash
which ares
# /usr/bin/ares = .deb
# /usr/local/bin/ares = compilado manual
```
