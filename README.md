CDP Flooding Denial of Service (DoS) - Script con Scapy

Este proyecto consiste en un script desarrollado en Python utilizando la librería Scapy para realizar una inundación de paquetes dirigida a la dirección multicast de CDP. El objetivo es demostrar vulnerabilidades en protocolos de descubrimiento de Capa 2 y la saturación de tablas de vecinos en dispositivos de red. Este material es únicamente educativo y debe usarse en entornos controlados con autorización explícita.

📋 Requisitos e Instalación
- Sistema Operativo: Kali Linux (recomendado para pruebas de red)
- Librerías de Python: scapy (con soporte para manipulación de tramas Ethernet)
- Dependencias: Privilegios de superusuario (root) para la manipulación de paquetes

⚙️ Parámetros Utilizados
- MAC Destino: 01:00:0c:cc:cc:cc (Dirección Multicast de Cisco)
- Device ID: Generado de forma aleatoria para simular múltiples dispositivos
- Interfaz de red: eth0 (configurable mediante la opción `--iface`)

Uso
1. Con permisos de root, instalar scapy: `pip install scapy`
2. Ejecutar el script de forma responsable (ejemplo):

```bash
sudo python3 script.py --iface eth0 --count 100 --interval 0.01
```

El script incluye una opción `--dry-run` que solo muestra qué paquetes se enviarían, sin transmitirlos.

🛡️ Medidas de Mitigación
- Deshabilitar CDP en interfaces conectadas a puertos de usuario final mediante el comando `no cdp enable`.
- Configurar Control Plane Policing (CoPP) para proteger la CPU del router.

Evidencias
Coloca las capturas de resultado (por ejemplo, `show_cdp_neighbors.png`) en la carpeta `images/` de este repositorio.

Responsable y Legal
Este material se proporciona con fines educativos y experimentales. No uses estos scripts contra redes o dispositivos sin autorización explícita del propietario.
