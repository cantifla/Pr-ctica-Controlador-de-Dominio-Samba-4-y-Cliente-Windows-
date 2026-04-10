Práctica: Controlador de Dominio Samba 4 y Cliente Windows 🌐
Autor: Edwind Isaías

Matrícula: 20240318

Dominio: SO3.inet

Usuario: lanegracubana

🚀 Pasos en el SERVIDOR (Linux)
1. Preparación e Instalación
Samba 4 requiere paquetes específicos para actuar como controlador de dominio (AD DC).

Bash
# Actualizar e instalar dependencias de Samba AD DC
sudo apt update
sudo apt install samba krb5-user smbclient -y
(Nota: Si te sale una pantalla azul de Kerberos pidiendo el "Realm", escribe SO3.INET en mayúsculas).

2. Creación del Usuario y Alta en Samba
Primero creamos el usuario en el sistema operativo y luego lo vinculamos a la base de datos de Samba.

Bash
# Crear el usuario en Linux
sudo adduser lanegracubana --gecos ""

# Asignar la contraseña (tu matrícula: 20240318)
echo "lanegracubana:20240318" | sudo chpasswd

# Agregar el usuario a la base de datos de Samba
sudo smbpasswd -a lanegracubana
3. Configuración del Dominio (Provisionamiento)
Antes de crear el dominio, debemos limpiar la configuración vieja de Samba.

Bash
# Detener servicios actuales
sudo systemctl stop smbd nmbd winbind
sudo systemctl disable smbd nmbd winbind

# Borrar el archivo de configuración original para que Samba genere uno nuevo de AD
sudo rm /etc/samba/smb.conf

# Provisionar el dominio (Interactúas con el asistente)
sudo samba-tool domain provision --use-rfc2307 --interactive
Al provisionar usa estos datos:

Realm: SO3.INET

Domain: SO3

Server Role: dc

DNS Backend: SAMBA_INTERNAL

DNS Forwarder: 8.8.8.8

Administrator Password: Una clave fuerte (ej. Unphu2026!)

🚀 Pasos en el CLIENTE (Windows 10)
4. Configuración de Red
Para que Windows vea el dominio, su DNS principal debe ser la IP de tu servidor Linux.

Ve a Configuración de Red > Cambiar opciones del adaptador.

Clic derecho en tu tarjeta de red > Propiedades > Protocolo de Internet versión 4 (TCP/IPv4).

Pon la IP de tu Windows fija y en Servidor DNS preferido pon la IP de tu Linux.

5. Unirse al Dominio
Clic derecho en Este equipo > Propiedades > Configuración avanzada del sistema.

Pestaña Nombre de equipo > botón Cambiar.

En Miembro de, selecciona Dominio y escribe: SO3.inet.

Te pedirá usuario y clave: Usa el Administrador del dominio que creaste en el paso 3.

Si dice "Bienvenido al dominio SO3.inet", ¡ya coronaste! Reinicia el Windows.

6. Autenticación con el Usuario
En la pantalla de bloqueo de Windows, selecciona "Otro usuario".

Escribe el usuario: lanegracubana.

Contraseña: 20240318.

Windows creará el perfil de usuario de dominio automáticamente.

🛠️ Plan de Contingencia (Troubleshooting)
🛡️ Si Windows dice "No se pudo contactar con el controlador de dominio":

Causa: Casi siempre es el DNS o el Firewall.

Solución: Haz un ping SO3.inet desde el CMD de Windows. Si no responde, revisa que el DNS en Windows sea la IP de Linux. Apaga el firewall en Linux momentáneamente: sudo ufw disable.

🛡️ Si el comando samba-tool no funciona:

Solución: Asegúrate de iniciar el servicio de AD DC (que es distinto al smbd normal):
sudo systemctl unmask samba-ad-dc
sudo systemctl start samba-ad-dc
