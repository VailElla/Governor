<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

<p align="center">
<img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor icon">
</p>

<h1 align="center">Governor</h1>

<p align="center">
Outil de barre de menu qui passe automatiquement les modes d’alimentation de macOS en fonction du temps d’inactivité de l’utilisateur et de la consommation moyenne de la CPU sur les 15 dernières secondes.
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> Les paquets v0.2.3 construits par `script/package_test_release.sh` sont marqués `UNNOTARIZED`. Vérifiez la source et le SHA-256 de chaque téléchargement avant de les installer manuellement. Ces constructions utilisent des signatures ad hoc et manquent à la fois de signature Developer ID et de notarisation Apple. Gatekeeper bloque le premier démarrage. Apple exige la notarisation pour les applications ayant un LaunchDaemon `SMAppService` ; par conséquent, ces constructions ne peuvent pas enregistrer un Helper racine persistant. La construction 7 demande l’autorisation de l’administrateur la première fois que vous activez le changement automatique dans chaque processus Governor. L’autorisation expire lorsque vous quittez, et aucune entrée n’apparaît dans Login Items.

## Fonctionnalités

- Sélectionne automatiquement les modes disponibles entre Faible consommation, Automatique et Haute consommation.
- Utilise la consommation CPU moyenne sur les 15 dernières secondes comme base de charge, sans utiliser des valeurs instantanées.
- Entre en mode Faible consommation lorsque l’utilisateur est resté inactif pendant longtemps et que la charge est faible ; réévalue immédiatement après reprise des opérations.
- Retourne automatiquement à Automatique lorsque Haute consommation n’est pas disponible, sans deviner les capacités en se basant sur le nom du modèle.
- Vous pouvez choisir de sauvegarder la luminosité d’écran intégrée avant d’entrer en mode Faible consommation, et elle reprendra après la sortie après un délai d’attente défini.
- Les états actif et inactif utilisent des intervalles de détection distincts, avec les secondes comme unité par défaut ; pour les états actif, vous pouvez choisir les millisecondes, les secondes ou les minutes, tandis que pour les états inactif, vous pouvez choisir les millisecondes ou les secondes.
- Dans la fenêtre des paramètres, vous pouvez choisir `English` ou `中文`. English est par défaut lors du premier démarrage ; si la langue préférée du système est détectée comme chinois, chinois est par défaut lors du premier démarrage. Cette configuration est sauvegardée après sélection manuelle et ne sera pas supplantée par les modifications ultérieures de langue système.
- Dans la fenêtre des paramètres, vous pouvez restaurer instantanément les valeurs par défaut des règles et des options sans modifier l’état actuel du commutateur d’automatisation.
- Lorsque le système détecte que l’utilisateur modifie manuellement le mode dans les paramètres du système ou dans d’autres logiciels, vous pouvez choisir dans les paramètres si vous souhaitez suspendre le contrôle automatique.
- Lorsque l’automatisation est désactivée ou lorsque vous quittez normalement, le mode précédant la prise en charge est restauré dès que les conditions de sécurité sont remplies.
- La version d’installation manuelle gratuite demande l’autorisation de l’administrateur une fois pour chaque processus Governor lorsque le basculement automatique est activé pour la première fois ; après autorisation réussie, l’entrée du mot de passe n’est pas nécessaire pour le basculement automatique pendant cette exécution, et elle devient invalide après la désactivation du Governor.
- La libération notariée enregistre le Helper racine intégré via `SMAppService` lors de la première activation ; après que l’administrateur l’approuve une fois dans « Login Items », le verrouillage/déverrouillage de l’écran, la redémarrage de l’application à l’arrêt et les activations ultérieures ne nécessiteront plus d’entrée du mot de passe administrateur.

## Règles de commutation par défaut

