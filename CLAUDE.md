# RhinoCommon API Reference

> **⚠️ This repo is READ-ONLY reference material.** Do not commit generated code, scripts, or project files here.

Markdown reference for the RhinoCommon .NET API (Rhino 8/9). Crawled from [developer.rhino3d.com/api/rhinocommon](https://developer.rhino3d.com/api/rhinocommon/). Use this to look up classes, methods, properties, and enums when building Rhino plugins, scripts, or automation tools.

## Structure

Files are organized by namespace (dots replaced with folder separators):

```
Rhino/
  _index.md              ← namespace index with type list
  IndexPair.md           ← individual type
  PersistentSettings.md
  ...
Rhino/Geometry/
  _index.md
  Mesh.md
  Brep.md
  Curve.md
  Point3d.md
  ...
```

### Key Namespaces

| Namespace | Types | What It Covers |
|---|---|---|
| `Rhino/Geometry/` | ~300 | Curves, meshes, breps, surfaces, points, transforms |
| `Rhino/DocObjects/` | ~133 | Document objects, attributes, layers, materials |
| `Rhino/FileIO/` | ~199 | File I/O, 3dm reading/writing |
| `Rhino/Display/` | ~90 | Viewports, display pipelines, colors |
| `Rhino/Commands/` | ~12 | Command infrastructure |
| `Rhino/Input/` | ~30 | User input, getters, custom options |
| `Rhino/Render/` | ~100+ | Render settings, materials, textures |
| `Rhino/UI/` | ~100 | UI panels, dialogs, controls |
| `Rhino/Runtime/` | ~50 | Runtime helpers, interop |
| `Rhino/ApplicationSettings/` | ~50 | Global app settings |

### Finding a Type

To find `Rhino.Geometry.Mesh`, look in `Rhino/Geometry/Mesh.md`.
To find `Rhino.DocObjects.ObjectAttributes`, look in `Rhino/DocObjects/ObjectAttributes.md`.

Each namespace has an `_index.md` listing all types with wikilinks.

## Each Type File Contains

- Class/struct/enum description
- Inheritance chain
- **Constructors** — with parameter signatures and descriptions
- **Properties** — name, description
- **Methods** — full signatures with parameter descriptions

## For Python Scripting

RhinoCommon is accessible from Python via `import Rhino`. The same classes, methods, and properties apply:
```python
import Rhino
mesh = Rhino.Geometry.Mesh()
point = Rhino.Geometry.Point3d(1.0, 2.0, 3.0)
```

## Companion Repos

- **Rhino Developer Guides** — tutorials, samples, how-tos
- **Blender Python API** — if cross-referencing Blender workflows
