Recherches sur comment optimiser les transaction des smart contracts sur [[Ethereum]] pour qu’elles soient les moins coûteuses et les plus performantes possibles.

## Sommaire
1. Pourquoi devoir optimiser les transactions
2. Solidity
	1. Optimiser le code
3. Alternatives à Solidity
	1. Vyper
	2. Rust
4. Storage décentralisés
	1. IPFS
5. Déploiement
6. Ressources

## Pourquoi devoir optimiser les transactions
Il est important d'optimiser les contrats intelligents sur Ethereum pour plusieurs raisons :

1.  Réduction des coûts de transaction : Les contrats intelligents Ethereum fonctionnent sur la base de la blockchain Ethereum, qui nécessite des frais de transaction pour chaque transaction. Une optimisation efficace des contrats intelligents peut réduire les coûts de transaction et améliorer l'efficacité globale du système.
2.  Amélioration de la sécurité : Les contrats intelligents Ethereum sont généralement utilisés pour stocker et gérer des actifs numériques, tels que des tokens ou des monnaies. Une erreur dans un contrat intelligent peut entraîner des pertes importantes d'actifs numériques. Une optimisation adéquate des contrats intelligents peut aider à améliorer la sécurité en réduisant les risques d'erreurs.
3.  Amélioration de la vitesse d'exécution : Les contrats intelligents Ethereum sont exécutés automatiquement sans intervention humaine. L'optimisation des contrats intelligents peut améliorer la vitesse d'exécution des transactions, ce qui est particulièrement important pour les applications financières où chaque seconde compte.
4.  Économie de ressources : Les contrats intelligents Ethereum sont exécutés sur un réseau décentralisé de nœuds informatiques. Une optimisation efficace des contrats intelligents peut économiser des ressources en réduisant la charge de travail des nœuds.

## Solidity

Pour optimiser un contrat intelligent écrit en Solidity, plusieurs astuces sont possibles.

### Bien s'outiller
Une bonne base est d'utiliser la version la plus à jours de Solidity et de se tenir au courant de comment évoluent les meilleures pratiques.

Il existe des outils comme `solc` ou `gas-reporter` pour analyser les fonction du contract, ce qui permet ensuite de les optimiser afin de réduire leur coût en gas.

Des environnement de développement comme `Truffle` permettent aussi d'optimiser le code lors de la compilation du contrat, ce qui augmente aussi l'efficacité des transactions.

Tester rigoureusement votre contrat est aussi primordiale pour s'assurer que ce dernier fonctionne correctement et aussi pour évaluer le coût global des transactions.

### Éviter les fonctions complexes, les appels récursifs et les boucles
Premièrement, Il est bon d'éviter de créer des fonctions trop complexes, car celles-ci peuvent ralentir l'exécution du contrat intelligent et augmenter le coût de la transaction. Essayez de garder vos fonctions simples et faciles à comprendre. Pour cela, il est conseillé d'éviter le plus possible les boucles et les fonctions récursives.

Les boucles dans les contrats intelligents peuvent consommer beaucoup de gaz et ralentir l'exécution de la transaction. Si possible, évitez les boucles et utilisez plutôt des méthodes de traitement en batch pour réduire le nombre de transactions.

Les appels récursifs peuvent être coûteux en termes de gaz et peuvent également entraîner des boucles infinies.

Si vous avez besoin d'utiliser des appels récursifs dans votre contrat intelligent, il existe des approches que vous pouvez utiliser pour les gérer de manière efficace et sécurisée.

Une approche consiste à utiliser des fonctions auxiliaires qui contiennent la logique de l'appel récursif, et à utiliser une fonction principale pour appeler ces fonctions auxiliaires. De cette manière, vous pouvez éviter les boucles infinies en limitant le nombre d'appels récursifs.