| Scène | Résultat |
|---|---|
| CPU > 60 % | Puissance élevée ; utiliser automatique lorsque l’environnement actuel ne le prend pas en charge |
| CPU ≤ 60 %, atteindre le temps d’inactivité défini | Puissance faible |
| CPU ≤ 60 %, l’utilisateur continue d’opérer | Automatique |
| L’utilisateur modifie manuellement le mode du système | Par défaut : poursuivre l’automatisation ; lorsque « Pause l’automatisation après changement manuel » est activé, pausez et attendez que l’utilisateur clique sur « Reprendre l’automatisation » |
| Permission, lecture ou changement échoué | Arrêtez toute écriture ultérieure et affichez la raison dans la barre de menu |

Le délai de non-activité continue par défaut est de 5 minutes. Lorsque l’appareil est actif, la détection est effectuée par défaut toutes les 5 secondes ; lorsque l’appareil est inactif, la détection est effectuée par défaut toutes les 1 seconde ; la plage d’intervalle de détection est de 100 millisecondes à 3600 secondes. La restauration de la luminosité est activée par défaut, et le temps d’attente est de 0 millisecondes par défaut ; vous pouvez saisir une valeur de 0 à 1000 millisecondes.

## Exigences système

- macOS 13 ou ultérieur
- Macs qui prennent en charge l’interface mode puissance `pmset` (l’état de disponibilité de Puissance élevée est détecté en temps réel par le système)
- Swift 6.2 ou ultérieur (lorsqu’il est compilé à partir du code source)
- La version d’installation manuelle gratuite nécessite un compte administrateur local pour activer le changement automatique ; l’autorisation est de nouveau requise à chaque fois que Governor est rouvert
- Pour activer le Helper racine persistant, une application doit être signée avec Developer ID et notariée par Apple ; l’administrateur n’a besoin de l’approuver qu’une seule fois dans « Sign-in Items » lors de l’enregistrement initial

## Construire à partir du code source

Governor est une application barre de menu SwiftUI gérée par le Swift Package Manager. Exécuter le script unifié arrêtera le processus ancien, générera `dist/Governor.app`, appliquera des signatures de développement ad hoc et lancera ; ce paquet d’application local n’est pas adapté à l’envoi ou à la distribution :

```bash
./script/build_and_run.sh
```

Construisez et validez uniquement les paquets d'application de développement local :

```bash
./script/build_and_run.sh --bundle-only
```

Construire, lancer et vérifier le processus et la signature :

```bash
./script/build_and_run.sh --verify
```

Mode débogage et journalisation :

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

Pour garantir que les préférences et les conteneurs d’applications des versions plus anciennes des utilisateurs soient conservés lors de l’upgrade, l’ID de bundle du paquet généré continue d’utiliser `com.ella.MacPower` ; tous les noms d’applications visibles, noms binaires et noms d’assets de sortie sont Governor.

Lors de la mise à jour depuis MacPower, fermez d'abord l'application ancienne et déplacez `/Applications/MacPower.app` dans la corbeille, puis installez `Governor.app` ; ne laissez pas les deux applications rester enregistrées ou fonctionner simultanément. Governor continuera de lire les préférences existantes.

## Test

```bash
./script/run_tests.sh
```

Couverture des tests des frontières de décision, fenêtre CPU de 15 secondes, pauses optionnelles après modification manuelle, terminaison en cas d’échec, récupération du mode et de l’intensité, protection contre le basculement concurrent, persistance du langage, machine de machine de registre initial `SMAppService`, et toutes les tables de permissions `pmset` pour l’Assistant racine. Les dépendances du système sont remplacées par des doubles de test lors des tests ; les tests ne demandent pas l’autorisation réelle de l’administrateur, ne mettent pas l’ordinateur local en veille, ne le redémarrent pas, ne le mettent pas hors service, ne se déconnectent pas, ni ne se déconnectent du réseau, ni ne enregistrent ou ne lancent l’Assistant racine réel. Le script de sortie vérifie la disposition du bundle signé du daemon, la décompression et le montage DMG/ZIP, les signatures et SHA-256.

