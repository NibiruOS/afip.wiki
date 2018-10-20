# Módulo WSAA
## Capa de datos
 * `WsaaDao`: DAO para leer y guardar los datos de la empresa (clase `CompanyInfo`). Esta clase contiene todos los datos de la empresa requeridos por AFIP, más algunos que sirven solo para uso general. A fin de brindar la posiblidad de que la aplicación controle más de una empresa a la vez, hay un campo que determina si la empresa es la que está activa.
 * `SetupDao`: DAO que permite leer la configuración (clase `Setup`). Se proveen 2 implementaciones, para los ambientes de homologación y de producción. Vale notar que se asume que sólo un servicio de facturación se utilizará a la vez (WSFE o MTCXA), por lo que la clase `Setup` sólo provee una dirección de WSDL de servicio de facturación.
 * `CredentialsDao`: Permite leer y guardar las credenciales (clase `Credentials`). De esta forma, mientras las credenciales sean válidas, no será necesario realizar un nuevo login contra AFIP.

### Datos de la compañía
Como se dijo antes, la clase `CompanyInfo` contiene los datos de la empresa. A continuación se detallan los mismos:

Datos de uso interno:
 * `id`: Un ID interno, utilizado por el mecanismo de persistencia utilizado. Por ejemplo, un entero incremental.
 * `active`: Bandera que indica si la compañía es la activa. Sirve para poder tener datos de más de una empresa en la misma aplicación. Sólo debe haber una empresa activa a la vez.

Datos requeridos por AFIP:
 * `name`: El nombre de la empresa.
 * `unit`: La unidad (área).
 * `cuit`: El CUIT.
 * `publicKey`: La clave pública utilizada para validar las firmas digitales.
 * `privateKey`: La clave privada utilizada para firmar digitalmente.
 * `certificate`: El certificado provisto por AFIP.
 * `alias`: El alias que se configuró en AFIP (en el DN).

Datos opcionales (no usados por AFIP):
 * `grossIncome`: El número de ingresos brutos.
 * `activityStartDate`: La fecha de inicio de actividades.
 * `taxCategory`: La condición frente al IVA.
 * `address`: La dirección.
 * `location`: La ciudad, pueblo, etc. donde se encuentra la empresa.

## Capa de servicios
 * `LoginCMS`: Realiza un login contra AFIP. Este servicio envía y recibe un `String`, siguiendo los formatos especificados para [Generación del documento del TRA (LoginTicketRequest.xml)](http://www.afip.gov.ar/ws/WSAA/Especificacion_Tecnica_WSAA_1.2.0.pdf).

## Capa de negocio
 * `WsaaManager`: Su función principal es ejecutar la operación de login, pero además provee métodos para generar claves, CSR, actualizar el certificado.
 * `WsaaTemplate`: Permite ejecutar un callback asegurando que se disponga de credenciales válidas para invocar los servicios de AFIP. Las credenciales son recuperadas/almacenadas utilizando una instancia de `CredentialsDao`. Si por algún motivo el servicio invocado lanzara una excepción de tipo `CredentialsException`, significa que las credenciales ya no son válidas. En este escenario, la implementación de `WsaaTemplate` realizará un nuevo login y ejecutará el callback de nuevo.
 * `XmlConverter`: Convierte instancias de objetos a XML y viceversa. Se utiliza para generar el `LoginTicketRequest.xml` y procesar la respuesta. La implementación varía de acuerdo a la plataforma, por lo que fue necesario crear esta interfaz.

