**Purpose & context**

Johnny is actively building a game project in Unreal Engine 5.7, using the Third Person template as a foundation. The work spans technical shader development, VFX, and Blueprint scripting. Current focus areas include a liquid shader system and Niagara particle effects, with UI/icon design as an adjacent creative task. The project appears to have a dark or gothic aesthetic dimension (e.g., vampire-themed UI elements).

**Current state**

- **Liquid shader**: Developing a material for liquid inside a geometry container, covering fill level (using local/object space coordinates), surface wobble driven by Blueprint parameters, Fresnel-based surface shading with foam edge effects, and depth-based color tinting. Using Dynamic Material Instances for runtime control. UE5.7's Substrate system is in scope.
- **Niagara VFX**: Building a short burst particle effect triggered on left mouse click. Enhanced Input is already wired into the ThirdPersonCharacter Blueprint. Key setup involves `Spawn Burst Instantaneous` module, Loop Behavior set to "Once," and either `Spawn System at Location` or `Spawn System Attached` depending on use case. Open question: whether the burst is a fixed-location impact or a character-attached effect (e.g., muzzle flash).
- **Material parameterization**: Understands the workflow for exposing Scalar, Vector, Texture Sample, and Static Switch parameters; using Material Instances and Material Parameter Collections for shared/runtime overrides.
- **UI**: Designed an SVG blood vial icon; fill-state variants and animated versions were proposed as next steps.

**On the horizon**

- Resolving the `Spawn System at Location` vs. `Spawn System Attached` decision for the burst VFX
- Potentially combining the click event with a shader wobble parameter nudge (particle effect + liquid shader interaction)
- Possible line trace from camera for aim-based particle spawning
- Continued liquid shader refinement (node-by-node wiring or structural diagram); aesthetic direction (stylized vs. physically accurate) not yet finalized
- Blood vial fill-state UI variants

**Key learnings & principles**

- Burst effects require removing conflicting continuous Spawn Rate modules; Loop Behavior "Once" + `Spawn Burst Instantaneous` is the correct pairing
- Local/object space (not world Z) is the right coordinate space for fill level to handle container movement correctly
- Substrate materials in UE5.7 follow the same parameterization workflow as classic materials

**Tools & resources**

- Unreal Engine 5.7 (Third Person template, Substrate system, Niagara, Enhanced Input, Blueprint scripting, Dynamic Material Instances, Material Parameter Collections)
- SVG for UI icon prototyping