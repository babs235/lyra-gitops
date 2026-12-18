# Projet final — chaîne GitOps de LYRA COMMERCE

## Architecture et choix

Checkout est déployé avec **Argo CD et Kustomize**. Kustomize convient ici, car les environnements partagent les mêmes manifestes et ne changent que le nombre de réplicas. Argo CD surveille Git et réconcilie le cluster ; l’ApplicationSet génère une Application par overlay. Les environnements utilisent des namespaces distincts (`checkout-dev`, `checkout-staging`, `checkout-prod`) pour éviter que des ressources de même nom se remplacent.

Le dépôt contient aussi deux démonstrations complémentaires pour catalogue : Flux gère les manifestes plats du TP3 ; un chart Helm est déployé séparément par Argo CD dans `catalogue-helm`. Flux et Argo CD ne gèrent donc jamais les mêmes ressources. Le chart Helm est pertinent pour catalogue, car ses valeurs (réplicas et demandes de ressources) se règlent par fichier d’environnement.

## Structure du dépôt

```text
apps/checkout/
  raw/                     # manifestes bruts du TP1
  base/                    # ressources Kustomize partagées
  overlays/{dev,staging,prod}/
apps/catalogue/
  deployment.yaml          # ressources suivies par Flux
  service.yaml
  chart/                   # chart Helm pour la démonstration
argocd/
  applications/            # Applications checkout et catalogue Helm
  app-of-apps/             # ApplicationSet multi-environnements
  notifications/           # configuration des alertes
flux/                      # GitRepository et Kustomization Flux
```

Les manifestes versionnés ne contiennent ni mot de passe, ni jeton, ni clé. Le dépôt GitHub est public ; les URLs du dépôt sont donc en HTTPS.

## Preuves de réconciliation

- **Argo CD / Kustomize** : `checkout-dev` est `Synced/Healthy` à 1/1, `checkout-staging` à 2/2 et `checkout-prod` à 4/4. Les trois Applications sont générées par l’ApplicationSet et déployées dans leurs namespaces dédiés.
- **Flux** : la source `lyra-gitops` et la Kustomization `catalogue` sont `READY=True`. Le Deployment `catalogue` est à 2/2.
- **Helm / Argo CD** : `catalogue-helm` est `Synced/Healthy` à 4/4 dans le namespace séparé `catalogue-helm`. `helm lint` réussit ; les rendus dev et prod produisent respectivement 1 et 4 réplicas.
- Une Application historique `checkout` du TP1/TP4 reste aussi dans `default`, sur l’overlay prod, à 4/4. Elle est distincte des trois namespaces de l’ApplicationSet.

## Incident et rollback vérifiés

Le commit `a530cb8` a introduit le tag inexistant `nginxdemos/hello:v9-ne-existe-pas` dans staging. Argo CD a correctement synchronisé ce qui était dans Git, mais le nouveau pod a affiché `ErrImagePull` puis `ImagePullBackOff` : un état `Synced` ne garantit pas que l’application soit `Healthy`.

Le commit de revert `80eec18` a restauré l’image valide. Argo CD est revenu à `Synced/Healthy` et staging à 2/2. Le commit `344aa7a` a ensuite promu checkout vers l’overlay prod ; le Deployment de production est à 4/4. L’historique conserve le changement fautif et son annulation.

## Observabilité — test de notification

Le déclencheur `on-health-degraded` a été testé en rendant temporairement l’image de `checkout-dev` invalide. L’Application est passée à `Degraded` et le contrôleur a envoyé l’alerte au webhook interne du labo. Le tag fautif et le réglage temporaire du délai ont ensuite été annulés par des commits de revert ; dev est revenu à `Healthy`.

Le guide propose le destinataire `console`, mais la version du contrôleur installée ne le prend pas en charge. La configuration utilise donc un webhook vers le service HTTPBin du cluster : la notification reste à l’intérieur du labo et ne requiert aucun secret.

## Synthèse personnelle — brouillon à personnaliser

Ce travail m’a montré la différence entre un déploiement push et GitOps en mode pull. Avec le push, un pipeline applique un changement au cluster ; si quelqu’un modifie ensuite le cluster directement, le dépôt ne reflète pas forcément la réalité. Avec le pull, Git décrit l’état souhaité et un contrôleur le compare en continu à l’état réel. Le statut de synchronisation et l’état de santé répondent à deux questions différentes : lors de l’erreur d’image, Argo CD avait synchronisé le manifeste fautif, mais le pod ne pouvait pas démarrer.

Kustomize m’a permis de partager une base et de ne faire varier que les paramètres propres à dev, staging et prod. J’ai aussi constaté qu’une ApplicationSet peut générer les Applications de chaque environnement, et que les namespaces les isolent. Flux sépare la récupération de la source Git de l’application des manifestes, tandis qu’Argo CD regroupe ces fonctions dans ses Applications. Dans les deux cas, un seul contrôleur doit gérer une ressource donnée.

Enfin, le rollback par `git revert` corrige l’état sans effacer l’historique : le changement fautif, le diagnostic et la réparation restent consultables. Dans une organisation réelle, j’ajouterais des revues de Pull Request et des images épinglées par version ou digest. Je ne mettrais jamais de secret dans Git ; je le fournirais avec un gestionnaire de secrets adapté.
