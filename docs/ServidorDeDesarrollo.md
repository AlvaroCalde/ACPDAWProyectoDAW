- [1.1 Ubuntu Server 26.04.1 LTS](#11-ubuntu-server-26041-lts)

  - [Configuración inicial](#configuración-inicial)

  - [Nombre y configuración de red](#nombre-y-configuración-de-red)

  - [Actualizar el sistema](#actualizar-el-sistema)

  - [Configuración de fecha y hora](#configuración-de-fecha-y-hora)

  - [Cuentas administradoras](#cuentas-administradoras)

  - [Cuentas desarrolladoras](#cuentas-desarrolladoras)

- [1.2 UFW](#12-ufw)

  - [Instalar cortafuegos](#instalar-cortafuegos)

  - [Instalar antivirus](#instalar-antivirus)

- [1.3 SSH](#13-ssh)

  - [Instalar SSH](#instalar-ssh)
  
  - [Comprobar conexión](#comprobar-conexión)

  - [Configuración SFTP](#configuración-sftp)

- [1.4 Apache HTTP](#14-apache-http)

  - [Instalación](#instalación)

  - [Verficación del servicio](#verficación-del-servicio)

  - [Módulos](#módulos)

  - [Protocolo HTTPS](#protocolo-https)
    
  - [Configuración SFTP](#configuración-sftp)

  - [Cuentas enjauladas](#cuentas-enjauladas)

- [1.5 Ejecución PHP con PHP-FPM](#15-ejecución-php-con-php-fpm)

  - [Instalación](#instalación-1)

  - [Extensiones](#extensiones)

  - [Configuración del php.ini para un entorno de desarrollo.](#configuración-del-phpini-para-un-entorno-de-desarrollo)

- [1.6 MariaDB](#16-mariadb)

  - [Instalación y configuración de MariaDB](#instalación-y-configuración-de-mariadb)

  - [Consola de MariaDB](#consola-de-mariadb)

  - [Creación de un usuario administrador](#creación-de-un-usuario-administrador)

- [1.7 PHPMyadmin](#17-phpmyadmin)

  - [Instalación](#instalación-2)

- [2. Sitios virtuales](#2-sitios-virtuales)

  - [2.1 Crear DNS sitio1 en Plesk](#21-crear-dns-sitio1-en-plesk)

  - [2.2 Configurar sitio1](#22-configurar-sitio1)

## 1. Servidor de Desarrollo

### 1.1 Ubuntu Server 26.04.1 LTS

#### Configuración inicial

**Configuración principal**

> **Nombre de la máquina**: acp-used
>
> **Memoria RAM**: 2G
>
> **Particiones**: 150G(/) y resto (350GB) (/var)
>
> **Configuración de red interface**: xxxx 
>
> **Dirección IP** :10.199.8.153/22
>
> **GW**: 10.199.8.1
>
> **DNS**: 10.151.123.21 o 10.151.126.21

Para cambiar el hostname se usa:

```
sudo hostnamectl set-hostname nuevo-nombre

```

Para comprobar todos estos valores debemos usar los siguientes comandos:

```
hostname

lsblk
sudo fdisk -l /dev/sda                          # Comprobar las distintas particiones del disco, su tamaño y su raíz

```

#### Nombre y configuración de red

**Configuración de red**
Antes de realizar cualquier cambio en la configuración mostramos la ip que tenemos y el dns de nuestra red mediante estos comandos.

```
ip a

```

Editar el fichero de configuración del interface de red  **/etc/netplan**.

```
# This is the network config written by 'subiquity'
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
- 10.199.8.153/22
      routes:
- to: default
          via: 10.199.8.1
      nameservers:
        addresses: [10.151.123.21, 10.151.126.21]
        search: [educa.jcyl.es]

```

Para terminar, debemos realizar el siguiente comando:

```
sudo netplan apply              # Aplicamos la configuración de red guardada en el archivo enp0s3.yaml.

```

#### Actualizar el sistema

Antes de realizar una instalación nueva o al encender nuestra máquina virtual se debe actualizar el sistema
y sus aplicaciones.

```
sudo apt update                 # Actualiza el sistema y aplicaciones
sudo apt upgrade                # Actualiza los paquetes

```

#### Configuración de fecha y hora

Para comprobar la fecha y la hora, y modificarlas, usaremos los siguientes comandos:

```
date                                                # Comprobar la fecha y hora
# Comprobar la hora y fechar en formato: día YYYY-MM-DD HH:MM:SS 
# También muestra la zona horaría en la que está trabajando el sistema.
timedatectl

# Para modificar la zona horaria debemos usar el siguiente comando:
sudo timedatectl set-timezone Europe/Madrid         # En caso de querer poner la zona horaria de Madrid UTG+1.

```

#### Cuentas administradoras

> root(inicio)
>
> miadmin/paso\\
>
> miadmin2/paso

Apache ya nos crea (durante la instalación principal) una cuenta administradora a la cual podemos introducirle un nombre y una contraseña(miadmin).

Una vez configurada la red y verificado el servicio, creamos el usuario miadmin2:

```
sudo adduser miadmin2                   #Creamos el usuario con contraseña paso e ignoramos el resto de datos que nos piden

```

Una vez creado el usuario tenemos que darle privilegios de sudo, es decir, meterle en el grupo sudoers para que pueda hacer ciertos comandos:

```
sudo usermod -aG sudo miadmin2          
# Meter al usuario miadmin2 en el grupo sudo sin quitarle del resto de grupos que pertenece y -G indica los grupos suplementarios a los que quieres añadir el usuario.
# Ahora lo que tenemos que hacer es el meter a miadmin2 en los mismos grupos que miadmin usando este comando y listando
  con cat /etc/group | grep miadmin     

**Comandos recomendados**
su nombreusuario                        # Inicia sesión en el usuario indicado.
exit                                    # Cierra la sesión actual.

```

#### Cuentas desarrolladoras

> operadorweb/paso
> operadorweb2/paso
> operadorweb3/paso

```
sudo adduser --home /var/www/html --ingroup www-data --shell /bin/bash operadorweb

# Ahora debemos cambiar el dueño de la carpeta /var/www/html para que pertenezca a operadorweb
sudo chown -R operadorweb:www-data /var/www/html            # Cambia el propietario y el grupo del directorio indicado.
sudo chmod -R 775 /var/www/html                             # Cambia los permisos del usuario propietario, del grupo y del resto de propieatarios.

# Para comprobar que los cambios han surgido efecto debemos hacer lo siguiente:
ls -al /var/www/html

drwxrwxr-x 2 operadorweb www-data  4096 oct  9 10:30 .
drwxr-xr-x 3 root        root      4096 oct  9 10:30 ..
-rwxrwxr-x 1 operadorweb www-data 10671 oct  9 10:30 index.html

```

## 1.2 UFW

#### Instalar cortafuegos

Para comprobar el estado del cortafuegos y saber si está activado o desactivado, se debe  usar el siguiente comando:

```
sudo systemctl status ufw                           # Mostrar el status del cortafuegos.
sudo systemctl start | restart ufw                    # Arrancar el cortafuegos.

```

De la misma manera podemos comprobar el SSH:

```
sudo systemctl status ssh                           # Mostrar el status del servicio SSH.
sudo systemctl start|restart ssh                    # Arrancar el servicio SSH.

# A mayores tenemos que comprobar el puerto del cortafuegos ufw 22.
sudo ufw status numbered

# Normalmente va a estar activo el puerto 22 y el puerto 22 v6. Éste último hay que borrarlo.
sudo ufw delete "numeropuerto"

```

#### Instalar antivirus

Se actualiza el servidor

```
sudo apt update
sudo apt upgrade -y

```

Se intala el antivirus clamav

```
sudo apt install clamav clamav-daemon -y

```

Se actualiza la base de datos del virus:
Pimero se detiene el servicio

```
sudo systemctl stop clamav-freshclam

```

y se actualiza la base de datos manualmente

```
sudo freshclam

```

Se inicia y habilita para el arranque automatico

```
sudo systemctl start clamav-freshclam
sudo systemctl enable clamav-freshclam

```

Se verifica el servicio de actualización de definiciones de virus esté activo:

```
systemctl status clamav-freshclam

```

Para saber la version del antivirus

```
clamscan --version

```

## 1.3 SSH

#### Instalar SSH

El protocolo de red SSH permite controlar y modificar servidores remotos de manera segura a través de Internet.

En el momento que estamos instalando el sistema operativo Ubuntu Server 26.04.1 LTS el instalador nos pregunta si queremos el servicio SSH.
Por tanto tenemos dos opciones para obtener el servicio SSH en nuestra máquina:

**1ª Opción:** preinstalarlo durante la instalación del sistema operativo.

**2ª Opción:** usar el siguiente comando:

```
# Actualizamos el sistema operativo.
sudo apt update

# Instalamos el servicio SSH.
sudo apt install openssh-server -y

```

En cualquiera de los dos casos debemos de comprobar que se ha instalado el servicio correctamente:

```
sudo systemctl status ssh

# En caso de necesitar iniciarlo o reiniciarlo tenemos este comando
sudo systemctl [start|restart] ssh

# Para que el servicio se inicie cada vez que se encienda la máquina tenemos este comando
sudo systemctl enable ssh

```

#### Comprobar conexión

Para conectarnos con la máquina con SSH deberemos abrir la consola de comandos en un dispositivo de la misma red
y escribir el siguiente comando:

```
ssh usuario@ip

```

Nos pedirá la contraseña del usuario y nos iniciará sesión. En ese momento podremos gestionar en remoto desde esa consola.
Hay que tener en cuenta que los límites de que se puede hacer los marcan los privilegios que tenga el usuario conectado.

#### Configuración SFTP

Para habilitar el acceso SFTP y restringir a los usuarios del grupo `sftpusers` a su propio directorio (enjaulados), editamos el archivo de configuración del servicio SSH:

```bash
sudo nano /etc/ssh/sshd_config
```

Buscamos la línea `Subsystem sftp /usr/lib/openssh/sftp-server`, la comentamos añadiendo `#` al principio y añadimos el resto de la configuración al final del archivo:

```
# Subsystem sftp /usr/lib/openssh/sftp-server

Subsystem sftp internal-sftp

Match Group sftpusers
ChrootDirectory %h
ForceCommand internal-sftp -u 2
AllowTcpForwarding yes
PermitTunnel no
X11Forwarding no
```

Guardamos los cambios y reiniciamos el servicio SSH para aplicarlos:

```bash
sudo systemctl restart ssh
```

### 1.4 Apache HTTP

#### Instalación

Para instalar un servidor web vamos a descargar y configurar Apache. El primer paso es actualizar el SO y
también los paquetes instalados. A continuación instalamos Apache2 y abrimos el puerto 80 que es el utilizados
por Apache. Al abrir el puerto se abrirá tanto el normal como el (v6) y, por recomendación de seguridad, lo borraremos.

```
sudo apt update                         #Actualizamos OS
sudo apt upgrade                        #Actualizamos paquetes instalados

sudo apt install apache2                #Instalamos Apache2 en la máquina
  
sudo ufw allow 80                       #Habilitamos el puerto 80 desde el cortafuegos.

sudo ufw status numbered                
sudo ufw delete 'numeropuerto'          #Borramos el puerto 80 (v6) usando su número de indetificación

```

Si no se ha añadido antes el usuario operadorweb:

```
sudo adduser --home /var/www/html --ingroup www-data --shell /bin/bash operadorweb

# Ahora debemos cambiar el dueño de la carpeta /var/www/html para que pertenezca a operadorweb
sudo chown -R operadorweb:www-data /var/www/html            # Cambia el propietario y el grupo del directorio indicado.
sudo chmod -R 775 /var/www/html                             # Cambia los permisos del usuario propietario, del grupo y del resto de propieatarios.

# Para comprobar que los cambios han surgido efecto debemos hacer lo siguiente:
ls -al /var/www/html

drwxrwxr-x 2 operadorweb www-data  4096 oct  9 10:30 .
drwxr-xr-x 3 root        root      4096 oct  9 10:30 ..
-rwxrwxr-x 1 operadorweb www-data 10671 oct  9 10:30 index.html

```

#### Verficación del servicio

Para verificar que Apache se ha instalado y está funcionando correctamente tenemos dos formas: entrando a un
navegador desde el ordenador anfitrión y buscando la página con al dirección IP de la máquina. Si aparece una
página como la de abajo es que Apache esta funcionando correctamente y que ambas máquinas están en la misma red.
La otra forma es mediante los siguientes comandos:

```
sudo service apache2 {opcion}
sudo systemctl {opcion} apache2

```

#### Módulos

A continuación se listan los módulos de Apache activos junto con una breve descripción de su función:

- **access_compat**: Proporciona compatibilidad con directivas de control de acceso antiguas de Apache 2.2 (como `Order`, `Allow` y `Deny`).

- **auth_basic**: Habilita la autenticación HTTP básica mediante nombre de usuario y contraseña.

- **authn_core**: Provee las funciones centrales de autenticación necesarias para otros módulos de verificación de identidad.

- **authz_core**: Proporciona las capacidades básicas de autorización y control de acceso.

- **autoindex**: Genera automáticamente listados de archivos cuando un directorio no contiene un archivo índice (como `index.html` o `index.php`).

- **cgi**: Permite la ejecución de scripts CGI (*Common Gateway Interface*).

- **cgid**: Ejecuta scripts CGI mediante un demonio externo, optimizado para MPM multihilo como *Event* o *Worker*.

- **deflate**: Comprime las respuestas HTTP (GZIP) antes de enviarlas al navegador para reducir el consumo de ancho de banda.

- **dir**: Gestiona la búsqueda y entrega de archivos índice predeterminados dentro de los directorios.

- **fcgid**: Ejecuta aplicaciones (como PHP) mediante el protocolo FastCGI con gestión eficiente de procesos persistentes.

- **filter**: Habilita el filtrado dinámico del contenido de salida antes de enviarlo al cliente.

- **headers**: Permite añadir, modificar o eliminar cabeceras HTTP tanto en peticiones como en respuestas.

- **include**: Habilita el soporte para *Server Side Includes* (SSI) en documentos web.

- **negotiation**: Gestiona la negociación de contenido (idioma, formato o codificación) según las preferencias del navegador.

- **passenger**: Integra Phusion Passenger para ejecutar aplicaciones web en Ruby, Python y Node.js.

- **proxy** *(activo y bloqueado por dependencias)*: Proporciona la funcionalidad base de proxy y proxy inverso.

- **proxy_fcgi** *(activo y bloqueado por dependencias)*: Permite redirigir peticiones hacia servidores FastCGI externos, como PHP-FPM.

- **proxy_http**: Gestiona el reenvío de tráfico HTTP y HTTPS cuando Apache actúa como proxy inverso.

- **proxy_lock** *(activo y bloqueado por dependencias)*: Proporciona mecanismos de bloqueo y sincronización para operaciones del módulo proxy.

- **proxy_wstunnel**: Permite tunelizar conexiones WebSocket (`ws://` y `wss://`) hacia aplicaciones backend.

- **reqtimeout**: Establece límites de tiempo para recibir cabeceras y cuerpos de peticiones, mitigando ataques de denegación de servicio como Slowloris.

- **rewrite**: Motor de reescritura de URL en tiempo real mediante expresiones regulares (clave para redirecciones y URLs amigables).

- **setenvif**: Define variables de entorno de forma condicional según características de la petición (IP, cabecera, navegador, etc.).

- **socache_shmcb**: Implementa una caché de objetos compartida en memoria de alto rendimiento, utilizada habitualmente para sesiones SSL/TLS.

- **suexec**: Permite ejecutar scripts CGI bajo el usuario propietario del dominio en lugar del usuario global del servidor web, aumentando el aislamiento.

- **userdir**: Habilita el acceso a directorios web personales de usuarios del sistema mediante rutas del tipo `/~usuario`.

#### Protocolo HTTPS

Es la versión segura del protocolo HTTP, el cual cifra la comunicación entre el navegador y el servidor,
garantizando confidencialidad, integridad y autenticación de los datos.

**Instalación**
Generar clave privada SSL

```
# Habilitamos el módulo ssl
sudo a2enmod ssl

# Generamos la solicitud de certificado.
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/acp-used.key -out /etc/ssl/certs/acp-used.crt

# A continuación vamos a introducir los datos del certificado:
Country Name: ES
State or Province Name: Zamora #opcional
Locality Name: Benavente
Organization Name: Instituto
Organizational Unit Name: Informatica #opcional
Common Name: acp-used
Email Address: alvaro.calper@educa.jcyl.es #opcional

# Para comprobar que se ha creado correctamente.
sudo ls /etc/ssl/certs | grep acp-used
sudo ls /etc/ssl/private | grep acp-used

# Reiniciamos el servicio apache
sudo systemctl restart apache2

# Nos situamos en el directorio /etc/apache2/sites-available y hacemos una copia del archivo default-ssl.conf
cd /etc/apache2/sites-available
sudo cp default-ssl.conf acp-used.conf

# Modificamos el archivo copiado acp-used.conf con las siguientes líneas:

SSLCertificateFile      /etc/ssl/certs/acp-used.crt
SSLCertificateKeyFile   /etc/ssl/private/acp-used.key

# Activamos el archivo de configuración modificado y reinicamos el servicio apache.
sudo a2ensite acp-used.conf
sudo systemctl restart apache2

# También debemos activar el puerto 443 en el firewall y borrar el v6.
sudo ufw allow 443
sudo ufw status numbered # Comprobar el número del puerto 443(v6)
sudo ufw delete (nº)

```

**Redirección de http a https**

Modificar el archivo de configuración de Apache

```
sudo nano /etc/apache2/apache2.conf

```

Busca las lineas que modifican el directorio var/www y en AllowOverride cambia None por All

Para quitar un aviso más adelante entramos a la configuración del sitio y añadimos un ServerName con el nombre del server

```
sudo nano /etc/apache2/sites-available/000-default.conf

ServerName acp-used

sudo apache2ctl configtest # Revisamos que la sintaxis esté bien(aquí daba el aviso)

sudo systemctl restart apache2

```

**Consejo**
Al entrar con un navegador al servidor, nos indica que no es seguro debido a que la autoridad certificadora no es segura.
El certificado es autofirmado por el usuario, en este caso yo, y no es de confianza para el navegador. Esto se puede resolver
de dos formas.

> 1. Pedir a una autoridad certificadora que firme el certificado para que así sea reconocido por el navegador y sea seguro.\\
>
> 2. Introducir como autoridad certificadora a tu propio usuario en tu dispositivo. No supone un riesgo ya que te estás dando confianza
>    a ti mismo.

#### Configuración SFTP

Para habilitar el acceso SFTP y restringir a los usuarios del grupo `sftpusers` a su propio directorio (enjaulados), editamos el archivo de configuración del servicio SSH:

```bash
sudo nano /etc/ssh/sshd_config
```

Buscamos la línea `Subsystem sftp /usr/lib/openssh/sftp-server`, la comentamos añadiendo `#` al principio y añadimos el resto de la configuración al final del archivo:

```
# Subsystem sftp /usr/lib/openssh/sftp-server

Subsystem sftp internal-sftp

Match Group sftpusers
ChrootDirectory %h
ForceCommand internal-sftp -u 2
AllowTcpForwarding yes
PermitTunnel no
X11Forwarding no
```

Guardamos los cambios y reiniciamos el servicio SSH para aplicarlos:

```bash
sudo systemctl restart ssh
```

#### Cuentas enjauladas

Un usuario **enjaulado** (*chroot*) ve su carpeta como si fuera la raíz `/` del sistema: no puede salir de ella ni ver nada del resto del servidor. Es la forma habitual de dar acceso a un alojamiento web a clientes o alumnos. La parte de SSH que lo hace posible se configuró en el apartado de SSH (`Match Group sftpusers`).

##### Configuración SFTP

Para que el enjaulamiento funcione, debemos editar el fichero `/etc/ssh/sshd_config`:

```bash
sudo nano /etc/ssh/sshd_config
```

Comentamos la línea `Subsystem sftp /usr/lib/openssh/sftp-server` y añadimos el bloque de configuración para el grupo `sftpusers`:

```
# Subsystem sftp /usr/lib/openssh/sftp-server

Subsystem sftp internal-sftp

Match Group sftpusers
ChrootDirectory %h
ForceCommand internal-sftp -u 2
AllowTcpForwarding yes
PermitTunnel no
X11Forwarding no
```

Por último, reiniciamos el servicio SSH para que surta efecto:

```bash
sudo systemctl restart ssh
```

**1. Crear el grupo** de los usuarios enjaulados:

```
sudo groupadd sftpusers

```

**2. Crear el usuario** `enjaulado1`, con grupo primario `www-data` y grupo secundario `sftpusers`:

```
# La opción -m crea el directorio si no existe
sudo useradd -g www-data -G sftpusers -m -d /var/www/enjaulado1 enjaulado1

# Establecer la contraseña (paso)
echo 'enjaulado1:paso' | sudo chpasswd

```

> **Corrección.** En la versión anterior los guiones de estas órdenes eran guiones largos tipográficos (`–g`, `–G`, `–d`, `–R`), que la terminal no reconoce como opciones: al copiar y pegar daban error. Aquí son guiones normales (`-`).

**3. La jaula debe pertenecer a `root`.** Es una exigencia de SSH: el directorio de la jaula tiene que ser de `root` y nadie más debe poder escribir en él. Si no se cumple, SSH rechaza la conexión.

```
# El directorio de la jaula pasa a ser de root
sudo chown root:root /var/www/enjaulado1

# Se elimina el permiso de escritura
sudo chmod 555 /var/www/enjaulado1

```

**4. Carpeta de trabajo.** Como el usuario no puede escribir en su propia jaula, se le crea dentro la carpeta `httpdocs`, que es donde trabajará:

```
# Crear la carpeta httpdocs
sudo mkdir /var/www/enjaulado1/httpdocs

# Permisos de la carpeta
sudo chmod -R 2775 /var/www/enjaulado1/httpdocs

# Propietario y grupo de la carpeta
sudo chown -R enjaulado1:www-data /var/www/enjaulado1/httpdocs

```

> **¿Qué es el 2 de `2775`?** Es el bit *setgid*: todo lo que se cree dentro de `httpdocs` heredará el grupo `www-data`, de modo que Apache siempre podrá leer lo que suba el usuario.

```
# Información de operadorweb
id operadorweb
grep operadorweb /etc/passwd

# Propiedad y permisos del directorio web
ls -la /var/www/
ls -ld /var/www/html

```

**Salida esperada:**

```
drwxrwxr-x 3 operadorweb www-data 4096 Sep 21 21:34 /var/www/html

```

```
# Permisos y directorios desde /var/www: debe aparecer "enjaulado1"
ls -l /var/www

# Lo mismo para la carpeta "enjaulado1": debe aparecer "httpdocs"
ls -l /var/www/enjaulado1

# Comprobar que el usuario está creado y pertenece a www-data y sftpusers
id enjaulado1

```

```
dr-xr-xr-x 3 root        root     4096 Nov 16 17:10 enjaulado1
drwxrwxr-x 3 operadorweb www-data 4096 Nov 16 17:05 html

drwxrwsr-x 2 enjaulado1  www-data 4096 Nov 16 17:10 httpdocs

uid=1003(enjaulado1) gid=33(www-data) groups=33(www-data),1004(sftpusers)

```

*(Los números de `uid` y de grupo pueden variar.)* En `ls -l` se muestra, por orden:

`(Permisos) (Nº de enlaces) (Propietario) (Grupo) (Tamaño) (Fecha) (Nombre)`

La `s` de `drwxrwsr-x` es el bit *setgid* del apartado anterior.

**Prueba real de la jaula**, desde una terminal del equipo anfitrión:

```
# Debe conectar (contraseña: paso). Dentro, "pwd" responde "/" y "ls" solo muestra httpdocs
sftp enjaulado1@10.199.8.153

# Debe ser rechazado: el usuario enjaulado no tiene acceso a la terminal
ssh enjaulado1@10.199.8.153

```

Dentro de la sesión SFTP, `cd httpdocs` y `put archivo.html` suben un archivo; `exit` cierra la conexión.

### 1.5 Ejecución PHP con PHP-FPM

FPM (FastCGI Process Manager) es un servidor de aplicaciones PHP que se encarga de interpretar código PHP.

#### Instalación

Una vez actualizado el sistema y mejorado los paquetes (update y upgrade) debemos de realizar los siguientes pasos:

```
# Comprobamos que apache está instalado y activo.
sudo systemctl status apache2

# A continuación instalamos PHP y PHP8.5-FPM
sudo apt install php8.5-fpm php8.5

```

En caso de no haber salido error al reiniciar, creamos en nuestro directorio ráiz del servidor un info.php y le introducimos lo siguiente:

```
<?php
phpinfo();
?>

```

Entramos en nuestra página principal y escribimos en la barra de busqueda:
`http://direccionip/info.php`. Nos debería de salir una página con la información de PHP.

Por último activamos (o comprobamos que esta activado) y se recarga apache2:

```
sudo a2enconf php8.5-fpm
sudo systemctl restart apache2

# Si se quisiera desactivar el fichero de configuración
sudo a2disconf php8.5-fpm

```

#### Extensiones

A continuación se listan las extensiones de PHP-FPM activas junto con una breve descripción de su función:

- **bcmath**: Proporciona funciones matemáticas de precisión arbitraria para trabajar con números decimales de cualquier tamaño y precisión.

- **curl**: Permite realizar peticiones HTTP, HTTPS, FTP y otros protocolos para comunicarse con APIs y servidores externos.

- **dba**: Ofrece una capa de abstracción para acceder a bases de datos de estilo Berkeley DB (clave-valor).

- **dom**: Permite manipular documentos XML y HTML mediante la API del Modelo de Objetos del Documento (DOM).

- **enchant**: Integra bibliotecas de corrección ortográfica para revisar y sugerir palabras en distintos idiomas.

- **fileinfo**: Detecta el tipo de contenido (MIME) y la codificación de archivos analizando sus secuencias de bytes mágicos.

- **gd**: Biblioteca para crear, editar y manipular imágenes dinámicamente (redimensionar, recortar, añadir marcas de agua, etc.).

- **imagick**: Conecta PHP con ImageMagick para el procesamiento avanzado de imágenes en múltiples formatos.

- **imap**: Habilita la comunicación con servidores de correo electrónico mediante protocolos IMAP, POP3 y NNTP.

- **intl**: Proporciona herramientas de internacionalización y localización (formateo de fechas, monedas, números y ordenación según idioma).

- **ldap**: Permite conectarse y consultar servidores de directorio LDAP (como Active Directory u OpenLDAP).

- **mbstring**: Gestiona cadenas de texto multibyte, imprescindible para trabajar correctamente con codificaciones como UTF-8.

- **mysqli**: Controlador mejorado para conectar y ejecutar consultas en bases de datos MySQL y MariaDB.

- **mysqlnd**: Controlador nativo de MySQL para PHP que gestiona la comunicación de bajo nivel y optimiza el rendimiento y la memoria.

- **odbc**: Permite la conexión a bases de datos compatibles con el estándar ODBC (*Open Database Connectivity*).

- **pdo**: Proporciona una capa de abstracción ligera y uniforme para acceder a distintos sistemas de bases de datos desde PHP.

- **pdo_mysql**: Controlador específico de PDO para interactuar con bases de datos MySQL y MariaDB.

- **pdo_odbc**: Controlador de PDO para conectarse a orígenes de datos mediante ODBC.

- **pdo_pgsql**: Controlador de PDO para interactuar con bases de datos PostgreSQL.

- **pdo_sqlite**: Controlador de PDO para trabajar con bases de datos ligeras SQLite.

- **pgsql**: Extensión nativa para conectarse y ejecutar consultas directamente sobre bases de datos PostgreSQL.

- **phar**: Permite crear, ejecutar y empaquetar aplicaciones o bibliotecas enteras de PHP en un único archivo `.phar`.

- **posix**: Proporciona acceso a funciones de sistema operativo compatibles con el estándar POSIX (procesos, usuarios, permisos, etc.).

- **pspell**: Permite realizar revisiones ortográficas y obtener sugerencias mediante el motor Aspell.

- **redis**: Cliente nativo de alto rendimiento para conectarse e interactuar con almacenes en memoria y caché Redis.

- **soap**: Habilita la creación y el consumo de servicios web basados en el protocolo SOAP y XML.

- **sodium**: Proporciona funciones criptográficas modernas y seguras (cifrado, firmas digitales, generación de hashes y claves).

- **sqlite3**: Permite gestionar bases de datos locales embebidas SQLite versión 3 sin necesidad de un servidor dedicado.

- **sysvmsg**: Implementa el soporte para colas de mensajes System V para la comunicación entre procesos.

- **sysvsem**: Proporciona mecanismos de semáforos System V para sincronizar el acceso a recursos compartidos entre procesos.

- **sysvshm**: Permite el uso de segmentos de memoria compartida System V entre distintos procesos.

- **tidy**: Analiza, limpia y repara código HTML/XHTML mal formado.

- **xmlreader**: Lector de documentos XML basado en flujo (*pull parser*) que consume muy poca memoria para archivos grandes.

- **xmlwriter**: Genera documentos y flujos XML de manera rápida y estructurada.

- **xsl**: Permite transformar documentos XML en otros formatos (como HTML o texto plano) mediante hojas de estilo XSLT.

- **zip**: Habilita la lectura, creación y extracción de archivos comprimidos en formato ZIP.

#### Configuración del php.ini para un entorno de desarrollo.

Primero se hace una copia del archivo.

```
cd /etc/php/8.5/fpm/
sudo cp php.ini php.ini.bk2026
sudo nano php.ini

```

- Configuración PHP por Entorno

Esta tabla compara las configuraciones de PHP para los entornos de **Desarrollo** y **Producción** en las secciones **General** y **Errores**.

| Directiva | DESARROLLO | PRODUCCIÓN | 
| ----- | ----- | ----- | 
| **GENERAL** |  |  | 
| `file-uploads` | `On` | `On` | 
| `allow-url_fopen` | `On` | `Off` | 
| `memory_limit` | `256M` | `256M` | 
| `upload_max_filesize` | `100M` | `100M` | 
| `max_execution_time` | `360` | `360` | 
| `date.timezone` | `Europe/Madrid` | `Europe/Madrid` | 
| **ERRORES** |  |  | 
| `display_errors` | `On` | `Off` | 
| `error_reporting` | `E_ALL` | `E_ALL & ~E_NOTICE` | 
| `display_startup_errors` | `On` | `Off` | 
| `log_errors` | `On` | `On` | 
| `error_log` | `/var/log/php_errors.log` | \- | 

La configuración que vamos a aplicar en nuestro servicio de PHP es el siguiente:

> display_errors: On
> display_startup: On
> memory_limit: 256M

El display_errors sirve para mostrar los errores de ejecución en la salida (navegador
o consola) y el display_startup_errors para controlar los errores que surgen durante la
ejecución PHP.

El límite de memoria o memory_limit en el archivo de configuración sirve para establecer
un límite máximo de memoria que puede usar un archivo PHP.

Una vez explicado vamos a ir paso por paso detallando como aplicar esta configuración:

Una vez instalado PHP y comprobado que nos funciona el info.php entramos en el directorio
/etc/php/8.5/fpm donde encontraremos el archivo de configuración php.ini.

```
cd /etc/php/8.5/fpm

# Listamos el contenido y encontramos el archivo de configuración php.ini. Lo copiamos.
sudo cp php.ini php.ini.backup

#Modificamos el archivo php.ini cambiando los valores de display_errors, display_startup_errors
y memory_limit con los valores de On, On y 256M. Puedes user ctrl+w para buscar palabras en 
el editor.
sudo nano php.ini

#Una vez modificado y guardado, reiniciamos el servicio PHP.
sudo systemctl restart php8.5-fpm

```

### 1.6 MariaDB

El gestor de base de datos que hemos escogido, compatible con PHP, es MariaDB.
MariaDB es un sistema de gestión de bases de datos relacional, muy similar a MySQL, permitiendo almacenar, organizar y acceder a información mediante el lenguaje SQL.
A continuación detallaremos el proceso de instalación y puesta en marcha de este servicio.

##### Instalación y configuración de MariaDB

```
# Actualizamos el OS
sudo apt update

# Instalamos MariaDB
sudo apt install mariadb-server -y

# Una vez instalado comprobamos la version de MariaDB instalada.
mariadb --version

```

**Configuración**

Una vez instalado el servicio de MariaDB nos vamos a la configuración de esta misma.

```
# Nos dirigimos a este archivo y lo modificamos /etc/mysql/mariadb.conf.d/50-server.cnf
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf

# Modificamos bind-address = 127.0.0.1 por: 0.0.0.0 y guardamos
# Reiniciamos el servicio
sudo systemctl restart mariadb

# Aunque no nos de error al reiniciar debemos hacer una comprobación para estar seguros de que el proceso está en ejecución.
sudo ss -punta | grep mariadb

# Nos debe salir una linea así: tcp LISTEN 0 80 0.0.0.0:3306 0.0.0.0:* users:(("mariadb",pid=7865,fd=22))

```

Con esto ya tenemos un servidor sql trabajando correctamente en nuestra máquina ubuntu server.
Para iniciar el servicio en modo comando, nos iniciará sin autenticar ningún usuario.

- Comandos útiles del servicio

| Acción | Comando | Descripción | 
| ----- | ----- | ----- | 
| Iniciar el servicio | `sudo systemctl start mariadb` | Inicia el servidor MariaDB. | 
| Detener el servicio | `sudo systemctl stop mariadb` | Detiene el servidor MariaDB. | 
| Reiniciar el servicio | `sudo systemctl restart mariadb` | Reinicia el servidor. | 
| Ver estado del servicio | `sudo systemctl status mariadb` | Muestra si el servidor está activo o inactivo. | 
| Habilitar inicio automático | `sudo systemctl enable mariadb` | Configura el servicio para iniciarse al arrancar el sistema. | 
| Deshabilitar inicio automático | `sudo systemctl disable mariadb` | Evita que el servicio se inicie automáticamente. | 
| Ver versión instalada | `mariadb --version` | Muestra la versión actual de MariaDB instalada. | 

#### Consola de MariaDB

Se entra al cliente:

```
sudo mariadb

```

Luego se ejecuta:

```
SHOW VARIABLES LIKE 'port';

```

Resultado esperado:

| Variable_name | Value | 
| ----- | ----- | 
| port | 3306 | 

#### Creación de un usuario administrador

En sistemas Ubuntu con MariaDB 10.3, el usuario **root** se autentica mediante el complemento **unix_socket** por defecto, en lugar de una contraseña.
Esto ofrece mayor seguridad, pero puede complicar el acceso desde programas externos (p. ej., phpMyAdmin).

> **No se recomienda modificar la cuenta root.**
> En su lugar, crea una cuenta administrativa independiente para autenticación con contraseña.

Se abre el cliente de MariaDB:

```
sudo mariadb

```

Luego se crea un nuevo usuario con privilegios de root:

```
CREATE USER 'adminsql'@'%' IDENTIFIED BY 'paso';
GRANT ALL PRIVILEGES ON *.* TO 'adminsql'@'%' WITH GRANT OPTION;

```

O también se puede usar:

```
GRANT ALL ON *.* TO 'adminsql'@'%' IDENTIFIED BY 'paso' WITH GRANT OPTION;

```

Se puede listar todos los usuarios y sus hosts:

```
SELECT User, Host FROM mysql.user;

```

Prueba de conexión con el nuevo usuario

```
mariadb -u adminsql -p 

```

- Asegurar el servidor MariaDB

Se ejecuta el script de seguridad:

```
sudo mariadb-secure-installation

```

Este asistente te permitirá:

- Configurar una contraseña fuerte para root.

- Eliminar usuarios anónimos.

- Deshabilitar el inicio de sesión remoto del root.

- Eliminar bases de datos de prueba.

- Recargar las tablas de privilegios.

- Pasos del asistente

1. Pulsa **Enter** si no hay contraseña de root definida.

2. Define una **contraseña segura** para el usuario root.

3. Elimina el usuario anónimo (**Sí**).

4. Desactiva el acceso remoto del usuario root (**Sí**).

5. Elimina la base de datos de prueba (**Sí**).

6. Recarga los privilegios (**Sí**).

### 1.7 PHPMyadmin

#### Instalación-2

- Se actualiza el servidor

```
sudo apt update
sudo apt upgrade

```

- Se instala phpMyadmin

```
sudo apt install phpmyadmin php-mbstring php-zip php-gd php-json php-curl

```

Para comprobar que funciona pega esto en el navegador cambiando IP por la IP del servidor `http://IP/phpmyadmin`

- En caso de que el enlace no funcione por la redirección a https prueba a instalar los siguientes módulos

```
sudo apt update
sudo apt install php libapache2-mod-php php-mysql php-mbstring
sudo systemctl restart apache2

```

**Conexión con NetBeans**

Ve a la pestaña services, click derecho en databases>New connection elige mariadb y pon el driver que se puede descargar aquí
https://dbschema.com/jdbc-driver/mariadb.html?srsltid=AU7gw4UWnA-b2npz9c4sMytfK6tYh_UTAg6pUr4ddLELS1TDDtim9ulA

Al dar a next en el host pones la ip del servidor y en el user name y password pones los datos de adminsql

Debes permitir el puerto 3306 en el cortafuegos y borras el V6

```
sudo ufw allow 3306

```

Das a next 2 veces y le das el nombre que quieras a la conexión

**Conexión con Visual Studio Code**

Debes instalar la extensión de MySQL y se añadirá una nueva pestaña lateral, haz click en esa pestaña y elige la opción de MariaDB.

Rellena los campos y ya está.

En el campo Group puedes poner lo que quieras, es para organizar a tu gusto la disposición de las conexiones.

## 2. Sitios virtuales

### 2.1 Crear DNS sitio1 en Plesk

Entramos en nuestra cuenta de Plesk, desplegamos nuestro dominio principal, damos a *Hosting y DNS* y a *DNS*.

Damos a **Añadir registro** y configuramos el nuevo DNS con los datos de nuestro servidor local (`Tipo: A`, `Nombre de dominio: sitio1`, `Dirección IP: 10.199.8.153`) y pulsamos **Aceptar**.

Damos a **Actualizar** en el aviso superior para aplicar los cambios. Si todo ha ido bien saldrá el mensaje de confirmación.

### 2.2 Configurar sitio1

Por si no tenemos la carpeta `error` en el directorio del usuario enjaulado (`enjaulado1`), la creamos y le damos permisos igual que a `httpdocs`:

```
sudo mkdir /var/www/enjaulado1/error
sudo chmod 2775 -R /var/www/enjaulado1/error
sudo chown enjaulado1:www-data -R /var/www/enjaulado1/error

```

Hacemos copia de seguridad del archivo por defecto para los sitios HTTP y abrimos la copia, en este caso `sitio1.conf`:

```
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/sitio1.conf
sudo nano /etc/apache2/sites-available/sitio1.conf

```

Por si necesitamos hacer la copia del archivo para HTTPS en vez del otro:

```
sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/sitio1.conf

```

Configuramos el archivo `sitio1.conf` (el que era HTTP) apuntando al directorio `httpdocs` de nuestro usuario enjaulado y enlazando con el socket de `php8.5-fpm`:

```
<VirtualHost *:80>

  ServerName sitio1.alvarocalper.ieslossauces.es

  ServerAdmin webmaster@localhost
  DocumentRoot /var/www/enjaulado1/httpdocs

  ErrorLog ${APACHE_LOG_DIR}/error-sitio1.log
  ErrorLog /var/www/enjaulado1/error/error.log
  CustomLog ${APACHE_LOG_DIR}/access-sitio1.log combined
  ProxyPassMatch ^/(.*\.php)$ unix:/run/php/php8.5-fpm.sock|fcgi://127.0.0.1/var/www/enjaulado1/httpdocs

</VirtualHost>

```

Ya hacemos lo siguiente:

```
# Habilita el nuevo sitio
sudo a2ensite sitio1.conf

# Deshabilita el sitio por defecto de Apache (opcional, si no lo necesitas)
sudo a2dissite 000-default.conf

# Verifica que la configuración de Apache no tenga errores
sudo apache2ctl configtest

# Recarga el servicio de Apache para aplicar los cambios
sudo systemctl reload apache2

```

Sólo tiene que haber tres sitios activos: `000-default.conf`, `sitio1.conf` y `acp-used.conf`. Para saber cuáles están activos:

```
apache2ctl -S

```

Agregamos lo que sea a la carpeta `/var/www/enjaulado1/httpdocs/` para visualizarlo desde el navegador.

> De momento funciona solo por HTTP; si se accede por HTTPS redirige a la carpeta principal `/var/www/html` a menos que se configure un VirtualHost específico para el puerto 443.
