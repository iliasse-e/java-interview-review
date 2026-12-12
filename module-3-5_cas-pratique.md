### Phase 1 : Front Angular minimal + CORS

Avant de parler de sécurité complexe, il te faut un périmètre fonctionnel concret :

* **Côté API Spring Boot :** Ajouter un fichier de configuration pour autoriser les CORS
* **Côté Front Angular :** Crée les pages ou vues essentielles (tableau de bord / comptes, formulaire de virement, affichage d'erreurs).

[Appli frontend](https://github.com/iliasse-e/e-banking-frontend)


[Appli backend](https://github.com/iliasse-e/e-banking-backend)

---

### Phase 2 : Spring Security classique (Auth locale / JWT maison)

C'est l'étape « laboratoire » pour ancrer les mécanismes de Spring Security :

1. **Chaîne de sécurité stateless :** Configure ta `SecurityFilterChain`, désactive la session HTTP classique si tu es en API REST, pose les règles d'accès (`authorizeHttpRequests`) et gère le CORS pour Angular.
2. **Authentification & rôles :** Mets en place un `UserDetailsService` (ou une gestion d'utilisateurs/rôles de test), puis un filtre JWT maison si c'est l'exercice prévu.
3. **Côté Angular :** Ajoute un intercepteur HTTP pour joindre le jeton (`Authorization: Bearer ...`) et un garde de route (`Guard`) pour protéger l'accès aux vues.

*Intérêt pédagogique :* Tu vois concrètement où vit le `SecurityContext`, comment fonctionnent les filtres et pourquoi écrire/maintenir sa propre logique d'authentification et de gestion de jetons devient vite lourd.


[dépôt backend / branche Spring Security](https://github.com/iliasse-e/e-banking-backend/tree/spring-security)

---

### Phase 3 : Migration du Back-end vers Keycloak (OAuth2 Resource Server)

Une fois la base comprise, tu fais ta migration côté serveur (sur une branche dédiée, c'est top pour montrer l'avant/après en entretien) :

1. **Préparation dans Keycloak :** Crée ton *Realm* e-banking, tes rôles (`CLIENT`, `ADMIN` ou `EMPLOYEE`), un client pour le front (type SPA public) et un utilisateur de test.
2. **Passage en Resource Server :** Remplace tes filtres JWT maison par `spring-boot-starter-oauth2-resource-server`. Configure l'`issuer-uri` de ton realm et un `JwtAuthenticationConverter` pour extraire les rôles de Keycloak (souvent dans `realm_access.roles`) vers les autorités Spring Security.
3. **Nettoyage :** Supprime le code d'émission de jetons maison et les filtres devenus obsolètes ; conserve les règles d'autorisation (`hasRole` / `@PreAuthorize`).

---

### Phase 4 : Migration du Front Angular vers OIDC / Keycloak


Côté Angular, la logique change aussi : le front ne gère plus un formulaire de connexion maison qui envoie un login/mot de passe à ton API métier :

1. **Flux OIDC :** Intègre une librairie OIDC/Keycloak adaptée à Angular (comme `angular-auth-oidc-client` ou l'écosystème officiel `keycloak-angular` / `keycloak-js`) pour piloter la connexion via Keycloak (flux Authorization Code avec PKCE).
2. **Intercepteur & rafraîchissement :** Configure l'intercepteur pour injecter automatiquement l'access token obtenu auprès de Keycloak sur les appels vers `/api/**`, et gère l'état connecté / déconnexion globale.
3. **Adaptation UI selon les rôles :** Affiche ou masque certaines actions (ex. : validation ou supervision) selon les rôles présents dans le jeton/profil utilisateur.

---

### Conseil pour l'entretien

Garde l'historique de ta migration (par exemple : *V1 auth locale / JWT maison* → *V2 Resource Server Keycloak + Angular OIDC*). En entretien, pouvoir expliquer **ce que tu as retiré** du code applicatif, **ce qui a été délégué à Keycloak**, et **les pièges rencontrés** (CORS, mapping des rôles, cohérence d'URL d'émetteur) est un argument très concret.

Si tu veux, on peut démarrer dès maintenant par la **Phase 3** sur ton API (la configuration `application.yml` + `JwtAuthenticationConverter`) ou vérifier d'abord comment tu as structuré ton projet e-banking.
