# Récupération en cas de redémarrage en boucle

[[toc]]

---

APatch a un mécanisme de récupération en cas de redémarrage en boucle (bootloop) qui peut vous aider à désactiver tous les modules et redémarrer l'appareil si un module malveillant est flashé et que l'appareil n'arrive plus à démarrer.

::: warning Attention
Ceci peut seulement vous aider **quand l'appareil ne peut pas démarrer à cause de modules malveillants ou en conflit**. Cependant, ce guide **ne pourra pas vous aider avec des problèmes comme la réinitialisation d'usine ou les pertes de données !**
:::

## Mécanismes intégrés

- Appuyez sur le bouton Volume Bas

Après **avoir maintenu le bouton d'alimentation jusqu'à ce que l'écran s'allume, appuyez en continu jusqu'à ce que le premier écran s'affiche**. De cette façon, le mode sans échec intégré dans APatch sera activé et tous les modules seront désactivés.

::: info Information
APatch a un large éventail de détection pour les boutons de volume. Même si la phase `post-fs` a été exécutée, APatch va annuler tous les changements effectués durant cette phase si un signal en provenance du Mode Sans Échec est détecté.

En d'autres termes, la vérification s'opèrera avant `sys.boot_completed=1`.
:::

- Entrer dans le Mode Sans Échec

Certaines ROMs, telles que MIUI ou Xiaomi HyperOS, peuvent activer le Mode Sans Échec dans leur environnement de récupération. Redémarrer dans l'environnement de récupération et entrer dans le Mode Sans Échec fourni avec la ROM activera également le Mode Sans Échec d'APatch.

---

::: tip Astuce
Après l'entrée dans le Mode Sans Échec, tous les modules sur la page du système d'APatch seront désactivés. Toutefois, vous pouvez effectuer l'opération "Désinstaller" pour supprimer tout module causant problème.
:::

## Quelques soucis

### Même après être entré dans le Mode Sans Échec, le système plante.

Cela peut arriver à cause d'échecs pour inverser les changements de la phase `post-fs`, ce qui peut provoquer des plantages. Un redémarrage forcé devrait régler le problème.


### Je ne peux pas voir le gestionnaire d'APatch après l'activation du Mode Sans Échec depuis l'environnement de récupération.
Vous êtes peut-être entré dans le Mode Sans Échec d'Android.

Quand vous y entrez, il y a une règle importante : toutes les applications ne faisant pas partie du système seront désactivées par Android. Le gestionnaire d'APatch n'étant pas considéré comme une application du système, cette règle va entraîner la désactivation de celui-ci.

Ce comportement est normal, et il montre que le Mode Sans Échec d'Android et d'APatch fonctionnent correctement. Du moment qu'APatch n'a pas été installé comme une application du système, tout ce que vous auriez à faire est de redémarrer votre appareil, Android quittera le Mode Sans Échec avec le gestionnaire d'APatch restauré. Par contre, APatch ne quittera pas le Mode Sans Échec automatiquement. Dans ce cas-là, vous pouvez désactiver les APMs problématiques.
