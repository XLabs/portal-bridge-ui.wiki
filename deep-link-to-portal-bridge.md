# Deep linking to portal bridge

## Goal

What if I want to share a link on social media or to a friend so her/he can start bridging between chains?

Well to do that I could use two mechanisms at the portal bridge that we are going to show you here:

### Path URL

We support an URL with the following format: www.portalbridge.com/**<source-chain>**/from/**<target-chain>** that will let you land to portal bridge with the **source-chain** and the **target-chain** pre-selected.

Examples: 

- https://www.portalbridge.com/aptos/from/sui
- https://www.portalbridge.com/near/from/bsc
- https://www.portalbridge.com/ethereum/from/arbitrum

this will redirect you to a query param based url (see below).

### Query Params 

On the other hand, we also support an URL with the following format: www.portalbridge.com/#/transfer?sourceChain=**<source-chain>**&targetChain=**<target-chain>** that will let you land to portal bridge with the **source-chain** and the **target-chain** pre-selected.

- https://www.portalbridge.com/#transfer?sourceChain=sui&targetChain=aptos
- https://www.portalbridge.com/#transfer?sourceChain=bsc&targetChain=near
- https://www.portalbridge.com/#transfer?sourceChain=arbitrum&targetChain=ethereum

> Not supported (at this moment): asset or coin pre-selection

## What chain names could you use?

All the chain names listed [here](https://github.com/wormhole-foundation/wormhole/blob/main/sdk/js/src/utils/consts.ts#L1)

## What about ids?

Also you could use the ids from the previous list to redirect replacing the name with the id.

Example:

- https://www.portalbridge.com/arbitrum/from/bsc
- https://www.portalbridge.com/23/from/4

- https://www.portalbridge.com/#transfer?sourceChain=bsc&targetChain=arbitrum
- https://www.portalbridge.com/#transfer?sourceChain=4&targetChain=23

where 4 is bsc id at https://github.com/wormhole-foundation/wormhole/blob/main/sdk/js/src/utils/consts.ts#L6
and 23 is abritrum id at https://github.com/wormhole-foundation/wormhole/blob/main/sdk/js/src/utils/consts.ts#L25
