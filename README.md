# Blender USD Layer Exporter

This is an experiment/demonstration of how to track changes made by users in Blender to contribute to an overall USD composition. To make this possible, a change to blender is required, from this [Pull Request](https://projects.blender.org/blender/blender/pulls/146239). The linked PR adds a new metadata property created during USD import, to track the prim path from the source usd file. Using this metadata we can compare changes between the source USD file and the initial export from blender. By running the `generate_usd_layer.py` script we can generate a USD layer with only the changes made. 

# PreRequisites  
 - **Blender** You must use the custom linux build of blender is included in this repo otherwise you will need to compile yourself by checking out the [branch](https://projects.blender.org/TinyNick/blender/src/branch/feature/usd-add-source-prim-metadata) and following [Blender's Build Guide](https://developer.blender.org/docs/handbook/building_blender/).

 - **UsdView** You can install `usdview` by following the instructions on [Pixar's OpenUSD Repo](https://github.com/PixarAnimationStudios/OpenUSD)

# Usage

1. Open the `source.usda` file in `usdview` to observe the current state of the file. 

    <img src="media/step_1.png" alt="Step 1" width="600px">


2. Launch Blender opening the `test.blend` file included in this repo (or import `source.usda` into a new file), and modify the cubes location, rotation or scale.

    <img src="media/step_2.png" alt="Step 2" width="600px">


3. Export using `File>Export>Universal Scene Description (.usd*)` to this repo's directory under `export.usda` 

4. Run the script using `python generate_usd_layer.py` which will create the `layer.usda` file.

    ```
    # Example of layer.usda

    #usda 1.0
    (
        subLayers = [
            @source.usda@
        ]
    )

    over "World"
    {
        over "cube_01"
        {
            over "Cube"
            {
                double3 xformOp:rotateXYZ = (-13.0, -1.8, 35.27)
            }
        }
    }


    ```
5. Open the `layer.usda` file in `usdview` to view the changes

    <img src="media/step_4.png" alt="Step 4" width="600px">

