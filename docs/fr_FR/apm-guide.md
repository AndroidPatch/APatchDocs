# Guide de développement pour AndroidPatch Module {#introduction}

APatch fournit un mécanisme modulaire (AndroidPatch Module) pour modifier une partition du système tout en préservant son intégrité. Ce mécanisme est souvent connu comme `systemless` (littéralement sans-système).

L'implémentation des modules d'APatch a été copiée et modifiée de [KernelSU](https://github.com/tiann/KernelSU).

Le code modifié peut être trouvé ici:

KernelSU: [https://github.com/tiann/KernelSU/tree/main/userspace/ksud](https://github.com/tiann/KernelSU/tree/main/userspace/ksud)  
APatch: [https://github.com/bmax121/APatch/tree/main/apd](https://github.com/bmax121/APatch/tree/main/apd)  

La documentation suivante a été copiée et modifiée de la documentation de KernelSU, et la plupart de son contenu reste inchangé. Les principaux points à noter sont les suivants :

1. Emplacement de fichier
2. Variables d'environnement
3. Prise en charge de SELinux, APatch utilise directement `magiskpolicy`

L'exécution du mécanisme des modules d'APatch est quasiment la même que celle de Magisk. Si vous êtes familier avec le développement de modules Magisk, le développement des modules d'APatch sera très similaire. Vous pouvez sauter la présentation des modules ci-dessous, et lire simplement ce qui a changé.

::: warning NOTE DE MISE À JOUR
À partir de la nouvelle version, APatch ne force plus l'authentification par la SuperKey. À la place, il vérifie la **signature du gestionnaire**.

Si vous vous mettez à jour depuis une version basée sur SuperKey, vous **devez** d'abord mettre à jour vers [ce build de transition](https://github.com/bmax121/APatch/actions/runs/24625900590) (connexion à GitHub requise ; si expiré, consultez les [Releases d'APatch](https://github.com/bmax121/APatch/releases) et le [guide de mise à jour](/fr_FR/update)) avant de mettre à jour vers la dernière version. Ne pas le faire peut résulter en un redémarrage en boucle ou une perte de l'accès root.
:::

[[toc]]

## BusyBox

APatch embarque un binaire de BusyBox complet en fonctionnalités (avec support complet de SELinux). L'exécutable est situé à `/data/adb/ap/bin/busybox`.
Le BusyBox d'APatch supporte le "Mode autonome du Shell ASH" activable à l'exécution (runtime toggle-able).
Ce que ce Mode Autonome veut dire, c'est que quand vous exécutez le shell de `ash` , chaque commande sans exception utilisera l'applet de BusyBox, qu'importe ce qui est défini dans `PATH`.

Par exemple, des commandes comme `ls`, `rm`, `chmod` **n'utiliseront PAS** ce qui se trouve dans `PATH` (pour le cas d'Android ce sera par défaut `/system/bin/ls`, `/system/bin/rm` et `/system/bin/chmod` respectivement), mais elles vont directement appeler les applets internes de BusyBox.
Ce qui assure que le script s'exécute toujours dans un environnement prévisible avec la suite de commande complète, qu'importe la version d'Android sur laquelle il tourne.
Pour forcer une commande à ne pas utiliser BusyBox, vous devrez l'appeler par son chemin complet.

Tous les scripts shell sans exception s'exécutant dans le contexte d'APatch seront exécutés par le shell `ash` de BusyBox avec le Mode Autonome activé. Ce qui importera pour les développeurs tiers, c'est que ça inclura tous les scripts d'installation et de démarrage.

Pour celles et ceux qui veulent utiliser ce Mode Autonome en dehors d'APatch, il y a 2 moyens de l'activer:

1. Définir la variable d'environnement `ASH_STANDALONE` à `1`.<br>Exemple : `ASH_STANDALONE=1 /data/adb/ap/bin/busybox sh <script>`
2. Activer avec les arguments de la ligne de commande :`/data/adb/ap/bin/busybox sh -o standalone <script>`

Pour s'assurer que toutes les sessions suivantes de `sh` soient aussi exécutées en Mode Autonome, la 1ère méthode est préconisée (et c'est celle qu'APatch et son gestionnaire utilisent en interne) car les variables d'environnements sont héritées par les processus enfants (child process).

::: tip DIFFÉRENCES PAR RAPPORT À KERNELSU
L'emplacement de BusyBox a été changé de `/data/adb/ksu/bin/busybox` à `/data/adb/ap/bin/busybox`.
:::

::: tip DIFFÉRENCES PAR RAPPORT À MAGISK
Le BusyBox d'APatch utilise désormais le fichier binaire compilé directement depuis le projet Magisk. **Merci Magisk!** Par conséquent, vous n'avez pas à vous soucier des problèmes de compatibilités des scripts entre Magisk et APatch, puisqu'ils sont exactement pareils !
:::

## Modules APatch {#APatch-modules}

Un module d'APatch est un dossier placé dans `/data/adb/modules` avec la structure suivante :

```txt
/data/adb/modules
├── .
├── .
|
├── $MODID                  <--- Le dossier est nommé après l'ID du module
│   │
│   │      *** Identité du Module ***
│   │
│   ├── module.prop         <--- Ce fichier stocke les métadonnées du module
│   │
│   │      *** Contenu du module ***
│   │
│   ├── system              <--- Ce dossier sera monté si skip_mount n'existe pas
│   │   ├── ...
│   │   ├── ...
│   │   └── ...
│   │
│   │      *** Indicateurs de statut ***
│   │
│   ├── skip_mount          <--- S'il existe, le dossier `/system` du module ne sera pas monté
│   ├── disable             <--- S'il existe, le module sera désactivé
│   ├── remove              <--- S'il existe, le module sera supprimé au prochain redémarrage
│   │
│   │      *** Fichiers optionnels ***
│   │
│   ├── post-fs-data.sh     <--- Ce script sera exécuté dans post-fs-data
│   ├── post-mount.sh       <--- Ce script sera exécuté dans post-mount
│   ├── service.sh          <--- Ce script sera exécuté dans late_start service
│   ├── boot-completed.sh   <--- Ce script sera exécuté à boot completed
|   ├── uninstall.sh        <--- Ce script sera exécuté quand APatch supprimera votre module
|   ├── action.sh           <--- Ce script sera exécuté quand l'utilisateur appuiera sur le bouton Action dans le gestionnaire d'APatch
│   ├── system.prop         <--- Les propriétés indiquées dans ce fichier seront chargés comme des propriétés du système par resetprop
│   ├── sepolicy.rule       <--- Des règles sepolicy personnalisées
│   │
│   │      *** Sont générés automatiquement, NE LES CRÉEZ/MODIFIEZ PAS ***
│   │
│   ├── vendor              <--- Un lien symbolique vers $MODID/system/vendor
│   ├── product             <--- Un lien symbolique vers $MODID/system/product
│   ├── system_ext          <--- Un lien symbolique vers $MODID/system/system_ext
│   │
│   │      *** Tout fichier(s)/dossier(s) supplémentaire(s) sont autorisé(s) ***
│   │
│   ├── ...
│   └── ...
|
├── autre_module
│   ├── .
│   └── .
├── .
├── .
```

::: tip DIFFÉRENCES PAR RAPPORT À MAGISK
APatch n'a pas Zygisk d'inclus, donc il n'y a pas de contenu qui y est relié dans le module.
Cependant, vous pouvez suivre [Prise en charge de Zygisk ?](/fr_FR/faq#zygisk-support) pour prendre en charge les modules utilisant Zygisk. Dans ce cas, le contenu du module Zygisk est le même que dans Magisk.
:::

### module.prop

`module.prop` est un fichier de configuration pour module. Sur APatch, si un module ne contient pas ce fichier, il ne sera pas reconnu en tant que tel. Le format du fichier est comme suit :

```txt
id=<string>
name=<string>
version=<string>
versionCode=<int>
author=<string>
description=<string>
```

- L'`id` doit correspondre à cette expression régulière: `^[a-zA-Z][a-zA-Z0-9._-]+$`<br>
  Exemples : ✓ `a_module`, ✓ `a.module`, ✓ `module-101`, ✗ `a module`, ✗ `1_module`, ✗ `-a-module`<br>
  Il s'agit de **l'identifiant unique** de votre module. Vous ne devriez pas le changer une fois que vous l'avez rendu public.
- `versionCode` doit être un **entier**. C'est utilisé pour comparer les versions.
- Les autres n'ayant pas été mentionnés plus haut sont des chaînes de caractères d'une **seule ligne**.
- Assurez-vous d'utiliser le type de saut de ligne `UNIX (LF)` et non pas celui de `Windows (CR+LF)` ou de `Macintosh (CR)`.

### Scripts Shell {#shell-scripts}

Les différences entre `post-fs-data.sh`, `post-mount.sh`, `service.sh` et `boot-completed.sh` sont décrites dans [Scripts de démarrage](#boot-scripts). Pour la plupart des développeurs de modules, `service.sh` sera suffisant si vous avez juste besoin d'un script de démarrage, si vous avez besoin d'exécuter un script après boot-completed, veuillez utiliser `boot-completed.sh`. Si vous avez besoin de faire un truc après avoir monté OverlayFS, veuillez utiliser `post-mount.sh`

Dans tous les scripts de votre module, veuillez utiliser `MODDIR=${0%/*}` afin d'obtenir le chemin du répertoire racine de votre module; **N'inscrivez pas** dans le marbre les chemins dans vos scripts.

::: tip DIFFÉRENCES PAR RAPPORT À MAGISK ET KERNELSU
Vous pouvez savoir si le script est en train de tourner grâce à la variable d'environnement `APATCH`. S'il est exécuté dans APatch, cette valeur sera définie à `true`.
:::

### Le répertoire `system`  {#system-directories}

Le contenu de ce répertoire sera superposé par dessus la partition du système `/system` avec OverlayFS après que le système ait démarré. 
Ce qui signifie que :

1. Les fichiers possédant le même nom que ceux du répertoire correspondant dans system seront écrasés par les fichiers dans ce dossier.
2. Les dossiers possédant le même nom que ceux du répertoire correspondant dans system seront fusionnés avec les dossiers de ce répertoire.

Si vous voulez supprimer un fichier dans le dossier système d'origine, vous avez besoin de créer un fichier avec le même nom que le fichier/dossier dans le répertoire du module en utilisant `mknod filename c 0 0`. De cette façon, le système OverlayFS va "faire disparaître" (whiteout) ce fichier comme s'il a été supprimé (la partition /system n'est en fait pas changée).

Vous pouvez également définir une variable `REMOVE` contenant une liste de répertoires dans `customize.sh` pour exécuter des opérations de retirement, et APatch exécutera automatiquement `mknod <TARGET> c 0 0` dans les répertoires correspondant du module. Par exemple:

```sh
REMOVE="
/system/app/YouTube
/system/app/Bloatware
"
```

La liste ci-dessus exécute : `mknod $MODPATH/system/app/YouTube c 0 0` et `mknod $MODPATH/system/app/Bloatware c 0 0`, `/system/app/YouTube` et `/system/app/Bloatware` ils seront retirés après que le module prenne effet.

Si vous souhaitez remplacer un répertoire dans le système, vous devez créer un répertoire avec le même chemin dans le dossier du module, et définir l'attribut `setfattr -n trusted.overlay.opaque -v y <TARGET>` pour ce dossier. De cette manière, le système OverlayFS remplacera automatiquement le répertoire dans le système (sans changer la partition /system).

Vous pouvez déclarer une variable nommée `REPLACE` dans votre fichier `customize.sh`, qui inclut une liste de répertoires à remplacer, et APatch va effectuer les opérations correspondantes dans le dossier de votre module. Par exemple :

```sh
REPLACE="
/system/app/YouTube
/system/app/Bloatware
"
```

Cette liste créera automatiquement les dossiers `$MODPATH/system/app/YouTube` et `$MODPATH/system/app/Bloatware`, puis va exécuter `setfattr -n trusted.overlay.opaque -v y $MODPATH/system/app/YouTube` et `setfattr -n trusted.overlay.opaque -v y $MODPATH/system/app/Bloatware`. Après que le module prenne effet, `/system/app/YouTube` et `/system/app/Bloatware` seront remplacés par des répertoires vides.

::: tip DIFFÉRENCES PAR RAPPORT À MAGISK
Le mécanisme systemless d'APatch est implémenté par l'OverlayFS du noyau, alors que Magisk utilise actuellement magic mount (bind mount). Ces 2 méthodes d'implémentation ont des distinctions importantes, mais l'objectif final reste le même : modifier les fichiers dans `/system` sans vraiment changer la partition `/system`. 
:::

Si vous êtes intéressé par OverlayFS, il est conseillé de lire la [documentation sur OverlayFS](https://docs.kernel.org/filesystems/overlayfs.html) du noyau Linux.

### system.prop

Ce fichier suit le même format que `build.prop`. Chaque ligne comprenant une paire `[clé]=[valeur]`.

### sepolicy.rule

Si votre module nécessite des correctifs supplémentaires pour sepolicy, veuillez ajouter des règles dans ce fichier. Chaque ligne sera traitée comme une déclaration de politique.

## Programme d'installation du module {#module-installer}

Le paquet d'installation d'un module APatch est un fichier ZIP pouvant être flashé avec le gestionnaire d'APatch, et son format est comme suit :

```txt
module.zip
│
├── customize.sh                       <--- (En option, plus de détails après)
│                                           Ce script sera chargé par update-binary
├── ...
├── ...  /* Restant des fichiers du module */
│
```

::: warning Attention
Il n'est **PAS** possible d'installer un module APatch dans un environnement de récupération tiers !
:::

### Personnalisation {#customizing-installation}

Si vous avez besoin de personnaliser le processus d'installation du module, vous pouvez, optionnellement, créer un script dans son dossier d'installation : `customize.sh`. Ce script sera **chargé** (et pas exécuté) par le script d'installation du module après l'extraction de tous les fichiers et l'application des règles de secontext. C'est très utile si votre module a besoin de s'adapter en fonction de l'ABI de l'appareil, ou si vous devez définir des permissions/secontext pour quelques-uns de ses fichiers.

Si vous souhaitez personnaliser entièrement le processus d'installation, déclarez `SKIPUNZIP=1` dans `customize.sh` pour passer toutes les étapes d'installation prédéfinies. Ce faisant, votre `customize.sh` sera chargé d'installer tout tout seul.

Le script `customize.sh` tourne dans le shell `ash` du BusyBox d'APatch avec le Mode Autonome activé. Les variables et fonctions disponibles sont indiquées ci-dessous :

#### Variables {#variables}

- `KERNELPATCH` (booléen): Sert à indiquer que ce script s'exécute dans l'environnement d'APatch, la valeur de cette variable sera toujours définie à `true`.
- `KERNEL_VERSION` (héxa): C'est le numéro de version du noyau, hérité de KernelPatch (p.e. `50a01` signifie 5.10.1).
- `KERNELPATCH_VERSION` (héxa): Hérité de KernelPatch, la version de celui-ci (p.e. `a05` signifie 0.10.5).
- `SUPERKEY` (string): Utilisée pour appeler kpatch ou supercall, héritée de KernelPatch.

- `APATCH` (booléen): Indique que ce script s'exécute dans l'environnement d'APatch, la valeur de cette variable sera toujours définie à `true`.
- `APATCH_VER_CODE` (int): Numéro de version actuel d'APatch (p.e. `10672`).
- `APATCH_VER` (string): Le nom de la version actuelle d'APatch (p.e. `10672`).

- `BOOTMODE` (booléen): Sur APatch, cette valeur sera toujours définie à `true`.
- `MODPATH` (chemin): Répertoire ou est installé le module.
- `TMPDIR` (chemin): Un dossier ou des fichiers temporaires peuvent être stockés.
- `ZIPFILE` (chemin): Paquet d'installation du module courant.
- `ARCH` (string): L'architecture du processeur de l'appareil, uniquement pour `arm64`.
- `IS64BIT` (booléen): Cet appareil est-il en 64 bits ?
- `API` (int): Version actuelle de l'Android API sur l'appareil (p.e. `23` sur Android 6.0).

::: warning Attention
Sur APatch, `MAGISK_VER_CODE` sera toujours `27000`, et `MAGISK_VER` sera toujours `v27.0`.
:::

#### Fonctions {#functions}

```txt
ui_print <msg>
    affiche <msg> sur la console
    Puisque 'echo' n'affiche pas dans les consoles des environnements de récupération tiers, évitez son utilisation.

abort <msg>
    affiche le message <msg> d'erreur sur la console et termine l'installation
    Puisque 'exit' va passer les étapes de nettoyage après l'installation, évitez de l'utiliser.

set_perm <target> <owner> <group> <permission> [context]
    si [context] n'est pas défini, la valeur par défaut sera "u:object_r:system_file:s0"
    cette fonction est une compilation des commandes suivantes:
       chown owner.group target
       chmod permission target
       chcon context target

set_perm_recursive <directory> <owner> <group> <dirpermission> <filepermission> [context]
    si [context] n'est pas défini, la valeur par défaut sera "u:object_r:system_file:s0"
    pour tous les fichiers dans <directory>, elle appellera:
       set_perm file owner group filepermission context
    pour tous les répertoires dans <directory> (y compris lui-même), elle appellera:
       set_perm dir owner group dirpermission context
```

## Scripts de démarrage {#boot-scripts}

Sur APatch, les scripts sont répartis en 2 types, en fonction de la phase où ils sont exécutés : la phase post-fs-data et la phase late_start service.

- Le mode post-fs-data

  - Cette étape BLOQUERA le démarrage. Le processus de démarrage est interrompu avant l'exécution ou après 10 secondes.
  - Les scripts s'exécuteront avant le montage des modules. Cela permet aux développeurs de modules d'ajuster leur environnement avant qu'ils soient montés.
  - Cette étape précède Zygote, qui représente quasiment tout Android.
  - **ATTENTION :** L'utilisation de `setprop` va complètement bloquer le processus de démarrage ! Veuillez plutôt utiliser `resetprop -n <prop_name> <prop_value>`.
  - **Lancez des scripts dans cette phase uniquement si vous en avez l'utilité**.

- Le mode late_start service 

  - Cette étape ne BLOQUE PAS le démarrage. Votre script se lance en parallèle avec le reste des processus de démarrage.
  - **C'est l'étape recommandée pour la plupart des scripts de démarrage**.

Sur APatch, les scripts de démarrage sont répartis en 2 catégories en fonction de leur emplacement : Les scripts Généraux et les Scripts de Modules.

- Scripts généraux
  - Situés dans `/data/adb/post-fs-data.d`, `/data/adb/service.d`, `/data/adb/post-mount.d` ou `/data/adb/boot-completed.d`.
  - Exécutés uniquement s'ils ont les droits d'exécution (`chmod +x script.sh`).
  - Les scripts dans `post-fs-data.d` se lancent dans le mode post-fs-data, et les scripts dans `service.d` s'exécutent dans le mode late_start service.
  - Les modules ne devraient **PAS** ajouter des scripts généraux au cours de leur installation.

- Scripts du module
  - Situés dans le dossier du module.
  - Exécutés uniquement si le module est activé.
  - `post-fs-data.sh` s'exécute dans le mode post-fs-data, `post-mount.sh` se lance dans le mode post-mount, et `service.sh` s'exécutent dans le mode late_start service, et `boot-completed` s'exécute dans le mode service après que le démarrage d'Android soit complété.

Tous les scripts de modules se lancent dans le shell du BusyBox d'APatch `ash` avec le Mode Autonome activé.

## Prise en charge des modules Lua {#lua-modules}

APatch supporte l'écriture de la logique des modules avec des scripts Lua. Un module Lua doit être appelé **`$MODID.lua`** (ID du module + `.lua`) et placé dans le répertoire racine du module:

```
/data/adb/modules/$MODID/$MODID.lua
```

Le fichier Lua doit retourner une table contenant les fonctions qui implémentent le cycle de vie du module. Exemple :

```lua
local M = {}

function M.version() -- version du module (conseillé)
    return 1
end

function M.post_fs_data(superkey)
    info("post_fs_data appelé")
end

function M.post_mount(superkey)
    info("post_mount appelé")
    if superkey == "kernelsu" then
        mount_source = "KSU"
    else
        mount_source = "APatch"
    end
    local libmagisk_mount = require("libmagic_mount")
    libmagisk_mount.magic_mount(mount_source)
end

function M.service(superkey)
    info("service appelé")
end

function M.action()
    info("action appelée")
    print("La fonction Action.")
    os.execute("sleep 2")
end

return M
```

### Étapes du cycle de vie {#lua-lifecycle}

| Fonction | Étape | Description |
|---|---|---|
| `post_fs_data(superkey)` | post-fs-data | S'exécute dans la phase post-fs-data, bloquant le démarrage, avant le montage des modules |
| `post_mount(superkey)` | post-mount | Se lance après le montage d'OverlayFS |
| `service(superkey)` | late_start service | Se lance dans la phase service, qui ne bloque pas le démarrage |
| `action()` | action | S'exécute quand l'utilisateur appuie sur le bouton Action dans APatch Manager |

Le paramètre `superkey` est `"kernelsu"` quand on veut activer le mode de compatibilité avec KernelSU ; sinon elle contient la SuperKey d'APatch.

### Fonctions globales intégrées {#lua-globals}

Les fonctions globales suivantes sont injectées dans tous les modules Lua à l'exécution:

| Fonction | Description |
|---|---|
| `info(msg)` | Enregistre un message dans le journal au niveau INFO |
| `warn(msg)` | Enregistre un message dans le journal au niveau WARN |
| `install_module(zip)` | Installe un module avec le chemin du zip renseigné |
| `setConfig(filename, content)` | Sauvegarde du texte à `/data/adb/config/<filename>` |
| `getConfig(filename)` | Lit du texte à `/data/adb/config/<filename>`; retourne une chaîne de caractère vide si le fichier n'existe pas |

### Prise en charge des bibliothèques natives {#lua-native}

Les bibliothèques natives `.so` placées dans le dossier du module peuvent être chargées avec `require()`. Le dossier du module est automatiquement ajouté au début du `package.cpath` de Lua, ce qui fait qu'une bibliothèque comme `libmagic_mount.so` peut être chargée comme ceci :

```lua
local lib = require("libmagic_mount")
```
