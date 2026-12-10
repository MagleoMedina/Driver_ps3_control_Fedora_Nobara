# Driver de control PS3 para Fedora / Nobara

Driver en Python para usar un mando de PlayStation 3 (incluidos los clones) por Bluetooth en Fedora y Nobara. Se salta el servicio Bluetooth del sistema, abre los sockets L2CAP directamente y expone el mando como un joystick virtual con `evdev`.

## Cómo funciona

- Se conecta a los sockets L2CAP de los puertos 17 y 19.
- Hace el handshake específico que necesitan los mandos clon.
- Traduce los datos crudos a un dispositivo de entrada virtual (`evdev`) correctamente configurado.
- Incluye `sixpair.c`, la herramienta para emparejar el mando con la dirección Bluetooth de la PC.

## Requisitos

- Fedora o Nobara.
- Python 3.14 (versión usada en el desarrollo).
- Herramientas de compilación y librerías de BlueZ.

```bash
sudo dnf install python3-pip python3-devel bluez git gcc make evdev
```

## Instalación

1. Verifica el controlador Bluetooth:

   ```bash
   bluetoothctl list
   ```

2. Desactiva el servicio Bluetooth del sistema:

   ```bash
   sudo systemctl mask bluetooth
   ```

3. Compila `sixpair`:

   ```bash
   gcc -o sixpair sixpair.c
   ```

4. Conecta el mando por USB y empareja:

   ```bash
   ./sixpair 33:03:30:0A:88:AA   # usa la MAC de tu controlador Bluetooth
   ```

   Desconecta el USB y espera a que las luces del mando se apaguen.

5. Ejecuta el driver:

   ```bash
   python3 driver.py
   ```

6. Presiona el botón PS del mando.

## Advertencia

`systemctl mask bluetooth` **desactiva el Bluetooth del sistema** para todos los dispositivos, no solo para el mando. Para revertirlo:

```bash
sudo systemctl unmask bluetooth
sudo systemctl start bluetooth
```

Hazlo en una máquina donde puedas permitirte perder el Bluetooth mientras usas el mando.

## Archivos

```
driver.py     # sockets L2CAP + joystick virtual con evdev
sixpair.c     # emparejamiento del mando con la MAC del adaptador
sixpair       # binario compilado
```

## Notas

- Probado con mandos clon; los originales suelen funcionar con el stack Bluetooth estándar.
- El driver debe ejecutarse con permisos para leer/escribir en `/dev/input/uinput` (normalmente el grupo `input` o `root`).
