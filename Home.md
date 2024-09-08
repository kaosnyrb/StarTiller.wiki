Welcome to the StarTiller wiki!

Here is a quick overview of how to use Startiller.


Creating a Seed Plugin
Startiller works by laying out packins based on proc gen.
Before building Startiller scans the selected plugib for packins that match have a editorid that contains one of the types defined in the generator.

For example the Fort generator looks for to_pck_wall_ which then finds all the packins that match that editor id.

When we are placing packins on the map we select one at random and remove it from the pool. This allows for a limitless amount of wall packins to be made which will be used in generations.

If an packins editorId contains "reuse" then it wont be deleted from the pool. This prevents you running out of packins to place.



Squishing the formIds


Backup -> Test -> prefab cycle


Making a POI Playable


Creating a new generator