# Dependency Injection in Spring

**How Spring creates objects and hands them to each other, in six steps.** One controller needs a coach; each project changes how it gets one.

![Spring Boot 3.3.1](https://img.shields.io/badge/Spring%20Boot-3.3.1-6DB33F?logo=springboot&logoColor=white)
![Java 22](https://img.shields.io/badge/Java-22-ED8B00?logo=openjdk&logoColor=white)

| Project | Question it answers |
|---|---|
| [`01-springcoredemo`](01-springcoredemo) | How does a controller get its dependency through the constructor? |
| [`02-components`](02-components) | How does Spring find classes in other packages? |
| [`03-setter-injection`](03-setter-injection) | What if the dependency arrives through a setter? |
| [`04-qualifiers`](04-qualifiers) | Which one is used when several classes fit? |
| [`05-primary`](05-primary) | How do I set a default? |
| [`06-lazy`](06-lazy) | When are the objects actually created? |

## Run it

You need Java 22 and Maven.

```bash
git clone https://github.com/Baraa-Rj/02-demo
cd 02-demo/01-springcoredemo
mvn spring-boot:run
```

Then open <http://localhost:8080/getDailyWorkout>.

## The whole series

1. [Spring Boot basics](https://github.com/Baraa-Rj/01-spring-boot-overview)
2. **Dependency injection** (this repository)
3. [JPA and Hibernate](https://github.com/Baraa-Rj/03-spring-boot-jpa-hibrnate)
4. [REST APIs](https://github.com/Baraa-Rj/04-spring-boot-crud)
5. [Securing a REST API](https://github.com/Baraa-Rj/05-spring-boot-secuity)
6. [Thymeleaf forms](https://github.com/Baraa-Rj/Spring-boot-MVC)
7. [Web CRUD](https://github.com/Baraa-Rj/07-spring-boot-spring-mvc-crud)
8. [Login pages and roles](https://github.com/Baraa-Rj/08-spring-boot-demosecurity)
9. [Entity relationships](https://github.com/Baraa-Rj/09-spring-boot-jpa-advanced)
10. [Aspect-oriented programming](https://github.com/Baraa-Rj/10-springboot-aop)

Practice projects from the luv2code Spring Boot course. For something I designed myself, see [usage-metering-service](https://github.com/Baraa-Rj/usage-metering-service).
