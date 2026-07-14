# Baseline de entorno y comandos

Proyecto: `smart-picking-qt5-robotics`  
Fecha: 2026-07-14  
Ticket: `SPQ-001`  
Commit: `main @ 9dafc09`

## Alcance de esta evidencia

Este ticket no cambia el comportamiento de la aplicación. Los únicos archivos
creados por el ticket son este documento y `requirements-legacy.txt`.

El árbol de trabajo ya contenía cambios antes de iniciar el ticket, autorizados
por el usuario para continuar. Por tanto, este ticket no puede demostrar un
árbol limpio ni atribuir esos cambios preexistentes a SPQ-001. El `git diff
--stat` inicial mostraba ocho archivos tracked modificados/eliminados (654
inserciones y 229 eliminaciones), incluidos `banapick/ui/live_panel.py`,
`examples/picker/camera.py` y `docs/BANAPICK_LIVE_UI_SPEC.md` eliminado.

## Versiones reales

Comandos ejecutados:

```bash
lsb_release -a
uname -a
python3 --version
jetson_release
nvidia-smi
```

Resultados:

- Ubuntu 22.04.4 LTS (Jammy).
- Linux `5.15.136-tegra` en `aarch64`.
- Python del sistema 3.10.12.
- `jetson_release`: NVIDIA Jetson Orin NX Engineering Reference Developer Kit,
  JetPack 6.0 / L4T 36.3.0; CUDA 12.2.140, cuDNN 8.9.4.25 y TensorRT 8.6.2.3.
- `nvidia-smi` falló en el primer entorno de ejecución: no pudo comunicarse con
  el driver NVIDIA. No se interpreta como ausencia de la instalación Jetson,
  pues `jetson_release` sí informó las bibliotecas instaladas.

## Entorno legacy

Comando de inventario ejecutado:

```bash
/home/ebenezer/Documents/deepstreamobjects/venv/bin/python3 -m pip freeze > requirements-legacy.txt
```

Resultado: correcto; `requirements-legacy.txt` contiene 144 dependencias.

El launcher `venv/bin/pip` no es ejecutable: su shebang referencia el path
inexistente `/home/ebenezer/Documents/deepstreamObjects/venv/bin/python3`
(`deepstreamObjects` con mayúscula). Se usó `python3 -m pip` del mismo venv,
que resolvió `pip 26.1` desde
`deepstreamobjects/venv/lib/python3.10/site-packages/pip`. Durante el freeze
apareció una advertencia no bloqueante de caché de pip no escribible.

## Pruebas de comandos existentes

### `./run.sh main.py --no-pipeline`

Primer intento en el entorno restringido: salida 1 con
`RuntimeError: Gtk couldn't be initialized`.

Reintento fuera del sandbox, limitado con `timeout 30s`, para poder confirmar
el arranque y cerrarlo sin interacción manual:

```bash
timeout 30s ./run.sh main.py --no-pipeline
```

Resultado observado: cargó el modelo activo `Banana (Seg Small)`, detectó la
cámara Scepter `192.168.1.101`, ejecutó `scInitialize`, encontró el serial
`GN3201PBCB2500042` y abrió la cámara. El proceso se detuvo por el timeout
(código 124), que fue el mecanismo de cierre del smoke test.

### `python3 -m banapick`

Primer intento en el entorno restringido: salida 134 por inicialización GTK,
errores CUDA y fallo de escritura del log de Scepter.

Reintento fuera del sandbox, limitado con `timeout 30s`:

```bash
timeout 30s python3 -m banapick
```

Resultado observado: inició la configuración MockRobot, el pipeline
DeepStream, NvMultiObjectTracker y deserializó correctamente el motor TensorRT
`models/banana-seg-small/model_b1_gpu0_fp16.engine`. La cámara no se encontró
en un primer intento y posteriormente el log informó `Cámara conectada`.
El proceso no produjo un cierre limpio verificable dentro de la ventana de
observación; no se declara como prueba verde.

### `python3 test_integration.py`

Primer intento restringido: salida 1 porque el sandbox denegó la creación de
socket para el simulador TCP (`PermissionError: [Errno 1] Operation not
permitted`).

Reintento fuera del sandbox, limitado con `timeout 60s`:

```bash
timeout 60s python3 test_integration.py
```

Resultado: `MockRobot` pasó y el simulador TCP escuchó en `127.0.0.1:9998`;
el primer pick avanzó hasta `Retrayendo...`. El proceso terminó por
segmentation fault bajo `timeout`, con código 139. Esta prueba no pasa.

## Bloqueos y limitaciones

1. El launcher legacy `venv/bin/pip` conserva un shebang roto; el freeze solo
   es reproducible mediante `venv/bin/python3 -m pip` hasta corregirlo fuera de
   este ticket.
2. El test de integración no termina correctamente en este entorno aun fuera
   del sandbox (segmentation fault bajo el timeout).
3. Las pruebas GUI son observaciones controladas por timeout: requieren una
   sesión gráfica interactiva para validar apertura y cierre manual limpios.
4. El árbol de trabajo conserva cambios preexistentes y no está limpio. No se
   modificaron esos archivos para este ticket.

## Reintento de despliegue en entorno nuevo

Por solicitud del usuario se creó el entorno temporal
`/tmp/smartpick-spq001-venv` con:

```bash
python3 -m venv --system-site-packages /tmp/smartpick-spq001-venv
```

El entorno usa Python 3.10.12 e importó correctamente `gi`, `cv2`, `numpy`,
`torch`, `ultralytics` y `pyds`. Versiones observadas: OpenCV 4.13.0, NumPy
2.2.6, torch 2.4.0a0+07cecf4168.nv24.05 y ultralytics 8.4.38.

Despliegues de smoke test fuera del sandbox y con timeout:

```bash
PYTHONNOUSERSITE=1 timeout 30s /tmp/smartpick-spq001-venv/bin/python -u main.py --no-pipeline
PYTHONNOUSERSITE=1 timeout 45s /tmp/smartpick-spq001-venv/bin/python -u -m banapick
```

El primero inicializó Scepter, encontró el serial `GN3201PBCB2500042` y abrió
la cámara. El segundo arrancó con `MockRobot`, inicializó DeepStream,
NvMultiObjectTracker y TensorRT, deserializó el motor
`models/banana-seg-small/model_b1_gpu0_fp16.engine` y conectó la cámara.
Los procesos se observaron solo durante el timeout; no constituyen una prueba
de cierre limpio. No se habilitó movimiento real del robot.

Este entorno está en `/tmp`, no es un lock de dependencias ni sustituye al
venv legacy de producción.

## Estado de aceptación

- Versiones y resultados reales: registrados.
- Freeze legacy: generado mediante el intérprete funcional del mismo venv.
- Ausencia de cambios preexistentes: no demostrable; el árbol ya estaba sucio
  antes de SPQ-001 y el usuario autorizó continuar con dichos cambios.
- Prueba de integración: fallida (segmentation fault). Por la regla del
  ticket, no se avanza a SPQ-002.
