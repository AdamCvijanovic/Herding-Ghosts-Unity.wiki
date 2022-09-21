# Aseprite Steps


**How to Animate**

First off here's a tutorial on how animating works in Aseprite https://youtu.be/B0enS9BJne4 


Separate moving parts on your animation into different Layers, as you can see in the image where I have the body parts separated. You can also select and add tags to your keyframes to separate them as in the below image. Please keep it organised and readable so the person putting the animation together in Unity can understand it. 
For reference: Character Walk is 6 frames. It doesn't need to be detailed. 

![Aseprite_Timeline](https://user-images.githubusercontent.com/98629617/191431785-0efd681c-bfe0-4763-9c56-b27745b2f08d.PNG)

**Export**
Export as a horizontal strip.

![Aseprite_Export](https://user-images.githubusercontent.com/98629617/191432722-40d32715-1aab-4904-bc9c-d2f448a4676d.PNG)


# Sprite sheet

Set canvas to the resolution of the sprite (32x or 64x). Times it by how many frames there are in the animation.
3 frame walk example:

![WalkSheetExample](https://user-images.githubusercontent.com/98629617/185566651-f0f0f0be-f816-48d0-ad51-f4417d022330.png)

# Unity Setup

In Unity on the sprite sheet asset:
- Select "Multiple" sprites and slice them by the resolution of the sprite (64/32/24)
- The rest have the same settings as in the Style Guide
- Open "Animation" and "Animator" windows
- Make a new animation file, title it something specific ie Player Walk Left/right/up/down, Ghost Customer Idle, etc. and place in it's own folder
- Click on the sprite sheet asset to open and view sliced frames
- Place frames along timeline and space them so it looks good


# Animations Required

*Player*
- Walk
- Idle
- Concentrating
- Victory pose
- Failed recipe 

*Ghost Cat*
- Kneading dough
- Idle

*Ghost Dog*
- Walk

*Customer*
- Walk/floating

*Food cooking*
- Cauldron stir/bubbles
- Oven on/off
- Sparkle on finished food

*Crops*
- Sprouts
- Almost
- Fully Grown
# Objects
![cauldronAnimation](https://user-images.githubusercontent.com/13725417/166406713-0f56ffa2-b5a5-492f-aea3-f8677104dc77.png)
![broomAttack_Large](https://user-images.githubusercontent.com/13725417/166406721-1b214ddc-b16c-40ad-93da-c2b08133da18.png)
![broomAttack_Small](https://user-images.githubusercontent.com/13725417/166406723-a0a9963d-262f-49ee-ba5b-7db3c584795f.png)

# Items
For Items that the player can pickup such as the broom or the salt shaker the objects will have an animation where they slowly bob up and down with a outline glow that dims and brightens in time with the bobbing. This can be implemented by animating transforms in Unity or sprite animation sheets.
