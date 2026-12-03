# DockerLabs · Obsession

En este laboratorio, un respaldo accesible desde la web reveló un nombre de usuario. La cuenta tenía una contraseña débil y permisos de sudo demasiado amplios. Al final confirmé acceso como root y encontré el archivo que cerraba el reto.

## 1. Despliegue y conectividad

Desplegué Obsession desde Kali. El contenedor recibió la dirección privada `172.17.0.2` en mi entorno. Las cuatro solicitudes ICMP recibieron respuesta, con un 0 % de pérdida.

Desde la carpeta con el paquete de Obsession y el script de DockerLabs, ejecuté el siguiente comando.

```bash
sudo bash auto_deploy.sh obsession.tar
```

En otra terminal, comprobé la conectividad con la IP que mostró el despliegue.

```bash
ping -c 4 172.17.0.2
```

![Dirección IP asignada al contenedor](capturas/01-despliegue.png)

![Resultado de la comprobación de conectividad](capturas/02-conectividad.png)

## 2. Reconocimiento de servicios

Para identificar los puertos TCP abiertos y las versiones de los servicios, ejecuté el siguiente comando.

```bash
nmap -sV -p- 172.17.0.2 -oN escaneo
```

La opción `-p-` recorre todos los puertos TCP, `-sV` identifica los servicios y `-oN escaneo` guarda la salida en el archivo `escaneo`. El escaneo identificó tres puertos abiertos.

| Puerto | Servicio | Versión detectada |
| --- | --- | --- |
| 21/tcp | FTP | vsftpd 3.0.5 |
| 22/tcp | SSH | OpenSSH 9.6p1 Ubuntu 3ubuntu13 |
| 80/tcp | HTTP | Apache httpd 2.4.58 (Ubuntu) |

![Escaneo con los tres servicios y sus versiones](capturas/03-servicios.png)

La página principal, «The Aesthetic Dream», presentaba un servicio de entrenamiento personal. En esa primera revisión no encontré una vía de entrada evidente.

![Página principal del servidor web de Obsession](capturas/04-web.png)

## 3. Archivos expuestos en FTP y HTTP

En FTP encontré y descargué `chat-gonza.txt` y `pendientes.txt`. El primero mencionaba un vídeo y una URL guardada en el equipo. El segundo aludía a permisos del sistema que podían ser inseguros. Ambos daban contexto para la investigación posterior.

![Listado de los dos archivos disponibles por FTP](capturas/05-archivos-ftp.png)

Después de descargar los archivos, comprobé su contenido desde la carpeta local del laboratorio.

```bash
ls
cat chat-gonza.txt
cat pendientes.txt
```

La enumeración web con DIRB detectó dos directorios con listado habilitado. Uno alojaba un manifiesto y el otro exponía un archivo de respaldo que revelaba el nombre de usuario utilizado en varios servicios. La búsqueda aportó una pista que no era visible al visitar la portada.

## 4. Acceso por SSH

La prueba de contraseñas reveló que la cuenta usaba una contraseña fácil de adivinar. La autenticación por SSH confirmó el acceso como usuario sin privilegios de root. Tras iniciar sesión, descargué y revisé los archivos del directorio `Documentos`. La imagen que encontré allí no aportó ninguna pista adicional.

Una vez dentro de la sesión, comprobé el directorio de trabajo y listé su contenido.

```bash
pwd
ls
```

El listado mostraba `Documentos` y `Proyectos`.

![Sesión del usuario y listado de su directorio personal](capturas/06-sesion-ssh.png)

En mi sesión, la salida de `pwd` era `/home/russoski`. Esto confirmó a qué cuenta correspondía el acceso. La pista acerca del vídeo seguía apuntando a un recurso distinto de la imagen encontrada en `Documentos`.

## 5. Escalada de privilegios y cierre del reto

Al revisar los permisos de sudo encontré que la cuenta podía ejecutar Vim como root. Un editor con capacidad para lanzar procesos externos se convierte en una vía de escalada cuando se ejecuta con esos privilegios. La salida de `id` confirmó que la sesión resultante tenía `uid=0(root)` y `gid=0(root)`.

En el directorio personal de root encontré `Video-Nagore-Fernandez.txt`. El archivo contenía el enlace al vídeo que mencionaba el chat de FTP. Abrí el vídeo y confirmé que era el recurso al que apuntaba la pista.

Verifiqué la identidad de la sesión con estos comandos.

```bash
whoami
id
```

`whoami` devolvió `root` y `id` confirmó los identificadores de usuario y grupo.

![Identidad de root y archivo final en su directorio personal](capturas/07-root.png)

Una vez confirmada la identidad de root, volví al directorio personal de esa cuenta y comprobé el archivo final.

```bash
cd
ls
cat Video-Nagore-Fernandez.txt
```

El listado devolvió `Video-Nagore-Fernandez.txt` y la lectura mostró una nota con la URL del vídeo. Ese archivo fue el resultado final del recorrido documentado.

## Mitigaciones

- Retirar los respaldos y notas internas de los directorios servidos por HTTP y FTP. Desactivar los listados de directorio donde no hagan falta.
- Preferir autenticación por clave en SSH y deshabilitar la autenticación por contraseña cuando sea viable.
- Retirar de sudo los editores capaces de lanzar procesos externos. Si la tarea consiste en editar un archivo concreto, limitar el permiso a ese archivo mediante `sudoedit`.
