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


---

**Video YouTube Julian:** https://youtu.be/QTN4FQU56lU?si=JPqdp_hYZjBvOFT6
