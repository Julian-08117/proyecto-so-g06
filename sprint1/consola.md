-CODIGO EL SPRINDT ND06-8DC5-

-VM de consola (g06-consola)-

|Se instalo debian con un particionado manual de /, swap, /home y /var. Disco de 25 GB y 2 CPU.|

| Partición | Tamaño | Por qué ?|
|---|---|---|
| `/` | 6GB| se uso ese tamaño pues el minimo era 5gb, teniendo en cuenta que / es una instalacion sin escritorio y ocupa poco lo dejamos en lo mas cercano al mminimo|
| `/var` | 12GB | SE COLOCO POR ENCIMA DEL MINUMO DE 10GB por que al ser la que mas va a crecer por que doker y kubernets usaran para guardar archivos  |
| /swap | 2GB| el minimo era 1GB pero samos 2gb para que quizas el sistema no se quede sin memoria en un pico |
| `/home` | 6.8  | el sobrante por que realmente es mas e lo que se usa  |

se instalaron las herramientas Make, rsync, curl, git y wget

|(las capturas en assets/imh/sprint1)|

Comandos: lsblk, df -h, cat /etc/fstab, make --version, rsync --version, curl --version, git --version, wget --version
|(las capturas en assets/imh/sprint1)|

|INSTANTANEA g06-consola llamada intalacion-limpia|
(la captura en assets/imh/sprint1)

comando del codigo del sprint
|Comandos: echo "ND06-8DC5" > codigo_sprint1.txt, cat codigo_sprint1.txt y date|





---

## VM Gráfica (`g06-grafica`)

Se instaló **openSUSE Leap** con entorno gráfico **KDE Plasma** y particionado manual:

| Partición | Tamaño | ¿Por qué? |
| :--- | :--- | :--- |
| `/` | 20 GiB | Se asignó este tamaño para alojar el sistema operativo openSUSE Leap, el entorno gráfico KDE Plasma y las aplicaciones instaladas con margen para actualizaciones. |
| `swap` | 2 GiB | Se definió este tamaño como memoria de respaldo para evitar bloqueos ante picos de consumo de RAM. |
| `/home` | 5 GiB | Se separó esta partición para almacenar de forma independiente los archivos, configuraciones y scripts del usuario. |

* **Particionado manual en el instalador:**  
  ![Particiones gráfica](../assets/img/sprint1/particiones-grafica.png)

### Evidencias y comandos (`g06-grafica`)

* **Código del Sprint 1 (`ND06-8DC5`):**  
  Comando usado: `echo "ND06-8DC5" > ~/codigo_sprint1.txt && cat ~/codigo_sprint1.txt && date`  
  ![Código Sprint 1 gráfica](../assets/img/sprint1/codigo-sprint1-grafica.png)

* **Verificación de discos y puntos de montaje:**  
  Comandos usados: `date && lsblk && df -h` y `date && cat /etc/fstab`  
  ![Discos gráfica](../assets/img/sprint1/lsblk-df-grafica.png)  
  ![fstab gráfica](../assets/img/sprint1/fstab-grafica.png)

* **Software instalado (2 navegadores: Firefox y Chromium; 2 editores: Kate y Nano):**  
  Comando usado: `sudo zypper install -y chromium nano gedit` y `date && firefox --version && chromium --version && kate --version && nano --version`  
  ![Software gráfica](../assets/img/sprint1/software-grafica.png)

---

## Red, Conectividad SSH e Instantáneas

* **Configuración de red (`ip a`) en ambas máquinas virtuales:**  
  Comando usado: `date && ip a`  
  ![IP gráfica](../assets/img/sprint1/ip-grafica.png)  
  ![IP consola](../assets/img/sprint1/ip-consola.png)

* **Prueba de conectividad (`ping`) hacia `g06-consola`:**  
  Comando usado: `date && ping -c 4 192.168.56.101`  
  ![Ping hacia consola](../assets/img/sprint1/ping-grafica.png)

* **Conexión SSH desde `g06-grafica` hacia `g06-consola`:**  
  Comandos usados: `ssh julian@192.168.56.101` y `hostname && date`  
  ![SSH hacia consola](../assets/img/sprint1/ssh-grafica.png)

* **Instantáneas (`instalacion-limpia`) en VirtualBox:**  
  ![Instantánea gráfica](../assets/img/sprint1/instantanea-grafica.png)  
  ![Instantánea consola](../assets/img/sprint1/instantanea-consola.png)


Video YouTube:https://youtu.be/R5_XptM7IZY



