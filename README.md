# builder

Repositorio de builds para:
- `audio.cpp` (Ubuntu x64 + CUDA 13.x para Turing+ (incl. Blackwell), Ubuntu x64 + CUDA 12.8 para
  Maxwell/Pascal/Volta y Linux arm64 CPU, en una única release con los `tar.gz`
  correspondientes y un asset `cudart-<paquete>` por build CUDA con las librerías del
  runtime, el equivalente al de llama.cpp)

Publica las releases con los binarios empaquetados y un script de instalación para Linux
que elige automáticamente el build adecuado para la máquina (ver [Perfiles](#perfiles)).

## Instalación

### Requisitos

- `curl`
- `jq`
- `tar`
- `sha256sum`

### Con el script

```bash
curl -fsSL https://raw.githubusercontent.com/iguruspain/builder/main/install.sh | bash
```

O descárgalo y ejecútalo localmente:

```bash
./install.sh
```

### Qué hace `install.sh`

El script instala todos los repos configurados de forma automática:

1. Deduce el **perfil** de la máquina con `uname -m` (ver [Perfiles](#perfiles)); con el perfil
   `cuda` además detecta la compute capability de la GPU con `nvidia-smi` y elige la rama del asset CUDA (13.x o 12.8).
2. Consulta la **última release** de cada repositorio vía la API de GitHub.
3. Localiza el asset que coincide con el patrón configurado **para ese perfil y ese asset CUDA**.
4. **Cachea** el archivo en `/tmp/` — si el SHA256 ya coincide, omite descarga y extracción.
5. **Verifica el SHA256** contra el digest publicado (si existe).
6. Extrae el contenido en el directorio de instalación.
7. Perfil `cuda`: si el sistema no tiene el runtime CUDA (`libcudart.so.NN`), descarga el
   asset `cudart-<asset>` de la misma release y lo extrae junto al binario
   (`RUNPATH $ORIGIN` lo resuelve: sin sudo ni variables de entorno).
8. Crea symlinks de los binarios en `~/.local/bin` (el directorio se crea si no existe).

> Asegúrate de que `~/.local/bin` esté en tu `PATH`.

### Uso

```bash
./install.sh              # Instala todos los repos configurados
./install.sh audiocpp     # Instala solo audiocpp
./install.sh llamacpp     # Instala solo llamacpp
./install.sh --list       # Lista repos configurados y el perfil detectado
./install.sh --profile arm64 audiocpp   # Fuerza el perfil (cuda | arm64)
./install.sh --help       # Muestra esta ayuda
```

### Perfiles

El perfil sale de `uname -m`; con `--profile` se puede forzar.

| `uname -m`        | Perfil  | Máquina                                              | llama.cpp                                  | audio.cpp                                  |
|-------------------|---------|------------------------------------------------------|--------------------------------------------|--------------------------------------------|
| `x86_64`          | `cuda`  | GPU NVIDIA Turing o superior (CC ≥ 8, incl. Blackwell / RTX 50xx) | `llama-bNNNN-bin-ubuntu-cuda-13.x-x64.tar.gz` | `audiocpp-<fecha>-bin-ubuntu-x64-cuda13.x-sm86-89-120.tar.gz` |
| `x86_64`          | `cuda`  | GPU NVIDIA pre-Turing (CC ≤ 7.5, ej. GTX 10xx)       | `llama-bNNNN-bin-ubuntu-cuda-12.8-x64.tar.gz` | `audiocpp-<fecha>-bin-ubuntu-x64-cuda12.8-sm61.tar.gz` |
| `aarch64`/`arm64` | `arm64` | Raspberry Pi y otros arm64 (solo CPU)                | `llama-bNNNN-bin-ubuntu-arm64.tar.gz`      | `audiocpp-<fecha>-bin-linux-arm64.tar.gz`  |

Notas:

- El perfil `cuda` asume una GPU NVIDIA. El asset 13.x enlaza contra CUDA 13.x y el 12.8
  contra CUDA 12.x (`libcudart.so.NN`, `libcublas.so.NN`, `libcufft.so.NN`...): si el
  sistema no trae ese runtime, `install.sh` descarga el asset `cudart-...` de la misma
  release (llama.cpp y audio.cpp publican uno por build) y lo extrae junto al binario —
  `RUNPATH $ORIGIN` lo resuelve sin sudo ni variables de entorno.
- CUDA 13 eliminó la compilación offline para Maxwell/Pascal/Volta: las GPUs pre-Turing las cubre
  el asset 12.8, elegido automáticamente vía `nvidia-smi --query-gpu=compute_cap`
  (sin GPU detectada, por defecto la rama 13.x).
- Builds de audio.cpp: el de 13.x compila `sm86;89;120` (`sm86` = RTX 30xx, `sm89` = RTX 40xx,
  `sm120` = Blackwell / RTX 50xx; ggml convierte el `120` en `120a`, que es la variante con los
  tensor cores de Blackwell) y el de 12.8, `sm61` (GTX 10xx); comprueba la arquitectura exacta en
  el nombre del asset.
- Blackwell (RTX 50xx, compute capability 12.0) pide driver NVIDIA ≥ 580 para el runtime CUDA 13.x
  que traen los assets `cudart-...`. Un binario compilado solo para `sm86` arranca igualmente vía
  JIT del PTX, pero recompila los kernels en el primer arranque y sin las rutas de Blackwell.
- Si la release más reciente no trae el asset de tu perfil/asset CUDA, se usa la más reciente que sí lo tenga.
- Los builds se compilan en Ubuntu 24.04 (glibc 2.39): en arm64 funcionan en Raspberry Pi OS **Trixie**
  y Ubuntu 24.04 o superior, no en Bookworm.
- El build arm64 de audio.cpp incluye los kernels de KleidiAI (Arm) para matmul cuantizado
  (`GGML_CPU_KLEIDIAI=ON` en el workflow de builds): cada variante `.so` compila los kernels
  según sus extensiones (+dotprod/+i8mm/+sme/+sve) y el dispatch se hace en runtime.
- Una x86_64 sin GPU NVIDIA no tiene build configurado; se puede forzar `--profile cuda`, pero no arrancará sin CUDA.

### Token de GitHub (opcional)

Si no usas credenciales, las descargas anónimas están sujetas a los límites de
la API de GitHub. Para evitarlo, exporta un token antes de ejecutar el script:

```bash
export GITHUB_TOKEN="ghp_..."
```

## Estructura

```
builder/
├── install.sh                              # Script unificado de descarga, verificación e instalación
├── README.md
└── .github/workflows/build-audiocpp.yml    # Builds de audio.cpp: paquetes + assets cudart-...
```
