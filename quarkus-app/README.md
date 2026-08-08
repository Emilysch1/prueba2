# quarkus-app

## Creacion de la clase main con Quarkus
- se crea la clase main 
-se pone una anotacion de Quarkus
## Extensiones incluidas

- **REST** (`quarkus-rest`)
- **REST Jackson** (`quarkus-rest-jackson`)
- **Hibernate ORM with Panache** (`quarkus-hibernate-orm-panache`)
- **JDBC Driver - PostgreSQL** (`quarkus-jdbc-postgresql`)

## Ejecutando la aplicación en modo dev

Puedes correr la app en modo dev, que habilita live coding, usando:

```shell script
./mvnw quarkus:dev
```

> **_NOTA:_**  Quarkus incluye una Dev UI, disponible solo en modo dev en <http://localhost:8080/q/dev/>.

## Empaquetando y ejecutando la aplicación

La app se puede empaquetar usando:

```shell script
./mvnw package
```

Esto produce el archivo `quarkus-run.jar` en el directorio `target/quarkus-app/`.
Ten en cuenta que no es un _uber-jar_, ya que las dependencias se copian dentro del directorio `target/quarkus-app/lib/`.

La aplicación se puede correr con `java -jar target/quarkus-app/quarkus-run.jar`.

Si quieres construir un _uber-jar_, ejecuta:

```shell script
./mvnw package -Dquarkus.package.jar.type=uber-jar
```

La app empaquetada como _uber-jar_ se puede correr con `java -jar target/*-runner.jar`.

## Creando un ejecutable nativo

Puedes crear un ejecutable nativo usando:

```shell script
./mvnw package -Dnative
```

O, si no tienes GraalVM instalado, puedes correr el build en un contenedor usando el builder image de Quarkus:

```shell script
./mvnw package -Dnative -Dquarkus.native.container-build=true
```

Puedes ejecutar tu ejecutable nativo con: `./target/quarkus-app-1.0.0-SNAPSHOT-runner`

Si quieres aprender más sobre cómo construir ejecutables nativos, consulta <https://quarkus.io/guides/maven-tooling>.

## Configuración del datasource

Este proyecto viene con un datasource PostgreSQL preconfigurado en `src/main/resources/application.properties`. Ajusta usuario, contraseña y URL según tu base de datos local antes de correr en modo dev:

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=postgres
quarkus.datasource.password=postgres
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydatabase
```

## Guías relacionadas

- Hibernate ORM with Panache ([guía](https://quarkus.io/guides/hibernate-orm-panache)): Simplifica tu código de persistencia para bases de datos relacionales vía Panache
- JDBC Driver - PostgreSQL ([guía](https://quarkus.io/guides/datasource)): Conecta tu aplicación a la base de datos PostgreSQL vía JDBC
- REST Jackson ([guía](https://quarkus.io/guides/rest#json-serialisation)): Serialización/deserialización JSON para REST vía Jackson
- REST ([guía](https://quarkus.io/guides/rest)): Un framework REST del lado del servidor reactivo que ofrece codificación en estilo imperativo y reactivo
