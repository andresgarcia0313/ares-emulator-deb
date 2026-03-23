# ares Emulator v147 - Paquete .deb para Ubuntu/Debian

Paquete `.deb` no oficial de [ares](https://ares-emu.net) v147, el emulador multi-sistema sucesor de bsnes/higan, compilado desde el source oficial para distribuciones basadas en Debian/Ubuntu.

ares es el emulador SNES mas preciso disponible (cycle-accurate), ademas de soportar NES, Game Boy, GBA, N64, Mega Drive, PlayStation, Neo Geo, y muchos mas.

## Instalacion rapida

### Opcion 1: Descargar el .deb precompilado (recomendado)

Descarga el `.deb` desde [Releases](https://github.com/andresgarcia0313/ares-emulator-deb/releases) e instala:

```bash
sudo dpkg -i ares-emulator_147-1_amd64.deb
sudo apt-get install -f  # instala dependencias faltantes
```

### Opcion 2: Compilar desde source

Ver [COMPILING.md](COMPILING.md) para instrucciones detalladas.

## Compatibilidad

| Distribucion | Versiones probadas/esperadas |
|---|---|
| **Ubuntu LTS** | 22.04 (Jammy), 24.04 (Noble) |
| **Ubuntu standard** | 24.10, 25.04, 25.10 |
| **Kubuntu** | 24.04+ (probado nativamente) |
| **Debian** | 12 (Bookworm), 13 (Trixie) |
| **Linux Mint** | 21.x, 22.x |
| **Pop!_OS** | 22.04+ |
| **Otras derivadas** | Cualquiera basada en Debian con GTK3 y libc >= 2.31 |

Las dependencias usan version floor minima y alternativas `pkg | pkg-t64` para la transicion de Ubuntu 24.04+.

> **Pendiente:** Falta validar el .deb en maquinas virtuales con cada distribucion listada. Si quieres ayudar con las pruebas, abre un issue reportando tu distro, version, y resultado de la instalacion. Ver [Contribuir](#contribuir).

## Contenido del paquete

- `/usr/bin/ares` -- Binario principal (18 MB)
- `/usr/share/ares/Shaders/shaders_slang/` -- 39 packs de shaders (CRT, upscaling, pixel-art, NTSC, scanlines, etc.)
- `/usr/share/ares/Database/` -- Bases de datos de sistemas
- `/usr/share/applications/ares.desktop` -- Lanzador de escritorio
- `/usr/share/icons/hicolor/256x256/apps/ares.png` -- Icono

## Configuracion grafica

Ver [GRAPHICS.md](GRAPHICS.md) para la guia completa de configuracion de shaders y calidad visual segun tu tipo de pantalla.

### Resumen rapido

| Tipo de pantalla | Shader recomendado | Ruta |
|---|---|---|
| **Portatil LCD/IPS** | ScaleFX (pixel art suavizado) | `edge-smoothing/scalefx.slangp` |
| **Monitor grande** | CRT-Royale (simula CRT) | `crt/crt-royale.slangp` |
| **Cualquiera** | Pixeles puros sin filtro | Sin shader |

## Librashader (opcional)

Para que los shaders funcionen, necesitas instalar [librashader](https://github.com/SnowflakePowered/librashader):

```bash
# Ubuntu 24.04
curl -fsSL https://download.opensuse.org/repositories/home:chyyran:librashader/xUbuntu_24.04/Release.key -o /tmp/librashader.key
gpg --dearmor < /tmp/librashader.key | sudo tee /etc/apt/keyrings/librashader.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/librashader.gpg] http://download.opensuse.org/repositories/home:/chyyran:/librashader/xUbuntu_24.04/ /" | sudo tee /etc/apt/sources.list.d/librashader.list
sudo apt update && sudo apt install librashader
```

Sin librashader, ares funciona perfectamente pero los shaders estaran deshabilitados.

## Desinstalar

```bash
sudo apt remove ares-emulator
```

## Contribuir

### Pruebas en maquinas virtuales (se necesita ayuda)

El paquete .deb fue compilado y probado nativamente en Kubuntu 24.04. **Se necesitan voluntarios** para validar la instalacion en:

- [ ] Ubuntu 22.04 LTS
- [ ] Ubuntu 24.10 / 25.04
- [ ] Debian 12 (Bookworm)
- [ ] Debian 13 (Trixie)
- [ ] Linux Mint 22
- [ ] Pop!_OS 24.04

Si puedes probar en alguna de estas distribuciones:

1. Descarga el `.deb` desde Releases
2. Intenta instalarlo: `sudo dpkg -i ares-emulator_147-1_amd64.deb && sudo apt-get install -f`
3. Ejecuta `ares` y verifica que abre correctamente
4. Abre un [issue](https://github.com/andresgarcia0313/ares-emulator-deb/issues) con:
   - Distribucion y version exacta (`lsb_release -a`)
   - Resultado de la instalacion (exito o errores)
   - Si funciona: captura de pantalla con un juego cargado

### Reportar bugs

Abre un issue describiendo el problema, tu sistema operativo, y los pasos para reproducirlo.

## Licencia

ares esta licenciado bajo [ISC License](https://github.com/ares-emulator/ares/blob/master/LICENSE). Este repositorio solo contiene scripts de empaquetado y documentacion.

## Enlaces

- [ares - Sitio oficial](https://ares-emu.net)
- [ares - GitHub](https://github.com/ares-emulator/ares)
- [librashader - GitHub](https://github.com/SnowflakePowered/librashader)
