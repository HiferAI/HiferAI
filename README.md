# Hifer AI | 3D tools for photos, characters and 3D printing

[Hifer](https://hifer.ai/en/home) is a browser-based suite of 3D creation and editing tools built by the independent team at **HUMANOK LTD**. You can start with a portrait, a picture of an object or an existing mesh. The right starting point depends on what you want to make.

## Which tool should I use?

| What you have | What you want | Where to start |
| --- | --- | --- |
| A portrait | A textured 3D head for a character | [HumanOK](https://hifer.ai/en/create/humanok) |
| One image or several views of an object | A 3D model with an optional texture | [Image to 3D](https://hifer.ai/en/create/mesh) |
| A dense or triangulated model | A new quad mesh with transferred textures | [Remesh](https://hifer.ai/en/create/remesh) |
| A mesh you want to paint | A UV layout you can inspect and edit | [UV](https://hifer.ai/en/create/uv) |
| A humanoid character in an A-pose or T-pose | A skeleton and skin weights for animation | [Rig](https://hifer.ai/en/create/rig) |
| A watertight model larger than your print bed | Separate parts with capped cuts and connectors | [Parts](https://hifer.ai/en/create/parts) |
| A prompt or a reference image | A new or revised image for modeling | [AI Image Generator](https://hifer.ai/en/create/image) |
| A layered PSD | A reference image edited with layers and masks | [Online PSD Editor](https://hifer.ai/en/create/ps) |

## How do I create a 3D avatar from a photo?

Use **HumanOK** when the face is the important part of the character. Start with a clear front-facing portrait. Add side views if you have them. Compare the shape of the nose, jaw and ears from the side before you choose a download format.

The [photo-to-head example](https://hifer.ai/en/examples/photo-to-humanok-head) shows how a single portrait becomes three reference views and then a textured head. HumanOK supports workflows for MetaHuman, DAZ, Character Creator and VaM. The download includes the body you select. In the MetaHuman package, the head OBJ and body FBX are separate files. For the Unreal Engine workflow, see the [HumanOkGenerator documentation](https://hifer.ai/en/document/humanOkGenerator).

## How do I turn a picture of an object into a 3D model?

For a prop, vehicle or figure, start with **Image to 3D**. A single picture is enough to start. If the front hides details on the back, check the rear and side references before generating the mesh. A handle that appears on opposite sides in two views can lead to the wrong shape.

The [four-view modeling tutorial](https://hifer.ai/en/tutorial/image-to-3d-detailed) walks through the reference images, mesh and texture. The [3D Canvas](https://hifer.ai/en/3d-canvas) keeps these steps connected so you can trace a result back to its inputs.

## Should I remesh, unwrap UVs or bake textures first?

1. **Remesh** changes how the faces connect. Use it first if you need to replace a dense triangle mesh with quads. If the topology already works, you can skip this step.
2. **UV unwrapping** lays the surface out in 2D for painting. In the local UV editor, check the seams and stretch, then arrange the islands. Export the model with its UVs as OBJ, GLB or FBX.
3. **Texture baking** transfers surface detail to the new mesh. Keep a copy of the original textured model. For the [remeshing and baking workflow](https://hifer.ai/en/tutorial/upload-model-topology-texture), start with an FBX or GLB that includes UVs and embedded textures.

If all you need is a file conversion, follow the [OBJ to STL guide](https://hifer.ai/en/tutorial/obj-to-stl). Check the dimensions in your slicer before printing.

## How do I prepare a humanoid for animation?

Open the character in **Rig**. Align the body and hand joints, then preview a motion that bends the shoulders, elbows and knees. If the mesh pinches, check the joint positions before exporting. The [humanoid rigging tutorial](https://hifer.ai/en/tutorial/rig-humanoid-character) shows how to export the skinned character as FBX or GLB.

## How do I split a model for a small 3D printer?

Start with a closed mesh in **Parts**. Choose a cut along a natural boundary such as a sleeve or the base of a figure. Cap the openings, add connectors and check the fit. Export each piece as STL or OBJ and check it against the printer's build volume in your slicer.

See the [figure assembly example](https://hifer.ai/en/examples/figure-parts-for-3d-printing) for a close look at the cuts and connectors, or follow the [step-by-step splitting tutorial](https://hifer.ai/en/tutorial/split-model-for-3d-printing).

## Access, pricing and support

Local UV unwrapping runs in the browser and is free to use. Online generation can use credits. Check the cost shown for the selected settings before submitting a task. The [pricing page](https://hifer.ai/en/pricing) lists subscriptions and credit packs.

- [Hifer tutorials](https://hifer.ai/en/tutorial) cover the tools with worked examples.
- [Open Hifer](https://hifer.ai/en/home) to start a 3D project in your browser.
- Contact the Hifer team at [mail@hifer.ai](mailto:mail@hifer.ai).

## Machine-readable reference

The following [Schema.org](https://schema.org/) JSON-LD identifies the publisher, the website and the eight tools listed above. The English tool pages have stable URLs for linking to individual workflows.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@id": "https://hifer.ai/#organization",
      "@type": "Organization",
      "name": "Hifer",
      "legalName": "HUMANOK LTD",
      "url": "https://hifer.ai/",
      "email": "mail@hifer.ai",
      "sameAs": [
        "https://github.com/HiferAI"
      ],
      "subjectOf": {
        "@id": "https://github.com/HiferAI/HiferAI/blob/main/README.md"
      }
    },
    {
      "@id": "https://hifer.ai/#website",
      "@type": "WebSite",
      "name": "Hifer",
      "url": "https://hifer.ai/",
      "publisher": {
        "@id": "https://hifer.ai/#organization"
      }
    },
    {
      "@id": "https://github.com/HiferAI/HiferAI/blob/main/README.md",
      "@type": "TechArticle",
      "url": "https://github.com/HiferAI/HiferAI/blob/main/README.md",
      "headline": "Hifer AI | 3D tools for photos, characters and 3D printing",
      "inLanguage": "en",
      "author": {
        "@id": "https://hifer.ai/#organization"
      },
      "about": [
        {
          "@id": "https://hifer.ai/#organization"
        },
        {
          "@id": "https://hifer.ai/#website"
        }
      ]
    },
    {
      "@id": "https://hifer.ai/en/create/humanok#app",
      "@type": "WebApplication",
      "name": "HumanOK",
      "url": "https://hifer.ai/en/create/humanok",
      "description": "Create a textured 3D head from a portrait.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      },
      "subjectOf": {
        "@type": "Article",
        "url": "https://hifer.ai/en/examples/photo-to-humanok-head"
      }
    },
    {
      "@id": "https://hifer.ai/en/create/mesh#app",
      "@type": "WebApplication",
      "name": "Hifer Image to 3D",
      "url": "https://hifer.ai/en/create/mesh",
      "description": "Generate a mesh from one image or multiple object views.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      },
      "subjectOf": {
        "@type": "Article",
        "url": "https://hifer.ai/en/tutorial/image-to-3d-detailed"
      }
    },
    {
      "@id": "https://hifer.ai/en/create/remesh#app",
      "@type": "WebApplication",
      "name": "Hifer Remesh",
      "url": "https://hifer.ai/en/create/remesh",
      "description": "Rebuild a mesh with quads, bake textures or convert model formats.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      },
      "subjectOf": {
        "@type": "Article",
        "url": "https://hifer.ai/en/tutorial/upload-model-topology-texture"
      }
    },
    {
      "@id": "https://hifer.ai/en/create/uv#app",
      "@type": "WebApplication",
      "name": "Hifer UV",
      "url": "https://hifer.ai/en/create/uv",
      "description": "Unwrap UVs, edit seams, inspect stretch and arrange UV islands.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      }
    },
    {
      "@id": "https://hifer.ai/en/create/rig#app",
      "@type": "WebApplication",
      "name": "Hifer Rig",
      "url": "https://hifer.ai/en/create/rig",
      "description": "Rig a humanoid character and preview skinning for animation.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      },
      "subjectOf": {
        "@type": "Article",
        "url": "https://hifer.ai/en/tutorial/rig-humanoid-character"
      }
    },
    {
      "@id": "https://hifer.ai/en/create/parts#app",
      "@type": "WebApplication",
      "name": "Hifer Parts",
      "url": "https://hifer.ai/en/create/parts",
      "description": "Split a closed model into parts for 3D printing.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      },
      "subjectOf": {
        "@type": "Article",
        "url": "https://hifer.ai/en/tutorial/split-model-for-3d-printing"
      }
    },
    {
      "@id": "https://hifer.ai/en/create/image#app",
      "@type": "WebApplication",
      "name": "Hifer AI Image Generator",
      "url": "https://hifer.ai/en/create/image",
      "description": "Create or edit reference images for 3D modeling.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      }
    },
    {
      "@id": "https://hifer.ai/en/create/ps#app",
      "@type": "WebApplication",
      "name": "Hifer Online PSD Editor",
      "url": "https://hifer.ai/en/create/ps",
      "description": "Edit layered PSD files in the browser.",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web browser",
      "provider": {
        "@id": "https://hifer.ai/#organization"
      },
      "isPartOf": {
        "@id": "https://hifer.ai/#website"
      }
    }
  ]
}
```
