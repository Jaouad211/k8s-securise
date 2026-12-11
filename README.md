# Sécurisation d'un cluster Kubernetes : du déploiement continu à la détection d'intrusion

Projet de fin d'année, Bachelor Cloud Computing, ESGI Toulon.

## Problématique

Comment protéger une application conteneurisée à chaque étape de son cycle de vie (construction de l'image, déploiement, exécution) dans un cluster Kubernetes ?

## Principe

On déploie une application existante (on ne la code pas), puis on la sécurise couche par couche. Chaque mesure est **démontrable** : on montre l'attaque ou l'erreur sans la protection, puis le blocage ou la détection avec.

## Les 3 couches

| Couche | Outils | Ce qu'on prouve |
|---|---|---|
| 1. Supply chain (build & CI) | Trivy (+ Cosign en bonus) | Une image avec des CVE CRITICAL/HIGH corrigeables fait échouer la CI |
| 2. Cluster (admission) | RBAC, NetworkPolicies, Pod Security Admission, Kyverno | Un pod privilégié / en `latest` / hors registre est refusé ; les flux non autorisés sont coupés |
| 3. Runtime (exécution & secrets) | Falco, Falcosidekick, Sealed Secrets | Un shell dans un pod lève une alerte ; aucun secret en clair dans Git |

## Démo finale (scénario d'attaque)

1. Un développeur pousse une image vulnérable → **la CI la bloque** (Trivy)
2. Quelqu'un tente de déployer un pod privilégié ou en `latest` → **refusé à l'admission** (PSA / Kyverno)
3. Un attaquant obtient un shell dans le pod frontend → **Falco lève une alerte**
4. Depuis ce pod, il tente de joindre la base de données → **bloqué par les NetworkPolicies**
5. Il cherche des secrets dans le dépôt Git → **ils sont chiffrés** (Sealed Secrets)
6. Il essaie d'utiliser le token du ServiceAccount → **RBAC le limite**

## Stack

- Cluster : k3s (1 control-plane + 1 ou 2 workers)
- Application : appli multi-services existante (frontend, backend, base de données)
- Déploiement : Kustomize ou Helm
- Sécurité : Trivy, Kyverno, Falco (driver eBPF moderne), Falcosidekick, Sealed Secrets

## Objectifs et planning

- [docs/objectifs.md](docs/objectifs.md) : problématique, 3 couches, démo en 6 étapes, définition de « terminé », ordre de sacrifice.
- [docs/planning.md](docs/planning.md) : plan 45 h jour par jour, tableau des 54 tâches, éléments coupés.
- [tasks/todo.md](tasks/todo.md) : cases à cocher par lot.

Le plan 45 h coupe Kyverno (réactivable au J10), Falcosidekick, Cosign et ArgoCD : la stack ci-dessous est la cible complète, pas le périmètre retenu.

## Structure du dépôt

```
/docs            -> rapport, schémas, journal des décisions
/infra           -> installation du cluster (scripts / Ansible)
/app             -> manifests de l'application (Kustomize/Helm)
/security
  /rbac
  /network-policies
  /pod-security
  /kyverno
  /falco
  /sealed-secrets
/ci              -> pipelines
/demo            -> scripts du scénario d'attaque, étape par étape
/tasks           -> todo.md (avancement) et lessons.md (leçons apprises)
```

## Définition de « terminé » pour chaque brique

1. Le manifest ou la config est versionné dans Git.
2. Un test prouve qu'elle fonctionne (commande bloquée ou détectée, avec la sortie attendue).
3. Le test « avant » (sans la protection) existe pour comparer.
4. 3 à 5 lignes de doc : ce que ça protège, contre quelle attaque, la limite connue.

## Règle sur les secrets

Aucun secret en clair dans ce dépôt. Un secret brut se nomme `*.secret.yaml` (ignoré par Git), il est chiffré avec `kubeseal` en `*-sealed.yaml`, et seul ce dernier est commité. Voir `.gitignore`.
