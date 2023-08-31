## HLD

![EchoTrade.app HLD](https://github.com/echotrade-app/whitepaper/assets/20872780/eb952e9e-e13e-486c-a9b6-f4c323a2a321)

## Critical Flows

### Create Basket

1. Traders request EchoTrade to create a Basket.
2. EchoTrade deploys a new Basket on the network and designates the ECTA address as the Administrator.
3. EchoTrade then calls the ECTA to add the new Basket by address.
4. The ECTA checks the superadmin address, and if it matches, it approves the new Basket.

### Investing in the Basket

1. An investor requests permission from EchoTrade, providing the amount and desired Basket. EchoTrade verifies the investor's eligibility and returns a signature to the investor.
2. The investor approves the amount from the base contract (usually USDT) to the Basket's address.
3. The investor calls the Basket contract with the amount and signature.
4. The Basket validates whether the signature comes from the Basket Administrator or its assistant.
5. The Basket transfers the amount from the investor's account to itself, updating its state. The invested funds are queued to be locked during the next profit sharing event. These funds are also instantly withdrawable if the investor changes their mind.

### Basket Profit Sharing

![Basket Profit Share Diagram](https://github.com/echotrade-app/whitepaper/assets/20872780/d016e021-0314-453d-a213-bb4aa141c25b)

#### With Profit

1. After the trader achieves profit through trading, they request a profit sharing event.
2. EchoTrade validates the profit amount and creates a signature to trigger the profit sharing function.
3. A history of trading activities, including positions and orders, is deployed on IPFS, and its CID is recorded.
4. The trader or EchoTrade calls the ProfitShare function of the Basket Contract.
5. The Basket validates the signature and data. Based on constant properties like trader success fee and admin success fee, the respective accounts are credited with their share of the profit. The investors' profits are distributed according to their locked amounts during the current iteration.
6. The Basket locks the queued funds awaiting participation in the profit sharing.
7. The Basket releases requested funds from the locked amount for investors who wish to withdraw their main funds.

#### With Loss

1. If the trader experiences losses through trading, they request a Lost Fund event.
2. EchoTrade validates the lost amount and creates a signature to trigger the lost amount function.
3. Similar to profit sharing, a history of trading activities is deployed on IPFS with its CID.
4. The trader or EchoTrade calls the ProfitShare function of the Basket Contract with a negative value.
5. The Basket validates the signature and data, then reduces the base funds of each investor based on their share of locked funds.
6. The Basket locks the queued funds awaiting participation in processing.
7. The Basket releases requested funds from the locked amount for investors who want to withdraw their main funds.

### ECTA Profit sharing

1. When the Baskets accumulate profits, they use their constant properties to deduct a portion of the gained profit from the SuperAdmin account, which corresponds to the ECTA address.
2. ECTA gathers profits from each Basket and allocates them among ECTA holders who have staked their tokens.
3. Each holder's share of the profits can be withdrawn at any time, providing them with the flexibility to access their earnings.

### Withdraw

#### Withdraw Profit

- Investors' profits are always withdrawable at any time, as they are distributed through the profit sharing process.

#### Withdraw Fund

1. An investor requests the Basket Contract to release their locked funds, either fully or partially.
2. The released funds become available during the next profit sharing event.
   - If the next profit sharing call results in a negative value (loss of base funds), it impacts the requested amount. For example, if you have 100 units locked as funds and request the release of 50 units, and the profit sharing results in a negative value, your share could become -20 units in total. In this case, you will have 40 units released and 40 units remaining locked in the Basket.

> Both queued funds and released funds can be withdrawn at any time.
