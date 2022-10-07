SEMESTER 2 CHANGES:

# Level Art (tile maps)


We're no longer building maps from tile maps, instead we have a house layout design and each room will be drawn individually and placed together on a tile map to be placed into the scene.

Each square on the grid is saved as a PNG when making a tile palette in Unity, except for transparent tiles. Thus, the purple tiles are registered and can be drawn over if new furniture needs to be added to the tile map.

Furniture that is going to become a _**prefab**_ needs to be whole, so it should be saved on a separate image so it isn't split into parts by the grid.

Furniture that will have _**collision**_ such as the book cases, chairs and tables need to be separated from the floor/walls and added onto a new layer in the grid within the scene's hierarchy. 

![Capture](https://user-images.githubusercontent.com/98629617/193447138-f5b6590c-c1bf-4582-8df4-998e038116d2.PNG)


# Size Consistency

- Tiles should slot onto a 32x32 grid
- Walls are 3 tiles tall
- Always place the PC in the scene to ensure the sizing isn't off

# Shop

This is where players will interact with ghost customers and deliver their orders
- Cash register
- Bakery displays
- Door bell

# Kitchen

Where the magic(al baking) happens
- Oven
- Stove
- Prep station
- Refinery (cauldron/alchemy table)

# Greenhouse

Where the player grows and picks ingredients

- Will need to be able to interact with all 11 ingredients

# Pantry

Where pre-picked ingredients live
- Shelf interaction

# Living Area

No function, just makes it look like a complete house


# Level Technical (Scene Requirements)

((needs to be added to by a programmer or someone who knows what they're doing lol)

_**Technical Items**_

* Game Manager - place [gameobject] into [blahblah] slot, etc.
* UI Manager

_**Asset Prefabs**_

* Player Prefab
* Cauldron Prefab
* Crop Prefabs
* Pantry Prefab

# Layering in Unity
For the tile map, each layer is a new 2D rectangular grid in the hierarchy. In the inspector under Tilemp Renderer and Order Layer set the numbers from 0-however many layers you need. If it requires collision, you can add a 2D Tilemap collider component to the square tiles and make edits if necessary so the collider matches the object.

Layering non-tilemap objects is possible if the Game Object has a Sprite Renderer component using the same technique as above.


**_Below is a guide to which layers should be in what order from bottom (0) to top._**

**Grids:**
* [Tiles] Background
* [Tiles] Floors
* [Tiles] Walls
* [Tiles] Furniture Behind
* [Tiles] Decorations Behind
* [Prefab] Environment Prefabs Behind
* [Prefab] Character
* [Prefab] Other
* [Tiles] Furniture Front
* [Tiles] Decoration Front




_**Other**_

# SEMESTER 1:


# DETAILS
The level designs were created in a 200x200 (small), 250x250 (medium) and 300x300 (large) format for a 20, 25 and 30 10x10 block grid ensuring everything was scaled correctly.

# SMALL LEVEL DESIGNS

## Design 1
![Small_Maps_1](https://user-images.githubusercontent.com/13725417/162912991-2432763a-bf16-4bf9-a3c6-6b7a5c729e3c.png)

## Design 2
![Small_Maps_2](https://user-images.githubusercontent.com/13725417/162913049-729814de-36fb-4265-993b-348d0568e151.png)

## Design 3
![Small_Maps_3](https://user-images.githubusercontent.com/13725417/162913057-935e277d-40c2-4714-8aaf-b0dcb8c16250.png)

## Design 4
![Small_Maps_4](https://user-images.githubusercontent.com/13725417/162913064-9e11ebb5-2ef2-4cba-ab6c-4b43757be465.png)


# MEDIUM LEVEL DESIGNS

## Design 1
![Medium_Maps_1](https://user-images.githubusercontent.com/13725417/162913088-153ebf24-3798-4c3b-9bcb-2eb4ebb7191a.png)

## Design 2
![Medium_Maps_2](https://user-images.githubusercontent.com/13725417/162913100-714f7d46-ae0d-449e-b433-1b9ec83ef352.png)

## Design 3
![Medium_Maps_3](https://user-images.githubusercontent.com/13725417/162913111-9b7a2c74-d4fe-4dee-84c2-2098458c82f5.png)

## Design 4
![Medium_Maps_4](https://user-images.githubusercontent.com/13725417/162913121-17567231-97c6-451a-b105-57cb85c4b093.png)


# LARGE LEVEL DESIGNS

## Design 1
![Large_Maps_1](https://user-images.githubusercontent.com/13725417/162913201-11362013-b541-4829-88cf-4de1a117bf9b.png)

## Design 2
![Large_Maps_2](https://user-images.githubusercontent.com/13725417/162913189-df18fdaf-7a3a-4d31-95e1-b5f9c5886437.png)

## Design 3
![Large_Maps_3](https://user-images.githubusercontent.com/13725417/162913178-4d8ba749-1030-4f08-89a6-1d52cfa39336.png)

## Design 4
![Large_Maps_4](https://user-images.githubusercontent.com/13725417/162913167-bd94f537-2155-4aea-904e-2b376dedee42.png)