Voici un exemple de cette approche :
``` solidity
pragma solidity ^0.8.0;

contract Example {
    function recursiveFunction(uint _n) public pure returns (uint) {
        return _recursiveFunction(_n, 0);
    }
    
    function _recursiveFunction(uint _n, uint _total) private pure returns (uint) {
        if (_n == 0) {
            return _total;
        } else {
            return _recursiveFunction(_n - 1, _total + _n);
        }
    }
}
```

Dans cet exemple, la fonction publique `recursiveFunction` appelle la fonction privée `_recursiveFunction`. La fonction `_recursiveFunction` contient la logique de l'appel récursif pour calculer la somme des entiers de 1 à n.

En utilisant cette approche, nous avons limité le nombre d'appels récursifs en utilisant une fonction auxiliaire privée pour gérer la logique de l'appel récursif, et en utilisant une fonction publique pour appeler la fonction auxiliaire. Cela nous permet d'utiliser des appels récursifs de manière efficace et sécurisée.

### Utiliser les types de données appropriés 
Dans un deuxième temps, il est conseillé d'utiliser des types de données appropriés. Les types de données plus petits consomment moins de gaz que les types de données plus grands. Il est donc bon d'utiliser des types de données appropriés pour les variables et les arguments de fonction dans votre contrat intelligent.

Supposons que vous avez une variable qui stocke un nombre compris entre 0 et 255. Dans ce cas, vous pouvez utiliser un type de données uint8 plutôt qu'un type de données uint256. Cela réduira la taille de la variable et donc le coût de gaz nécessaire pour stocker cette variable.

Voici un exemple de code Solidity utilisant uint8 plutôt que uint256 pour stocker une variable :

``` solidity
pragma solidity ^0.8.0;

contract Example {
    uint8 public myNumber; // utilise un uint8 plutôt qu'un uint256 pour stocker myNumber
    
    function setNumber(uint8 _number) public {
        myNumber = _number;
    }
}
```

Dans cet exemple, nous utilisons un uint8 pour stocker la variable `myNumber` plutôt qu'un uint256, car nous savons que cette variable ne dépassera jamais la plage de 0 à 255. En utilisant un uint8, nous économisons du gaz lors de la définition et de la modification de cette variable.

### Bien utiliser les événements
Les événements dans Solidity sont un moyen efficace de communiquer des informations aux clients et aux applications tierces en temps réel. L'utilisation des événements peut aider à optimiser les transactions d'un contrat intelligent en réduisant le nombre de transactions nécessaires pour récupérer des données ou des informations importantes.

Voici quelques exemples d'utilisation des événements pour optimiser les transactions dans un contrat intelligent :

1.  Suivi des états importants : vous pouvez utiliser des événements pour suivre les états importants du contrat intelligent, tels que l'achèvement d'une tâche ou la modification d'un état clé. Cela peut aider les clients à récupérer les informations nécessaires sans avoir à interroger constamment le contrat intelligent.
2.  Surveillance des transactions importantes : vous pouvez utiliser des événements pour surveiller les transactions importantes qui se produisent dans le contrat intelligent, telles que les dépôts ou les retraits de fonds. Cela peut aider les clients à recevoir des alertes en temps réel sur les transactions importantes, plutôt que de devoir interroger régulièrement le contrat intelligent pour vérifier les transactions.
3.  Gestion des erreurs : vous pouvez utiliser des événements pour signaler les erreurs qui se produisent dans le contrat intelligent, telles que les tentatives de dépôt de fonds insuffisants. Cela peut aider les clients à être informés des erreurs immédiatement, plutôt que de découvrir des erreurs après la soumission de la transaction.

### Structure de données
Struct vs mapping

### Limiter les appels de fonction externe
Le fait de limiter les appels de fonction externe dans un contrat intelligent peut aider à optimiser les performances et à réduire les coûts de gaz nécessaires à l'exécution des transactions.

Lorsqu'un contrat intelligent appelle une fonction externe, cela implique une communication entre différents contrats sur la blockchain, ce qui peut entraîner des coûts de gaz élevés. Par conséquent, il est important de minimiser le nombre d'appels de fonction externe dans un contrat intelligent autant que possible.

