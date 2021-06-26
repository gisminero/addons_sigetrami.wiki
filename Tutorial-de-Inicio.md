Tener en cuenta la documentacion oficial del framework ODOO 12, cito en el siguiente enlace: 

[https://www.odoo.com/documentation/12.0/](https://www.odoo.com/documentation/12.0/)

# Instalación inicial# 

[https://www.odoo.com/documentation/12.0/administration/install.html](https://www.odoo.com/documentation/12.0/administration/install.html)

# Configuración Adicional# 
Para mantener el orden, intalamos los modulos de la aplicación SIGETRAMI, en un directorio diferente al directorio que contiene los módulos por defecto.
Se debe configurar el archivo de iniciacion de odoo, para incluir los addons en un nuevo directorio llamado addons_sigetrami.
En Debian/Ubuntu, el archivo de configuracion se encuentra por defecto en /etc.
En Windows se encuentra en el directorio principal de la instalacion de odoo, Ej: C:/Archivos de Programa/odoo-12.
En el archivo configuración, agregar el nuevo directorio agregando lo a la clave **addons**, por ejemplo en Ubuntu 20 quedaria: addons_path = /opt/odoo/odoo/addons, /opt/odoo/odoo/addons_sigetrami
No se debe remover el addons por defecto, solo agregar el nuevo directorio.

# Información general para creacion de módulos# 
[https://www.odoo.com/documentation/12.0/](https://www.odoo.com/documentation/12.0/)
Ingresar en Devpelover/Reference





