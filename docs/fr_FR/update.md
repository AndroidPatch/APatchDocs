# Mise à jour

[[toc]]

::: warning NOTE DE MISE À JOUR (DE LA SUPERKEY À LA SIGNATURE DU GESTIONNAIRE)
À partir des nouvelles versions, APatch n'impose plus l'authentification par SuperKey et vérifie à la place la **signature du gestionnaire**.

Si vous mettez à jour depuis une version basée sur la SuperKey vers une version avec vérification de signature, vous **devez** d'abord mettre à jour via le [build de transition](https://github.com/bmax121/APatch/actions/runs/24625900590) (connexion à GitHub requise ; si l'artefact CI a expiré, consultez les [Releases d'APatch](https://github.com/bmax121/APatch/releases) pour les instructions de transition) avant de passer à la dernière version, ou reflasher une image `boot.img` d'origine fraîchement patchée. Ignorer cette étape peut provoquer un bootloop ou une perte de l'accès root.
:::

## Mise à jour d'APatch classique

::: info Information
Vous pouvez mettre à jour directement depuis l'application.
:::

1. Téléchargez la dernière version du gestionnaire d'APatch

> Veuillez rentrer votre SuperKey si demandé.

2. Appuyez sur le bouton dans le coin supérieur droit ![Patch Button](/PButton.png)

3. Sélectionnez `Patcher et installer`

## Mise à jour OTA avec conservation d'APatch

::: tip Astuce
Le processus de mise à jour OTA d'APatch fonctionne de la même manière que celui de Magisk.
:::

1. Téléchargez et commencez l'installation de la mise à jour OTA avec le logiciel de votre ROM.

2. Après que l'installation OTA soit complétée (quand il vous sera demandé de redémarrer), ouvrez le gestionnaire d'APatch et appuyez sur le bouton dans le coin supérieur droit ![Patch Button](/PButton.png)

3. Sélectionnez `Installer à l'emplacement inactif (Après OTA)`

::: warning Attention
La fonctionnalité de mise à jour OTA est actuellement instable et peut causer des problèmes. Si un problème se produit, [allez sur le dépôt GitHub d'APatch pour soumettre un problème](https://github.com/bmax121/APatch/issues/new/choose).
:::

::: info FAITES ATTENTION
Si vous utilisez MIUI ou Xiaomi HyperOS, prenez garde aux points suivants:

À la différence de Magisk ou KernelSU, APatch ne sauvegarde pas la `boot.img` d'origine quand il patche. Si vous n'avez pas restauré manuellement la `boot.img` d'origine avant une mise à jour du système, la vérification va échouer, et vous serez forcé d'utiliser une ROM complète afin de finaliser le processus de mise à jour.

Si vous utilisez MIUI ou Xiaomi HyperOS (en particulier l'édition Dev), nous vous recommandons de restaurer la `boot.img` manuellement avant une mise à jour du système.
:::

## Divers {#miscellaneous}

Le contenu qui a été décrit dans ce document est basé sur la dernière version du gestionnaire d'APatch. Si vous ne pouvez pas trouver les boutons mentionnés dans ce document, ![Patch Button](/PButton.png) cela signifie que votre version du gestionnaire d'APatch est trop vieille.

::: warning Attention
Les versions plus anciennes ne sont plus prises en charge et peuvent compromettre la SuperKey.
:::

Dans quelques mises à jour majeures, de nouvelles versions de KernelPatch ne seront peut-être pas compatibles avec les anciennes versions, **ce qui causera une perte des droits root** après la mise à jour. Si une incompatibilité pareille se produit, elle sera indiquée dans les notes de mises à jour. Si ça se produit, nous vous recommandons de refaire les étapes d'installation en utilisant la `boot.img` d'origine.

**Il y a un nombre extrêmement réduit de cas où le changement d'emplacement OTA ne fonctionne pas**. L'échantillon est trop réduit pour déterminer la cause exacte du problème. Si cela arrive, réinstallez l'application manuellement. Additionnellement, et si vous le souhaitez, vous pouvez signaler le problème et publier des logs sur la page [Problèmes](https://github.com/bmax121/APatch/issues/new/choose) de GitHub.
