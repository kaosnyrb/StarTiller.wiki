Welcome to the StarTiller wiki!

Here is a quick overview of how to use Startiller.


# Creating a Seed Plugin
There is a seed plugin in the release.

Startiller works by laying out packins based on proc gen.
Before building Startiller scans the selected plugib for packins that match have a editorid that contains one of the types defined in the generator.

For example the Fort generator looks for to_pck_wall_ which then finds all the packins that match that editor id.

When we are placing packins on the map we select one at random and remove it from the pool. This allows for a limitless amount of wall packins to be made which will be used in generations.

If an packins editorId contains "reuse" then it wont be deleted from the pool. This prevents you running out of packins to place.

We also include a worldspace that is cloned as a base to work on. We also grab the BTD file to copy over the terrain info

Squishing the formIds
Startiller currently has an issue where it doesnt like gaps in the formid distrubion. To fix that load the seed ESM in xEdit and rightclick on the esm and hit Renum er formids. This will squish the IDs into proper shape.

Backup -> Test -> prefab cycle


Making a POI Playable


Creating a new generator