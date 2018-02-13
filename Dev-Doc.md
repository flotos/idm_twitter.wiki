- Technicals choices
- DSL Grammar explanations

# Technical choices
### Xtext
We decided to use XText instead of Jetbrains MPS because we studied it in our IDM lessons, whereas MPS is totally different and we thought that improve our knowledge is a better idea

### Java
After the choice of XText, Java is the natural environment to use it

### Github
Github is one of the best versionning tools and most of our team knew how to use it

### Google API
We decided to use Google API which allows us to get the coordinates of a country

### Twitter API
Twitter's API is needed because our goal is to get some tweets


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