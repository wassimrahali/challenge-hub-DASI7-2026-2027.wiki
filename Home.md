# ChallengeHub Wiki

Nov 18, 2026 · @wassim

## Overview

ChallengeHub is a hackathon platform where a company publishes its real technical problems as challenges, the platform runs participants' code against tests automatically, ranks teams live, and lets the company recruit the best developers. It is the AWD mini-project (ESPRIT, 2026-2027), built by a team of 6 students as 7 microservices.

The frontend (Angular) talks only to the API Gateway. The gateway checks the Keycloak token, finds the right service through Eureka, and forwards the request. Services read their settings from the Config Server and call each other by name over REST.

| MS | Service (Eureka name) | Technology | Database | Planned port | Owner |
| --- | --- | --- | --- | --- | --- |
| MS1 | user-service | Spring Boot 3 | PostgreSQL | 8081 | Whole team |
| MS2 | hackathon-service | Spring Boot 3 | PostgreSQL | 8082 | Student 1 |
| MS3 | probleme-service | Spring Boot 3 | PostgreSQL | 8083 | Student 2 |
| MS4 | soumission-service | Spring Boot 3 | MongoDB | 8084 | Student 3 |
| MS5 | execution-service | Python FastAPI | MySQL | 8085 | Student 4 |
| MS6 | classement-service | NestJS | PostgreSQL | 8086 | Student 5 |
| MS7 | talent-service | Spring Boot 3 + Mail | MongoDB | 8087 | Student 6 |

Infrastructure: Keycloak (8180), Eureka Server (8761), Config Server (8888), API Gateway (8080).

Build order: Keycloak, Eureka, Config Server, API Gateway, then MS1 together, then each person's own service.

## Repository structure

One repository, one folder per microservice, and a separate folder for infrastructure. Business services never contain infrastructure code.

```
challenge-hub-DASI7-2026-2027/
├── backend/
│   ├── ms1-utilisateurs/      Spring Boot, PostgreSQL
│   ├── ms2-hackathon/         Spring Boot, PostgreSQL
│   ├── ms3-problemes/         Spring Boot, PostgreSQL
│   ├── ms4-soumissions/       Spring Boot, MongoDB
│   ├── ms5-execution/         FastAPI, MySQL
│   ├── ms6-classement/        NestJS, PostgreSQL
│   ├── ms7-talent/            Spring Boot + Mail, MongoDB
│   └── README.md
├── infrastructure/
│   ├── keycloak/realm-export/ exported realm (challengehub-realm.json)
│   ├── eureka-server/
│   ├── config-server/
│   ├── config-repo/           one yml file per service
│   ├── api-gateway/
│   ├── postgres/init.sql      creates one database per service
│   ├── docker-compose.yml
│   └── .env.example           fake values, committed
├── frontend/                  Angular
├── documentation/             spec, diagrams, API contracts
├── .gitignore
└── README.md
```

Rules:

- Spring Boot services use a pom.xml. MS5 uses requirements.txt and MS6 uses package.json, not a pom.xml.
- Commit .env.example, never .env.
- Each person works only in their own backend folder, to avoid merge conflicts.
- Shared files (root README, .gitignore, docker-compose.yml, config-repo) are changed in small PRs, announced to the team first.

## Git workflow

Every change goes through a Pull Request and a review. Nobody pushes directly to main or develop.

| Branch | Purpose | Merge rule |
| --- | --- | --- |
| main | Stable, tagged releases | PR from develop, 2 approvals |
| develop | Integrated work | PR from feature or bugfix branch, 1 approval |
| feature/\* | New work, started from develop | Squash and merge |
| bugfix/\* | Bug fixes, started from develop | Squash and merge |
| hotfix/\* | Urgent fix, started from main | PR to main, then merged back into develop |

Both rulesets also require resolved conversations, dismiss stale approvals, linear history (no merge commits) and block force pushes on those two branches. You can never approve your own PR.

**Daily loop for every task**

```bash
git checkout develop
git pull origin develop
git checkout -b feature/what-you-do
# work, then:
git status
git add backend/ms2-hackathon
git commit -m "feat: add create hackathon endpoint"
git push -u origin feature/what-you-do
```

Then open a PR into develop, get it reviewed, fix comments on the same branch (add, commit, push again), and use Squash and merge. Afterwards: checkout develop, pull, and start the next branch.

**Naming**

