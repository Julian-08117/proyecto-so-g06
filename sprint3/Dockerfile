# Imagen base oficial de AlmaLinux 9 para el Grupo 06
FROM almalinux:9

# Instalar git, curl, nano (editor) y gcc (compilador)
RUN dnf -y install --allowerasing git curl nano gcc && dnf clean all

# Crear usuario sin permisos de administrador llamado appuser
RUN useradd -m -s /bin/bash appuser

# Definir directorio de trabajo en la carpeta personal del usuario
WORKDIR /home/appuser

# Ejecutar el contenedor con el usuario sin privilegios
USER appuser

# Comando por defecto al iniciar el contenedor
CMD ["/bin/bash"]
