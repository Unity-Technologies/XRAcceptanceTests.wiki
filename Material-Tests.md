**Purpose**: These tests target the Standard Surface shader, Render Textures, render buffers, and other common material setups. 

**Test Setup**: Each rotating cube is an individual test identified by the label in front of each cube.  

**Test Method**: Compare the materials to the images and descriptions below.  



## Standard
Expected Result: The cube’s surface should be gray and specular highlights should be apparent as the object rotates. 

<img src="https://github.com/Unity-Technologies/XRAcceptanceTests/blob/2018.3/Documentation/materialsStandard.png" alt="drawing" width="200"/>

## Transparent
Expected Result: A small opaque orange cube should be visible inside of a larger transparent orange cube.

<img src="https://github.com/Unity-Technologies/XRAcceptanceTests/blob/2018.3/Documentation/materialsTransparent.png" alt="drawing" width="200"/>

## Stencil
Expected Result: An opaque dark gray cube should have a square window facing the user.  The inside of the cube should appear to be orange.  A second smaller opaque orange cube should be visible through the window inside of the dark gray cube.

<img src="https://github.com/Unity-Technologies/XRAcceptanceTests/blob/2018.3/Documentation/materialsStencil.png" alt="drawing" width="200"/>

## Set Target Buffers
Expected Result: Each face should have a thin uniform border while the interior should contain a gradient from orange at the center to black near the edges.  The intensity of the interior faces should pulsate - starting completely black and transitioning to an orange gradient.

<img src="https://github.com/Unity-Technologies/XRAcceptanceTests/blob/2018.3/Documentation/materialsSetTargetBuffers.png" alt="drawing" width="200"/>

## Render Texture
Expected Result: An orange square should rotate clockwise on each face of a cube.

<img src="https://github.com/Unity-Technologies/XRAcceptanceTests/blob/2018.3/Documentation/materialsRenderTexture.png" alt="drawing" width="200"/>

## GPU Instancing
Expected Result: A large orange cube should be visible in both eyes.

<img src="https://github.com/Unity-Technologies/XRAcceptanceTests/blob/2018.3/Documentation/materialsGPUInstancing.png" alt="drawing" width="200"/>

