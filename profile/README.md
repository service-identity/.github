# Service Identity

Plateforme d'authentification complète (landing page, page de connexion, API et base de données) déployée en production sur **Microsoft Azure**, avec une architecture sécurisée : HTTPS partout, base de données privée, secrets dans Azure Key Vault et accès gérés par IAM.

Projet réalisé par **Oumar BAH TOURE** dans le cadre du module Cloud Computing (ENIAD Berkane) · [Portfolio](https://bahoumartoure.vercel.app/)

## Les dépôts

| Dépôt | Rôle | Technologie | Port |
|---|---|---|---|
| [`identity-service`](https://github.com/service-identity/identity-service) | API d'authentification : comptes, mots de passe BCrypt, JWT RS256, rôles | Spring Boot 3.4, Java 17, PostgreSQL 16, Flyway | `8081` |
| [`identity-frontend`](https://github.com/service-identity/identity-frontend) | Inscription, connexion, profil | Next.js exporté en statique, servi par Nginx non-root | `8080` |
| [`landing-page`](https://github.com/service-identity/landing-page) | Page publique, bouton vers la connexion | Next.js standalone, Node non-root | `3000` |

## Architecture

```mermaid
flowchart LR
    U[Utilisateur<br/>navigateur] -->|HTTPS 443| WAF[App Gateway + WAF<br/>jour de la démo]
    subgraph GH[GitHub]
        CI[GitHub Actions<br/>lint, tests, build] --> GHCR[GHCR<br/>3 images Docker]
    end
    subgraph AZ[Azure · rg-identity-demo]
        WAF --> L
        subgraph VNET[VNet 10.0.0.0/16 · réseau privé]
            subgraph ACA[snet-aca · Container Apps]
                L[landing] --> F[identity-front] --> A[identity-api]
            end
            subgraph PGNET[snet-pg · privé]
                DB[(PostgreSQL 16<br/>sans IP publique)]
            end
        end
        KV[Key Vault<br/>mot de passe BD, clés JWT]
        MI[Identité managée<br/>Secrets User]
        LA[Log Analytics]
    end
    GHCR -->|images| ACA
    A -->|5432 · TLS| DB
    MI -->|lit| KV
    MI -.->|secrets| A
    ACA -.->|logs| LA
```

Seules les trois applications sont joignables depuis Internet, en HTTPS. La base de données et les secrets n'ont aucune adresse publique.

## Sécurité

| Exigence | Mise en œuvre |
|---|---|
| Communications chiffrées | HTTPS avec certificats gérés par Azure ; TLS entre l'API et la base (`sslmode=require`) |
| Pare-feu | VNet privé, sous-réseaux délégués, base sans IP publique ; Application Gateway + WAF (règles OWASP) le jour de la démo |
| Secrets | Azure Key Vault, lus par une identité managée : rien dans Git, rien dans les images |
| IAM du cloud | Azure RBAC, moindre privilège : `Key Vault Secrets Officer` pour l'administrateur, `Key Vault Secrets User` pour les conteneurs |
| IAM applicatif | JWT RS256, jetons de rafraîchissement avec rotation, rôles `CLIENT` / `ADMIN` / `SUPER_ADMIN` : `401` sans jeton, `403` sans le bon rôle |

## Déploiement

Le déploiement est découpé en couches, construites de bas en haut, avec un script PowerShell par couche (exécutés dans Azure Cloud Shell) :

| Ordre | Couche | Ressources Azure |
|---|---|---|
| 1 | Fondations + réseau | Groupe de ressources, VNet, sous-réseaux `snet-aca` et `snet-pg` |
| 2 | Sécurité / IAM | Key Vault, secrets, identité managée, rôles RBAC |
| 3 | Données | PostgreSQL Flexible Server B1ms, accès privé |
| 4 | Plateforme | Log Analytics, environnement Container Apps |
| 5 | Application | Container App `identity-api` |
| 6 | Présentation | Container Apps `identity-front` et `landing` |

Chaque dépôt a sa CI GitHub Actions : lint, tests et build à chaque pull request, puis publication de l'image Docker sur GHCR depuis `main`.

Configuration détaillée (variables d'environnement, secrets, sondes de santé) : [`identity-service/docs/AZURE-CONFIG.md`](https://github.com/service-identity/identity-service/blob/main/docs/AZURE-CONFIG.md).
