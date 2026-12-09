# GAME_PROGRAM-EX--1
## NAME: SRIHARIKUMAR K
## REG NO: 212225230273

## Implementing Various Effects in a Material Using Unreal Engine

### Aim
To create and implement a material in Unreal Engine by modifying its Base Color, Metallic, Roughness, and Emissive properties to achieve different visual effects.

### Experiment Description
This experiment demonstrates how to create a custom material in Unreal Engine and apply it to a 3D sphere. Various material properties are modified to achieve a golden metallic, reflective, and emissive appearance.

### Software Requirements
- Unreal Engine
- Unreal Engine Material Editor

### Implementation

**1. Creating the Material**
- Open Unreal Engine and navigate to the Content Drawer.
- Create a new Material and name it `M_GoldenMaterial`.
- Open the Material Editor.

**2. Configuring Base Color**
- Add a `Constant3Vector` node.
- Set the RGB values to create a golden color.
- Connect the output to the Base Color input.

**3. Configuring Metallic**
- Add a Constant node.
- Set its value to `1.0`.
- Connect it to the Metallic input to achieve a metallic surface.

**4. Configuring Roughness**
- Add another Constant node.
- Set its value to `0.0`.
- Connect it to the Roughness input to achieve a smooth, reflective surface.

**5. Configuring Emissive Color**
- Add a `Constant3Vector` node and select a bright golden color.
- Add a `Multiply` node to control the emissive intensity.
- Connect the golden color to the first Multiply input.
- Add a Constant node with a value of `3.0` and connect it to the second Multiply input.
- Connect the Multiply output to the Emissive Color input.
- This produces a golden self-illuminating effect.

**6. Applying the Material**
- Save and apply the material.
- Add a Sphere to the Level Viewport.
- Drag and drop the created material onto the sphere.
- Observe the metallic reflections and emissive appearance.

### Material Properties

| Property | Value | Description |
|---|---|---|
| Base Color | Golden Yellow | Defines the golden surface color |
| Metallic | 1.0 | Produces a metallic appearance |
| Roughness | 0.0 | Creates a smooth, reflective surface |
| Emissive Color | Golden × 3.0 | Produces a self-illuminating effect |

### Output

### Screenshots

| Golden Metallic Sphere | Material Editor Graph – Metallic |
|:---:|:---:|
| ![Golden Sphere](https://github.com/user-attachments/assets/e82798bd-1d4c-4d6b-bef4-c7608d52360c) | ![Metallic Material Graph](https://github.com/user-attachments/assets/bbfe7aba-b9f6-4237-a8b7-669ec9059c18) |
| **Golden Emissive Sphere** | **Material Editor Graph – Emissive** |
| ![Golden Emissive Sphere](https://github.com/user-attachments/assets/e489356c-0bf8-4b44-b54c-ba7922799ac3) | ![Emissive Material Graph](https://github.com/user-attachments/assets/19144d13-a2bf-447e-8552-efa923447692) |


### Result

Successfully implemented a custom golden metallic and emissive material in Unreal Engine by modifying Base Color, Metallic, Roughness, and Emissive properties and applying the material to a 3D sphere.
