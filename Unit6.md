Chris Martinez
July 6, 2026


The question I chose is:
 In Chapter 13, the rocket ship fires bullets to destroy the alien spaceships. This is accomplished by using the sprite utility groupcollide(). Search the pygame documentation or other resources on the web and discuss this method does.


In chapter 13, the ship fires bullets to destroy alien spaceships. In the development world, especially in game development, to check whether an object touches or collides with another object, one will have to use the function or the sprite utility pygame.sprite.groupcollide().

To go more in-depth, this function checks the two groups of sprites at the same time, and this is done by looking at their boundary boxes, which are called reacts, to see if the two overlap. For this function to work, it needs four parameters in total, two sprite groups, and two true or false switches/Booleans called dokill1 and dokill2.

If a developer sets a do_kill to true, pygame deletes any sprite in that group if they overlap. So, in our case, if the bullet hits the alien spaceship, then both the bullet and the alien spaceship get deleted to make the game fair. After this, it will return a dictionary of the collisions.
