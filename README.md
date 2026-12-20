# 🔐 Spring Boot OAuth2 Authentication

<p align="center">
  <strong>Secure Authentication using Spring Security and GitHub OAuth 2.0</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk" alt="Java 17"/>
  <img src="https://img.shields.io/badge/Spring_Boot-3.5.7-brightgreen?style=for-the-badge&logo=springboot" alt="Spring Boot 3.5.7"/>
  <img src="https://img.shields.io/badge/Spring_Security-6.x-green?style=for-the-badge&logo=springsecurity" alt="Spring Security"/>
  <img src="https://img.shields.io/badge/OAuth2-GitHub-black?style=for-the-badge&logo=github" alt="GitHub OAuth2"/>
</p>

---

## 🚀 About the Project

A Spring Boot application implementing secure authentication using **GitHub OAuth 2.0** and Spring Security.

Users can log in using their GitHub accounts without creating separate application credentials.

## 🛠️ Tech Stack

- ☕ Java 17
- 🍃 Spring Boot 3.5.7
- 🔒 Spring Security
- 🔑 OAuth 2.0
- 🐙 GitHub OAuth App
- 📦 Maven
- ⚙️ YAML Configuration

## ✨ Features

- GitHub OAuth2 Login
- Secure authentication using Spring Security
- Automatic redirection to GitHub
- Authorization code exchange
- OAuth2 access token handling
- Protected application endpoints

## 🔄 Authentication Flow

```text
       User
        |
        v
 Spring Boot Application
        |
        v
  Spring Security
        |
        v
   GitHub Login
        |
        v
 User Authorization
        |
        v
 Authorization Code
        |
        v
 Access Token Exchange
        |
        v
 Authentication Success
        |
        v
 Protected Resources
```

## ⚙️ Configuration

Add your GitHub OAuth credentials to `application.yml`:

```yaml
server:
  port: 8080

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

**GitHub Callback URL:**

```text
http://localhost:8080/login/oauth2/code/github
```

> ⚠️ Never expose your GitHub Client Secret or commit real credentials to GitHub.

## ▶️ Run the Application

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project:

```bash
cd 1_SB_OAuth_Authentication
```

Build the project:

```bash
mvn clean install
```

Run the application:

```bash
mvn spring-boot:run
```

Open in browser:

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

<p align="center">
  <strong>Built with ☕ Java & Spring Boot</strong>
  <br/>
  <em>Learning • Building • Improving</em>
</p>
