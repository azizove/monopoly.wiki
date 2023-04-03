# Rencontre Atelier Roadmap ETH Toronto MoneyPoly

31 mars 2023

Lien google meet : https://drive.google.com/file/d/1H5zDHkrbjDeX2YrcPKz75gbs4HfRaerX/view

Lien du Figma :  https://www.figma.com/file/zGSBlALcslEUOEKNt6kNb7/Roadmap-moneypoly-ETH-Toronto?node-id=0-1&t=dIHvTdF6bNn1PcEE-0


# Rencontre Business model Canva

24 mars 2023

**Spike : Structure de coût** 

optimiser les coûts : 

- voir section Sacha ‘’pourquoi devoir optimiser les transactions’’
    - réduire nos coûts monétaires
    - mais aussi écologique
    - qu’est-ce qu’on externalise ? qu’est-ce qu’on fait sur la blockchain ?

**Quel technologie utiliser ?**

- Solidity
    - version la plus à jour de Solidity
    - outils ‘’livrairy’’ solc (compilateur qui permet d’optimiser et gas-reporter (analyser notre contrat et identifier les points sensibles à améliorer)
    - truffle : faire des builds optmiser
    - Tester en continue
    - Éviter les fonctions complexe (frais lié à la complexité des transaction, plus une fonction est complexe, plus ça coûte chers)
    - Si utiliser des fonctions recursive : voir l’approche de Sacha
    - Utiliser juste la ‘’Mémoire’’ quantité numérique qu’on a besoin
    - Sytème d’événement en Solidity : permet de stocker de l’information, *‘’stockage légé’’*. Maximiser l’information dans un stockage
    - Limiter à des appels à des fonctions externes.. Il faut faire une balance avec le point plus haut
        - utiliser des structure de donnée intégrées
        - Utiliser des bibliothèques
        - Utiliser des contrats de registre
    - Les failles de Solidity
        - moins sécure
        - dette technique
- Vyper
    - Apprendre avec expérience
    - proche de Python, facile a écrire et lire,
    - facile à audité
    - plus strict et plus sur (ex: impossible de faire des fonctions récursives)
    - par nature il va chercher à optimiser le code
    - facilite la rédaction
- Rust
    - Sécurité, compilateur t’empêche de faire des erreurs majeur
    - Performance
    - Modularité : créer des bibliothèques réutilisable
    - communauté commence à grandir
    - courbe d’apprentissage assez importante
- Passer à une blockchain L2 ?

**Storage de donnée :**

- pour les donner plus lourde ?
- IPFS :
    - décentralisé,
    - utiliser pour des Médias ex: une image avatar pour ton profil
- storage externe ?
- ou back-end

**Déploiement :**

- Si plusieurs partie, est-ce qu’à chaque fois on veut déployer un contrat ?
- 1 contrat par partie ?
    - plusieurs instence pour 1 contrat ?
    - des techniques qui permettrait de réduire le coût .. À voir
    - Passer par des contrats Proxy
    - 1 gros contrat avec des sous-contrats ?

**Faire des tests finaux avec Gas Reporter simulation pour avoir une idée finale du coût de notre infrastructure.** 

**Léo à documenter : Conservateur : Taux fixe entre notre Jeton et l'ETH**

- vient Répondre a un des critères des Juges

Google Doc Draft : https://docs.google.com/document/d/1zyFqHagAvn4RLiR9NNAVLV6qrbmZypM_XFjGcwcJWVc/edit

Business Model Generator Session Link : https://drive.google.com/file/d/14LMO0ZbXAsiPR3ov0cNUEbXNerOrV9X-/view

Miro Dashboard: [https://miro.com/app/board/uXjVMbWmOcU=/#tpicker-content](https://miro.com/app/board/uXjVMbWmOcU=/#tpicker-content)