Voici quelques stratégies pour limiter les appels de fonction externe dans un contrat intelligent :

1.  Utiliser des structures de données intégrées : plutôt que d'appeler une fonction externe pour récupérer des données à partir d'un contrat tiers, vous pouvez utiliser des structures de données intégrées telles que des mappings ou des tableaux pour stocker et récupérer des données directement depuis le contrat actuel.
2.  Utiliser des bibliothèques : les bibliothèques sont des contrats autonomes qui contiennent des fonctions réutilisables pouvant être appelées par d'autres contrats. En utilisant des bibliothèques, vous pouvez encapsuler la logique réutilisable dans un contrat séparé et éviter d'avoir à appeler des fonctions externes à partir du contrat principal.
3.  Utiliser des contrats de registre : un contrat de registre est un contrat qui contient des informations sur d'autres contrats sur la blockchain. En utilisant un contrat de registre, vous pouvez éviter de devoir appeler des fonctions externes pour récupérer des informations sur d'autres contrats.

## Alternatives à Solidity
### Vyper
Vyper est un langage de programmation de contrat intelligent similaire à Solidity, mais conçu spécifiquement pour être plus sûr et plus facile à auditer. Vyper est considéré comme une alternative plus simple et plus sécurisée à Solidity pour écrire des contrats intelligents sur la blockchain Ethereum.

Voici quelques raisons pour lesquelles Vyper peut être une bonne alternative à Solidity pour écrire des contrats intelligents optimisés :

1.  Vyper est plus facile à auditer : Vyper est conçu pour être plus facile à auditer que Solidity. Cela est dû à sa syntaxe simplifiée, qui élimine les fonctionnalités avancées de Solidity qui peuvent rendre la lecture et l'audit de contrats plus difficiles.
2.  Vyper est plus sûr : Vyper est conçu pour être plus sûr que Solidity en éliminant certaines fonctionnalités potentiellement dangereuses de Solidity. Par exemple, Vyper ne prend pas en charge les tableaux dynamiques, ce qui réduit le risque de dépassement de tableau.
3.  Vyper est plus strict : Vyper est conçu pour être plus strict que Solidity, ce qui signifie qu'il est plus facile de détecter les erreurs de programmation courantes. Cela peut aider à réduire les risques d'erreurs et de bugs dans les contrats intelligents.
4.  Vyper peut aider à réduire les coûts de gaz : Vyper est conçu pour générer un bytecode plus court que Solidity, ce qui peut aider à réduire les coûts de gaz nécessaires à l'exécution des transactions sur la blockchain Ethereum.



## Déploiement
Le déploiement est une étape importante dans la mise en oeuvre d'un contrat intelligent et il est donc pertinent de chercher à l'optimiser. Voici quelques-unes des stratégies courantes pour améliorer l'efficacité du déploiement de contrats intelligents :

1.  Utiliser des bibliothèques et des contrats intelligents déjà déployés : Les développeurs peuvent réduire les coûts de déploiement en utilisant des bibliothèques et des contrats intelligents déjà déployés sur la blockchain Ethereum plutôt que de réécrire le même code à chaque fois. Cela permet également de réduire les risques d'erreurs et de renforcer la sécurité du contrat.
2.  Utiliser des compilateurs optimisés : Les développeurs peuvent utiliser des compilateurs optimisés tels que `solc`, le compilateur Solidity standard, ou Remix, un IDE en ligne pour Solidity qui utilise également le compilateur `solc`. Ces compilateurs peuvent aider à générer un bytecode optimisé et à réduire les coûts de gaz.
3.  Utiliser des contrats intelligents minimalistes : Les contrats intelligents minimalistes, qui ne contiennent que le code nécessaire à leur fonctionnement, sont généralement plus rapides à déployer et moins coûteux en termes de gaz que les contrats plus volumineux.
4.  Utiliser des outils de simulation : Les développeurs peuvent utiliser des outils de simulation, tels que Ganache ou Hardhat, pour simuler le déploiement et l'exécution de leurs contrats intelligents avant de les déployer sur la blockchain. Cela peut aider à identifier les problèmes de performance et à optimiser les coûts de gaz.
5. Utiliser des contrats proxy pour optimiser les coûts de déploiement de plusieurs contrats similaires : Les contrats proxy sont des contrats intelligents qui servent d'intermédiaires pour d'autres contrats intelligents. Ils peuvent être utilisés pour déployer plusieurs instances d'un contrat intelligent similaire avec un coût de déploiement initial moins élevé. Au lieu de déployer plusieurs instances du même contrat intelligent, chaque instance peut être associée à un contrat proxy unique qui contient la logique de routage des appels de fonction vers le contrat intelligent sous-jacent.

