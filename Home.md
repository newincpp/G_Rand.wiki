# Welcome to the G_Rand wiki.


Before explaining anything I want to talk about the philosophy of this project.
I want to write something modern Graphic engine with everyone for everyone who want to make video games or any 3D interactive application with performances.
Why a new engine ? because unreal give you much more than the render, Unity do not give you sources, irrlicht and godot don't have modern rendering techniques like PBR and other illumination techniques... And I don't want to list every engine in the world to say they are not that good.

### So here is the Idea, I bring the philosophy of Linux in a game engine which mean:
* Anyone can pull request
* I will accept every pull request as long as you explain how it make the engine better (don't need to write a giant report...)
* You can fork, copy, extend as you wish
* (When it will reach an usable) you will be able use it in any Free and Commercial project
* If you contribute more than average people I can think about adding you to direct contributor of the project.
* I don't care if you are a close friend or a stranger only your code quality and your communication quality is important if you want to be a part of direct contributor.
* There is a page about coding style, please follow those rules.


### For the direct engine Ideology:
* I want to have extremely simple Object
* Any logic feature must be generic
* Any library not directly linked to the Display API (like X11) of the OS must NOT be dynamically linked.
* The features must be related as much as possible with graphics only (understand "I don't want a 
'do-it all' engine")
* It's okay to drop the support of any old hardware and some not-so-old hardware.
* There a big chance for OpenGL to be dropped when Vulkan will be released.