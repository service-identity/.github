# Organisation `reset-identity`

Plateforme d'authentification autonome prête pour **Azure Container Apps**, découpée en dépôts séparés sous un point d'entrée commun.

## Dépôts de la plateforme

| Dépôt | Rôle | Stack & Conteneur | Port |
|---|---|---|---|
| [**`identity-service`**](https://github.com/reset-identity/identity-service) | API d'authentification, JWT RS256, Flyway & Azure Key Vault config | Spring Boot 3.4, Java 17, PostgreSQL 16 (UID `1000`) | `8081` |
| [**`identity-frontend`**](https://github.com/reset-identity/identity-frontend) | Interface de connexion, inscription, reset password, Google OIDC & `/account` | Next.js 16.3 export statique + Nginx non-root (UID `101`) | `8080` |
| [**`landing-page`**](https://github.com/reset-identity/landing-page) | Page d'accueil et boutons de redirection vers `/login` | Next.js standalone, Node 24 non-root (UID `1001`) | `3000` |

## Flux applicatif

```text
landing-page (NEXT_PUBLIC_APP_URL -> /login)
       │
       ▼
identity-frontend (API_URL runtime via /env-config.js)
       │
       ▼
identity-service (/api/v1/auth/**, /api/v1/users/me) ──► PostgreSQL 16
```

## Déploiement Cloud Azure

Le guide complet des variables d'environnement, secrets **Azure Key Vault** (`DB_PASSWORD`, `JWT_PRIVATE_KEY`, `GOOGLE_CLIENT_ID`), ports et sondes Container Apps (`/actuator/health/liveness`, `/actuator/health/readiness`, `/healthz`) est maintenu dans :
- [`identity-service/docs/AZURE-CONFIG.md`](https://github.com/reset-identity/identity-service/blob/main/docs/AZURE-CONFIG.md)
