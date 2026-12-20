# 🔐 Spring Boot OAuth2 Authentication

\<p align="center">   \<b>Secure Authentication using Spring Security and GitHub OAuth 2.0\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk](https://img.shields.io/badge/Java-17-orange?style=for-the-badge\&logo=openjdk)" />   \<img src="[https://img.shields.io/badge/Spring%20Boot-3.5.7-brightgreen?style=for-the-badge&logo=springboot](https://img.shields.io/badge/Spring%20Boot-3.5.7-brightgreen?style=for-the-badge\&logo=springboot)" />   \<img src="[https://img.shields.io/badge/Spring%20Security-6.x-green?style=for-the-badge&logo=springsecurity](https://img.shields.io/badge/Spring%20Security-6.x-green?style=for-the-badge\&logo=springsecurity)" />   \<img src="[https://img.shields.io/badge/OAuth2-GitHub-black?style=for-the-badge&logo=github](https://img.shields.io/badge/OAuth2-GitHub-black?style=for-the-badge\&logo=github)" /> \</p>

## 🚀 About the Project

A Spring Boot application demonstrating secure user authentication using **GitHub OAuth 2.0** and Spring Security.

Users can authenticate through their GitHub accounts without creating separate application credentials.

## 🛠️ Tech Stack

- Java 17
- Spring Boot 3.5.7
- Spring Security
- OAuth 2.0
- GitHub OAuth App
- Maven
- YAML Configuration

## ✨ Features

- GitHub-based authentication
- OAuth 2.0 authorization flow
- Secure login using Spring Security
- Automatic redirection to GitHub
- Authorization callback handling
- Protected application endpoints

## 🔄 Authentication Flow

1. User accesses the Spring Boot application.
2. Spring Security redirects the user to GitHub.
3. User authenticates with GitHub.
4. GitHub redirects back with an authorization code.
5. Spring Security exchanges the code for an access token.
6. User gets authenticated and accesses protected resources.

## ⚙️ Configuration

Configure your GitHub OAuth credentials in `application.yml`:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            client-id: YOUR_CLIENT_ID
            client-secret: YOUR_CLIENT_SECRET
            scope:
              - read:user
              - user:email
```

**Note:** Never commit your actual Client ID credentials or Client Secret to GitHub.

## ▶️ Run the Application

```bash
mvn clean install
mvn spring-boot:run
```

Application URL:

```text
http://localhost:8080
```

## 🎯 Learning Outcomes

- Understanding OAuth 2.0 authentication.
- Implementing GitHub login with Spring Security.
- Understanding authorization codes and access tokens.
- Configuring OAuth2 clients.
- Securing Spring Boot applications.

---

\<p align="center">
&#x20; \<b>Built with ☕ Java & Spring Boot\</b>
&#x20; \<br/>
&#x20; \<i>Learning. Building. Improving.\</i>
\</p>
