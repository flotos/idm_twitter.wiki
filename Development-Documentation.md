- Technicals choices
- DSL Grammar explanations

# Project setup
Clone the project
```git clone https://github.com/flotos/idm_twitter.git```
## For the DSL
Import every project from `/dsl` in your workspace.
Generate the XDSL, and then run the new Eclipse to try out the DSL.

# Technical choices
### Xtext
We chose XText for various reasons :
* The team is already efficient on Java
* XText has already been studied, so the team has a common ground in it.
* Alternatives did not have additional required features.

### Java
After the choice of XText, Java is the natural environment to use it.

### Github
Github is a stable and efficient git host and gather multiple productivity tools and most of our team knew how to use it.

### APIs
* Google map and geolocalisation : We decided to use Google API to get the coordinates of a country from its name, as the Twitter API requires geo-coordinates.
* Twitter : Twitter's API is needed to gather the hashtags frequencies to compare.

### Web technologies
* D3, three.js: Efficient vector-based displays with multiple map libraries and templates available.
* Firebase: Easy real-time database with wrapper for Java and Javascript. Allows to place listeners on the database.

# DSL Grammar Specifications
We need to declare lists of hashtags and countries, and reuse them to generate multiple maps.
This is why we chose to make those lists instantiable.
Then, a query is made to create a map.

This is an example of this grammar : 

```
tags presidents [ #trump:blue, #hillary:green ]
tags hockeyTeams [ #sharks:blue, #otter:red ]

countries northAmerica [ country USA, country Canada ]

map USElection displays presidents in northAmerica
map hockeyTrend displays hockeyTeams in northAmerica
```