| Type | Branch example | Commit example |
| --- | --- | --- |
| Feature | feature/eureka-server | feat: add eureka server |
| Bugfix | bugfix/ranking-score | fix: correct score computation |
| Docs | feature/readme | docs: update README |
| Refactor | feature/clean-dto | refactor: simplify DTO mapping |

Commit prefixes: feat, fix, docs, refactor, test, chore.

**Release**

When develop is stable, open a PR from develop to main (2 approvals), merge it, then tag it:

```bash
git checkout main
git pull origin main
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

**Team rules**

- Never commit passwords, API keys or .env files.
- Pull develop before starting a task, and keep PRs small.
- Announce any change to a shared API or DTO in the PR description and in the group chat.
- Use git add on your own folder, not git add . .
- Git does not track empty folders, so use a .gitkeep file.

## Keycloak

Keycloak handles accounts, login and roles, and issues the JWT tokens that the gateway checks. It runs in Docker on port 8180 (not 8080, to avoid clashes with Spring Boot services).

A realm is an isolated space with its own users, roles and clients. We use one realm named challengehub. The master realm is only for administering Keycloak and is never used for the app.

**What to configure in the admin console**

| Item | Value |
| --- | --- |
| Realm | challengehub |
| Realm roles | PARTICIPANT, ORGANISATEUR, ADMIN (PARTICIPANT as default role) |
| Frontend client | challengehub-frontend, public, standard flow, PKCE S256, redirect http://localhost:4200/\*, web origin http://localhost:4200 |
| Test users | one per role, non-temporary password, email verified |
| Self-registration | on (the Visitor creates an account) |

Backend services and the gateway need no client of their own: they are resource servers and only need the issuer URL http://localhost:8180/realms/challengehub. The one exception is MS1, which will need a service-account client when it creates users through the Keycloak admin API.

The role is in the token under realm\_access.roles. Spring Security does not read that path by default, so the gateway and each service need a small converter that maps it to ROLE\_ authorities.

**Start it**

```bash
cd infrastructure
cp .env.example .env     # then edit the passwords
docker compose up -d keycloak
```

Open http://localhost:8180 and log in with the admin values from .env.

**Export the realm so teammates can import it**

```bash
docker compose stop keycloak
docker compose run --rm keycloak export \
  --dir /opt/keycloak/data/import \
  --realm challengehub \
  --users realm_file
