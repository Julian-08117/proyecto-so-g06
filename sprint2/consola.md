# Evidencias de Consola - Sprint 2 (Julián - G06)

A continuación se documentan las prácticas de administración de usuarios, permisos, privilegios `sudo`, configuración de firewall con `ufw`, pruebas de servidor web y script de diagnóstico realizadas en el servidor `g06-consola`.

## 1. Permisos y grupos en `/srv/proyecto`
Verificación de pertenencia al grupo `proyecto`, permisos colaborativos (`SGID`) en el directorio y control de acceso frente a usuarios no autorizados.

![Permisos de proyecto](../assets/img/sprint2/sprint2-permisos-proyecto-G06.png)

## 2. Privilegios de administrador con `sudo`
Restricción de lectura en archivos críticos del sistema (`/etc/shadow`) y verificación de permisos delegados mediante `sudo`.

![Privilegios sudo](../assets/img/sprint2/sprint2-sudo-privilegios-G06.png)

## 3. Gestión de propietarios y permisos (`chown` y `chmod`)
Modificación de propietario, grupo y permisos (`660`) sobre el archivo `config.txt` para habilitar la lectura y escritura.

![Cambio de propietario y permisos](../assets/img/sprint2/sprint2-chown-chmod-config-G06.png)

## 4. Estado inicial del Firewall (`ufw`)
Verificación del estado activo del firewall y reglas iniciales habilitadas para administración remota por SSH (puerto `22/tcp`).

![Estado inicial de UFW](../assets/img/sprint2/sprint2-ufw-firewall-G06.png)

## 5. Conexión SSH y despliegue de servidor HTTP
Acceso remoto mediante SSH al servidor y ejecución de un servidor web temporal con Python en el puerto `8080`.

![Conexión SSH y servidor HTTP](../assets/img/sprint2/sprint2-ssh-http-server-G06.png)

## 6. Verificación de bloqueo en el Firewall
Prueba de conexión con `curl` hacia el puerto `8080` desde el cliente, confirmando el bloqueo por defecto (`Connection timed out`).

![Bloqueo de puerto 8080 con curl](../assets/img/sprint2/sprint2-curl-bloqueo-puerto8080-G06.png)

## 7. Apertura del puerto `8080` en UFW
Habilitación del tráfico entrante por el puerto `8080/tcp` con `sudo ufw allow 8080/tcp` y validación de la respuesta `200 OK` en el servidor.

![Habilitación de puerto 8080 en UFW](../assets/img/sprint2/sprint2-ufw-allow-puerto8080-G06.png)

## 8. Acceso exitoso al servidor web
Nueva petición `curl` hacia el puerto `8080` tras configurar el firewall, obteniendo el listado HTML del directorio.

![Acceso exitoso al puerto 8080](../assets/img/sprint2/sprint2-curl-acceso-puerto8080-G06.png)

## 9. Script de diagnóstico del sistema
Ejecución del script personalizado en `g06-consola` mostrando fecha, usuario, consumo de memoria RAM y espacio en disco.

![Script de diagnóstico](../assets/img/sprint2/sprint2-script-diagnostico-G06.png)

Sprint 2 ND06-54KD: Docker, procesos y script gráfico

SPRINT 2 - CÓDIGO ND06-54KD
DOCKER, PROCESOS Y SCRIPT GRÁFICO

=== DOCKER ENGINE ===

Realicé la instalación del Docker Engine siguiendo claramente la guía
oficial para Debian:
https://docs.docker.com/engine/install/debian/

Comandos:

    date && docker ps && docker version && docker run hello-world && docker info | grep "Docker Root Dir" && df -h /var/lib/docker

- Docker guarda todos sus datos en la partición /var, puesto que fue la
  que se reservó para Docker durante la instalación del sistema:
  /var/lib/docker. Principalmente guarda registros y servicios en
  ejecución.

- Docker equivale a ser administrador porque Docker se ejecuta con
  permisos de root, y al agregar un usuario al grupo docker se le da
  permiso para comunicarse con el socket de Docker
  (/var/run/docker.sock), crear y modificar sobre el sistema. Por eso se
  ve como un control total y, por ende, como un usuario administrador.

=== PROCESOS ===

Comandos:

    python3 zombi.py &
    date && ps -eo pid,ppid,stat,comm
    sleep 300 & date && ps aux | head -n 8 && pstree -p | head -n 10 && pgrep -a sleep
    nice -n 10 sleep 200 & renice -n 15 -p $(pgrep -n sleep) && cat /proc/meminfo | head -n 5 && pkill sleep
    htop

Evidencias (assets/img/sprint2/):

- sprint2-procesos-1-estados-zombi.png  (Estados R, S, T y Z)
- sprint2-procesos-2-htop.png           (htop)
- sprint2-procesos-3-nice-proc.png      (nice, renice y /proc)
- sprint2-procesos-4-pstree-pgrep.png   (ps, pstree y pgrep)

- Ejecuté el programa zombi.py, y también miré los procesos en tiempo
  real utilizando ps, htop, pstree y pgrep, y las prioridades de
  ejecución con nice y renice, además de que usé pkill para finalizar.

- En el archivo de ejecución de zombi.py nos encontramos que el proceso
  hijo queda en Z porque terminó muy rápido y el padre no llama a
  wait(). Entonces, hasta que el padre no recoja ese estado o termine,
  permanecerá en Z.

- Diferencia entre nice y renice: la diferencia es que nice se usa al
  iniciar el proceso, y renice cuando ya está corriendo.

=== DIFICULTADES ===

Realmente se tuvieron problemas con los tiempos (el cómo los manejé),
con los implementos de trabajo.
(las imagenes de evidencias se encuentran en la carpeta assets/img/sprint2)
---

**Video YouTube Julian y pablo :** https://youtu.be/QTN4FQU56lU?si=JPqdp_hYZjBvOFT6
