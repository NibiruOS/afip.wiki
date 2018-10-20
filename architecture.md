# Arquitectura
## Inyección de dependencias
En términos generales, las clases están pensadas para ser usadas utilizando el patrón de [inyección de dependencias](https://en.wikipedia.org/wiki/Dependency_injection).

### Bibliotecas para inyeccción de dependencias
Existe una especificación estándar de Java ([JSR 330](https://www.jcp.org/en/jsr/detail?id=330)) que define anotaciones comunes. Todas las clases están configuradas con anotaciones estándar de JSR 330, por lo que se puede ysar cualquier inyector de dependencias que las soporte. Por ejemplo:

 * [Dagger 2](https://google.github.io/dagger/)
 * [Guice](https://github.com/google/guice)
 * [Spring Framework](https://spring.io/)

### Separación entre interfaz e implementación
Para implementar el patrón de inyección de dependencias de manera apropiada, se debe realizar una separación entre las interfaces (contratos) y sus correspondientes implementaciones (clases concretas). Por convención, este proyecto incluye las interfaces en subpaquetes de un paquete denominado `api` y las implementaciones bajo un paquete denominado `impl`. 

## Subproyectos
El proyecto está organizado en 3 subproyectos:

 * `ar.com.system.afip`: Contiene los componentes comunes.
 * `ar.com.system.afip.android`: Contiene componentes especificos para correr en plataforma android.
 * `ar.com.system.afip.jre`: Contiene componentes para ejecutar en un ambiente Java estándar.

## Servicios de afip
A su vez, dentro de cada proyecto, los paquetes están organizados de acuerdo al servicio de AFIP con el cual interactúen. Por ejemplo, en los componentes comunes:

 * `ar.com.system.afip.wsaa`: Servicio WSAA.
 * `ar.com.system.afip.wsfe`: Servicio WSFE.
 * `ar.com.system.afip.wsmtxca`: Servicio MTXCA.

## Agrupación por capa
Dentro de cada módulo para cada servicio de AFIP, los subpaquetes están organizados por capa. La convención de nombres es la siguiente:

 * `data`: Persistencia de datos local (DAOs, modelo de dominio, etc).
 * `bussines`: Lógica de negocios.
 * `service`: Acceso a servicios remotos de AFIP.

Las capas de datos y servicios tienen implementaciones diferentes de acuerdo a la plataforma (Android o JRE), mientras que (en términos generales, pero no siempre) la capa de negocios es genérica.
