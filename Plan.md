Nota bene: must-haves refers explicitly not to what has to be completed to successfully finish the thesis, but rather to what parts of the system should work before it can be used by the end-users

We choose to study federated learning (instead of distributed learning), because this field is less researched, poses more significant challenges regarding incentives/privacy, and does not necessarily depend on a central party which justifies the usage of the Trustchain

# Must-haves
## Step 1
Establish network of 5 geographically distributed nodes successfully running a trustchain network and communicating with each other

## Step 2
Successfully train a CNN on the MNIST database on a single node

## Step 3
Implement most basic gossiping protocol for distributed CNN-training: https://arxiv.org/pdf/1611.04581.pdf

# Should-haves
## Step 4
Add incentive mechanism

A few examples from the literature are:
- Stackelberg: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8963610 / https://arxiv.org/pdf/1911.05642.pdf
- Contract theory: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8851649 / https://dl.acm.org/doi/pdf/10.1145/3375627.3375840
- Reputation: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8832210&tag=1

I want to take a different approach:
1. Strong identities by giving people €0,01 when they use the app and hashing their bank account
2. Letting everyone verify if contribution of a random other person improves the accuracy based on his/her own data => put this on the blockchain (RONI)
3. You only get updates when you reasonably contribute model updates to the system => infer from blockchain

## Alternative Step 4
Add trimmed mean or median as defense mechanism against poisoning attacks https://www.usenix.org/system/files/sec20summer_fang_prepub.pdf
- Other papers use KRUM: https://arxiv.org/pdf/1811.09904.pdf
- However, this does require a reasonably consistent database shared between all participants; trusthchain seems insufficient for this purpose
And do something else to prevent Sybil attacks
- E.g. PoS: https://arxiv.org/pdf/1811.09904.pdf

## Step 5
Do something to guarantee user privacy
- E.g. differentially private noise / Shamir secrets: https://arxiv.org/pdf/1811.09904.pdf

## Step 6
Replace SGD (that everyone uses, why???) with something way better https://ruder.io/optimizing-gradient-descent/index.html#whichoptimizertouse

# Could-haves