## Paquet d'installation manuelle gratuite (non notarié)

Lorsqu’il n’y a pas de participation au programme Apple Developer, un fichier DMG de glisser-déposer et installer ainsi qu’un fichier ZIP de sauvegarde peuvent être générés avec le label `UNNOTARIZED` clairement indiqué :

```bash
./script/package_test_release.sh
```

Le script est chargé en mode Release et applique des signatures ad hoc, ce qui confirme que Gatekeeper ne le traitera pas à tort comme une distribution de confiance ; le DMG contient `Governor.app`, un raccourci d’installation par glisser-déposer pointant vers `/Applications`, ainsi que des instructions de sécurité. Lorsque le changement automatique est activé pour la première fois, macOS demandera l’autorisation de l’administrateur ; cette autorisation est conservée uniquement au sein du processus Governor actuel et doit être réautorisée après avoir quitté l’application. Exemple de sortie sur une machine Apple Silicon actuelle :

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

Tout d’abord, vérifiez SHA-256, puis ouvrez DMG et faites glisser `Governor.app` vers `Applications`. La première ouverture sera bloquée par macOS ; seul lorsque vous confirmez que la source de téléchargement et la valeur de vérification sont fiables pouvez-vous sélectionner « Toujours ouvert » dans « Paramètres système → Confidentialité et sécurité ». Cette approbation manuelle ne constitue qu’une exception pour le Mac actuel, et ne peut remplacer la signature Developer ID ou la certification Apple.

Placez DMG, ZIP et le fichier correspondant `.sha256` dans le même répertoire et exécutez :

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256 n’est utilisé qu’à des fins de détection de corruption de transmission ou de modifications de fichiers et ne peut pas vérifier l’identité de l’éditeur. Le paquet d’installation manuelle `UNNOTARIZED` ne doit pas être décrit comme une version officielle « signée », « notariée », « Developer ID trusted », « trusted par Gatekeeper » ou « registré comme Helper de privilèges ». Ce pont d’autorisation de session repose sur l’API dépréciée d’Apple, qui pourrait être supprimée dans de futures versions de macOS ; ne supprimez pas l’attribut quarantine via Terminal ni désactivez Gatekeeper de manière globale — uniquement après avoir vérifié la source et SHA-256, configurez le système pour créer une exception « toujours ouverte » pour cette application.

## Signer et notarier une libération pour l’assistant

`script/package_release.sh` est une étape obligatoire pour l’Assistant persistant v0.2.3, et non une procédure cosmétique optionnelle. Ce n’est qu’après que toutes les étapes — signature de l’ID du développeur, certification Apple, binding et vérification Gatekeeper — soient terminées que `SMAppService` peut enregistrer le daemon racine ; l’application peut encore être distribuée gratuitement, mais le mainteneur doit posséder ces identifiants Apple. Il ne s’agit pas d’une déclaration de confiance concernant l’actif GitHub `UNNOTARIZED`.

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

Ce processus facultatif permettra de créer et de vérifier l'ID de l'équipe, de soumettre la notarisation, de lier les documents et de réaliser l'évaluation Gatekeeper, puis générera :

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

Le fichier SHA-256 n’est utilisé qu’aux fins des vérifications d’intégrité de transmission et ne peut pas prouver l’identité de l’éditeur. Pour le processus de maintenance détaillé, voir [RELEASING.md](RELEASING.md).

## Permissions et limites de sécurité

Le Governor, côté application, ne réalise que des requêtes `pmset -g` fixes en lecture seule. La version d’installation manuelle gratuite, après que l’utilisateur active explicitement le basculement automatique, utilise une passerelle d’autorisation administrateur au niveau de session pour exécuter le tableau de permissions d’enquête pour le chemin fixe `/usr/bin/pmset` ; elle ne prend pas en charge des shells, des chemins d’exécution, des environnements, des commandes arbitraires ou des paramètres, et met fin à l’autorisation lors de la sortie du processus. Ce chemin compatible utilise l’API dépréciée d’Apple et ne peut être utilisé qu’en tant que solution d’installation manuelle clairement signalée.

