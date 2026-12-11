# EXP05 - Setting Up Spring Security in a Spring Boot Project

## AIM:
To write a program for setting up Spring Security in a Spring Boot project to secure endpoints with HTTP Basic authentication and role-based access control.

## ALGORITHM:
1. Create a Spring Boot project using Maven with the following dependencies:
   - Spring Web (`spring-boot-starter-webmvc`)
   - Spring Security (`spring-boot-starter-security`)
   - Spring Boot DevTools (optional)
2. Create a `SecurityConfig` configuration class annotated with `@Configuration` and `@EnableWebSecurity`.
3. Configure a `SecurityFilterChain` bean to permit `/public` without authentication and require authentication for all other requests using HTTP Basic authentication.
4. Define an in-memory user (`username: user`, `password: password`, role `USER`) using `InMemoryUserDetailsManager` and `BCryptPasswordEncoder`.
5. Create a `HelloController` with `/public` and `/private` endpoints.
6. Run the Spring Boot application (`.\mvnw.cmd spring-boot:run`).
7. Test `/public` (accessible directly) and `/private` (prompts for username and password) using a browser or Postman.

## PROGRAM CODE:

```text
demo/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── DemoApplication.java
│       │       ├── HelloController.java
│       │       └── SecurityConfig.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

### pom.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.2.0</version>
		<relativePath/>
	</parent>
	<groupId>com.example</groupId>
	<artifactId>demo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>demo</name>
	<properties>
		<java.version>25</java.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>
	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
</project>
```

### DemoApplication.java
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}
```

### SecurityConfig.java
```java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    public InMemoryUserDetailsManager userDetailsService(PasswordEncoder passwordEncoder) {
        UserDetails user = User.builder()
            .username("user")
            .password(passwordEncoder.encode("password"))
            .roles("USER")
            .build();
        return new InMemoryUserDetailsManager(user);
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### HelloController.java
```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/public")
    public String publicEndpoint() {
        return "This is a public endpoint.";
    }

    @GetMapping("/private")
    public String privateEndpoint() {
        return "This is a secured endpoint. You are authenticated!";
    }
}
```

### application.properties
```properties
spring.application.name=demo
```

## Output:
<img width="1917" height="1137" alt="get" src="https://github.com/user-attachments/assets/b9d40c29-069b-4a49-95f4-0fb212e31a21" />
<img width="1917" height="1137" alt="2" src="https://github.com/user-attachments/assets/e176c650-2534-4a71-ac0f-2e2074edfbd9" />
<img width="1551" height="900" alt="3" src="https://github.com/user-attachments/assets/48cfb4af-43a6-4f63-a770-4f2929d2373b" />
<img width="1917" height="1141" alt="4" src="https://github.com/user-attachments/assets/6680cdfd-01d4-4326-a7d9-cd22aec00d03" />
<img width="1917" height="1145" alt="5" src="https://github.com/user-attachments/assets/05d36ae8-cbec-4a26-93f8-02edf8854e1c" />


## Result:
Thus, Spring Security was successfully configured in a Spring Boot application using `SecurityFilterChain`, `InMemoryUserDetailsManager`, and `BCryptPasswordEncoder`. The `/public` endpoint was accessible without authentication, and `/private` required valid HTTP Basic credentials (`user` / `password`).
