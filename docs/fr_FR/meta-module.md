# Métamodules

Les métamodules sont une fonctionnalité révolutionnaire de KernelSU qui décharge les fonctions systèmes essentielles de son coeur vers des modules enfichables (pluggables). Ce virement en matière d'architecture maintient la stabilité et la sécurité de KernelSU tout en offrant un meilleur potentiel d'innovation pour l'écosystème des modules.

APatch a également adopté ce mécanisme de métamodules par la suite, en découplant la logique intégrée de montage des partitions de son démon principal (`apd`) vers des métamodules autonomes, tout en maintenant la compatibilité avec les métamodules conçus pour KernelSU. Par conséquent, dans les versions récentes d'APatch, si vous utilisez des modules APM classiques qui modifient `/system` ou d'autres fichiers de partition, vous **devez d'abord choisir et installer un métamodule** (tel qu'une implémentation OverlayFS, Magic Mount ou Hybrid Mount listée ci-dessous ; un seul métamodule peut être actif à la fois), sinon le montage des fichiers des modules ne prendra pas effet.

::: warning Note :
Après l'installation du métamodule, vous devrez redémarrer pour installer d'autres modules.
:::

Le tableau ci-dessous contient les métamodules actuellement disponibles :

|Métamodules disponibles|
|--|
|[OverlayFS](https://github.com/KernelSU-Modules-Repo/meta-overlayfs)|
|[Mountify](https://github.com/backslashxx/mountify)|
|[Magic Mount](https://github.com/7a72/meta-magic_mount)|
|[Magic Mount RS](https://github.com/Tools-cx-app/meta-magic_mount)|
|[Hybrid Mount](https://github.com/YuzakiKokuban/meta-hybrid_mount)|
