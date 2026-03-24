# Proyecto 1: Bastionado y Securización de SSH en Debian Headless

## 🎯 Objetivo del Proyecto
Asegurar el acceso remoto a un servidor Debian eliminando las vulnerabilidades asociadas a la autenticación por contraseña y previniendo ataques de fuerza bruta al servicio SSH.

## 🛠️ Tecnologías Utilizadas
* **OS:** Debian GNU/Linux (Headless)
* **Servicios:** OpenSSH Server
* **Herramientas:** `ssh-keygen`, `nano`, `systemctl`
* **Criptografía:** Algoritmo Ed25519

## 📝 Pasos Realizados

### 1. Creación de Usuario Administrador
Para evitar el uso del usuario `root`, se creó un usuario estándar con privilegios de superusuario mediante el grupo `sudo`.
`adduser [usuario]`
`usermod -aG sudo [usuario]`

### 2. Generación e Implementación de Claves SSH
Se generó un par de claves criptográficas utilizando el algoritmo Ed25519 (por su alto rendimiento y seguridad) en la máquina cliente. La clave pública se copió al servidor.
`ssh-keygen -t ed25519 -C "admin-key"`
`ssh-copy-id [usuario]@[ip_servidor]`

### 3. Hardening del archivo de configuración SSH (`sshd_config`)
Se modificó el archivo `/etc/ssh/sshd_config` para aplicar las siguientes políticas de seguridad:
* `PermitRootLogin no`: Se deshabilitó el acceso directo al usuario root.
* `PasswordAuthentication no`: Se forzó el uso exclusivo de claves SSH, deshabilitando el login por contraseña.
* `Port 2222`: (Opcional) Se cambió el puerto por defecto para mitigar escaneos automatizados (bots) en el puerto 22.

### 4. Aplicación de Cambios
Se reinició el servicio SSH de manera segura, manteniendo la sesión actual abierta para evitar pérdida de acceso en caso de errores de configuración.
`sudo systemctl restart ssh`

## 💡 Resultados y Aprendizaje
El servidor ahora es invulnerable a ataques de diccionario o fuerza bruta basados en contraseñas. Comprendí la importancia de probar las conexiones en sesiones paralelas antes de cerrar la sesión principal para evitar bloqueos accidentales.
