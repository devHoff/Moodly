<div align="center">

# Moodly

### Swipe for friends, not dates.

  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>

</div>

<br/>

Moodly is an Android app that helps first-year university students build a social life. It takes the swipe mechanic popularized by dating apps and points it at friendship: you match with people who share your taste in music, films and games, chat, and organize real-world hangouts together.

## ✨ Highlights

- **Interest-based matching**: swipe through profiles built from interests and sub-interests; a mutual swipe creates a connection.
- **Real-time chat** between connections, plus group chats created automatically for each event.
- **Hangouts**: create an event with date, time and place, invite connections and track who confirmed.
- **Full-stack architecture**: Kotlin + Jetpack Compose client talking to a Spring Boot REST API backed by MySQL, with auth, profile photo uploads and a documented API.

## Team

Built as the Computer Engineering team project at IADE (Lisbon) by Arthur Hoffmann, Deuwer Rabelais, Isimar Quixito, Miguel Almeida and Vivandro Kambanza. I worked on the product concept, documentation and the pitch presentations.

## Repository layout

| Folder | What's inside |
|---|---|
| `Frontend/Moodly` | Android app (Kotlin, Jetpack Compose): auth, swipe, connections, chat, events, profile |
| `Backend/server` | Spring Boot REST API: controllers, JPA models and repositories |
| `Base de Dados` | MySQL schema, seed data and queries |
| `documentação` | Project deliverables: concept, data guide, user manual and REST API reference |

## Run it

**Database**: create a MySQL database called `moodly` and run the scripts in `Base de Dados`.

**Backend**:

```bash
cd Backend/server
./mvnw spring-boot:run     # http://localhost:8080
```

Set your own database credentials in `src/main/resources/application.properties`.

**App**: open `Frontend/Moodly` in Android Studio and run it on an emulator or device.

The full REST reference is in [`documentação/Terceira Entrega/Rest.md`](documentação/Terceira%20Entrega/Rest.md).
