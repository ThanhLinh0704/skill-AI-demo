# Skill: Spring Boot MySQL Config

## Rules
- Use MySQL
- Use port 3307

## Config

spring.datasource.url=jdbc:mysql://localhost:3307/demo_db
spring.datasource.username=root
spring.datasource.password=123456

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

## STRICT
- MUST use port 3307
- MUST include JPA config