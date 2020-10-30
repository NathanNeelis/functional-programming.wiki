## Research Case

**Main research question: At which train stations are you able to park your car?**  
> Assumption: I think you can park your care more often at smaller train stations. For the bigger ones you usually have P+R parking places outside the city center to reach it.

**Sub question 1:** Can you also recharge your parked car?   
> Assumption: I think there will be at least 4 electric charge parking spots for each parking area. But I also think this number will increase if the total amount of parking spots increases. Let's say 2 electric for each 150 parking spots.

**Sub question 2:** Are you able to park your car if you are disabled?   
> Assumption: This has to be a must. But often there are only like 2 or 3 disabled parking places. I'm intrigued to find out if there are more on bigger parking area's.

**Sub question 3:** Where can you grab a OV-fiets after you parked your car?
> Assumption: In The Netherlands you can rend a bike at train stations, these are called an OV-fiets. I assume if you can park your car there would be 5-10 bikes available to enter the city center from there on out.

**(Optional) Sub question 4:** Which P+R is the best parking spot for visiting Amsterdam Central station?
> Assumption: That depends on price and location with a decent public transport option. I know for a fact that the one in Amsterdam Noord is a decent one, although I don't know much about the other P+R's.

### Which data do I need?
#### mandetory
**Parking areas locations**  
Variables: location  
Dataset: [Geo parkeer garages]([RDW dataset: GEO Parkeerkarages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34)  
Dataset: [RDW dataset: Geometrie gebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7)  
Dataset: [NS API - P+R locations](https://apiportal.ns.nl/docs/services/Places-API/operations/autoSuggest)  

**Electric charge and disabled parking spaces**  
Variables: total amount parking spaces, electric charge parking spaces, disabled parking spaces.  
Dataset: [RDW dataset: Specificaties parkeergebieden](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s)  

**NS station locations**  
Variables: location  
Dataset: [NS API - Places](https://apiportal.ns.nl/docs/services/Places-API/operations/autoSuggest)   

**OV Fiets locations and amount**  
Variables: Location, amount  
Dataset: [NS API - Places](https://apiportal.ns.nl/docs/services/Places-API/operations/autoSuggest)   


### Concept
Making a geographical map for parking places near train stations and inform the reader about electric charge spots and the amount of disabled spots.  

![station](https://user-images.githubusercontent.com/55492381/97205202-6d970580-17b7-11eb-897c-123833afc26b.jpg)