docker compose start keycloak
```

The file challengehub-realm.json lands in infrastructure/keycloak/realm-export/. Check it for secrets before committing.

**Import (teammates)**

Nothing to do: git pull, copy .env.example to .env, run docker compose up -d. The compose file mounts realm-export and starts Keycloak with --import-realm, which imports the realm only if it does not exist yet. To reload a changed realm: docker compose down -v, then up -d (this deletes local Keycloak data).

Whenever someone changes the realm (role, client, redirect URI), they re-export it, commit the JSON in a small PR, and announce it.

## Eureka Server

Eureka is the service directory. Each service registers under its name (for example hackathon-service), and other services and the gateway call it by that name instead of a host and port. It lives in infrastructure/eureka-server on port 8761.

**Files**

- pom.xml: Spring Boot 3.3.5, Spring Cloud 2023.0.3, Java 17, dependencies Eureka Server and Actuator. The Boot and Cloud versions must stay paired.
- EurekaServerApplication.java: the main class with @EnableEurekaServer, package com.carthys.challengehub.eureka.
- application.yml: port 8761, name eureka-server, register-with-eureka false and fetch-registry false (it must not register with itself), self-preservation off for development only, health and info endpoints exposed.
- Dockerfile (multi-stage) and .gitignore (target/, .idea/, .vscode/, .env).

**Run and check**

```bash
cd infrastructure/eureka-server
mvn spring-boot:run
```

Open http://localhost:8761. The dashboard should load, with no instances registered yet. Once the other pieces run, CONFIG-SERVER and API-GATEWAY appear there.

Other services register with eureka.client.service-url.defaultZone set to http://localhost:8761/eureka/ (http://eureka-server:8761/eureka/ inside Docker) and a spring.application.name that matches the agreed kebab-case name.

## Config Server and config-repo

The Config Server serves shared and per-service settings from one place. It runs on port 8888 with the native profile, reading files from infrastructure/config-repo, and registers itself with Eureka. Both folders are committed to Git, so no passwords or secrets belong in them: database credentials come from environment variables.

**config-repo contents**

| File | Content |
| --- | --- |
| application.yml | Shared settings: Eureka URL and the Keycloak issuer http://localhost:8180/realms/challengehub |
| api-gateway.yml | Port 8080 |
| user-service.yml | Port 8081 |
| hackathon-service.yml | Port 8082 |
| probleme-service.yml | Port 8083 |
| soumission-service.yml | Port 8084 |
| execution-service.yml | Port 8085 |
| classement-service.yml | Port 8086 |
| talent-service.yml | Port 8087 |

The file name must match the service's spring.application.name. If the team changes a port or a name, it changes here first and is announced.

**Run and test** (start Eureka first)

```bash
cd infrastructure/config-server
mvn spring-boot:run
```

- http://localhost:8888/hackathon-service/default returns JSON with the port and shared settings. An empty answer usually means a wrong search path to config-repo.
- http://localhost:8761 shows CONFIG-SERVER registered.

Inside Docker, config-repo is mounted at /config-repo and the search location is set with SPRING\_CLOUD\_CONFIG\_SERVER\_NATIVE\_SEARCH\_LOCATIONS=file:/config-repo.

## API Gateway

The gateway is the single entry point on port 8080. It checks the Keycloak JWT, finds the target service through Eureka and forwards the request. The frontend, Postman and curl all go through it. It registers in Eureka as api-gateway and reads config-repo/api-gateway.yml.

**Routes** (all under /api, forwarded with lb://service-name)

| Path prefix | Service |
| --- | --- |
| /api/utilisateurs/**, /api/entreprises/** | user-service |
| /api/hackathons/**, /api/equipes/**, /api/inscriptions/\*\* | hackathon-service |
| /api/problemes/\*\* | probleme-service |
| /api/soumissions/\*\* | soumission-service |
| /api/executions/\*\* | execution-service |
| /api/classements/\*\* | classement-service |
| /api/portfolios/**, /api/recrutements/** | talent-service |

**Public routes (no token):** POST /api/utilisateurs/inscription, GET /api/hackathons/\*\*, and /actuator/health. Everything else needs a valid token.

**Security:** the gateway is a resource server. The roles in realm\_access.roles are mapped to ROLE\_ authorities by a small converter. CORS allows http://localhost:4200.

**Inside Docker:** the token's issuer is http://localhost:8180/..., but the gateway container cannot reach that address. Set the JWK set URI to http://keycloak:8080/realms/challengehub/protocol/openid-connect/certs and do not set issuer-uri.

**Test**

- Without a token, a protected route returns 401.
- A PARTICIPANT token on POST /api/hackathons returns 403.
- A valid token passes the gateway. It may then return 503 or 404 until the target service is running, which is fine.
- api-gateway appears in the Eureka dashboard.

The gateway is built last of the infrastructure pieces because it needs Eureka and Keycloak.

## Docker Compose

One file, infrastructure/docker-compose.yml, runs the whole system on a shared network named challengehub.

| Group | Contents | Starts with |
| --- | --- | --- |
| Default stack | keycloak-db, keycloak, eureka-server, config-server, api-gateway | docker compose up -d |
| services profile | postgres, mongo, mysql, and MS1 to MS7 | docker compose --profile services up -d |

Business services sit behind the services profile so that services nobody has built yet do not break a normal start.

**Environment file.** Copy .env.example to .env and edit the values. It holds the Keycloak admin login, the Keycloak database settings (KC\_DB\_NAME, KC\_DB\_USER, KC\_DB\_PASSWORD), POSTGRES\_USER and POSTGRES\_PASSWORD, and MYSQL\_ROOT\_PASSWORD. .env is never committed.

**Databases.** One Postgres container holds user\_db, hackathon\_db, probleme\_db and classement\_db, created by infrastructure/postgres/init.sql. MongoDB serves MS4 and MS7, and MySQL serves MS5.

**Commands**

```bash
cd infrastructure
cp .env.example .env
docker compose up -d --build                         # infrastructure only
docker compose --profile services up -d --build      # everything
docker compose --profile services up -d --build postgres hackathon-service   # just what you need
docker compose ps
docker compose logs -f api-gateway
docker compose down                                  # add -v to delete data
```

**Why service names instead of localhost.** Inside a container, localhost is the container itself. Containers reach each other by compose service name (eureka-server, config-server, keycloak), passed through environment variables that override config-repo.

| Caller | Address |
| --- | --- |
| You, from your machine | localhost and the published port |
| Another container | The compose service name and port, for example hackathon-service:8082 |
| A microservice calling another | The Eureka name only, with no port |
| Frontend, Postman, curl | localhost:8080/api/... through the gateway |

Docker startup order: depends\_on waits for a container to start, not for Spring to be ready, so keep restart: unless-stopped and make config clients tolerant of a late Config Server.

If Docker answers permission denied on /var/run/docker.sock, add your user to the docker group with sudo usermod -aG docker $USER and reopen the terminal.

## Ports, names and URLs

The ports are the plan from config-repo. The port number is only a convention: if a service uses another one (for example 8034), change it in config-repo, in docker-compose.yml and in any direct URL, and announce it. The gateway routes by name, so it needs no change.

**Infrastructure**

| What | URL |
| --- | --- |
| Keycloak admin | http://localhost:8180 |
| Token endpoint | http://localhost:8180/realms/challengehub/protocol/openid-connect/token |
| Keycloak JWKS | http://localhost:8180/realms/challengehub/protocol/openid-connect/certs |
| Eureka dashboard | http://localhost:8761 |
| Config Server example | http://localhost:8888/hackathon-service/default |
| Gateway health | http://localhost:8080/actuator/health |

**Services, direct (to check each one is alive)**

| Service | Port | Health | API docs |
| --- | --- | --- | --- |
| MS1 user-service | 8081 | localhost:8081/actuator/health | localhost:8081/swagger-ui.html |
| MS2 hackathon-service | 8082 | localhost:8082/actuator/health | localhost:8082/swagger-ui.html |
| MS3 probleme-service | 8083 | localhost:8083/actuator/health | localhost:8083/swagger-ui.html |
| MS4 soumission-service | 8084 | localhost:8084/actuator/health | localhost:8084/swagger-ui.html |
| MS5 execution-service (FastAPI) | 8085 | localhost:8085/health | localhost:8085/docs |
| MS6 classement-service (NestJS) | 8086 | localhost:8086/health | as configured by its owner |
| MS7 talent-service | 8087 | localhost:8087/actuator/health | localhost:8087/swagger-ui.html |

**Business endpoints through the gateway.** Base http://localhost:8080, with the header Authorization: Bearer followed by the token, unless public.

| MS | Endpoints |
| --- | --- |
| MS1 | POST /api/utilisateurs/inscription (public), GET /api/utilisateurs/{id}, PATCH /api/entreprises/{id}/validation |
| MS2 | POST /api/hackathons, GET /api/hackathons/{id}, PATCH /api/hackathons/{id}/statut, POST /api/equipes, POST /api/equipes/{id}/invitations, POST /api/inscriptions |
| MS3 | POST /api/problemes, POST /api/problemes/{id}/tests, GET /api/problemes/{id} |
| MS4 | POST /api/soumissions, GET /api/soumissions/{id}, GET /api/soumissions/meilleures?problemeId= |
| MS5 | GET /api/executions/{soumissionId} (POST /api/executions is internal, called by MS4) |
| MS6 | GET /api/classements/{hackathonId}, GET /api/classements/{hackathonId}/resolveurs?problemeId=, POST /api/classements/{hackathonId}/validation |
| MS7 | GET /api/portfolios/{userId}, PATCH /api/portfolios/{userId}/visibilite, GET /api/recrutements/candidats?hackathonId=&top=, POST /api/recrutements |

A browser can only open GET links that need no token (health, Swagger, Eureka). The others need Postman or curl with the token.

## Running and testing a microservice

The example is MS2 (hackathon-service). Start what it depends on first, then the service, then check it, always testing through the gateway before opening a PR.

**1. Start the infrastructure and the database**

```bash
cd infrastructure
docker compose up -d keycloak eureka-server config-server api-gateway
docker compose --profile services up -d postgres
```

If you run the service from your machine, the postgres service must publish its port (add ports with 5432:5432, or 5433:5432 if 5432 is taken).

**2. Run the service**

From your machine:

```bash
cd backend/ms2-hackathon
SPRING_CONFIG_IMPORT=optional:configserver:http://localhost:8888 \
EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://localhost:8761/eureka/ \
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/hackathon_db \
SPRING_DATASOURCE_USERNAME=challengehub \
SPRING_DATASOURCE_PASSWORD=your_password \
SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI=http://localhost:8180/realms/challengehub/protocol/openid-connect/certs \
mvn spring-boot:run
```

Or in Docker:

```bash
cd infrastructure
docker compose --profile services up -d --build postgres hackathon-service
docker compose logs -f hackathon-service
```

**3. Check it is alive**

- http://localhost:8082/actuator/health shows UP.
- http://localhost:8761 shows HACKATHON-SERVICE registered.
- http://localhost:8082/swagger-ui.html lists the endpoints.

**4. Call it through the gateway.** Create a temporary test client in Keycloak (public, Direct access grants on, never exported into the realm file), then:

```bash
TOKEN=$(curl -s -X POST \
  http://localhost:8180/realms/challengehub/protocol/openid-connect/token \
  -d grant_type=password -d client_id=postman-test \
  -d username=organisateur1 -d password=YOUR_PASSWORD | jq -r .access_token)

