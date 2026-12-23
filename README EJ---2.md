# Práctica 1.6.8: Respaldo y restauración de configuraciones

Comandos tomados de las salidas de Packet Tracer. Se incluyen los errores cometidos.

✅ Correcto · ❌ Error o no hizo lo esperado · ⌨️ Comando escrito a medias o incompleto

---

## ROUTER R1

### Errores durante la configuración inicial

| Comando | Estado | Qué pasó |
|---|---|---|
| `service password-encryption` | ✅ | Cifra las contraseñas |
| `banner motd # Acceso no autporizado prohibido#` | ❌ | Error de escritura: "autrizado" |
| `interface range f0/1 - 4 , f0/7 - 24 , g0/1 - 2` | ❌ | Es un comando del switch; el router lo rechazó (se intentó 2 veces) |

La configuración guardada muestra después el mensaje ya corregido.

### Restauración desde TFTP

```
copy tftp: running-config
  Address: 192.168.1.3
  Source filename: R1-confg
```

### Respaldo en flash

```
dir flash:
more flash:R1-running-config-backup
```

Nota: en la flash quedó un archivo llamado `dir flash:`, porque ese texto se escribió cuando pedía el nombre.

### Borrado y primer intento (con errores)

| Comando o respuesta | Estado | Qué pasó |
|---|---|---|
| `erase startup-config` | ✅ | Borró la NVRAM |
| `reload`, `Save? no`, `confirm: n` | ❌ | La `n` canceló el reinicio |
| `enable` | ✅ | Seguía en `R1#` |
| `copy flash:R1-running-config-backup running-config` | ❌ | `Invalid input` (2 veces): Packet Tracer no aceptó esta forma |

### Reinicio y restauración desde flash

```
reload
  Save? no
  Proceed with reload? [Enter]
  Initial configuration dialog? no
enable
copy flash: running-config
  Source filename: R1-running-config-backup
  Destination filename: [Enter]
```

### Encender la interfaz, verificar y guardar

```
configure ter              ⌨️
configure terminal
inter                      ⌨️
interface g0/0/1
no sh
end
show ip interface brief
copy running-config startup-config
```

Resultado: `GigabitEthernet0/0/1  192.168.1.1  up  up` y `[OK]`.

---

## SWITCH S1

### Configuración inicial

```
enable
conf                       ⌨️
configure terminal
hostname S1
no ip domain-lookup
enable secret class
line console 0
password chetes12
login
exit
line vty 0 15
password class1 12
login
exit
service password-encryption
banner motd #Acceso no autorizado prohibido #
interface range f0/1 - 4 , f0/7 - 24 , g0/1 - 2
shutdown
exit
interface vlan 1
ip ad                      ⌨️
ip address 192.168.1.11 255.255.255.0
no sh
exit
ip default-gateway 192.168.1.1
end
copy running-config startup-config
```

### Antes del respaldo

| Comando | Estado | Qué pasó |
|---|---|---|
| `enable` | ✅ | |
| `class1` | ❌ | Se escribió como comando; el switch no lo reconoció |
| `copy running-config startup-config` | ✅ | `[OK]` |

### Respaldo a TFTP

```
copy running-config tftp:
  Address: 192.168.1.3
  Destination filename: [Enter]  (S1-confg)
```

### Cambio de nombre

| Comando | Estado | Qué pasó |
|---|---|---|
| `enable` | ✅ | |
| `configura terminal` | ❌ | Es `configure` |
| `conf`, `configure ter` | ⌨️ | Incompletos |
| `configure terminal` | ✅ | |
| `hostname Switch1` | ✅ | |
| `end` | ✅ | |

### Restauración desde TFTP

| Comando | Estado | Qué pasó |
|---|---|---|
| `copy tftp: running-config` con `S1-config` | ❌ | El archivo no existe: sobra la "i" |
| `copy tftp: running-config^Z` | ⌨️ | Terminó con Ctrl+Z |
| `copy tftp: running-config` con `S1-confg` | ✅ | El nombre volvió a `S1` |
| `show running-config` | ✅ | Muestra `hostname S1` |

---

## SERVER (PC-A, 192.168.1.3)

```
ping 192.168.1.11
ping 192.168.1.1
```

Se hicieron dos rondas. Ambos equipos respondieron. En algunos casos se perdió el primer paquete (`Request timed out`).
