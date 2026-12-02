# trivy-playbook
# Playbook Trivy — Escáner de vulnerabilidades

Guía práctica para entender, instalar y probar Trivy en una máquina virtual Debian 13 sobre Proxmox.

## Índice

1. [Qué es Trivy](#qué-es-trivy)
2. [Ejemplo sencillo: la ITV](#ejemplo-sencillo-la-itv)
3. [Aviso de seguridad antes de instalar](#aviso-de-seguridad-antes-de-instalar)
4. [Requisitos del laboratorio](#requisitos-del-laboratorio)
5. [Instalación](#instalación)
6. [Pruebas](#pruebas)
7. [Comandos favoritos](#comandos-favoritos)
8. [Generar y ver informes](#generar-y-ver-informes)
9. [Problemas frecuentes y soluciones](#problemas-frecuentes-y-soluciones)
10. [Limpieza](#limpieza)
11. [Fuentes](#fuentes)

---

## Qué es Trivy

Trivy es un escáner de seguridad de código abierto de Aqua Security. Analiza un servidor, una carpeta de código o una imagen Docker y genera un informe de los problemas conocidos que encuentra. No modifica nada: solo lee.

| Escáner | Qué busca | Ejemplo |
| --- | --- | --- |
| `vuln` | Paquetes y librerías con vulnerabilidades publicadas (CVE) | Django 2.2.0 con fallos ya corregidos en versiones posteriores |
| `secret` | Contraseñas, tokens y claves escritos en ficheros | Un token de GitHub dentro de `config.py` |
| `misconfig` | Malas prácticas en ficheros de configuración | Un Dockerfile que ejecuta el contenedor como root |
| SBOM | Inventario completo de componentes y versiones | Lista de todas las librerías de una aplicación |

Objetivos que puede analizar:

- `rootfs`: el sistema de archivos de una máquina completa.
- `fs`: una carpeta concreta, por ejemplo un proyecto de código.
- `image`: una imagen de contenedor, descargada del registro sin necesidad de Docker.
- `sbom`: un fichero SBOM existente, sin necesidad del software original.

## Ejemplo sencillo: la ITV

Trivy funciona como la ITV de un coche. El inspector no repara nada: revisa cada pieza, la compara con una lista de defectos conocidos y entrega un informe con la gravedad de cada fallo.

Trivy hace lo mismo con el software. Compara cada paquete con una base de datos de vulnerabilidades e indica qué está mal, su gravedad (LOW, MEDIUM, HIGH, CRITICAL) y en qué versión se corrige.

## Aviso de seguridad antes de instalar

> [!WARNING]
> No instales nunca las versiones **0.69.4, 0.69.5 ni 0.69.6**. En marzo de 2026 Trivy sufrió un ataque a su cadena de suministro y esas versiones contenían malware que robaba credenciales ([GHSA-69fq-xp46-6x23](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23), CVE-2026-33634). Las versiones actuales son seguras.

- Comprueba siempre la versión con `trivy --version` después de instalar.
- Instala desde el repositorio oficial firmado, no desde scripts de terceros.
- Lección: incluso las herramientas de seguridad hay que verificarlas.

## Requisitos del laboratorio

| Recurso | Mínimo recomendado | Motivo |
| --- | --- | --- |
| Sistema | Debian 13, sin escritorio | Menos RAM y menos paquetes que analizar |
| CPU / RAM | 2 vCPU / 4 GB | `/tmp` en Debian 13 usa la mitad de la RAM |
| Disco | 32 GB (6 GB libres) | La base de datos de Java ocupa casi 1 GB comprimida |
| Red | Salida a internet | Descarga de las bases de datos de vulnerabilidades |

## Instalación

Se instala desde el repositorio oficial de Aqua Security.

### 1. Herramientas previas

```bash
sudo apt-get update
sudo apt-get install -y wget gnupg
```

- Actualiza la lista de paquetes e instala `wget` (para descargar) y `gnupg` (para verificar firmas).

### 2. Clave del repositorio

```bash
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
```

- Descarga la clave pública de Aqua Security, la convierte a formato binario y la guarda en `/usr/share/keyrings/`.
- `apt` la usará para comprobar que los paquetes los firmó realmente Aqua.

### 3. Añadir el repositorio

```bash
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list
```

- `signed-by=` limita esa clave solo a este repositorio.
- `generic` sirve para cualquier versión de Debian o Ubuntu.

### 4. Instalar y verificar

```bash
sudo apt-get update
sudo apt-get install -y trivy
trivy --version
```

- Comprueba que la versión no sea 0.69.4, 0.69.5 ni 0.69.6.

### 5. Descargar la base de datos (opcional)

```bash
trivy image --download-db-only
```

- Descarga la base de datos de CVE (unos 140 MB) a `~/.cache/trivy`. Trivy la actualiza sola cuando hace falta.

## Pruebas

Tres pruebas cubren los usos principales: la propia máquina, un proyecto con fallos puestos a propósito y una imagen Docker antigua.

### Prueba A: escanear la VM

```bash
sudo trivy rootfs --scanners vuln --pkg-types os --severity HIGH,CRITICAL /
```

- `rootfs /` analiza todo el sistema de archivos.
- `--pkg-types os` analiza solo los paquetes de Debian, sin necesidad de la base de datos de Java.
- La tabla resultante muestra el paquete, el CVE, la gravedad, la versión instalada y la versión que lo corrige.

### Prueba B: proyecto con fallos a propósito

Se crea una carpeta con tres errores típicos.

```bash
mkdir -p ~/lab-trivy/app && cd ~/lab-trivy/app
```

- Crea la carpeta de prueba y entra en ella.

```bash
cat > requirements.txt <<'EOF'
Django==2.2.0
requests==2.19.0
EOF
```

- Dependencias de Python en versiones antiguas, con CVE conocidos.

```bash
cat > config.py <<'EOF'
GITHUB_TOKEN = "ghp_1234567890abcdefghijABCDEFGHIJ123456"
EOF
```

- Un token de GitHub falso, pero con formato real, escrito dentro del código.

```bash
cat > Dockerfile <<'EOF'
FROM ubuntu:latest
RUN apt-get update && apt-get install -y curl
CMD ["bash"]
EOF
```

- Un Dockerfile que usa la etiqueta `latest` y se ejecuta como root.

```bash
trivy fs --scanners vuln,secret,misconfig .
```

- Resultado esperado: CVE en `requirements.txt`, un secreto CRITICAL en `config.py` y avisos de configuración en `Dockerfile`.

### Prueba C: imagen Docker antigua

```bash
trivy image --severity CRITICAL python:3.4-alpine
```

- Trivy descarga la imagen del registro sin necesidad de tener Docker instalado.
- Es una imagen muy antigua, así que aparecen muchas vulnerabilidades críticas.

## Comandos favoritos

| Para qué | Comando |
| --- | --- |
| Ver los fallos de la máquina que ya tienen parche | `sudo trivy rootfs --scanners vuln --ignore-unfixed /` |
| Ver solo lo grave de la máquina, incluidas las librerías Java | `sudo env TMPDIR=/var/tmp trivy rootfs --scanners vuln --severity HIGH,CRITICAL /` |
| Revisar un proyecto: CVE, secretos y configuración | `trivy fs --scanners vuln,secret,misconfig .` |
| Revisar una imagen de contenedor | `trivy image --severity CRITICAL python:3.4-alpine` |

### 1. Fallos con parche disponible

```bash
sudo trivy rootfs --scanners vuln --ignore-unfixed /
```

- `--ignore-unfixed` oculta los fallos sin corrección publicada. Lo que queda se puede resolver actualizando.
- Es el comando más práctico para decidir qué actualizar.

### 2. Solo lo grave, usando el disco como temporal

```bash
sudo env TMPDIR=/var/tmp trivy rootfs --scanners vuln --severity HIGH,CRITICAL /
```

- `TMPDIR=/var/tmp` evita el error de espacio: en Debian 13 `/tmp` está en RAM y la base de datos de Java no cabe.
- `env` delante hace que la variable llegue a Trivy a través de `sudo`.
- `--severity HIGH,CRITICAL` reduce la salida a lo prioritario.

### 3. Revisar un proyecto completo

```bash
trivy fs --scanners vuln,secret,misconfig .
```

- Analiza la carpeta actual (`.`) con los tres escáneres a la vez.
- Es útil antes de subir código a un repositorio o de desplegar una aplicación.

### 4. Revisar una imagen

```bash
trivy image --severity CRITICAL python:3.4-alpine
```

- Cambia `python:3.4-alpine` por la imagen que vayas a usar, por ejemplo `nginx:latest`.
- Conviene hacerlo antes de desplegar cualquier contenedor.

## Generar y ver informes

Guardar el resultado en JSON permite escanear una vez y revisarlo después en el formato que haga falta.

### Generar

```bash
trivy fs --format json --output ~/lab-trivy/informe.json ~/lab-trivy/app
trivy fs --format cyclonedx --output ~/lab-trivy/sbom.json ~/lab-trivy/app
```

- El primero guarda el informe en JSON, que pueden leer otros programas (SIEM, scripts, paneles).
- El segundo genera un SBOM en formato CycloneDX: el inventario de componentes.

### Ver

```bash
# Navegador (visor JSON integrado de Firefox)
firefox ~/lab-trivy/informe.json

# Volver a ver la tabla sin escanear de nuevo (solo informes JSON de Trivy, no SBOM)
trivy convert --format table ~/lab-trivy/informe.json

# Recorrer el JSON completo (requiere: sudo apt-get install -y jq)
jq . ~/lab-trivy/informe.json | less

# Listar los componentes del SBOM
jq '.components[] | {name, version}' ~/lab-trivy/sbom.json

# Buscar vulnerabilidades a partir del SBOM, sin tener el software
trivy sbom ~/lab-trivy/sbom.json
```

### Listado de vulnerabilidades con jq

```bash
jq -r '.Results[].Vulnerabilities[]? | [.Severity, .VulnerabilityID, .PkgName, .InstalledVersion, .FixedVersion] | @tsv' ~/lab-trivy/informe.json
```

- Muestra una vulnerabilidad por línea: gravedad, CVE, paquete, versión instalada y versión corregida.
- El `?` evita errores en los ficheros que no tienen vulnerabilidades.

## Problemas frecuentes y soluciones

### `user is not in the sudoers file`

Causa: si al instalar Debian se pone contraseña de root, el usuario no se añade al grupo `sudo`.

```bash
su -
apt-get install -y sudo
usermod -aG sudo <usuario>
id <usuario>
reboot
```

1. `su -` cambia a root. Pide la contraseña de root, no la del usuario.
2. `apt-get install -y sudo` instala sudo si no está.
3. `usermod -aG sudo <usuario>` añade el usuario al grupo `sudo`. Sin la `-a` el usuario sale de sus otros grupos.
4. `id <usuario>` debe mostrar `27(sudo)`.
5. `reboot` aplica el grupo nuevo. En un escritorio gráfico no basta con cerrar la terminal.

Comprobación: `sudo whoami` debe responder `root`.

### `no space left on device`

Causa: Trivy detecta librerías Java y descarga su base de datos (casi 1 GB comprimida). La descarga va a `/tmp`, que en Debian 13 está en RAM y no tiene sitio suficiente.

```bash
df -h / /tmp
```

- Muestra el espacio libre en el disco (`/`) y en la RAM (`/tmp`).

Soluciones:

- Escanear solo los paquetes del sistema: añadir `--pkg-types os`.
- Usar el disco como temporal: `sudo env TMPDIR=/var/tmp trivy ...`. Necesita 5–6 GB libres en `/`.
- Si el disco va justo: ampliarlo en Proxmox (VM → Hardware → disco → Disk Action → Resize) y extender la partición dentro de Debian.


## Fuentes

- [Instalación oficial de Trivy](https://trivy.dev/docs/dev/getting-started/installation/)
- [Aviso de seguridad GHSA-69fq-xp46-6x23](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)
- [Repositorio de Trivy](https://github.com/aquasecurity/trivy)
