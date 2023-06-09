# Option 1 Product 
is a decentralized version of the application. The entire game logic is located in the smart contract Monopoly.sol. The in-game currency is an ERC20 token deployed by the MoneyPoly.sol contract. Each player's action sends a transaction to the contract, which stores the players' positions, houses, the current player's turn, and provides random dice rolls. Only one game can be played simultaneously. It starts when 4 players are connected and assigned a player number. The game stops and resets when there is only one player remaining with a positive balance. 


# Judge Criteria #1 : Concept & Idea 
- [ ]  How innovative is the idea? Assess the concept, degree of innovation, potential impact, and its application to the future needs of the blockchain ecosystem.
- [ ]  Is the concept/idea original? Assess the degree of innovation (is it novel?), and the potential impact it could have in the present day and in the future. 
- [ ]  Are you disrupting an industry?

Key Criteria :
- Innovativeness
- Originality
- Disruption potential

# Judge Criteria #2 : Product
- [ ]  Product: Did the demo work?
- [ ]  Degree of completeness (concept vs. working product).
- [ ]  To what degree has the product been developed? 
- [ ]  Has the project moved from concept to MVP. 
- [ ]  How many features discussed in the concept paper/documents are executable in the MVP? 

Key Criteria:
- Working demo
- Impression of demo
- User experience
- Description of features (existing and future)

# Judge Criteria #3 : Technical Implementation
- [ ]  What work has been made on the frontend and backend?

**Option 1 answer** : In terms of the backend, the complete smart contract has been developed from the ground up using Truffle and Ganache. Multiple versions have been created to assess the effectiveness of different architechtures. Additionally, a dashboard has been incorporated to facilitate easier testing of the connection with the frontend. Extensive testing has been conducted on all the functions of the smart contract to ensure smooth data trasnfer to the frontend, with special consideration given to handling edge cases to prevent any possibility of cheating by users. 

Regarding the frontend, a gameboard has been forked, adapted and connected to the smart contract. 

- [ ]  What percentage of the code is original?
 
**Option 1 answer** : About 50%, the entire smart contracts code is original. 

- [ ]  What is the purpose of the existing codebase?

**Option 1 answer** : The purpose of this version is to provide users with complete trust in the game logic since it is contained within a smart contract. The goal is to offer players an entertaining experience without the need to trust a server or a team development. The long-term objective is to use the game's revenue for staking and thus promote the security and decentralization of the blockchain. In its final form, this project aims to be autonomous and uncensorable. 

- [ ]  How many commits?

**Option 1 answer** : 30

- [ ]  How many Lines of code?

**Option 1 answer** : 300 lines for the smart contracts and 300 lines for the front end. 

- [ ]  General assessment of Github repo and degree of executability.

**Option 1 answer** : The repository uses minimal dependencies, making it highly executable. In an environment configured for React and Truffle, the project can be lauched without needing to install additional dependencies. 

Key Criteria:
- Organization of code
- How much development work did you commit
- What accelerators and libraries did you use (or identify for future use)

# Judge Criteria #4 : Technical Feasibility
- [ ]  Is this project technically feasible?

**Option 1 answer** : Yes, it's basically finished.

- [ ]  Do you have a proper understanding of the resources and associated costs required to fully deliver on the vision?

**Option 1 answer** : The project requires very few resources to come to fruition. There are deployment costs to consider, as well as expensesa associated with purchasing a domain name. However, these could be avoided by utilizing a decentralized front-end. Since no back-end or server is used in this solution, there are no costs to anticipate in that regard. 

One potentially costly aspect would be the budget needed for a thorough audit of the contracts. 

- [ ]  What existing work are you able to leverage to bring this product to reality (DeFi composable building blocks, open source code, libraries, SDKs, developer tools, licensed software, etc.)?

**Option 1 answer** : The major challenge that remains for this version is the management of revenue. As mentioned earlier, the idea is to use this revenue for on-chain staking. One possibility is to consider redistributing the staking rewards to users. 

One option would be to leverage a decentralized liquid staking provider like Lido, where the earned ETH can be converted into stETH. Integration with decentralized exchange APIs such as Uniswap would be necessary in this case. 

Another possibility would be to propose a decentralized version of the front end by utilizing the Blockchain Operating System technology developed by Near Protocol. 

- [ ]  What considerations have been made with regards to security (from a code and management standpoint)?

