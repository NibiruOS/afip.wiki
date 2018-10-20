# Módulo WSFE
## Capa de servicios
 * `ServiceSoap`: Cliente SOAP para el servicio WSFE, generado a partir de su WSDL.

## Capa de negocio
 * `WsfeManager`: Wrapper sobre `ServiceSoap` que tiene las siguientes responsabilidades:
   * Asegurar que haya credenciales válidas para invocar a los métodos de `ServiceSoap` (la implementación utiliza `WsaaTemplate` para este fin).
   * Realizar conversiones menores de datos.
   * Manejo de errores. Por ejemplo, analizar respuestas de error y lanzar excepciones. Donde aplique, lanzar una instancia de `CredentialsException`, de modo que `WsaaTemplate` la capture y realice un nuevo login.
