# Little Loom Crafts — Java + Tomcat Practice App

A small JSP/Servlet shop demo packaged as a WAR for Apache Tomcat 9.

## Requirements
- JDK 11
- Apache Maven 3.8+
- Apache Tomcat 9

## Build
```bash
mvn clean package
```
WAR output: `target/handcraft-store.war`

## Deploy to Tomcat
Copy the WAR into Tomcat's `webapps` directory, then start Tomcat.
Browse to:
- `http://localhost:8080/handcraft-store/` (if deployed under its WAR name)
- `http://localhost:8080/handcraft-store/products`

If renamed to `ROOT.war`, open `http://localhost:8080/` and products at `/products`.

## Maven tests
```bash
mvn test
```
This starter project currently uses deployment smoke checks documented under `src/test/README.md`; add JUnit tests as a next exercise.

## Docker
After building the WAR:
```bash
docker build -t handcraft-store .
docker run --rm -p 8080:8080 handcraft-store
```

## Jenkins
The included Jenkinsfile runs Maven package and test stages and archives the WAR. Configure a Maven tool named `Maven` in Jenkins.