**Option 1 answer** : This version leaves no room for any possibility of cheating. Modifiers are used to control the legitimacy of access to each function, and no arguments or parameters are passed from the front end to the back-end. 

Key Criteria:
- Does the scope seem reasonable?
- What architecture considerations have been made to accelerate development/delivery?
- Security considerations

# Judge Criteria #5 : Business Potential/Real Life Impact


### 1. Can it be a viable business?

Yes, our business model approach has been created to be viable and scalable. The population will always seek for entertainment, money and risk.
Our smart contract cumulates ETH while gaming. We stake these ETH in a validator, in order to participate in the decentralization and security of the blockchain.

### 2. What is the impact?

The purpose of our product is to educate a diversify population about the web3 technology. By diversify I mean : grand'ma with grand'pa playing with a 11 years old budy and a financial woman with a transgender around 45 year old. We are proposing a product for 10 to 99 year's old. We want to bring a inclusive culture. 
Two products
1. Free on test.net to improve the young generation on financial literacy while playing a game
2. Premium product : To play, you need to exchange your ETH to buy our tokens

### 3. What is the revenue model?

To participate in a game, a player must have a wallet with the minimum amount of MPL tokens. He can obtain it via a dedicated contract, at a fixed rate, against ETH. This is the only way to issue MPL tokens. Each MPL is then backed by a fixed amount of ETH.

When there is only one player left, the game ends. The winner ends up with a positive MPL balance. He can exchange them at a fixed rate against a part of the ETH retained in the swap contract. As a game of MPL has been burned, the winner has fewer chips than the sum of the chips purchased by the players to participate in the game. This economic model is therefore conservative: the ETH balance of the swap contract will be, by design, always be positive.

### 4. What is the market size?

International market, no border. The market segment knows a little bit about the web3 or is willing to learn about it. The market in indifinite, you only need to have internet connexion from all around the world. 

### 5. Who are the users?

Our customers like risk & reward. They have a MetaMask and probably aged between 25 and 35. They have a financial interest to win and no fear of losing money. Additionaly, we would like to see more of the LGBTQI2+ community. 

We also have end user who ends up experienceing our product on Test.net. They want to get educated about financial portfolio management.

### 6. What differentiates this project from the competition, what is the secret sauce that will make this protocol/idea a success, long-term?

We deliver value to our customer by bringing them newness, a new design, a new business model, accessibility, education, risk, equity, adrenalines and no gender defined. This is not about us making profit but for the users to gain and become part of the game creator. It increase social credibility in the web3 but at a same time can be a guilty pleasure. In other words, we participate in the security and decentralization of Ethereum by staking Eth, which is a totally innovative model to our knowledge. Unlike other projects that seek personal enrichment, we want to participate directly in the good health of the blockchain.

### 7. What is the roadmap : Is there growth potential beyond the initial idea?

Sure, the goal is to create a community around the web3 game and allow anyone to be part of the creation. Open community with a Discord and a self-service approche. We need short or long term customer relationship. Our strategy is to offer DAO and NFT in the future. We need autonomous co-creator to bring that product to a higher stand. In addition, it would generate a return (around 5% APR on Ethereum), which could be redistributed to the community. For example, it would be possible to:

- To continue Mint new MPL tokens against these ETH, to distribute them to the community, in the form of MPL staking returns, or marketing operations
Offer winners an NFT, which they could stake on a dedicated UI. They would receive a staking return from their NFT, in ETH.
- Transfer a percentage to pay the team, the management fees. In the philosophy of the blockchain, to set up a DAO which, by community vote, could decide the best allocation for the ETH accumulated by the contract. The NFTs mentioned above could play the role of governance token and granted voting power.
- Or a mixture of these different solutions.

Key Criteria:
- Viablility of business model
- Lucrative market (or correct identification of sticky niche market)
- Defencibility (long-term viability) of the idea
- Understanding of market and commetitors
- Does the development cost make sense based on the potential value of the project?

Miro Dashboard: [https://miro.com/app/board/uXjVMbWmOcU=/#tpicker-content](https://miro.com/app/board/uXjVMbWmOcU=/#tpicker-content)


# Judge Criteria #6 : Overall Impression

- [ ]  How they told their story?
- [ ]  Is the presentation clear and concise?
- [ ]  Were you able to understand the idea? 
- [ ]  Where there any unanswered questions or gaps in the story?

Key Criteria:
- Compelling story
- Easy to understand idea
- Ability to answer questions
- Crispness and "wow factor"