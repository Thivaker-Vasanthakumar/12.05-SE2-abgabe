![Workflow](https://github.com/zhaw-iwi/freelancer4u-fs26/actions/workflows/ci-badge.yml/badge.svg) ![Coverage](https://github.com/zhaw-iwi/freelancer4u-fs26/blob/main/.github/badges/jacoco.svg) ![Branches](https://github.com/zhaw-iwi/freelancer4u-fs26/blob/main/.github/badges/branches.svg)

# Freelancer4u
Freelancer4u ist ein vereinfachtes Job-Portal für Freelancer aus dem Bereich Softwareentwicklung.
Es werden zwei Rollen unterschieden:
- **Admin**: Kann Companies und Jobs verwalten.
- **User**: Kann Jobs suchen, übernehmen und abschliessen.

![Use Case Diagramm](doc/uc-diagram.drawio.svg)

## Setup

### Quick Start

1. Configure backend environment variables.
2. Start the backend.
3. Configure frontend environment variables.
4. Start the frontend.

### Backend

Create `.env` in the project root (or use `.env.sample` if available):

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<database>?appName=<app>
AUTH0_DOMAIN=<your-auth0-domain>
OPEN_AI_KEY=<your-openai-key>
```

Create `.vscode/launch.json`:

```json
{
    "configurations": [
        {
            "type": "java",
            "name": "Spring Boot-Freelancer4uApplication<freelancer4u>",
            "request": "launch",
            "cwd": "${workspaceFolder}",
            "mainClass": "ch.zhaw.freelancer4u.Freelancer4uApplication",
            "projectName": "freelancer4u",
            "args": "",
            "envFile": "${workspaceFolder}/.env"
        }
    ]
}
```

Create `.vscode/settings.json` (for tests in VS Code):

```json
{
    "java.test.config": [
        {
            "name": "TestConfig",
            "env": {
                "MONGODB_URI": "mongodb+srv://<user>:<password>@<cluster>/<database>?appName=<app>",
                "AUTH0_DOMAIN": "<your-auth0-domain>",
                "OPEN_AI_KEY": "<your-openai-key>"
            }
        }
    ],
    "java.test.defaultConfig": "TestConfig"
}
```

Sample `src/main/resources/application.properties`:

```properties
spring.application.name=freelancer4u
spring.mongodb.uri=${MONGODB_URI}
spring.mongodb.database=Freelancer

spring.security.oauth2.resourceserver.jwt.issuer-uri=https://${AUTH0_DOMAIN}/

spring.ai.openai.api-key=${OPEN_AI_KEY}
# For debugging (optional):
logging.level.org.springframework.ai.chat.client.advisor=DEBUG
```

Run backend:

```bash
sh mvnw spring-boot:run
```

### Frontend

Create `frontend/.env` based on `frontend/.env.example`, then run:

```bash
cd frontend
npm install
npm run dev
```