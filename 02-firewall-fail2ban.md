# Proyecto 2: Implementación de Firewall y Mitigación de Fuerza Bruta

## 🎯 Objetivo del Proyecto
Restringir el acceso de red al servidor únicamente a los puertos necesarios y automatizar el bloqueo de direcciones IP maliciosas que intenten realizar ataques de fuerza bruta.

## 🛠️ Tecnologías Utilizadas
* **Firewall:** UFW (Uncomplicated Firewall)
* **IPS/IDS Básico:** Fail2ban
* **Sistema de control de servicios:** systemd

## 📝 Pasos Realizados

### 1. Configuración de UFW (Políticas de Red)
Se instaló UFW para gestionar las reglas de `iptables` de forma simplificada.
* Se configuró una política de denegación por defecto para el tráfico entrante (`deny incoming`).
* **Regla crítica:** Se permitió explícitamente el tráfico TCP en el puerto SSH (ej. `2222/tcp`) ANTES de habilitar el firewall para evitar la pérdida de acceso remoto.
* Se habilitó el firewall para que persista tras los reinicios.
`sudo ufw allow [puerto]/tcp`
`sudo ufw enable`

### 2. Implementación de Fail2ban (Seguridad Activa)
Se instaló Fail2ban para analizar los logs del sistema y banear dinámicamente atacantes.
* Se siguió la buena práctica de clonar `jail.conf` a `jail.local` para proteger las configuraciones de futuras actualizaciones del paquete.
* Se habilitó e inició el servicio mediante `systemctl`.
* Se verificó el funcionamiento del "jail" de `sshd` usando la herramienta de cliente.
`sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`
`sudo fail2ban-client status sshd`

## 💡 Resultados y Aprendizaje
El servidor ahora cuenta con una capa de seguridad a nivel de red. Aprendí la importancia de la secuencia de comandos al configurar firewalls remotos (abrir puertos antes de habilitar) y la arquitectura básica de "jails" en Fail2ban para la defensa automatizada.
