Se utiliza como base para desarrollo la aplicación ODOO 12, en su versión Community.
Tener en cuenta la documentacion oficial del framework ODOO 12, cito en el siguiente enlace: 

[https://www.odoo.com/documentation/12.0/](https://www.odoo.com/documentation/12.0/)

El framework brinda la posibilidad de lograr rápidos desarrollos en modelo MVC, ofreciendo una sólida interfaz para el usuario.

# Instalación inicial 

[https://www.odoo.com/documentation/12.0/administration/install.html](https://www.odoo.com/documentation/12.0/administration/install.html)

# Configuración Adicional 
Para mantener el orden, intalamos los modulos de la aplicación SIGETRAMI, en un directorio diferente al directorio que contiene los módulos por defecto.
Se debe configurar el archivo de iniciacion de odoo, para incluir los addons en un nuevo directorio llamado addons_sigetrami.
En Debian/Ubuntu, el archivo de configuracion se encuentra por defecto en /etc.
En Windows se encuentra en el directorio principal de la instalacion de odoo, Ej: C:/Archivos de Programa/odoo-12.
En el archivo configuración, agregar el nuevo directorio agregando lo a la clave **addons**, por ejemplo en Ubuntu 20 quedaria: addons_path = /opt/odoo/odoo/addons, /opt/odoo/odoo/addons_sigetrami
No se debe remover el addons por defecto, solo agregar el nuevo directorio.

# Módulos SIGETRAMI
La aplicación SIGETRAMI, se corresponde con una serie de módulos que cumplen diferentes funciones y se encuentran relacionados, mediante dependencias.
Los módulos pueden agruparse en dos grandes grupos USUARIOS y CONFIGURACIÓN:

USUARIOS 
GEPROMI: Módulo base, que provee menús y accesos principales a la aplicación.
EXPEDIENTES:

 

## Instalación de Módulos SIGETRAMI
Los módulos, deben ser copiados en el direcorio addons_sigetrami, se deberá reiniciar el servicio que corre el servidor odoo y luego ingresar a la aplicación como super administrador para instalar mediante el gestor de aplicaciones.

## Orden de Instalación
Al instalar 

# Adecuación de estilos (css)
Por el momento solo debió adecuarse el color principal de la aplicación, afecta color de barra de navegación principal, botones activos, y color de fuente activa.
El cambio de realizó en el archivo css ubicado en /addons/web/static/scr/scss/primary_variables.scss
Valor Original: $o-community-color: #7C7BAD;
Nuevo Valor: $o-community-color: #0072bb; 
Este color de corresponde a .bg-primary {background-color: #0072bb !important;
De la publicación poncho, que propone la unificaciòn de estilos correspondientes al estado nacional.
[https://github.com/argob/poncho](https://github.com/argob/poncho)

# Información general para creacion de módulos# 
[https://www.odoo.com/documentation/12.0/](https://www.odoo.com/documentation/12.0/)
Ingresar en Devpelover/Reference





