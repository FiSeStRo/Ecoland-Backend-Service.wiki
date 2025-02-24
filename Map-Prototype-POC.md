# POC Transportation and Map
This is a POC on how we will set up a protype for Maps
We would need the use of Maps to determine places where buildings can be place, what distance lies between different buildings.
Additionally the map should indicate factors of different efficiency of productions or for cities where goods can be sold.`

## Map Layout
The Map is divided as a grid and the distance from any grid to it's neighbor is one. The each section of the grid contains information about the given properties.

## Properties
each section can have:
- a population as uint (ℕ) 
- a name e.g. city name
- different properties where each can range from 0-255 (so that they can displayed a color values on a map later)
  - Agriculture
  - Raw materials
  - Forestry
## Distance
The Distance between each section is 1
Land Transportation can only move vertical and horizontal not diagonal
Air Transportation can move diagonal

## Example Map
![GridMap drawio](https://github.com/user-attachments/assets/70fea52b-a749-4e73-95bb-45584339111a)


