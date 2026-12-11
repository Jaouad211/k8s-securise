# Avancement

Plan 45 h (15 jours × 1 h × 3 personnes). Détail, estimations et preuves attendues : [docs/planning.md](../docs/planning.md). Objectifs et démo : [docs/objectifs.md](../docs/objectifs.md).

Règle : on ne coche une case que si la preuve attendue (colonne « Preuve » du planning) est versionnée ou capturée.

## Commun · Socle (J1 à J3)

- [ ] S-01 · Cadrage : rôles, appli, VM, `/docs/cadrage.md` (J1, tous)
- [ ] Demande de validation du périmètre réduit envoyée à l'école (J1, avant le J2)
- [x] Dépôt Git créé et structuré
- [ ] S-02 · Branche main protégée, PR obligatoire (J2, P1)

## P1 · Supply chain + RBAC

- [ ] C-01 · Registre GHCR (J2)
- [ ] C-02 · Pipeline build & push, tag = SHA (J3–J4)
- [ ] C-03 · Actions et images CI épinglées par digest SHA (J4)
- [ ] C-04 · Trivy bloquant sur CRITICAL/HIGH corrigeables (J5)
- [ ] C-05 · Tests avant/après Trivy + runbook étape 1 (J6)
- [ ] S-09 · Snapshot de la VM, restauration testée (J7)
- [ ] D-02 · Checklist de reset de la démo (J7)
- [ ] K-02 · RBAC : ServiceAccounts dédiés, token non monté (J8)
- [ ] K-03 · Tests RBAC + runbook étape 6 (J9)
- [ ] *(option J10)* K-09 à K-11 · Kyverno, seule politique « interdire latest »

## P2 · Cluster

- [ ] S-03 · VM ≥ 4 Go de RAM, SSH par clé (J2)
- [ ] S-05 · k3s installé, NetworkPolicies actives (J3)
- [ ] S-07 · vote et result exposés via Traefik (J4)
- [ ] K-01 · Namespaces et labels (J5)
- [ ] S-08 · Matrice des flux dans `/docs/flux.md` (J5)
- [ ] K-04 · Default-deny ingress/egress + DNS (J6)
- [ ] K-05 · NetworkPolicies des flux autorisés (J7)
- [ ] K-06 · Tests NetworkPolicies + runbook étape 4 (J8)
- [ ] K-07 · Labels PSA restricted sur `app` (J9)
- [ ] K-08 · Test du pod privilégié + runbook étape 2 (J9)

## P3 · Runtime

- [ ] S-06 · Manifests Kustomize conformes PSA restricted (J2–J3)
- [ ] S-04 · BTF vérifié sur la VM (J3)
- [ ] S-06 · Appli déployée dans `app`, un vote apparaît dans result (J4)
- [ ] R-01 · Sealed Secrets + clé sauvegardée hors Git (J5)
- [ ] R-02 · Mot de passe DB en SealedSecret + gitleaks à 0 (J6)
- [ ] R-04 · Falco `modern_ebpf` Running (J7)
- [ ] R-05 / R-06 · Tests Falco, bruit réduit, runbook étape 3 (J8)
- [ ] R-03 · Test Sealed Secrets + runbook étape 5 (J9)
- [ ] D-08 · Journal des décisions tenu au fil de l'eau

## Marge (J10 et J11)

- [ ] Retard résorbé, ou éléments coupés selon l'ordre de sacrifice

## Commun · Démo & rapport (J12 à J15)

- [ ] D-04 · Démo complète sur la VM restaurée depuis le snapshot (J12)
- [ ] D-06 · Rapport en brouillon, une couche par personne (J13)
- [ ] D-07 · Schémas (J13, P1)
- [ ] D-05 / D-03 · Répétition chronométrée + vidéo de secours (J14)
- [ ] D-09 · Slides (J15)
- [ ] D-10 / D-11 · Questions du jury + répétition de l'oral (J15)

## Coupé dans le plan 45 h

Mise à niveau K8s (M-01), Kyverno avancé (K-12), Cosign (C-08, C-09), ArgoCD (C-10), Falcosidekick + UI (R-07), Discord/Slack (R-08), rapport Trivy en artefact (C-06), docs séparées par couche (C-07, K-13, R-09). Voir [docs/planning.md](../docs/planning.md#ce-qui-est-coupé).
