# Planning et tableau des tâches

> Copie versionnée du tableau de tâches ([Claude Sheet](https://claude.ai/artifact/VVLPDQBrTACKA5r2UZBiTb)), état au 2026-12-11.
> Les objectifs, la démo et la définition de « terminé » sont dans [objectifs.md](objectifs.md).
> Le suivi au jour le jour se fait dans [../tasks/todo.md](../tasks/todo.md).
>
> **Statut : plan proposé, pas encore validé par le groupe ni par l'école.**

## Résumé

| | |
|---|---|
| Budget | 15 jours × 1 h × 3 personnes = **45 h** |
| Travail planifié | 39 h |
| Marge | 6 h (13 %, J10 et J11). Atteindre 20 % obligerait à couper RBAC ou une étape de la démo. |
| Infra | 1 seule VM k3s |
| Organisation | Socle en commun (J1 à J3), puis **3 couches en parallèle**, une par personne. Pas de relais séquentiel : il ferait attendre deux personnes sur trois. |

### Répartition des lots

| Personne | Lot | Tâches principales |
|---|---|---|
| P1 | Supply chain + RBAC | Dépôt, registre GHCR, pipeline, actions épinglées par SHA, Trivy bloquant, snapshot, RBAC |
| P2 | Cluster | VM, k3s, exposition, matrice des flux, NetworkPolicies, PSA (Kyverno optionnel) |
| P3 | Runtime | Manifests de l'appli directement conformes PSA, Sealed Secrets, Falco |

RBAC est passé de P2 à P1 pour équilibrer la charge.

## Grille jour par jour

| Jour | P1 · Supply chain | P2 · Cluster | P3 · Runtime | Preuve en fin de journée |
|---|---|---|---|---|
| J1 | Cadrage commun : rôles, appli, cluster à 1 VM, envoi du périmètre réduit à l'école (S-01) | *idem* | *idem* | `/docs/cadrage.md` poussé ; demande de validation envoyée à l'école |
| J2 | Dépôt Git structuré + registre GHCR (S-02, C-01) | 1 VM (≥ 4 Go de RAM), SSH par clé (S-03) | Manifests Kustomize de l'appli, écrits d'emblée conformes à PSA restricted (S-06, K-07) | Arborescence poussée ; SSH OK |
| J3 | Pipeline : build d'un service (C-02) | Installer k3s, vérifier que les NetworkPolicies sont actives (S-05) | Vérifier le BTF sur la VM, finir les manifests (S-04, S-06) | `kubectl get nodes` → Ready ; `/sys/kernel/btf/vmlinux` présent |
| J4 | Push vers GHCR avec tag = SHA + actions épinglées par SHA (C-02, C-03) | Exposer vote et result via Traefik (S-07) | Déployer l'appli dans le namespace `app` (S-06) | Un vote apparaît dans result ; image tagée SHA dans le registre |
| J5 | Trivy bloquant sur CRITICAL/HIGH corrigeables (C-04) | Namespaces, labels et matrice des flux (K-01, S-08) | Sealed Secrets + sauvegarde de la clé hors Git (R-01) | Job rouge sur image vulnérable ; `kubeseal --fetch-cert` répond |
| J6 | Tests avant/après Trivy + runbook étape 1 (C-05) | Default-deny ingress/egress + ouverture DNS (K-04) | Mot de passe DB en SealedSecret + scan gitleaks (R-02) | Appli cassée par le deny (attendu) ; gitleaks → 0 fuite |
| J7 | Snapshot de la VM + checklist de reset (S-09, D-02) | NetworkPolicies des flux autorisés (K-05) | Falco avec le driver `modern_ebpf` (R-04) | Appli de nouveau fonctionnelle ; Falco Running |
| J8 | RBAC : ServiceAccounts dédiés, token non monté (K-02) | Tests NetworkPolicies + runbook étape 4 (K-06) | Tests Falco (shell, fichier sensible), réduction du bruit, runbook étape 3 (R-05, R-06) | `nc` vers db → timeout ; alerte visible dans `kubectl logs` de Falco |
| J9 | Test RBAC + runbook étape 6 (K-03) | PSA restricted + test du pod privilégié + runbook étape 2 (K-07, K-08) | Test Sealed Secrets + runbook étape 5 (R-03) | Les 6 étapes de la démo ont leur runbook |
| J10 | **MARGE** : rattrapage. Si rien à rattraper : Kyverno avec la seule politique « interdire latest » | **MARGE** : rattrapage. Sinon : brouillon des slides | **MARGE** : rattrapage. Sinon : plan du rapport | Retard résorbé, sinon on coupe (voir « Ce qui est coupé ») |
| J11 | **MARGE** : rattrapage | **MARGE** : rattrapage | **MARGE** : rattrapage | Tout ce qui précède est fait ou abandonné |
| J12 | Intégration : démo complète sur la VM restaurée depuis le snapshot (D-04) | *idem* | *idem* | Les 6 étapes passent d'affilée |
| J13 | Rapport : intro, couche 1, schémas (D-06, D-07) | Rapport : couche 2 (D-06) | Rapport : couche 3 + journal des décisions (D-06, D-08) | Rapport complet en brouillon |
| J14 | Répétition chronométrée de la démo, enregistrée comme vidéo de secours (D-05, D-03) | *idem* | *idem* | Démo dans le temps ; vidéo lisible hors ligne |
| J15 | Slides + répétition de l'oral et des questions du jury (D-09, D-10, D-11) | *idem* | *idem* | Slides finales ; chacun répond sur les 3 couches |

## Tableau des tâches

Légende de la colonne « Plan 45 h » : le jour où la tâche est faite, ou **Coupé**. Le responsable est celui du plan 45 h (il diffère du tableau complet pour RBAC). Heures : estimation basse, haute, et version minimale.

### 0 · Mise à niveau

| ID | Tâche | Resp. | Bas | Haut | Min | Priorité | Plan 45 h | Preuve attendue |
|---|---|---|---|---|---|---|---|---|
| M-01 | Mise à niveau Kubernetes (Pod, Deployment, Service, Namespace, ConfigMap/Secret, describe/logs/exec) | Tous | 9 | 18 | 0 | Optionnel | **Coupé** | Chaque membre déploie nginx, l'expose, lit ses logs et explique Pod / Deployment / Service sans notes |

> Attention : M-01 n'est optionnelle que si le groupe a déjà les bases. Sinon chaque blocage coûtera plus cher que les 9 h économisées.

### 1 · Socle

| ID | Tâche | Resp. | Bas | Haut | Min | Priorité | Plan 45 h | Preuve attendue |
|---|---|---|---|---|---|---|---|---|
| S-01 | Cadrage et répartition | Tous | 1,5 | 3 | 1 | Indispensable | J1 | `/docs/cadrage.md` complété et validé par les 3 |
| S-02 | Dépôt Git structuré (main protégée, PR obligatoire) | P1 | 1 | 2 | 0,5 | Indispensable | J2 | Arborescence poussée ; un push direct sur main est refusé |
| S-03 | Provisionner la VM (≥ 4 Go de RAM, SSH par clé) | P2 | 2 | 5 | 1,5 | Indispensable | J2 | SSH OK ; ressources notées dans `/infra/README.md` |
| S-04 | Vérifier le noyau BTF pour Falco | P3 | 0,5 | 1 | 0,5 | Indispensable | J3 | `ls /sys/kernel/btf/vmlinux` renvoie le fichier |
| S-05 | Installer k3s (version épinglée, contrôleur NetworkPolicy actif) | P2 | 2 | 4 | 1,5 | Indispensable | J3 | `kubectl get nodes` → Ready ; une NetworkPolicy deny-all de test bloque un curl |
| S-06 | Déployer l'application (Kustomize, namespace `app`, tags fixes) | P3 | 3 | 6 | 2 | Indispensable | J2–J4 | `kubectl get pods -n app` → Running ; un vote apparaît dans result |
| S-07 | Exposer l'application (Traefik) | P2 | 1 | 2 | 0,5 | Indispensable | J4 | Accès navigateur à vote et result |
| S-08 | Cartographier les flux réseau | P2 | 1 | 2 | 0,5 | Indispensable | J5 | Matrice dans `/docs/flux.md` |
| S-09 | Snapshot et réinstallation rapide | P1 | 0,5 | 3 | 0,5 | Indispensable | J7 | Restauration testée : retour à l'état socle en moins de 30 min |

### 2 · Supply chain

| ID | Tâche | Resp. | Bas | Haut | Min | Priorité | Plan 45 h | Preuve attendue |
|---|---|---|---|---|---|---|---|---|
| C-01 | Registre d'images (GHCR) | P1 | 1 | 3 | 0,5 | Indispensable | J2 | Un pod tire une image du registre sans ImagePullBackOff |
| C-02 | Pipeline build & push (tag = SHA, jamais `latest`) | P1 | 3 | 6 | 2 | Indispensable | J3–J4 | Un commit déclenche le pipeline ; l'image taguée SHA apparaît dans le registre |
| C-03 | Épingler la chaîne CI par digest SHA (cas réel : trivy-action compromise en mars 2026, CVE-2026-33634) | P1 | 0,5 | 1,5 | 0,5 | Indispensable | J4 | Aucune référence par tag mobile (`@v1`, `@latest`) dans le pipeline |
| C-04 | Scan Trivy bloquant (`--severity CRITICAL,HIGH --ignore-unfixed --exit-code 1`, avant le push) | P1 | 2 | 4 | 1,5 | Indispensable | J5 | Le job échoue (exit 1) sur une image vulnérable |
| C-05 | Tests avant / après Trivy (démo étape 1) | P1 | 1,5 | 3 | 1 | Indispensable | J6 | Logs des 3 runs dans `/demo/etape1` |
| C-06 | Rapport Trivy en artefact CI | P1 | 0,5 | 1,5 | 0 | Optionnel | **Coupé** | Rapport téléchargeable depuis le run |
| C-07 | Doc couche 1 | P1 | 1 | 2 | 0,5 | Indispensable | **Coupé** (écrite dans le rapport, J13) | Section relue par un autre membre |
| C-08 | Bonus : signature Cosign | P1 | 3 | 6 | 0 | Sacrifiable | **Coupé** | `cosign verify` OK sur l'image signée, échec sinon |
| C-09 | Bonus : vérification de signature à l'admission | P1 | 3 | 6 | 0 | Sacrifiable | **Coupé** | Pod avec image non signée refusé |
| C-10 | Bonus : ArgoCD (GitOps) | P1 | 4 | 8 | 0 | Sacrifiable | **Coupé** | Un commit dans `/app` est déployé sans kubectl manuel |

### 3 · Cluster

| ID | Tâche | Resp. | Bas | Haut | Min | Priorité | Plan 45 h | Preuve attendue |
|---|---|---|---|---|---|---|---|---|
| K-01 | Namespaces et labels | P2 | 0,5 | 1 | 0,5 | Indispensable | J5 | `kubectl get ns --show-labels` conforme au manifest |
| K-02 | RBAC moindre privilège (un SA par composant, token non monté, aucun cluster-admin) | P1 | 3 | 5 | 1,5 | Indispensable | J8 | `kubectl auth can-i --list --as=system:serviceaccount:app:vote` → quasi rien |
| K-03 | Tests RBAC avant / après (démo étape 6) | P1 | 1,5 | 3 | 1 | Indispensable | J9 | `kubectl auth can-i get secrets -n app --as=system:serviceaccount:app:vote` → `no` |
| K-04 | NetworkPolicy default-deny ingress + egress, ouverture DNS | P2 | 2 | 4 | 1 | Indispensable | J6 | Appli cassée (le deny marche) mais la résolution DNS fonctionne |
| K-05 | NetworkPolicies des flux autorisés | P2 | 3 | 6 | 2 | Indispensable | J7 | Appli de nouveau fonctionnelle : vote → result OK |
| K-06 | Tests NetworkPolicies avant / après (démo étape 4) | P2 | 1,5 | 3 | 1 | Indispensable | J8 | `nc -zv db 5432` : OK avant, timeout après. Sorties dans `/demo/etape4` |
| K-07 | PSA restricted + durcissement des manifests | P3 (manifests) / P2 (labels) | 3 | 7 | 2 | Indispensable | J2 + J9 | Tous les pods Running avec `enforce=restricted`, aucun warning |
| K-08 | Tests PSA avant / après (démo étape 2) | P2 | 1 | 2 | 0,5 | Indispensable | J9 | Message « violates PodSecurity restricted » capturé |
| K-09 | Installer Kyverno | P1 | 1 | 2 | 0,5 | Indispensable | **Coupé** (option J10) | Pods kyverno Running, CRD présentes |
| K-10 | Politiques Kyverno (version 45 h : seulement « interdire latest ») | P1 | 3 | 6 | 1 | Indispensable | **Coupé** (option J10) | `kubectl get clusterpolicy` → READY true |
| K-11 | Tests Kyverno avant / après | P1 | 2 | 4 | 0,5 | Indispensable | **Coupé** (option J10) | `kubectl run test --image=nginx:latest -n app` : créé avant, refusé après |
| K-12 | Kyverno avancé (mutations, génération de NetPol) | P2 | 3 | 6 | 0 | Sacrifiable | **Coupé** | Nouveau namespace → NetPol générée automatiquement |
| K-13 | Doc couche 2 | P2 | 1,5 | 3 | 0,5 | Indispensable | **Coupé** (écrite dans le rapport, J13) | Section relue par un autre membre |

### 4 · Runtime

| ID | Tâche | Resp. | Bas | Haut | Min | Priorité | Plan 45 h | Preuve attendue |
|---|---|---|---|---|---|---|---|---|
| R-01 | Installer Sealed Secrets + sauvegarde de la clé privée **hors Git** | P3 | 1,5 | 3 | 1 | Indispensable | J5 | Contrôleur Running ; `kubeseal --fetch-cert` répond |
| R-02 | Chiffrer les secrets de l'appli + scan gitleaks de l'historique | P3 | 2 | 4 | 1 | Indispensable | J6 | gitleaks → 0 fuite ; l'appli démarre avec le secret déchiffré |
| R-03 | Tests Sealed Secrets avant / après (démo étape 5) | P3 | 1 | 2 | 0,5 | Indispensable | J9 | Recherche dans le dépôt → uniquement des SealedSecret |
| R-04 | Installer Falco (`driver.kind=modern_ebpf`, version épinglée) | P3 | 2 | 4 | 1,5 | Indispensable | J7 | DaemonSet Running, logs sans erreur de driver |
| R-05 | Règles Falco (règles par défaut : shell, fichier sensible ; pas de règle maison) | P3 | 3 | 6 | 1 | Indispensable | J8 | Règles chargées, visibles dans les logs |
| R-06 | Tests Falco + réglage des faux positifs (démo étape 3) | P3 | 2 | 4 | 1 | Indispensable | J8 | Alerte avec pod, namespace et commande en quelques secondes |
| R-07 | Falcosidekick + UI | P3 | 2 | 4 | 1 | Indispensable | **Coupé** (alerte montrée par `kubectl logs`) | L'alerte apparaît dans l'UI |
| R-08 | Alertes Discord / Slack | P3 | 1 | 2 | 0 | Sacrifiable | **Coupé** | Message reçu sur le salon |
| R-09 | Doc couche 3 | P3 | 1,5 | 3 | 0,5 | Indispensable | **Coupé** (écrite dans le rapport, J13) | Section relue par un autre membre |

### 5 · Démo & rapport

| ID | Tâche | Resp. | Bas | Haut | Min | Priorité | Plan 45 h | Preuve attendue |
|---|---|---|---|---|---|---|---|---|
| D-01 | Runbooks du scénario en 6 étapes (commande, sortie attendue, phrase d'explication) | Chaque responsable de couche | 4 | 8 | 2 | Indispensable | J6–J9 | Un membre qui n'a pas construit la couche joue l'étape avec le seul runbook |
| D-02 | Reset de la démo (**checklist** au lieu d'un script) | P1 | 3 | 6 | 1 | Indispensable | J7 | La démo se rejoue après reset |
| D-03 | Vidéo de secours (enregistrée pendant la répétition) | Tous | 1 | 3 | 0,5 | Indispensable | J14 | Vidéo lisible hors ligne |
| D-04 | Intégration de bout en bout | Tous | 4 | 10 | 2 | Indispensable | J12 | Démo complète jouée sur la VM restaurée depuis le snapshot |
| D-05 | Répétitions de la démo | Tous | 6 | 12 | 3 | Indispensable | J14 | Deux répétitions consécutives sans accroc et dans le temps |
| D-06 | Rapport écrit | Tous | 10 | 20 | 4,5 | Indispensable | J13 | Rapport complet relu par les 3, au format demandé par l'école |
| D-07 | Schémas (architecture, flux, pipeline, scénario) | P1 | 2 | 4 | 0,5 | Indispensable | J13 | Schémas intégrés au rapport et aux slides |
| D-08 | Journal des décisions | P3 | 1,5 | 3 | 0,5 | Indispensable | Au fil de l'eau + J13 | Une entrée par choix structurant |
| D-09 | Slides de soutenance (centrées sur la démo) | Tous | 4 | 8 | 1,5 | Indispensable | J15 | Deck validé par les 3 |
| D-10 | Préparation aux questions du jury | Tous | 4,5 | 9 | 1,5 | Indispensable | J15 (allégé) | Chacun répond sur les 3 couches |
| D-11 | Répétition de l'oral complet | Tous | 3 | 6 | 1,5 | Indispensable | J15 | Temps respecté, transitions fluides |

### Transverse

| ID | Tâche | Resp. | Bas | Haut | Min | Priorité | Plan 45 h | Preuve attendue |
|---|---|---|---|---|---|---|---|---|
| T-01 | Coordination : points courts, revues de PR croisées, mise à jour du tableau | Tous | 3 | 6 | 1,5 | Indispensable | Continu | Statuts à jour chaque semaine |

## Ce qui est coupé

Constat : le sujet tel qu'il est écrit demande 105 à 219 h rien que pour l'indispensable. 45 h en couvrent au mieux 43 %, et 21 % avec l'estimation haute.

| Élément coupé | Réf. | Coût évité (h, bas) | Impact sur la démo | Réactivable sur la marge ? |
|---|---|---|---|---|
| Mise à niveau Kubernetes | M-01 | 9 | Aucun direct, mais gros risque si le groupe débute | Non |
| Kyverno (installation, politiques, tests) | K-09 à K-11 | 6 | Étape 2 : seul le refus du pod privilégié (PSA) est montré, pas le refus de `:latest` | **Oui** : P1 au J10, une seule politique tirée de la bibliothèque Kyverno |
| Kyverno avancé | K-12 | 3 | Aucun | Non |
| Cosign + vérification à l'admission | C-08, C-09 | 6 | Aucun (bonus) | Non |
| ArgoCD | C-10 | 4 | Aucun | Non |
| Falcosidekick + UI | R-07 | 2 | Alerte montrée avec `kubectl logs` : moins visuel, aussi probant | Non |
| Alertes Discord / Slack | R-08 | 1 | Aucun | Non |
| Règle Falco maison | R-05 (partie) | 1,5 | Aucun : les règles par défaut couvrent le shell et la lecture de fichier sensible | Non |
| Cluster multi-nœud (1 seule VM) | S-03, S-05 (partie) | 1,5 | Aucun. Limite à citer à l'oral : pas de trafic entre nœuds | Non |
| Rapport Trivy en artefact CI | C-06 | 0,5 | Aucun | Non |
| Script de reset automatisé (remplacé par une checklist) | D-02 | 2 | Reset plus lent entre deux répétitions | Non |
| Créneau dédié à la vidéo de secours (enregistrée au J14) | D-03 | 1 | Aucun | Non |
| Docs séparées par couche (écrites dans le rapport) | C-07, K-13, R-09 | 4 | Aucun | Non |
| Quiz croisé dédié (intégré au J15) | D-10 | 3 | Préparation à l'oral plus légère | Non |

## Risques connus

- **Périmètre non validé par l'école** : à obtenir par écrit avant le J2.
- **Images de l'appli qui tournent en root** : bloquant pour PSA restricted (K-07). À vérifier dès le J2, sinon rebuild ou autre image.
- **Noyau sans BTF** : empêche le driver `modern_ebpf` de Falco. À vérifier au J3, avant de figer l'OS de la VM.
- **Intégration (D-04)** : le poste le plus sous-estimé. PSA + NetworkPolicies + Falco ensemble ne doivent ni casser l'appli ni saturer la VM.
- **Clé du contrôleur Sealed Secrets** : sans sauvegarde hors Git, une réinstallation rend tous les secrets illisibles.
