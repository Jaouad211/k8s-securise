# Objectifs du projet

> Source : instructions du projet et tableau des tâches ([Claude Sheet](https://claude.ai/artifact/VVLPDQBrTACKA5r2UZBiTb)).
> Le planning détaillé est dans [planning.md](planning.md). L'avancement est suivi dans [../tasks/todo.md](../tasks/todo.md).

## Problématique

Comment protéger une application conteneurisée à chaque étape de son cycle de vie (construction de l'image, déploiement, exécution) dans un cluster Kubernetes ?

On déploie une application existante (on ne la code pas), puis on la sécurise couche par couche. Chaque mesure doit être **démontrable** : on montre l'attaque ou l'erreur sans la protection, puis le blocage ou la détection avec.

## Contraintes

| Contrainte | Valeur |
|---|---|
| Volume | 1 h par personne et par jour pendant 15 jours, soit 15 h par personne et **45 h au total** |
| Charge estimée du sujet complet | 105 à 219 h pour l'indispensable seul, 129 à 266 h pour tout |
| Conséquence | Périmètre réduit obligatoire (voir « Périmètre retenu ») |
| Infra | Une seule VM k3s (au moins 4 Go de RAM, noyau avec BTF pour Falco) |
| Application | Appli multi-services existante, par exemple example-voting-app (vote, result, worker, redis, db) |

## Les 3 couches

| Couche | Ce qu'on met en place | Ce qu'on prouve | Responsable |
|---|---|---|---|
| 1. Supply chain (build & CI) | Pipeline CI, registre GHCR, tag = SHA du commit, actions épinglées par SHA, scan Trivy bloquant | Une image avec des CVE CRITICAL/HIGH corrigeables fait échouer la CI | P1 |
| 2. Cluster (déploiement & admission) | RBAC moindre privilège, NetworkPolicies default-deny + flux nécessaires, Pod Security Admission `restricted` (Kyverno optionnel) | Un pod privilégié est refusé ; les flux non autorisés sont coupés ; le token du ServiceAccount ne donne rien | P1 (RBAC), P2 (NetPol, PSA) |
| 3. Runtime (exécution & secrets) | Manifests conformes PSA, Sealed Secrets, Falco (driver `modern_ebpf`) | Un shell dans un pod lève une alerte ; aucun secret en clair dans Git | P3 |

## Démo finale : scénario d'attaque en 6 étapes

C'est le fil rouge de la soutenance. Tout ce qu'on construit doit servir l'une de ces étapes.

| # | Attaque ou erreur | Protection | Preuve attendue | Tâches |
|---|---|---|---|---|
| 1 | Un développeur pousse une image vulnérable | **La CI la bloque** (Trivy) | Job en échec (exit 1) sur l'image vulnérable, vert sur l'image corrigée | C-04, C-05 |
| 2 | Quelqu'un déploie un pod privilégié (ou en `latest` si Kyverno est réactivé) | **Refusé à l'admission** (PSA, Kyverno) | Message « violates PodSecurity restricted » | K-07, K-08 (K-09 à K-11) |
| 3 | Un attaquant obtient un shell dans le pod frontend | **Falco lève une alerte** | Alerte avec pod, namespace et commande dans `kubectl logs` de Falco | R-04 à R-06 |
| 4 | Depuis ce pod, il tente de joindre la base | **Bloqué par les NetworkPolicies** | `nc -zv db 5432` : OK avant, timeout après | K-04 à K-06 |
| 5 | Il cherche des secrets dans le dépôt Git | **Ils sont chiffrés** (Sealed Secrets) | Recherche dans le dépôt : uniquement des SealedSecret ; gitleaks : 0 fuite | R-01 à R-03 |
| 6 | Il utilise le token du ServiceAccount | **RBAC le limite** | `kubectl auth can-i get secrets -n app --as=system:serviceaccount:app:vote` → `no` | K-02, K-03 |

## Définition de « terminé » pour chaque brique

Une brique n'est terminée que si on a :

1. le manifest ou la config versionné dans Git ;
2. **un test qui prouve qu'elle fonctionne** : la commande qui doit être bloquée ou détectée, avec la sortie attendue ;
3. le test « avant » (sans la protection) pour comparer ;
4. 3 à 5 lignes de doc : ce que ça protège, contre quelle attaque, la limite connue.

Exemple : `kubectl run test --image=nginx --privileged -n app` → refusé par PSA avec le message `violates PodSecurity "restricted:latest"`.

## Périmètre retenu (plan 45 h)

**On garde** : les 6 étapes de la démo, et les briques à ne jamais couper : Trivy bloquant, NetworkPolicies, PSA, Falco, Sealed Secrets, plus RBAC.

**On coupe** (détail et heures évitées dans [planning.md](planning.md#ce-qui-est-coupé)) : mise à niveau Kubernetes, Kyverno (réactivable au J10 avec la seule politique « interdire latest »), Kyverno avancé, Cosign, ArgoCD, Falcosidekick + UI, alertes Discord/Slack, règle Falco maison, cluster multi-nœud, rapport Trivy en artefact, script de reset (remplacé par une checklist), docs séparées par couche (écrites directement dans le rapport).

**À faire valider par l'école, par écrit, avant le J2** : sans cette validation, le jury peut pénaliser l'absence de Kyverno ou des bonus. Sinon, demander un volume horaire révisé.

## Ordre de sacrifice si on prend du retard

Couper dans cet ordre, en commençant par le haut :

1. ArgoCD (déjà coupé)
2. Cosign (déjà coupé)
3. Alertes externes : Falcosidekick, Discord (déjà coupées)
4. Kyverno avancé, puis Kyverno (déjà coupés dans le plan 45 h)
5. Ensuite, réduire la finition (slides, répétitions) avant de toucher une brique de sécurité.

**Ne jamais couper** : Trivy bloquant, NetworkPolicies, PSA, Falco, Sealed Secrets.

## Hors périmètre

Service mesh (Istio, Linkerd), multi-cluster, multi-cloud, SIEM complet, développement d'une application, haute disponibilité du control-plane, Vault.
