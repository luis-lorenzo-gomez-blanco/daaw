# Checklist de Verificación - Servicio FTP (vsftpd)

**Alumno/a:** [Nombre y Apellidos]  
**Fecha de realización:** [DD/MM/2026]  
**IP del Servidor FTP:** [Ej. 192.168.1.50]  

---

## 1. Estado del Servicio, Grupos y Configuración General

| Estado | Ítem a comprobar | Resultado esperado | Evidencia (Captura de pantalla) |
| :---: | :--- | :--- | :---: |
| [ ] | **Estado del demonio `vsftpd`** | El servicio se encuentra activo (`active (running)`) mediante `systemctl status vsftpd`. | `![Estado servicio](images/01-estado-servicio.png)` |
| [ ] | **Puertos a la escucha** | El servidor escucha en el puerto 21 (y rango pasivo configurado) verificado con `ss -tulpn`. | `![Puertos](images/02-puertos.png)` |
| [ ] | **Grupos y permisos en sistema** | Los grupos `ftp_admins`, `ftp_editores` y `ftp_invitados` existen (`getent group`) y son propietarios de sus directorios correspondientes (`ls -ld`). | `![Grupos y permisos](images/03-grupos-permisos.png)` |
| [ ] | **Acceso anónimo bloqueado** | Al intentar conectar como usuario `anonymous`, el servidor rechaza el acceso (`530 Login incorrect`). | `![Bloqueo anonimo](images/04-anonimo-bloqueado.png)` |
| [ ] | **Mensaje de bienvenida (Banner)** | Al establecer conexión desde consola o cliente gráfico se muestra el mensaje personalizado configurado en `ftpd_banner`. | `![Banner](images/05-banner.png)` |

---

## 2. Comprobación de Modos de Transferencia (Texto vs. Binario)

| Estado | Ítem a comprobar | Resultado esperado | Evidencia (Captura de pantalla) |
| :---: | :--- | :--- | :---: |
| [ ] | **Transferencia en Modo Texto (ASCII)** | Desde cliente consola, se activa el modo texto (`ascii` / `200 Switching to ASCII mode`) y se transfiere un fichero de texto plano (`.txt` / `.html`) verificando que se lee correctamente sin caracteres extraños. | `![Modo ASCII](images/06-modo-ascii.png)` |
| [ ] | **Transferencia en Modo Binario (Binary)** | Desde cliente consola, se activa el modo binario (`binary` / `200 Switching to Binary mode`) y se transfiere una imagen o archivo comprimido (`.png` / `.zip`) verificando su integridad (ej. `md5sum` idéntico en origen y destino). | `![Modo Binario](images/07-modo-binario.png)` |

---

## 3. Comprobación de Usuarios y Permisos por Grupo

### 3.1. Grupo `ftp_admins` — Usuario `admin_web` *(Prueba desde Cliente Gráfico - FileZilla)*

| Estado | Ítem a comprobar | Resultado esperado | Evidencia (Captura de pantalla) |
| :---: | :--- | :--- | :---: |
| [ ] | **Autenticación y ruta inicial** | Inicia sesión correctamente y accede al directorio `/var/www/html`. | `![Login admin](images/08-admin-login.png)` |
| [ ] | **Permisos de escritura y subida** | Permite subir un archivo de prueba (`index_test.html`) y crear subcarpetas sin errores. | `![Subida admin](images/09-admin-subida.png)` |
| [ ] | **Permisos de modificación y borrado** | Permite renombrar y eliminar archivos existentes en `/var/www/html`. | `![Borrado admin](images/10-admin-borrado.png)` |

### 3.2. Grupo `ftp_editores` — Usuario `editor_web` *(Prueba desde Cliente Consola - `ftp` / `lftp`)*

| Estado | Ítem a comprobar | Resultado esperado | Evidencia (Captura de pantalla) |
| :---: | :--- | :--- | :---: |
| [ ] | **Autenticación y jaula (`chroot`)** | Inicia sesión en su directorio `/home/editor_web/ftp`. Al ejecutar `pwd` muestra `/` y `cd ..` no permite subir de nivel. | `![Chroot editor](images/11-editor-chroot.png)` |
| [ ] | **Permisos de lectura y escritura** | Permite subir (`put`) y descargar (`get`) archivos dentro de su directorio asignado. | `![Escritura editor](images/12-editor-escritura.png)` |
| [ ] | **Permisos de borrado** | Permite eliminar (`delete`) archivos propios dentro de su directorio. | `![Borrado editor](images/13-editor-borrado.png)` |

### 3.3. Grupo `ftp_invitados` — Usuario `invitado_ftp` *(Prueba desde Consola o Cliente Gráfico)*

| Estado | Ítem a comprobar | Resultado esperado | Evidencia (Captura de pantalla) |
| :---: | :--- | :--- | :---: |
| [ ] | **Autenticación y jaula (`chroot`)** | Inicia sesión en `/srv/ftp/publico` sin posibilidad de salir hacia otros directorios del sistema. | `![Chroot invitado](images/14-invitado-chroot.png)` |
| [ ] | **Permiso de lectura (Descarga)** | Permite listar el contenido (`ls`) y descargar archivos existentes (`get`) correctamente. | `![Lectura invitado](images/15-invitado-lectura.png)` |
| [ ] | **Restricción de escritura (Bloqueo)** | Al intentar subir un archivo o crear una carpeta, el servidor devuelve error de permiso denegado (`550 Permission denied`). | `![Bloqueo escritura](images/16-invitado-bloqueo-escritura.png)` |
| [ ] | **Restricción de borrado (Bloqueo)** | Al intentar eliminar o renombrar un archivo existente, el servidor bloquea la operación (`550 Permission denied`). | `![Bloqueo borrado](images/17-invitado-bloqueo-borrado.png)` |

---

## 4. Observaciones e Incidencias

*(Espacio reservado para que el alumno documente cualquier problema encontrado durante el despliegue, configuración de permisos de grupo en Linux, configuración de `vsftpd.conf` o reglas de firewall y cómo lo resolvió).*
