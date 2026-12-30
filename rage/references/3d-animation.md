# 3D and animation

**Specialties:** hard-surface and organic modeling, texturing, rigging, animation, lighting, VFX, archviz, CAD and 3D printing.

**Settle first:** where it ends up (game engine, still render, video, web, 3D printer), software and version, realistic or stylized, real-world size.

| They say | Professionals say |
|---|---|
| low detail, blocky | low-poly, polygon budget, flat or smooth shading |
| smooth, clean shape | topology, quads, edge flow, subdivision, bevels |
| wrap a picture on it | UV unwrapping, texel density |
| looks like real metal or wood | PBR material: base color, roughness, metallic, normal map |
| fake the fine detail | bake high-poly to low-poly normal map |
| make it move | rig, armature, weight painting, IK and FK |
| moves naturally | timing, spacing, anticipation, follow-through, arcs, easing |
| dramatic light | three-point, rim light, HDRI, key-to-fill ratio |
| looks real | path tracing, global illumination, imperfections, camera settings |
| cloth, smoke, water | simulation, cache |
| repeat it everywhere | instancing, procedural nodes, scattering |
| can be printed | manifold, watertight, wall thickness, overhangs, tolerance |

**Best practice**
- Work from references at real-world scale, with transforms applied.
- Block out proportions and silhouette before detail.
- Set budgets up front: triangles, texture size, render time.
- Animate in passes: blocking, spline, polish.
- For print, set clearances and wall thickness for the actual process and material.

**A strong prompt states:** end use, software, style traits, dimensions, polygon and texture budget, materials, lighting and camera, animation length and frame rate, export format (glTF, FBX, STL, 3MF, STEP), naming.

**Watch for:** detail nobody will see, unapplied scale, flipped normals, visual models used where engineering CAD is needed.
