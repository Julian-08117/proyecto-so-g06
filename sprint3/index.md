Sprint 3: Contenedores con Docker y Orquestación con Kubernetes

• Grupo: Grupo 06
• Integrante: Julián David Ipia (Julian-08117) Juan Pablo
• Código del grupo: ND06-KDQ4
• Repositorio público en Docker Hub: juliandvd/proyecto-so-g06:1.0

Videos de Evidencia y Sustentación

• Video del Sprint 3: https://youtu.be/N8EJxThq8AM?si=312b_k5BFc2ptBs2
• Video de Sustentación Tardía - Julián David Ipia: https://youtu.be/gQ_UpY_6uuU?si=JU3zTl_csQ1KIky-

0. Verificación del Código del Grupo en Ambas VMs

Se registró el código asignado ND06-KDQ4 en el archivo ~/codigo_sprint3.txt tanto en la máquina virtual gráfica (g06-grafica - openSUSE Leap) como en la máquina de consola (g06-consola - Debian), verificando la fecha y hora del sistema.
bash
echo "ND06-KDQ4" > ~/codigo_sprint3.txt
cat ~/codigo_sprint3.txt && date
Usa el código con precaución.

1. Construcción de Imagen Personalizada con Dockerfile

Se diseñó un Dockerfile basado en la imagen oficial almalinux:9. Mediante dnf se instalaron las herramientas requeridas (git, curl, nano y gcc) y se configuró el usuario sin privilegios appuser (USER appuser) para evitar ejecutar procesos como root dentro del contenedor.
bash
docker build -t juliandvd/proyecto-so-g06:1.0 .
docker images && date
Usa el código con precaución.

2. Gestión del Ciclo de Vida del Contenedor

Se ejecutó un contenedor en segundo plano a partir de la imagen construida y se validó mediante docker exec que las herramientas instaladas están operativas y que el proceso corre bajo el usuario appuser.
bash
docker run -dit --name prueba-g06 juliandvd/proyecto-so-g06:1.0 /bin/bash
docker ps
docker exec prueba-g06 whoami
docker exec prueba-g06 git --version
docker exec prueba-g06 gcc --version
docker logs prueba-g06
Usa el código con precaución.
Posteriormente se inspeccionó la configuración del contenedor, se detuvo su ejecución y se eliminó dejando limpio el entorno local.
bash
docker inspect prueba-g06 | head -n 20
docker stop prueba-g06
docker rm prueba-g06
docker ps -a && date
Usa el código con precaución.

3. Publicación y Descarga desde Docker Hub

La imagen etiquetada como juliandvd/proyecto-so-g06:1.0 se publicó en el repositorio público de Docker Hub junto con su documentación en el README.
bash
docker login -u juliandvd
docker push juliandvd/proyecto-so-g06:1.0
date
Usa el código con precaución.
Para comprobar la disponibilidad remota de la imagen, se eliminó de la caché local con docker rmi y se descargó nuevamente desde el registro público con docker pull.
bash
docker rmi juliandvd/proyecto-so-g06:1.0
docker pull juliandvd/proyecto-so-g06:1.0
docker images && date
Usa el código con precaución.
Vista pública del repositorio en Docker Hub mostrando la etiqueta 1.0 y el archivo README documentado:

4. Orquestación en Kubernetes con Minikube

Se inicializó un clúster local de Kubernetes mediante minikube start --driver=docker con usuario sin privilegios y se verificó que el nodo principal estuviera en estado Ready.
bash
minikube kubectl -- get nodes && date
Usa el código con precaución.
Se aplicó el manifiesto deployment.yaml para desplegar 2 réplicas iniciales de la imagen juliandvd/proyecto-so-g06:1.0 y se verificó el estado Running de los pods y sus direcciones IP internas.
bash
minikube kubectl -- apply -f deployment.yaml
minikube kubectl -- get pods -o wide && date
Usa el código con precaución.
Se ejecutaron comandos dentro de uno de los pods activos mediante kubectl exec, confirmando nuevamente el funcionamiento de git y la ejecución bajo appuser.
bash
minikube kubectl -- exec despliegue-g06-7c58cd88b7-q4qnn -- git --version
minikube kubectl -- exec despliegue-g06-7c58cd88b7-q4qnn -- whoami
date
Usa el código con precaución.
Finalmente, se escaló el Deployment a 4 réplicas y se eliminó manualmente uno de los pods, evidenciando cómo el controlador ReplicaSet de Kubernetes recrea automáticamente una nueva instancia para mantener el estado deseado.
bash
minikube kubectl -- scale deployment despliegue-g06 --replicas=4
minikube kubectl -- get pods
minikube kubectl -- delete pod despliegue-g06-7c58cd88b7-q4qnn
minikube kubectl -- get pods && date
Usa el código con precaución.

