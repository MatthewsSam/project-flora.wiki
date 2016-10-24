# Welcome to the project-chloris wiki!

## Introduction to the project
The objective of this project is to create a basic horror game with Godot Engine to showcase the engine's 3D capabilities. We aim to continue to update this project, as new features are added to Godot, but initially we are hoping to complete the first version of this project by the time Godot Engine 3.0 is released.

Before contributing you must familiarize yourself with the project. Be sure that all your commit are done according to the following rules:

1. Always keep the project clean. No unused files or assets
2. Respect the folder structure
3. No copyrighted material in the game (you must have the right to publish all your code)

## Folder Structure

This might not be the best folder structure it's based on the SuperTuxKart project.

* /art/assets All assets, textures 3D objects, gui icons, etc
* /art/media All .blend and sources for art (things that aren't essential to the game but must be there in case we have to re export it)
* /scripts All scripts (gd scripts)
* /worlds All levels and the player scene

We must keep all art related stuff in the art/ folder to be sure we can separate the art folder later if needed

## How to export your asset from blender

1. Create a folder in /art/media/category_of_your_asset/name_of_your_asset
2. Create your object in blender
3. Texture it, put the texture in /art/assets/category_of_your_asset/
4. Export the scene and select the following tags in the blender exporter:
4.0