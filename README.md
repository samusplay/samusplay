# 👋 Hola, soy Samuel Esteban Rodríguez

**Desarrollador de software · DevOps** · Bogotá, Colombia 🇨🇴

Me gusta convertir proyectos académicos en sistemas que se pueden desplegar y operar de verdad: APIs limpias, autenticación con JWT, contenedores e infraestructura como código.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/samuel-esteban-rodriguez-vargas-396207323/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:samuelrodriguezv389@gmail.com)
[![Bluesky](https://img.shields.io/badge/bluesky-0285FF?logo=bluesky&logoColor=white)](https://bsky.app/profile/samuelrodriguez06.bsky.social)

---

## 🚀 Proyecto destacado: CampusStudy

Plataforma de **microservicios** para organizar la vida académica (materias, grupos, tareas, notificaciones y estadísticas), desplegada en **Azure** con **Terraform**.

```mermaid
flowchart LR
    U([Usuario]) --> FE[Frontend<br/>Next.js]
    U --> GW[API Gateway<br/>FastAPI]
    FE --> GW
    GW --> S1[Auth · Spring Boot]
    GW --> S2[Materias · .NET]
    GW --> S3[Grupos · Spring Boot]
    GW --> S4[Tareas · .NET]
    GW --> S5[Notificaciones · NestJS]
    GW --> S6[Estadísticas · Python]
```

- **8 servicios**, cada uno con **su propia base de datos** (PostgreSQL, SQL Server y MongoDB).
- **Azure Container Apps**, Container Registry con identidad administrada y bases de datos administradas.
- **Terraform** con un módulo reutilizable para las aplicaciones.
- **GitLab CI/CD**: compilación, imagen, prueba de humo y publicación.
- **Permisos por equipo** con Azure RBAC: cada equipo ve los logs de su propio servicio.
- Pruebas **E2E** que verifican el recorrido completo a través del gateway.

| Repositorio | Qué contiene |
|---|---|
| [`infra-Campusstudy`](https://github.com/samusplay/infra-Campusstudy) | Entorno local con Docker Compose y **documentación de la arquitectura** |
| [`Tareas-campus`](https://github.com/samusplay/Tareas-campus) | Servicio de tareas en .NET 8 (vertical slices, MediatR, Polly) |
| [`auth-service-campusStudy`](https://github.com/samusplay/auth-service-campusStudy) | Autenticación y usuarios con Spring Boot y JWT |
| [`campusStudy-frontend`](https://github.com/samusplay/campusStudy-frontend) | Aplicación web con Next.js y Tailwind |
| [`tests-campusstudy`](https://github.com/samusplay/tests-campusstudy) | Pruebas de extremo a extremo con pytest |

---

## 🌱 Ahora mismo

- ☁️ Profundizando en **Azure**, **Terraform** y **Kubernetes**.
- 🧱 Practicando arquitectura de microservicios y buenas prácticas de pruebas.
- 📚 Aprendiendo **Next.js**, **NestJS** y **Node.js**.

## 🤝 Busco

- Oportunidades como **desarrollador junior** en backend, full-stack o DevOps.
- Colaborar en proyectos con **Java / Spring Boot**, **.NET**, **Angular** o **Next.js**.

## 💬 Pregúntame sobre

Spring Boot · Angular · Docker · Git · GitLab CI · APIs REST y JWT · Azure Container Apps · Terraform

---

## 💻 Tecnologías

**Backend**
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)

**Frontend**
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Angular](https://img.shields.io/badge/angular-%23DD0031.svg?style=for-the-badge&logo=angular&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Next.js](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)

**Datos**
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**DevOps y nube**
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitLab CI](https://img.shields.io/badge/gitlab%20CI-%23181717.svg?style=for-the-badge&logo=gitlab&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)

---

## 📊 Estadísticas de GitHub

![Estadísticas](https://github-readme-stats.vercel.app/api?username=samusplay&theme=dark&hide_border=true&include_all_commits=false&count_private=false)
![Lenguajes](https://github-readme-stats.vercel.app/api/top-langs/?username=samusplay&theme=dark&hide_border=true&layout=compact)

---

<sub>☕ Si algo de lo que hago te sirvió, puedes [invitarme un café](https://paypal.me/samusplay).</sub>
