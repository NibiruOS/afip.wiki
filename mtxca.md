# Módulo MTXCA
## Capa de servicios
 * `MTXCAServicePortType`: Cliente SOAP para el servicio MTXCA, generado a partir de su WSDL.

## Capa de negocio
 * `MtxcaManager`: Wrapper sobre `MTXCAServicePortType` que tiene las siguientes responsabilidades:
   * Asegurar que haya credenciales válidas para invocar a los métodos de `MTXCAServicePortType` (la implementación utiliza `WsaaTemplate` para este fin).
   * Realizar conversiones menores de datos.
   * Manejo de errores. Por ejemplo, analizar respuestas de error y lanzar excepciones. Donde aplique, lanzar una instancia de `CredentialsException`, de modo que `WsaaTemplate` la capture y realice un nuevo login.
