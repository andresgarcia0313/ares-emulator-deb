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
