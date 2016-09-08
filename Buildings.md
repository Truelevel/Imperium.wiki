# Buildings

### 1) Granary

A granary is a storehouse for threshed grain or animal feed. Its basical building, which helps to produce food at the city.


### 2) Sawmill

A sawmill is a facility where logs are cut into lumber. Its basical building, which helps to increase production at the city.


### 3) Market

An actual place where buyers and sellers interact to trade goods. Its basical building, which helps to increase gold income at the city.

###Formulas for basical buildings:

level = level of building

Output: 
_level * (6 + level * 4)_  (granary: food, sawmill: production, market: gold)

Cost:
_level * 40 * (1 + (level - 1) * 0.85)_  (production)

_Maintance = level_ (gold)