Dans la version signée par l’ID du développeur et notariée, seule la composante suivante peut modifier les paramètres d’alimentation : un Helper racine enregistré via `SMAppService`. Le Helper expose une seule méthode XPC, dont l’entrée est trois enums entiers représentant la source d’alimentation, le mode et le style de contrôle ; il génère sa propre table de licence fixe, efface l’environnement du sous-processus, n’a ni shell, ni chemins, ni environnement, ni commandes, ni aucune entrée de paramètre ; les requêtes et réponses utilisent la liste d’autorisation `NSSecureCoding`.

Lorsque la restauration de luminosité est activée, cette fonctionnalité s’applique uniquement à l’écran intégré du système et analyse dynamiquement l’interface `DisplayServices` de luminosité de macOS au sein du processus local ; elle n’exige pas les privilèges administrateur. Lorsque l’interface n’est pas disponible ou que l’écran ne la prend pas en charge, elle passe l’opération en douceur, sans affecter le changement de mode d’alimentation.

Pour l’application officielle et l’Assistant, l’utilisation bidirectionnelle de XPC nécessite la signature du code : le daemon accepte des connexions uniquement à l’identifiant de l’application et à l’ID d’équipe spécifiés, et l’application se connecte uniquement au service Mach de l’identifiant d’Assistant et de l’ID d’équipe spécifiés. Lorsqu’elle est explicitement activée pour la première fois et si le daemon n’est pas enregistré, l’application appelle `SMAppService.register()` une seule fois ; lorsqu’une approbation est requise, l’automatisation est arrêtée et l’option « Ouvrir les paramètres de connexion » est proposée — le mot de passe administrateur ne sera jamais de nouveau demandé pendant le timer, la répétition en cas d’échec, le verrouillage/déverrouillage de l’écran ou le redémarrage de l’application.

## Limites connues

- Ne prend en charge que macOS 13 et les versions ultérieures.
- `dist/Governor.app` construit à partir du code source, et l’installation manuelle gratuite des fichiers DMG et ZIP constituent des paquets ad hoc non vérifiés par Apple et nécessitent l’autorisation manuelle de l’utilisateur pour la première ouverture ; ils ne peuvent pas enregistrer le Helper racine `SMAppService`, mais peuvent demander l’autorisation d’administrateur lorsque le basculement automatique est activé pour la première fois dans chaque processus.
- High Power est optionnel uniquement lorsque le système indique effectivement le support.
- La restauration de la luminosité ne couvre actuellement que les écrans intégrés ; la luminosité DDC/CI pour les écrans externes n’est pas couverte dans la version initiale.
- La version initiale manque de règles relatives à la proportion de batterie, de règles par application, de plans programmés, de notifications, de fonctionnalités d’apprentissage ou d’une interface de diagnostic avancée.
- Les applications de barre de menu utilisent la politique d’activation `.accessory` ; elles ne affichent pas d’icônes Dock ni la fenêtre principale.

## Structure du projet

```text
Sources/Governor/               Application de la barre des menus, services et interface
Sources/GovernorCore/           Logique de décision et de coordination
Sources/GovernorHelperSupport/  Contrat XPC et commandes pmset autorisées pour root
Sources/GovernorPowerHelper/    Service XPC root limité aux commandes autorisées
Tests/                          Tests du noyau et des services
Resources/                      Icône de l’application
script/                         Compilation, tests et création des paquets
VERSION                         Version, numéro de build et étiquette
RELEASING.md                    Installation manuelle et notarisation facultative
```

## Version

- Version actuelle : `0.2.3` (build `7`)
- Tag de sortie : `v0.2.3`
- Nom de version : **Correction de l’aide lors de la survol des paramètres**

## Licence Open Source

Ce projet est open source selon la [Licence MIT](LICENSE).