### Alternatives à Ethereum
Il peut y avoir plusieurs raisons d'utiliser une alternative à Ethereum pour déployer un smart contract EVM. Que ce soit pour réduire les frais de transactions, augmenter la vitesse de transaction, permettre une meilleure évolutivité ou une meilleur sécurité; il existe de nombreuses alternatives à Ethereum capables d'exécuter des contrats intelligents écrient en Solidity ou en Vyper. Ces solutions peuvent être des blockchains directement ou alors des couche de deuxième niveau par dessus Ethereum ou d'autres blockchains.

#### Polygon
Polygon (anciennement Matic Network) est une plateforme de scaling pour Ethereum qui vise à résoudre les problèmes d'évolutivité de la blockchain Ethereum en permettant des transactions plus rapides et moins coûteuses. Polygon est conçu pour fonctionner en synergie avec Ethereum, en fournissant une couche de scalabilité supplémentaire à la blockchain existante.

L'un des principaux avantages de Polygon est sa vitesse de traitement des transactions. En utilisant des chaînes latérales (sidechains) qui sont connectées à Ethereum, Polygon permet des transactions beaucoup plus rapides et moins coûteuses que sur la blockchain Ethereum principale. En outre, Polygon prend en charge plusieurs types de jetons, ce qui permet une interopérabilité avec d'autres blockchains.

Polygon propose également une gamme d'outils de développement pour faciliter la création de dApps (applications décentralisées) et de contrats intelligents sur sa plateforme. Ces outils comprennent une bibliothèque de contrats intelligents pré-écrits, une interface de programmation d'application (API) et des portefeuilles compatibles.

Enfin, Polygon est conçu pour être compatible avec les outils et les infrastructures existants d'Ethereum, ce qui facilite la migration des applications et des contrats intelligents d'Ethereum vers Polygon. Cela permet aux développeurs de profiter des avantages de la plateforme Polygon sans avoir à abandonner la sécurité et la robustesse de la blockchain Ethereum.

#### Binance Smart Chain
Binance Smart Chain (BSC) est une blockchain parallèle à la blockchain Binance Chain qui prend en charge les contrats intelligents et les applications décentralisées. BSC est conçu pour offrir une alternative à Ethereum en fournissant une plateforme de contrat intelligent compatible avec Ethereum, mais avec des frais de transaction moins élevés et une vitesse de transaction plus rapide.

L'un des avantages de BSC par rapport à Ethereum est sa rapidité de traitement des transactions. BSC utilise une méthode de consensus de preuve d'enjeu délégué (Delegated Proof of Stake ou DPoS), qui permet un traitement plus rapide des transactions. Cela signifie que les transactions peuvent être traitées en quelques secondes avec des frais de transaction beaucoup plus bas que ceux d'Ethereum.

En outre, BSC prend en charge les contrats intelligents écrits en Solidity, le langage de programmation utilisé par Ethereum. Cela signifie que les développeurs qui ont créé des contrats intelligents pour Ethereum peuvent facilement les déployer sur BSC sans avoir à réécrire leur code.

