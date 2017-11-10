# **Star Defenders**



DOCUMENT’S PURPOSE
The purpose of this document is to accurately describe the solution for implementing the current “Tower Defense” game.
This document serves as construction guide for our development team.


DOCUMENT’S CONTENT
The document contains four essential sections:
1. Data modeling - the main used data structures, and the classes schema.
2. Architectural model and component model - contains system’s architecture and describes architecture’s components.
3. User Interface model
4. Testing components


GENERAL DESCRIPTION
This is a simple, Star Wars themed, Tower Defense game. The purpose is to defend the “castle” (in our case, the Rebel Headquarters) for as long as possible: the player has to place and upgrade defensive items, so the score would be as high as possible in the end.




TEAM
Andreea Dobroțeanu - Project Manager & Technical Writer
Alexandra Catrinescu - Software Developer
Cosmin Dragoș Deliu - Software Developer
Iustinian David Coriiu - Software Developer
Octavian Chiriac - Quality Assurance


TECHNOLOGIES
Unity (v5.6) - C#



DATA MODELING

TECHNICAL CLASS DESCRIPTION

Main Container
DefensiveManager - handles the overall background items; should actually have been named GameContainer.
public void Start ()
private void CreateBackgroundContainer()
private void CreateStateContainer()
private void CreateScoreContainer()
private void CreateDefensiveContainers()
public void PlaceDefensiveContainers(int i, Vector3 startPosition)
Defense
TowersManager - this handles the defense management
protected void Awake()
Tower - static defense
public void Upgrde()
public void OnMouseDown()
public void OnMouseDown()
TowerButton - handles the defense selection events
public void OnBeginDrag(PointerEventData eventData)
public void OnDrag(PointerEventData data)
public void OnEndDrag(PointerEventData eventData)
Misc
CameraMovement
private void Update ()
private void GetInput()
private void GetInput()
Point
public Point(int x, int y)
TileScript - grid positioning
public void Setup(Point gridPosition, Vector3 worldPosition)






ARCHITECTURAL AND COMPONENT-LEVEL DESIGN

SYSTEM’S ARCHITECTURE

Our game’s architecture has the following overall structure:
Game container (the DefensiveManager) - the instance that “orchestrates” basically everything:
Life
Coins
Game start/end logic
Decides when an enemy wave should start etc.
Defense - this is actually split in 2 parts:
Static defense - 3 types of upgradeable towers, with 3 levels each;
Dynamic defense - 2 types, with 3 upgrade levels.
Chewbacca
Yoda
They are mostly the same, except that the dynamic defense is moving in a specific area (RotatingTower).
The defense can be bought depending on user’s coins.
The defense items can also be sold.
Each item of this type is better at something: one has better attack speed, another causes more damage, and the most expensive one, of course, has them both.

Enemies 
each enemy has some features, and those are improving with every level;
The WaveSpawner handles which enemies should come in an enemy wave; this one also handles the Enemies creation.
The enemies also have a HealthBar, which should show their life state (how much they have left).



PLANNING: https://www.meistertask.com/projects/fnpa06i3tk/join/ 