curl -i http://localhost:8080/api/hackathons/1                     # no token: expect 401
curl -i -X POST http://localhost:8080/api/hackathons \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"titre":"Green Coding Challenge","dureeHeures":2,"tailleMaxEquipe":3}'   # expect 201
```

Adjust the JSON field names to the DTO.

**Test layers**

| Layer | What it checks | Tool |
| --- | --- | --- |
| Unit | Business rules: status order BROUILLON, INSCRIPTIONS\_OUVERTES, EN\_COURS, CLÔTURÉ; team size; registration only while open | JUnit, Mockito (MS1 client mocked) |
| Controller | Status codes (201, 400, 403, 404, 409) and roles | @WebMvcTest with a fake JWT |
| Integration | Repositories and SQL against a real database | Testcontainers with PostgreSQL |
| Manual | The real path through the gateway with a token | curl, Postman, Swagger |

**End-to-end scenario (from the spec)**

1. Organiser creates a hackathon and opens registrations.
2. Organiser publishes a problem and adds its tests.
3. Participant creates a team and registers it.
4. Organiser sets the hackathon to EN\_COURS.
5. Participant submits code and gets 202 with an id.
6. A few seconds later GET /api/executions/{id} shows the verdict and percentage.
7. GET /api/classements/{hackathonId} shows the team's score and rank.
8. Organiser validates the ranking, then the portfolio is updated.

**Failure tests.** Stop MS5 and submit code: the submission must stay EN\_ATTENTE and be retried later. Stop MS2 and submit: MS4 must return 503.

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| permission denied on /var/run/docker.sock | Your user is not in the docker group | sudo usermod -aG docker $USER, then reopen the terminal (or use sudo meanwhile) |
| docker compose cp: file not found in container | The export never ran, or it ran inside the live server | Stop keycloak and run the one-off export with docker compose run --rm keycloak export into the mounted realm-export folder |
| git pull origin develop: couldn't find remote ref develop | develop exists only on your machine | git push -u origin develop |
| Push of develop rejected: branch must not contain merge commits (GH013) | Linear history rule and a merge commit in the history | If the merge commit is only local, recreate develop from main. If it is already on main, set the protect-develop ruleset to Disabled, push, then set it back to Active. Never force push |
| Zone.Identifier file in Git | Windows adds it to files copied from a download | git rm -f with a quoted wildcard, add \*:Zone.Identifier to .gitignore, and unzip inside WSL |
| git checkout -b says the branch already exists | You created it earlier | git checkout the branch, and if it has no commits of its own, git reset --hard develop |
| 401 from the gateway with a valid token | Issuer mismatch: localhost versus keycloak, or localhost versus 127.0.0.1 | Use the JWK set URI http://keycloak:8080/... inside Docker and do not set issuer-uri |
| 403 as organiser | The realm\_access.roles claim is not mapped to ROLE\_ authorities | Add the role converter in the gateway and the services |
| Role missing from the token | The user has no role, or you read resource\_access | Assign the role to the user and read realm\_access.roles |
| CORS error from Angular | Wrong Web origins on the frontend client | Set http://localhost:4200 |
| Port 8080 already in use | Another app uses it | Keycloak is mapped to 8180 on purpose |
| Service missing in Eureka | Wrong spring.application.name or Eureka URL | Match the agreed kebab-case name and check the URL |
| Config Server returns an empty answer | Wrong search path to config-repo | Fix the native search location (file:/config-repo in Docker) |
| 503 when creating a hackathon | MS1 is not running, and MS2 must verify the organiser company | Run MS1 or use a dev stub |
| Realm changes not visible to a teammate | The import only runs when the realm does not exist | docker compose down -v, then up -d |
| .env appears in git status | .gitignore is missing or incomplete | Add .env to infrastructure/.gitignore before git add |

Check git status before every commit: no .env, no target/, no .idea/.
