## Research Case

**Main research question: Are at some cities the P+R parking area's more often paid services than in other cities?**  
> Assumption: Yes, I think there is a difference. I expect to see a difference in bigger cities to have more paid services than smaller cities. To refer to an area in The Netherlands I think that the "Randstad" has more paid P+R services than outside the Randstad. For people unknown with the term "The Randstad", this is the area in The Netherlands with the biggest cities in a chain.

**Sub question 1:** Are there more free P+R parking services outside of the Randstad?  
> Assumption: Because you can park your car better at the centrum of the cities outside of the Randstad I think in order to promote the P+R parking area's they probably are free or at least very cheap. Otherwise, why bother parking your car outside the city center.

**Sub question 2:** Are there more paid P+R parking services inside the Randstad than free P+R services?  
> Assumption: So looking at it from the other side, I might get surprised here that there actually are more free or cheap P+R parking services than paid ones because the Randstad cities try to keep the cars out of the city center at all costs. I'm intrigued!

**Sub question 3:** Are there more P+R parking area's near cities in the Randstad then there are P+R parking area's near cities outside the Randstad?  
> Assumption: I think that there are more P+R parking areas near cities inside the Randstad because it is so much harder to park your car in the city center of Randstad cities. 

**(Optional) Sub question 4:** Which P+R is the best parking spot for visiting Amsterdam?
> Assumption: That depends on price and location with a decent public transport option. I know for a fact that the one in Amsterdam Noord is a decent one, although I don't know much about the other P+R's.

**(Optional) Sub question 5:** Are P+R parking area's often more paid services in the cities where the income of citizens is higher?
> Assumption: I don't think so, because the P+R is more related to tourism. It shouldn't matter if the citizens have a higher income. The ones that pay at the parking area are often ones from other areas.

### Which data do I need?
#### mandetory
**P+R free parking areas**  
Variables: location (stad), location GPS  
Dataset: [NS API - Places](https://apiportal.ns.nl/docs/services/Places-API/operations/autoSuggest)  

**P+R paid parking areas**  
Variables: location (stad), location GPS, if possible: rate  
Dataset: [NS API - Places](https://apiportal.ns.nl/docs/services/Places-API/operations/autoSuggest)   

#### Optional
**NS station locations**  
Variables: location
Dataset: [NS API - Places](https://apiportal.ns.nl/docs/services/Places-API/operations/autoSuggest)   

**Andere OV services**  
Variables: location 
Dataset: Not yet found one.

**Average income for each city**  
Variables: cities, income
Dataset: There is some CBS data on, but I haven't found out how to extract what I need.


### To do
* Find a way to map the amount of P+R parking places for each city, free and paid.
* Map all paid P+R parking areas on the rate. How much do they cost?

### Concept
I want to create a bar chart for the 9 Randstad cities. That shows the difference in paid and free P+R parking areas. And maybe, if the data is there a difference in rates. I would also like to pick out some cities outside the Randstad and show the difference in paid and free P+R.
  
After that, I would like so like to visualize a geographical map of all P+R parking places. I want to show the difference between paid and free. And I also want to highlight the best P+R spot to visit Amsterdam and maybe other cities.   

OLD concept: Making a geographical map for parking places near train stations and inform the reader about electric charge spots and the amount of disabled spots.  

![station](https://user-images.githubusercontent.com/55492381/97205202-6d970580-17b7-11eb-897c-123833afc26b.jpg)


