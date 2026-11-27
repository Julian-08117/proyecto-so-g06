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
