## 1. Outline 📕
Basically, we implement our solar system, by modeling Sun, Mercury, Venus, Earth, Moon, Mars, Jupiter, Saturn, Uranus, Neptune, etc...

The user can move around this space from the perspective of the spaceship.

Add interactions with collision effect and blackholes 

## 2. Key features 💡
1) User can actively explore outer space by flying spaceship
2) Controlling spaceship's perspective, planet's rotation and revolution speed
3) Movable objects and events such as blackhole that resets current progress
4) Could be used as educational purpose of learning solar system

## 3. Implementation details 📝
**1) Spaceship** 🚀
* spaceship object load
* spaceship movement arrow keys
* Implementation of various viewpoints

**2) Solar system modeling** 🌞
* Create a sphere geometry object to create the sun and planets
* The material of all planets is set to _MeshPhongMaterial_
* Size, position, and rotation speed of the planets are set according to a proportional relationship
https://user-images.githubusercontent.com/50551231/200167309-bbcac030-ba65-427d-86fd-9207dbb0f675.mp4


**3) Player UI** 🤷‍♂️
* User can control revolution speed and rotational speed
https://user-images.githubusercontent.com/50551231/200167316-eceff0b2-0c26-453c-9540-12017a4c3346.mp4
* When the spaceship is within a certain planet radius, planet information is output.


**4) Object interaction** 🌠
> Blackhole
* Create a class that control the movement of blackhole
* Move the position of the object in the spot closest to the spaceship
* Control collision event by calculating distance between objects

> Asteroid
* Objects orbiting between Mars and Jupiter using gltf model
* Effect on collision with spaceship (Three.js fog event)
* Random location & scale in each object

<img width="426" alt="image" src="https://user-images.githubusercontent.com/50551231/200167270-d5c60ffa-6158-451c-af17-dc0637fd32ff.png">

## 4. Use tips ⁉
* W, A, S, D : User's up, down, left, right move
* Q, E : Adjust the y position of the spaceship
* Shift, Ctrl : Up or down the speed of the spaceship
* With perspective button, switch first person/third person/overall perspective

https://user-images.githubusercontent.com/50551231/200172653-d974e7f1-f5db-4fc7-b13d-5b52c4f92007.mp4


