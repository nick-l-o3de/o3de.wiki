
## AFTER we submit to development, BEFORE its ready to remove "PREVIEW"
These changes are mainly related to public API, platforms, and file formats that will be difficult
to change later since people may generate files based on the source data or try to make PRs or changes or depend on APIS.

- [x] Reorg library, move any public headers meant to interact from other gems into OpenParticle.API library
- [x] DOCUMENTATION
  -  [ ] EBUS interface docs
- [x] Run the library through Address Sanitizer and fix any memory corruption errors found.
- [ ] Make Mesh rendering work on mobile pipeline, somehow!
   - this may work now, retest!
- [ ] save the graphics view positions of nodes and stuff into the source particle file instead of a particlelayout file.

## After PREVIEW removal (sooner though, would be nice!)
The following would be nice to get soon, but doesn't change the file formats of source assets and public APIs, and thus 
doesn't necessarily block removal of PREVIEW.
- [ ] Some Way to dynamically spawn and manage particle instances via API.  Expose `Asset<particle>` and a system component to spawn them.
- [ ] Some way to dynamically set particle properties using an API.
   - Most likely, we would add a per-particle UI that lets you add arbitrary values, like
     - "Name" : string
     - "Value" : Any<Value> - allow float, color, vector2, vector3
   - Most likely, update hte particles - they can currently sample from a const value, a curve, a random.  Add ability to sample from a "named param".
   - Add API to set/get the param values by name.

- [x] Replace job system with AZ Job System if possible, we dont need multiple job thread pools running
- [ ] Move any useful things like CubicInterp into AZCore math if missing.
    - [ ] Add tests for any supplied functions converted from simucore to AzCore
- [ ] Consider moving Noise.h and the Random stuff from simucore into AZCore math utils and absorbing anything missing.  It has several different noise implementations. 
   - [ ] We could also see if the FastNoise library we already use provides these functions
- [x] Make AutomatedTesting depend on it 
   - [ ] and add some sanity tests.
- [x] Revisit dependencies in Particle Builder (Asset processor)
- [ ] The Particle Thumbnailer just returns   `m_pixmap.load(":/AssetEditor/default_document.svg");` (ParticleMaterialThumbnail.cpp)
  we can improve this.  It also appears to be attaching to the Material bus for some reason?
- [ ] Remove the Platform/Android/Android_gem.json and other similar files, they don't do anything
   Before you do this, INVESTIGATE maybe it does something?
- [ ] Investigate necessity of particle editor icon file and RC file, since we use QT there might be a different way to do this.
- [ ] If possible, use the DPE to edit particle properties.
- [ ] Replace default Qt controls with O3DE Controls (From Qt Control Gallery) where appropriate to skin the viewport consistently
- [ ] Investigate ComboBoxWidget.cpp - this should not be necessary to customize so much with proper reflection.
- [ ] Make it so that the graphics view for the particle systems editor doesn't stack everything on top of each other initially.
  (Why is it a graphics view instead of property view, anyway? do we plan to connect nodes together in the future?

LONGER TERM
- [ ] rework virtual const CameraTransform& GetParticleEditorCameraTransform() = 0; to remove the mutex requirement
- [ ] Consider absorbing some of the controls into the core controls library, like CurveEditor.cpp, Gradient Editor.
   - [ ] Curve has been added, but more work needs to be done for particles to use the O3DE Curve instead of their own.
- [x] (REMOVED) Figure out why OpenParticleBrowserWidget.cpp is necessary, instead of using the generic asset browser from O3DE.  Maybe there
  is a way to improve or extend O3DE's asset browser
- [ ] Can we spawn particles in the UI?
- [ ] Add any escalation required to the assets.
- [ ] Take a look at the hot reloading code
- [ ] Some way to instantly or quicky set particle textures in the particle editor
  * Note, texture, not material.  
  * (Nick Opinion is not necessarily the correct opinion): If I was a user I'd want to just assign a texture directly in the render component just like you can with a Material component on a mesh in the 3d world editor.  With Atom, the cleanest way to achieve this would be to have a picker for the material which by default has the correct base material and shader, but then allow overriding of specific slots using Atom's Material Instancing function.  Not by making new actual material files.  Atom allows you to create a material based on another material, and override properties (such as texture) **per instance** without modifying or requiring a new .material file to be creatred, this would be ideal in this case - ie, just choose Sprite Emissive.material and have a field for "override texture".  Under the hood it would not be making NEW material files, it would be instancing "sprite emissive.material" and **overriding** the path to texture for it.  Just like the 3d world editor, when you add a "material" component to the mesh, you can pick materials to assign to each slot (this is unnecessary for particles, since its just 1 slot), but you can also click the little thing on there to specify per-instance overrides.  Just like the 3d world, it doesn't make new material files.  It stores those overrides in properties.  Then when the object is spawned, and the material component activates, it overrides those material properties.  We may even be able to reuse that code.