5. Cuadro Comparativo: Instalador de AlmaLinux (Anaconda)

A continuación se compara el proceso de instalación de AlmaLinux 9 (usado como base de nuestro contenedor) frente a las distribuciones instaladas en el Sprint 1 (openSUSE Leap y Debian):

Criterio	AlmaLinux 9 (Anaconda)	openSUSE Leap (YaST)	Debian (Debian-Installer)
Interfaz del instalador
	Gráfica web/GTK centralizada tipo hub and spoke (resumen único donde se configuran idioma, disco y red sin orden rígido).	Gráfica/ncurses paso a paso altamente modular con propuestas automáticas editables antes de instalar.	Basada en texto o GTK secuencial estricto, ligera y orientada a bajo consumo de recursos.
Particionado y sistema de archivos
	Usa XFS por defecto sobre LVM; permite particionado automático o manual (Blivet-GUI).	Usa Btrfs con subvolúmenes y snapshots (Snapper) para / y XFS para /home por defecto.	Usa ext4 por defecto con esquemas guiados o particionado manual tradicional.
Gestión de paquetes base
	Basado en paquetes RPM gestionados con dnf (sucesor de yum), compatible binariamente con RHEL.	Basado en paquetes RPM gestionados con zypper y patrones de software predefinidos.	Basado en paquetes DEB gestionados con apt y tasksel durante la instalación.
Configuración de usuario y root
	Permite deshabilitar la cuenta root y crear un usuario administrador con permisos sudo desde la misma pantalla.	Permite usar la misma contraseña para usuario y administrador o configurar cuentas separadas.	Si se deja vacía la clave de root, deshabilita root y otorga sudo al primer usuario creado.
Selección de entorno y perfil
	Incluye perfiles preconfigurados (Server with GUI, Minimal Install, Custom Operating System).	Ofrece roles de sistema claros (Escritorio KDE/GNOME, Servidor, Servidor Transaccional).	Permite elegir entornos de escritorio y utilidades estándar en el paso de selección de programas (tasksel).
Post-instalación y uso en nube/contenedores
	Muy usado en servidores empresariales y contenedores (almalinux:9 minimal/UBI) por su ciclo de soporte largo (10 años).	Destaca por la administración centralizada posterior mediante YaST2 en entornos de escritorio y servidor.	Muy ligero y estable tanto para servidores minimalistas como para imágenes base de contenedores (debian:bookworm-slim).

5. Cuadro Comparativo: Instalador de AlmaLinux (Anaconda)Exportar a Hojas de cálculo

6. Conclusiones

• Julián David Ipia: El desarrollo completo de este Sprint 3 permitió comprender de forma práctica cómo empaquetar una distribución Linux empresarial como AlmaLinux 9 en una imagen reproducible mediante un Dockerfile, aplicando buenas prácticas de seguridad al ejecutar los procesos con un usuario sin privilegios (appuser). Además, publicar la imagen en Docker Hub y desplegarla en un clúster de Kubernetes con Minikube demostró la diferencia entre gestionar contenedores aislados y orquestar réplicas declarativas con tolerancia a fallos y autorecuperación automática mediante ReplicaSet.

7. Declaración de Uso de Herramientas de Inteligencia Artificial

Para la elaboración de este Sprint 3 se utilizó un asistente de inteligencia artificial (Google Gemini) como apoyo técnico para la verificación de sintaxis del Dockerfile en AlmaLinux 9, la estructura del manifiesto deployment.yaml de Kubernetes, la resolución de incidencias de red y memoria en VirtualBox con Minikube y la organización de la documentación en Markdown. Todos los comandos, construcciones de imágenes, publicaciones en Docker Hub, despliegues en el clúster y videos de sustentación fueron ejecutados y verificados directamente por Julián David Ipia en sus máquinas virtuales.
