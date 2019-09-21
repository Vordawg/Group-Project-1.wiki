# Bitcoin mining calculator #

## Team Members ##
* Ivor Wallace, 
* Owais Master, 
* Talib Shaikh, 
* D. Rafael Hermoso 

## Project description ##
Our project will use a bitcoin API from blockchain.com to track the hashrate of the bitcoin network. the hashrate translates directly into mining difficulty, which translates into how much electricity will be needed to mine 1 bitcoin. 

Using this info, alongside info from utility company API's, and other energy API's (solar, wind, gas, etc) we will acquire the users cost for a kilowatt hour, and calculate how many kilowatt hours they will need to use to mine 1 bitcoin (given the current hashrate). Having this info we can tell the user, based on which miner they are using, approximately how much it will cost them to mine 1 bitcoin. 

The UX/UI will prompt the user to input their location, and desired model of miner (antminer S9, dragonmint miner, etc). Using only these 2 inputs from the user, we will generate a bar graph. The bar graph will display the cost for 1 bitcoin with their local utility company, and the other bars will display alternative energy sources like wind, solar, and natural gas. This will let the user know how much of a difference they might make by switching to renewable energy. This charting library (most likely D3) will be our new technology for the project. 

## APIs Used ##
* https://www.blockchain.com/api
* https://developer.nrel.gov/api/cleap/v1/cities
* https://developer.nrel.gov/api/cleap/v1/energy_expenditures_and_ghg_by_sector

## Task breakdown ##
1. capture user data (location and model of bitcoin miner).
2. the users submitted location data is used in the AJAX call to https://developer.nrel.gov/api/cleap/v1/cities to pull their local utility data.
3. that call forwards to this API https://developer.nrel.gov/api/cleap/v1/energy_expenditures_and_ghg_by_sector to retrieve the megawatt cost, which we divide by 1000 to get the kilowatt hour cost for the user in their district. 
4. using the captured user data on the model of miner they are using, the cost to run their miner in their utility district is compared to the current hash-rate of the bitcoin network. 
5. the higher the hash-rate, the more kilowatt hours required to mine 1 btc, the lower the hash rate, the lower the kilowatt hours. using an equation (yet to be written, or google foo'd) we will determine an approximation of the amount of kilowatt hours required for the user to mine 1 bitcoin, and what that will cost them if they are using their local utility company.
6. in a bar graph, we will display this value, alongside the values of alternative energy sources like wind, solar, and natural gas, using these three API's: 
A)#
B)#
C)#
 