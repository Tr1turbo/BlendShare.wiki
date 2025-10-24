The asset does not contain original vertex properties; the blendshapes are extracted by calculating shape deformation.
Users can easily apply these blendshapes to compatible models.

<img width="500" alt="BlendShapeDataSO" src="https://github.com/user-attachments/assets/fc24421d-6c20-4166-bbbb-509cc4461b48" />


1. Locate the Assets
    After importing the UnityPackage, navigate to the designated folder where the BlendShapes Data assets are stored.

2. Inspect the Asset
   Select the desired asset, then review its properties using the Unity Inspector.

3. Apply BlendShapes
    - Click `Apply blendshapes` to add blendshapes directly to the original FBX file.
    - Click `Apply blendshapes as new FBX` to generate a copy of original FBX and add blendshapes to the copy.
        > Even if the Normals, UVs, and blendshapes of the original FBX are modified, you can still apply blendshapes to FBX.
    - Click `Create Meshes` to generate a mesh asset with blendshapes added.
    This is faster than generating an FBX file but has strict limits, as it does **not allow any modification** of the original FBX.

4. Using Generated Meshes

    When using the `Apply blendshapes as new FBX` or `Create Meshes` option, replace the current mesh in the `SkinnedMeshRenderer` component with the newly generated mesh.

