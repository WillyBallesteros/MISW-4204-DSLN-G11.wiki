# Requerimientos de Negocio

## Gratuidad.
La aplicación debe ser gratuita para todos los usuarios de Internet.

## Creación de Cuenta.
Los usuarios deben poder registrarse y crear una cuenta en el sistema.

## Conversión de Formatos.
Los usuarios deben poder cambiar el formato de archivos multimedia de forma sencilla, se permiten los siguientes formatos para origen y destino MP4, WEBM, AVI, MPEG or WMV

## Consulta de Archivos.
Los usuarios deben tener acceso a un administrador para cargar y gestionar sus archivos.

## Selección de Formato Destino.
Los usuarios deben poder seleccionar el formato de destino al realizar la conversión de archivos multimedia.

# Requerimientos Funcionales:

## Registro de Usuarios:
* Los usuarios deben proporcionar un nombre de usuario y una dirección de correo electrónico para registrarse junto con una contraseña y su verificación.
* La contraseña debe ser segura, contener mínimo un carácter en mayúscula, minúscula, numero y especial, y mínimo una longitud de 8 caracteres.

## Inicio de Sesión:
* Los usuarios registrados deben poder iniciar sesión en sus cuentas.
* Debe existir un mecanismo seguro de autenticación.
## Carga de Archivos:
* Los usuarios registrados deben poder cargar archivos multimedia en diferentes formatos de video.
* La aplicación debe admitir una variedad de formatos de archivo, incluyendo MP4, WEBM, AVI, MPEG y WMV.

## Conversión de Formatos:
* Los usuarios deben poder seleccionar un archivo y el formato de destino al realizar la conversión.
* La aplicación debe realizar la conversión de forma asincrónica para evitar tiempos de espera prolongados.
* Deben proporcionarse opciones para verificar el estado de las conversiones en curso.

## Descarga de Archivos:
* Los usuarios deben poder descargar los archivos convertidos una vez que estén disponibles.
* Se deben proporcionar enlaces de descarga para los archivos, original y convertido.

## Administrador de Archivos:
* Los usuarios deben poder ver y gestionar los archivos cargados en sus cuentas.
* Deben poder eliminar archivos.

## Seguridad:
* La aplicación debe garantizar la seguridad de los archivos y los datos de los usuarios.
* Se deben implementar medidas de seguridad para proteger contra amenazas como la inyección de código malicioso.


# Requerimientos No Funcionales:

## Rendimiento:
* La aplicación debe ser rápida y eficiente en la conversión de archivos.
* Debe manejar múltiples solicitudes de conversión simultáneamente.

## Escalabilidad:
* El sistema debe ser escalable para manejar un crecimiento en la cantidad de usuarios y archivos.

## Tolerancia a Fallos:
* El sistema debe ser tolerante a fallos y capaz de recuperarse de problemas inesperados.

## Seguridad:
* Los datos de los usuarios y los archivos deben ser almacenados y transmitidos de forma segura.
* Deben implementarse medidas de seguridad contra ataques cibernéticos.

## Monitorización:
* Debe existir un sistema de monitorización para rastrear el estado de las conversiones y el rendimiento del sistema.

## Procesamiento Asíncrono:
* El procesamiento asincrónico debe ser implementado de manera eficiente para evitar bloqueos y retrasos en las conversiones.
