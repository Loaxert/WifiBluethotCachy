# Reparación de Wi-Fi y Bluetooth (MediaTek MT7922) en CachyOS

Este documento detalla la solución técnica para corregir los errores de comunicación (`patch semaphore` e `IO_PAGE_FAULT`) entre chips MediaTek y procesadores AMD.

## 🛠 1. Configuración del Kernel (Limine)

Es necesario añadir parámetros de arranque para evitar conflictos con la protección de memoria de AMD (**IOMMU**) y la gestión de energía del bus PCIe.

1.  **Abrir el archivo de configuración:**
    ```bash
    sudo micro /etc/default/limine
    ```
2.  **Añadir parámetros:**
    En la línea `KERNEL_CMDLINE[default]`, añade al final (dentro de las comillas):
    *   `iommu=pt`: Permite el acceso directo del driver al hardware.
    *   `pcie_aspm=off`: Evita que el chip entre en modo de ahorro de energía profundo (causante de cuelgues).

3.  **Actualizar el cargador:**
    ```bash
    sudo limine-deploy
    ```

---

## ⚡ 2. Reset Eléctrico (El paso más importante)

Si el chip está bloqueado a nivel de hardware, el sistema no lo verá hasta que se vacíe la energía residual.

1.  **Apaga** el equipo.
2.  **Desconecta** el cable de alimentación.
3.  Mantén el botón de encendido presionado por **60 segundos**.
4.  Vuelve a conectar y enciende.

---

## 🖥 3. Ajustes de Compatibilidad (Dual Boot / BIOS)

Para evitar que el problema se repita, realiza estos cambios:

*   **En Windows:** Desactiva el "Inicio Rápido" en las *Opciones de Energía*.
*   **En BIOS:** Desactiva la opción "Fast Boot".

---

## 🔍 Comandos de Diagnóstico

Si el error vuelve a ocurrir, verifica el estado con:


| Comando | Función |
| :--- | :--- |
| `rfkill list` | Revisa si el hardware está bloqueado (debe aparecer algo). |
| `dmesg \| grep mt7921e` | Muestra si el firmware cargó correctamente. |
| `inxi -N` | Confirma que el driver está activo en la tarjeta. |