BSC offre également une interopérabilité avec Ethereum. Les utilisateurs peuvent facilement échanger des jetons entre Ethereum et BSC en utilisant des ponts (bridges) qui permettent la communication entre les deux blockchains.

Enfin, BSC offre une large gamme d'outils et de fonctionnalités pour faciliter le développement de dApps et de contrats intelligents sur sa plateforme. Ces outils incluent une interface de programmation d'application (API) et des portefeuilles compatibles, ainsi qu'une documentation complète pour aider les développeurs à créer des applications sur BSC.

#### Avalanche
Avalanche est une plateforme blockchain qui prend en charge les contrats intelligents et les applications décentralisées. Avalanche est conçu pour offrir une alternative à Ethereum en fournissant une plateforme de contrat intelligent compatible avec Ethereum, mais avec des performances améliorées, une scalabilité accrue et une flexibilité de développement améliorée.

Avalanche est capable de traiter jusqu'à 4 500 transactions par seconde (TPS), ce qui est considérablement plus rapide que la vitesse de traitement de transaction d'Ethereum.

Avalanche est aussi capable de prendre en charge les contrats intelligents écrits en Solidity, le langage de programmation utilisé par Ethereum, ainsi qu'un langage de script appelé AssemblyScript. Cela signifie que les développeurs qui ont créé des contrats intelligents pour Ethereum peuvent facilement les déployer sur Avalanche sans avoir à réécrire leur code.

Avalanche offre également une interopérabilité avec Ethereum et d'autres blockchains, permettant aux utilisateurs de transférer des actifs d'une blockchain à une autre en utilisant des ponts (bridges) qui permettent la communication entre les différents réseaux.

Enfin, Avalanche offre une grande flexibilité de développement, en permettant aux développeurs de créer des sous-réseaux personnalisés avec des règles de consensus et des paramètres personnalisés pour répondre aux besoins spécifiques de leur application. Cela permet aux développeurs de personnaliser et d'optimiser leur réseau pour répondre à leurs besoins de performance, de sécurité et de coûts.

## Storage décentralisé
### IPFS
L'utilisation de systèmes de stockage décentralisés tels qu'IPFS (InterPlanetary File System) peut aider à optimiser les contrats intelligents de plusieurs façons :

1.  Réduction des coûts de stockage : Les contrats intelligents sur Ethereum sont stockés sur la blockchain, ce qui peut être coûteux en termes de frais de gaz. L'utilisation d'IPFS pour stocker des données hors chaîne peut réduire considérablement les coûts de stockage, car les données ne sont pas stockées directement sur la blockchain.
2.  Amélioration des performances : Le stockage hors chaîne peut également améliorer les performances des contrats intelligents, car les données peuvent être récupérées plus rapidement depuis IPFS que depuis la blockchain Ethereum.
3.  Confidentialité accrue : Les données stockées sur IPFS sont cryptées, ce qui peut aider à renforcer la confidentialité des contrats intelligents et des données associées.
4.  Mise à jour des contrats intelligents : Les données stockées sur IPFS peuvent être mises à jour plus facilement que les contrats intelligents stockés sur la blockchain, ce qui peut simplifier la maintenance et les mises à jour des contrats intelligents.
5.  Interopérabilité : IPFS est une technologie open source qui peut être utilisée pour stocker des données pour d'autres réseaux blockchain, ce qui peut faciliter l'interopérabilité entre différentes plateformes.

## Ressources

- [[Solidity] Optimize Smart Contract Gas Usage](https://medium.com/joyso/solidity-save-gas-in-smart-contract-3d9f20626ea4)
- [How to optimize gas cost in a Solidity smart contract? 6 tips](https://eattheblocks.com/how-to-optimize-gas-cost-in-a-solidity-smart-contract-6-tips/)
- [Vyper — Vyper documentation](https://docs.vyperlang.org/en/stable/)