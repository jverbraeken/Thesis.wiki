Nota bene: must-haves refers explicitly not to what has to be completed to successfully finish the thesis, but rather to what parts of the system should work before it can be used by the end-users

We choose to study federated learning (instead of distributed learning), because this field is less researched, poses more significant challenges regarding incentives/privacy, and does not necessarily depend on a central party which justifies the usage of the Trustchain

# Must-haves
## Step 1
Create IPv8 overlay in SuperApp and let it run on a few servers, see:
- https://github.com/Tribler/kotlin-ipv8/blob/8792a95243f84979dfeaaaf37fae78c8d0485df8/doc/OverlayTutorial.md
- https://github.com/Tribler/kotlin-ipv8/tree/8792a95243f84979dfeaaaf37fae78c8d0485df8
- https://github.com/Tribler/trustchain-superapp/blob/master/doc/AppTutorial.md

## Step 2
Successfully train a CNN on the MNIST database on a single node

## Step 3
Implement most basic gossiping protocol for distributed CNN-training: https://arxiv.org/pdf/1611.04581.pdf
- Create block type I: *blk_parameters*

# Should-haves
## Step 4
Prevent attacks (sybil + injection)

1. Strong identities by giving people €0,01 when they use the app and hashing their bank account
2. Peers select models by considering the reputation of the peers that created them
3. Letting everyone verify if contribution of a random other person improves the accuracy based on his/her own data => put this on the blockchain (RONI)
- Create block type II: *blk_reputation*
- Perhaps also establish reputation based on KRUM, median, FoolsGold, ...
- Put most emphasis on most recent interactions in calculating someone's reputation
- Incentive mechanism: limit functionality of app when people don't train the model

Useless literature stuff:
- Stackelberg: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8963610 / https://arxiv.org/pdf/1911.05642.pdf
- Contract theory: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8851649 / https://dl.acm.org/doi/pdf/10.1145/3375627.3375840
- Reputation: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8832210&tag=1

## Step 5
Use differentially private noise to enhance privacy
- Also consider using Shamir secrets: https://arxiv.org/pdf/1811.09904.pdf
- Or make all peers completely anonymous
- Or apply dimensionality reduction (PCA): https://arxiv.org/pdf/1902.10799.pdf

# Could-haves
## Step 6
Replace SGD (that everyone uses, why???) with something way better https://ruder.io/optimizing-gradient-descent/index.html#whichoptimizertouse

## Step 7
Develop a general supply/demand platform where people can request other people to train their models, people choose which models they want to train
- Financial incentives
- Both federated and distributed learning

## Step 8
Take the average of lots of models in the early stages of the network (initially large fluctuations) and phase this averaging out when the model eventually converges
- Use averaging based on weights to put more emphasis on models trained with lots of training data (FedAVG / FedSGD)