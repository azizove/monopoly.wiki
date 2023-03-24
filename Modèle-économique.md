Le modèle économique qui fait consensus au 03-24 est le suivant :

# 1. Posséder des MPL
Pour participer à une partie, un joueur doit avoir un portefeuille le montant minimum de token MPL.
Il peut s'en procurer via un contrat dédié, à taux fixe, contre de l'ETH. 
C'est la seule façon d'émettre des tokens MPL. Chaque MPL est alors backé par un montant fixe d'ETH.
![image](https://user-images.githubusercontent.com/96847276/227643361-a3d3aa4a-68dd-4066-821a-51baa3643990.png)

# 2. Pendant la partie
Le joueur va pouvoir construire des maisons en burnant des tokens.
Il va aussi transférer de ses jetons aux autres joueurs, quand il va payer des loyers.
![image](https://user-images.githubusercontent.com/96847276/227643944-4c2e531d-8ee9-402e-b1d5-942c629ad6c8.png)

# 3. Fin de partie
Quand il ne reste plus qu'un joueur en jeu, la partie s'arrète. Le gagnant termine avec un solde positif de MPL.
Il peut les échanger à taux fixe contre une partie de l'ETH retenue dans le contrat swap.
Comme une partie de MPL a été burn, le gagnant possède moins de jetons que la somme des jetons achetés par les joueurs pour participer à la partie.
Ce modèle économique est donc conservatif : la balance ETH du contrat swap sera, par design, toujours positive.
![image](https://user-images.githubusercontent.com/96847276/227646098-0646912d-4f47-4c71-93f0-a88f8ae0ad9d.png)

# 4. Pistes futures
Nous avons donc un contrat qui accumule de l'ETH avec l'utilisation du jeu. Nous pourrons faire en sorte de stake ces ETH dans un validateur,
de façon à participer à la décentralisation et à la sécurité de la blockchain. De plus, cela permettrait de dégager un rendement (environ 5% APR sur Ethereum), qui pourrait être redistribué à la communauté. Il serait par exemple possible de :
- Mint de nouveaux tokens MPL contre ces ETH, pour les distribuer à la communauté, sous forme de rendement de staking de MPL, ou d'opérations marketing
- Offrir aux gagnants un NFT, qu'il pourraient stake sur une UI dédiée. Il toucheraient un rendement de staking de leur NFT, en ETH.
- En transférer un pourcentage pour payer la team, les frais de gestion.
- Dans la philosophie de la blockchain, mettre en place une DAO qui, par vote communautaire, pourrait décider de la meilleure allocation pour les ETH accumulés par le contrat. Les NFT mentionnés plus haut pourraient jouer le role de token de gouvernance et accordé un pouvoir de vote.
- Un mélange de ces différentes solutions.