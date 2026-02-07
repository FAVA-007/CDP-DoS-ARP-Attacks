# 🚨 CDP Flooding Denial of Service (DoS) - Scapy

> **Proyecto educativo de ciberseguridad** | Ataques de Capa 2 | Layer 2 Discovery Protocol Attacks

## 📖 Descripción

Este proyecto contiene un script educativo en **Python** utilizando la librería **Scapy** para demostrar vulnerabilidades en el protocolo **CDP (Cisco Discovery Protocol)**. 

El objetivo es ilustrar cómo un atacante puede realizar una **inundación de paquetes CDP** para:
- Saturar las tablas de vecinos en switches y routers Cisco
- Causar denial of service en dispositivos de red
- Exponer vulnerabilidades en protocolos de descubrimiento de Capa 2

⚠️ **AVISO LEGAL:** Este material es **solo para fines educativos**. Está estrictamente prohibido su uso en redes sin autorización explícita del propietario.

---

## 📋 Requisitos del Sistema

| Requisito | Detalles |
|-----------|----------|
| **SO** | Kali Linux (recomendado) / Linux con privilegios root |
| **Python** | 3.7 o superior |
| **Librerías** | `scapy` |
| **Privilegios** | Acceso root para manipular paquetes de red |

### 🔧 Instalación Rápida

```bash
# Instalar dependencias
sudo apt update
sudo apt install python3-pip

# Instalar Scapy
pip3 install scapy

# Clonar o descargar el repositorio
git clone https://github.com/FAVA-007/CDP-DoS-ARP-Attacks.git
cd CDP-DoS-ARP-Attacks
```

---

## ⚙️ Parámetros del Script

### Configuración por Defecto

| Parámetro | Valor | Descripción |
|-----------|-------|-------------|
| **MAC Destino** | `01:00:0c:cc:cc:cc` | Dirección Multicast de Cisco |
| **Device ID** | Aleatorio | Simula múltiples dispositivos |
| **Interfaz** | `eth0` | Red de ataque (configurable) |
| **Intervalo** | `0.01s` | Tiempo entre paquetes |

---

## 🚀 Uso del Script

### Opción 1: Simulación (Sin Enviar Paquetes)

```bash
sudo python3 script.py --dry-run --iface eth0 --count 10
```

### Opción 2: Ejecución Controlada

```bash
# Enviar 100 paquetes con intervalo de 0.1 segundos
sudo python3 script.py --iface eth0 --count 100 --interval 0.1
```

### Opción 3: Inundación Continua (Presiona Ctrl+C para detener)

```bash
sudo python3 script.py --iface eth0 --interval 0.01
```

### Opciones Disponibles

```
--iface IFACE              Interfaz de red (default: eth0)
--dst DST_MAC              MAC destino (default: 01:00:0c:cc:cc:cc)
--count COUNT              Número de paquetes (0 = infinito)
--interval SECONDS         Delay entre envíos (default: 0.01)
--dry-run                  No enviar paquetes; solo simular
--device-prefix PREFIX     Prefijo para Device ID (default: dev)
```

---

## 🛡️ Medidas de Mitigación

### En Equipos Cisco

```cisco
! Deshabilitar CDP en interfaces específicas
interface GigabitEthernet0/0
  no cdp enable

! O deshabilitar CDP globalmente
no cdp run

! Configurar Control Plane Policing (CoPP)
policy-map PROTECT-CPU
 class CDP-TRAFFIC
  police 1000 conform-action transmit exceed-action drop
```

### En la Red

- ✅ Implementar **Dynamic ARP Inspection (DAI)**
- ✅ Usar **BPDU Guard** en puertos de acceso
- ✅ Limitar paquetes CDP con **ACLs**
- ✅ Monitoreo con **SNMP traps**

---

## 📸 Evidencias

Coloca tus capturas de pantalla en la carpeta `images/`:

```
images/
├── show_cdp_neighbors.png
├── switch_before_attack.png
└── switch_after_attack.png
```

---

## 📚 Archivos del Proyecto

```
CDP-DoS-Scapy/
├── script.py          # Script principal de ataque
├── README.md          # Este archivo
└── images/            # Capturas de pantalla
```

---

## ⚖️ Consideraciones Legales

**ESTE SCRIPT SOLO DEBE USARSE:**

- ✅ En laboratorios académicos autorizados
- ✅ En redes de prueba controladas
- ✅ Con permiso explícito del propietario de la red
- ✅ Para fines educativos y de investigación

**PROHIBIDO:**

- ❌ Usarlo contra redes ajenas sin autorización
- ❌ Causa de daño deliberado
- ❌ Violación de leyes locales de ciberseguridad

---

## 👨‍💻 Autor

**Proyecto Académico** | Ciberseguridad - Capa 2  
*Desarrollado con fines educativos*

---

## 📖 Referencias

- [Cisco CDP Protocol](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-software/12069-cdp-protocol.html)
- [Scapy Documentation](https://scapy.readthedocs.io/)
- [Layer 2 Security](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/12013-sp-layer2sec.html)
