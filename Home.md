# Bitcoin mining calculator #

## Team Members ##
*

## Project description ##
Our project will use a bitcoin API from blockchain.com to track the hashrate of the bitcoin network. the hashrate translates directly into mining difficulty, which translates into how much electricity will be needed to mine 1 bitcoin. 

Using this info, alongside info from utility company API's, and other energy API's (solar, wind, gas, etc) we will acquire the users cost for a kilowatt hour, and calculate how many kilowatt hours they will need to use to mine 1 bitcoin (given the current hashrate). Having this info we can tell the user, based on which miner they are using, approximately how much it will cost them to mine 1 bitcoin. 

The UX/UI will prompt the user to input their location, and desired model of miner (antminer S9, dragonmint miner, etc). Using only these 2 inputs from the user, we will generate a bar graph. The bar graph will display the cost for 1 bitcoin with their local utility company, and the other bars will display alternative energy sources like wind, solar, and natural gas. This will let the user know how much of a difference they might make by switching to renewable energy. This charting library (most likely D3) will be our new technology for the project. 

## APIs Used ##
*
## Task breakdown ##
1. 