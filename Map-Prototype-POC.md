# POC Transportation and Map
This is a POC on how we will set up a protype for Maps
We would need the use of Maps to determine places where buildings can be place, what distance lies between different buildings.
Additionally the map should indicate factors of different efficiency of productions or for cities where goods can be sold.`

## Map Layout
The Map is divided as a grid and the distance from any grid to it's neighbor is one. The each section of the grid contains information about the given properties.

## Properties
each section can have:
- optional a city population as uint (ℕ) 
- optional a name e.g. city name
- different properties where each can range from 0-255 (so that they can displayed a color values on a map later)
  - Agriculture
  - Raw materials
  - Forestry
### City
in a city processed goods can be sold, depending on it's size
a city has:
- a population --> determents how fast items can be sold
- a name 

the city is linked as a special entity on the map, so that it's more scalable to add additional content for the city
 
## Distance
The Distance between each section is 1
Land Transportation can only move vertical and horizontal not diagonal
Air Transportation can move diagonal

## Example Map
![GridMap drawio](https://github.com/user-attachments/assets/70fea52b-a749-4e73-95bb-45584339111a)

### Database Changes 
buildings table will get 2 additional fields long / lat to determine it's position:
new buildings Table:
```sql 
Table buildings {
  id int [pk, increment] 
  user_id int [not null, ref: > users.id]
  def_id int [not null, ref: > def_buildings.id]
  name varchar
  time_build timestamp [not null]
  lan int
  lat int
  foreign key (lan, lat) references map(lan, lat)
}
```

2 new Tables will be created map and city: 
adjust one map point to multiple productId
```sql
Table map {
  lan int
  lat int
  name varchar
  city_id int
  primary key (lan, lat)
  foreign key (city_id) references city(id)
}

Table city {
  id int [pk]
  name varchar
  pop int [not null]
  lan int [not null]
  lat int [not null]
}

Table rel_product {
  lan int [pk]
  lat int [pk]
  prouctId int [pk]
  value int
}

```
![Screenshot 2025-02-24 224712](https://github.com/user-attachments/assets/cd8c9410-14a1-4739-a69f-1516840ddceb)

## Additional Services
There should be new endpoints for the map for the user to interact with it
the following new endpoints should be created:
- get cities --> get location/name/population of cities
- get map
- get map section

in addition a admin service should be created that allows the admin to interact with the map in a GUI and adjust it.
