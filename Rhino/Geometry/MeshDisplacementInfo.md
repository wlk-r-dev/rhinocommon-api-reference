# MeshDisplacementInfo

MeshDisplacementInfo
MeshDisplacementInfo class
Contains mesh displacement information.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

MeshDisplacementInfo(RenderTexture texture, TextureMapping mapping)
Constructs a displacement information instance with default values. Users of this class should not rely on default values to stay constant across service releases.

## Properties (16)

Black
Value considered lowest point in the displacement.
BlackMove
The amount of displacement for the black color in the texture.
ChannelNumber
Mapping channel number for the displacement mapping.
FaceLimit
Runs a mesh reduction as a post process o simplify the result of displacement to meet the specified number of faces.
FairingAmount
Straightens rough feature edges. The value specifies the number of passes.
InstanceTransform
Instance transformation of the mesh.
Mapping
The texture mapping of the mesh.
MappingTransform
Texture mapping transform.
MemoryLimit
Specifies how much memory can be allocated for use by the displacement mesh. Value in megabytes.
PostWeldAngle
Specifies the maximum angle between face normals of adjacent faces that will get welded together.
RefineSensitivity
Specifies how sensitive the divider for contrasts is on the displacement texture.
Specify 1 to split all mesh edges on each refine step.
Specify 0.99 to make even slight contrasts on the displacement texture cause edges to be split.
Specifying 0.01 only splits edges where heavy contrast exists.
RefineStepCount
Specifies the number of refinement passes.
SweepPitch
Specifies how densely the object is initially subdivided. The lower the value, the higher the resolution of the displaced mesh.
Texture
The texture used as displacement.
White
Value considered highest point of the displacement texture.
WhiteMove
The amount of displacement for the white color in the texture.
