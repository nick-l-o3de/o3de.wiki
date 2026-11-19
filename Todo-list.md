* See also [Particle System Todo](https://github.com/nick-l-o3de/o3de/wiki/Particle-System-Todo)


### Current tasks
- [ ] Investigate Console multiplayer replication
```cpp
AZ_CVAR(uint32_t, vsync_interval, 1, OnVsyncIntervalChanged, AZ::ConsoleFunctorFlags::Null, "Set swapchain vsync interval");
```
was replicating this value to clients.  We may need to scan code for `AZ::ConsoleFunctorFlags::Null` and make sure client only settings are set instead to `AZ::ConsoleFunctorFlags::DontReplicate`
- [ ] Investigate flaky tests:
  *  FileWatcherUnitTest/FileWatcherUnitTest_DefaultExclusions.ProjectRootHasCache_FiltersAsExpected/0, where GetParam() = false
  *  ActionManagerFixture.VerifyActionHotkeyTriggered
- [ ] Create some basic technical documentation for the DPE.
- [ ] RenderDoc - see if there's way to make it actually pluggable instead of a recompile.
- [ ] Child Processes should include parameters from parent, like --rhi-device-validation and -rhi
- [ ] (In Progress) Upgrade OIIO (and its python module), use that instead of Qt for image processing. (Make sure TGA still works)
- [ ] Investigate Actual Gem Packaging - can we build gems from installer, can we pull their "sdks" out of mixing in bin?
- [ ] Can we fold paths on windows to be shorter?
- [ ] Particle System docs - bus API
- [ ] Update python plugin gem template to emit the actual exception in bootstrap.py
- [ ] Discord topic "mouse bug smoothing" https://discord.com/channels/805939474655346758/1508959436515836056
- [ ] Installer: CMake IMPORTED_LOCATION and IMPORTED_IMPLIB the other way around.
- [ ] Particle Bug:  You cannot remove event handlers.
- [ ] Particle Issue:  Undo is completely absent from the Particle UI
- [ ] Particle:  Color over time causes compile error in AP. (Need 100% repro)
- [ ] Bug: Test hair.fbx (downloadeD) to see why it errors.  Too many LODS but we should not crash we should  just ignore excess lods with warnings.
- [ ] Bug: Fix spurious `-- Packaging is not supported for this platform/configuration` and `-- CPack Package Version: 4.2.0`
- [ ] Bug: Input/movement not working? https://discord.com/channels/805939474655346758/1486105511265959946/1486105511265959946  Input under linux is broken?  Wayland only? XCB only?  wayland-on-xcb
    - Related - [ ] Investigation: Is StartingPointInput broken in C++?
- [ ] Bug: "Recent Files" don't work with Asset Editor
  - retest after the fixes already in PR
- [ ] Bug: Fix asset browser filter and regular tree behavior, something is wrong with multiple roots
  - retest after the fixes already in PR
- [ ] Improvement: Finish working on i18n!
- [ ] Investigation: lua scripts binding to network input components 
- [ ] (partially done) Improvement: eliminate the level.pak stuff (legacy feature, causes a regex in ap)
- [ ] Improvement: Job Cancellation (AP) - It should be possible to skip re-analysis (even re-scanning) of existing files due to deps, if they come from
      adding files from scanner.  See discussion from carbonated.
- [ ] Improvement: Asset Editor should show the source files on browse and shouldn't require clicking on product.  This  is also the case for Particle Editor, other editors.  Find out why you can't just show source files.
- [ ] Move all apps to "C" Locale by default, allow other locales to opt in, rather than the other way around (perf issue)
- [ ] Improve: iterating into all subobject (engine.json for example) when building a project.  Only active gems!

### Todo (in no particular order)
- [ ] Using O3DE in an external project - Make it so that ZLIB only imports if its not already imported.
   - map 3rdParty::ZLIB to ZLIB::ZLIB and 3rdParty::zlib also, but only if they dont exist
   - add variables O3DE_MAP_CONFIG_xxxx (where xxx is `PROFILE`, `RELEASE`, `DEBUG`) that do like this inside ly_add_target
```cmake
set_target_properties(targetname PROPERTIES
  MAP_IMPORTED_CONFIG_${O3DE_MAP_PROFILE} profile
  MAP_IMPORTED_CONFIG_${O3DE_MAP_RELEASE} release
  )
```
so that people can set it to like `RELWITHDEBINFO` and it will use profile for that.
- [ ] Improve: when asked to decompose a mesh, check it already meets criteria and return input mesh if it does without decomposing.
- [ ] Improve: https://github.com/o3de/o3de/pull/19332 - benchmark mimalloc combinations
- [ ] Investigate: why does having a const AZStd::regex at global scope cause massive amounts of stack smash death?  Can we just use std regex?
- [ ] Improve: review AssetBundler usability (add multiple, add wildcards, show missing, etc)
   * Issue:  Cannot add bulk assets
   * Issue:  Cannot add assets not present on current machine (ie, PC only on PC)
- [ ] Bug: review install on release monolithic creating engine.pak out of entire cache!
- [ ] Improve: review "building a release game" steps and instructions on website.
- [ ] review https://github.com/o3de/o3de.org/discussions/2746
- [ ] Improve: Update [android generation documentation](https://www.docs.o3de.org/docs/user-guide/platforms/android/generating_android_project_windows/)
- [ ] Improve: Update docs to mention get python. 
- [ ] Bug: animgraphcomponent can't hot reload despite having the code to do so
- [ ] Improve: Profile why having materials showing up in the Asset Browser slows things down insanely (guessing thumbnail gen)
- [ ] See about thinning out Legacy/CryCommon with things like WINAPI being declared for linux (InterlockedIncrement for example)

- [ ] Can We stop relying on Qt to read some of the file formats?
- [ ] Investigate Script events changing while in the editor causing corruption.
1. open the editor
1. Create a script event asset
1. use the script event asset in script canvas, so have a scene with a script canvas in it that uses that script event
1. save everything
1. Modify the script event, by changing a paramter some how.
1. Witness the error in the editor console
- [ ] Investigate spurious allocation error in tests:
```
cmake --target AzTestRunner AzCore.Tests 
AzTestRunner.exe AzCore.Tests AzRunBenchmarks 
```
- [ ] Figure AR linux failure out
```
 =================================== FAILURES ===================================
 __ TestEditorTest.test_single_crash_test[linux-AutomatedTesting-linux_editor] __
 /data/workspace/o3de/AutomatedTesting/Gem/PythonTests/editor_test_testing/TestSuite_Main.py:129: in test_single_crash_test
     result.assert_outcomes(failed=1)
 E   AssertionError: assert {'errors': 0,...pped': 0, ...} == {'errors': 0,...pped': 0, ...}
 E     Omitting 4 identical items, use -vv to show
 E     Differing items:
 E     {'failed': 0} != {'failed': 1}
 E     {'passed': 1} != {'passed': 0}
 E     Full diff:
 E       {
 E        'errors': 0,
 E     -  'failed': 1,
 E     ?            ^
 E     +  'failed': 0,
 E     ?            ^
 E     -  'passed': 0,
 E     ?            ^
 E     +  'passed': 1,
 E     ?            ^
 E        'skipped': 0,
 E        'xfailed': 0,
 E        'xpassed': 0,
 E       }


```
- [ ] Figure this out:
```
  AssetBuilder: C: [Trace] = D:/o3de-repos/o3de/Code/Framework/AzCore/AzCore/RTTI/BehaviorContext.cpp(107): 'bool __cdecl AZ::ValidateAzEventDescription(const class AZ::BehaviorContext &,const class AZ::Behav
  iorMethod &)'
  AssetBuilder: C: [Type] = Trace::Error
  AssetBuilder: E: BehaviorContext: AzEventDescription only contains names for 1 parameters, while the AZ::Event(On PlayerId Changed Event) accepts 0 parameters
```

Investigate - https://discord.com/channels/805939474655346758/1430657384577241219 - multiplayer export issues


- [ ] Investigate:  Multiplayer client disconnect, then reconnect, causes prediction failures and other issues.  Related to not calling unloadlevel (?)
- [ ] https://github.com/o3de/o3de/issues/19305 - duplicate fbx in level crash?
- [ ] Figure this out:  Global Skylight stops working if you quit and restart the editor.  24.04 and 25.10
- [ ] AP branch token mismatch from causes skipping waiting for criticals.
    -  This can happen if branch token is updated.
- [ ] We have to figure out a way to use PDBs on windows and dbgs in our releases on Linux.  Basically rework debug syms.
- [ ] Can't delete an empty folder or a folder with only ignored items, "Wildcard search did not match any files."
- [ ] Algorithms.CopyBackwardFastCopy is spewing errors for some unknown reason in GHA.  CCAche issue? Bad linkage?
- [ ] Find another way to deal with view resizing timer code... we can't just skip resizes.
- [ ] Reinstate https://github.com/o3de/o3de/pull/19243 after fixing it.
- [ ] Fix startup warnings.
```
[Warning] (System) - <Audio>: Running without any AudioSystem!
[Warning] XML reader: Can't open file (@user@/Editor/EditorEventLog.xml)
[Warning] (Az Console) - attempted to assign out of range value -128
[Warning] XML reader: Can't open file (F:/Projects/o3de/TestProject02/user/Sandbox/Macros.xml)
[Warning] (Application) - 'IsPrefabSystemEnabled' is deprecated, the editor only supports prefabs for level editing.
[Warning] (SandboxIntegration) - Unable to find icon path "Editor/Icons/Components/FlyCameraInput.svg" for component type: Fly Camera Input
[Warning] (AssetContainer) - Asset lightingpresets/thumbnail.lightingpreset.azasset ({4F3761EF-E279-5FDD-98C3-EF90F924FBAC}:0) references/depends on asset {A5767C6B-5DB4-5999-A717-4587BEDF5CDE}:bb8 which does not exist in the catalog and cannot be loaded.
[Warning] (AssetContainer) - Asset lightingpresets/thumbnail.lightingpreset.azasset ({4F3761EF-E279-5FDD-98C3-EF90F924FBAC}:0) references/depends on asset {A5767C6B-5DB4-5999-A717-4587BEDF5CDE}:7d0 which does not exist in the catalog and cannot be loaded.
[Error] (PassFactory) - FAILED TO CREATE PASS [DiffuseProbeGridUpdatePass]. Could not find pass template [DiffuseProbeGridUpdatePassTemplate]
[Warning] (Az Console) - attempted to assign out of range value 112
[Error] (PassFactory) - FAILED TO CREATE PASS [DiffuseProbeGridUpdatePass]. Could not find pass template [DiffuseProbeGridUpdatePassTemplate]
[Warning] (AssetManager) - GetAsset called for asset which does not exist in asset catalog and cannot be loaded. Asset may be missing, not processed or moved. AssetId: {A5767C6B-5DB4-5999-A717-4587BEDF5CDE}:bb8
[Warning] (AssetManager) - GetAsset called for asset which does not exist in asset catalog and cannot be loaded. Asset may be missing, not processed or moved. AssetId: {A5767C6B-5DB4-5999-A717-4587BEDF5CDE}:7d0
[Warning] (AssetDatabase) - Load time threshold exceeded: LoadAssetData call for lightingpresets/thumbnail.lightingpreset.azasset took 1726 ms to load 1007 bytes (  0.5698 KB/s)
```
- [ ] don't duplicate scan folders in AP in the DB - like the registry folder is automatically added, as is assets of a gem. Ignore dupes when adding scan folders in the API
- [ ] Update other 3p to follow the pattern in miniaudio!
- [ ] Update openmesh to take advantage of the [] operators, possibly consider going back to a prebuilt package sad face
- [ ] Update multiplayer to have which mobile passes to enable in AP regset file.
- [ ] Extract ap platforms from the big setreg file to its own for easy override
- [ ] Miniaudio:  Make sure it uses null audio where it should, like in builders!
- [ ] See if there's some way to refresh old asset references on data at rest in prefabs.
  - This is more about the problem where a prefab has a reference to data at rest, like, a spawner in a prefab
    with a generic asset on it, that asset is pinned and not updated when it is refreshed on disk.
  - currently people get around it by making sure they always connect to the reload bus and always use the passed in asset, because that invokes GetAsset, 
    which always returns the freshest copy.
- [ ] morph targets: Investigate "import blendshape animations" not working without really finicky blendshape names
- [ ] Figure out and test inotify handles on Linux, open files too.
- [ ] FBX - See if there's a simple way to impl builtin materials, so that mateiral overrides are not required.
     - preferably by an overrideable python "material associator" script that tech art can modify for their studio
     - include "find this texture" code in there too.
- [ ] clang19 PhysX fix https://github.com/NVIDIA-Omniverse/PhysX/issues/413 - only appears to affect windows msvc clang?
   - check if I patched this locally and just forgot...
```cpp
// unsigned compares are not supported on x86
PX_FORCE_INLINE VecU16V V4U16CompareGt(VecU16V a, VecU16V b)
{
	const __m128i signBit = _mm_set1_epi16(static_cast<std::int16_t>(0x8000));

	__m128i a_i = _mm_xor_si128(_mm_castps_si128(a), signBit);
	__m128i b_i = _mm_xor_si128(_mm_castps_si128(b), signBit);
	__m128i result = _mm_cmpgt_epi16(a_i, b_i);

	return _mm_castsi128_ps(result); // Back to __m128

}

PX_FORCE_INLINE VecU16V V4I16CompareGt(VecU16V a, VecU16V b)
{
	return internalWindowsSimd::m128_I2F(
	    _mm_cmpgt_epi16(internalWindowsSimd::m128_F2I(a), internalWindowsSimd::m128_F2I(b)));
}

PX_FORCE_INLINE Vec4V Vec4V_From_VecU32V(VecU32V a)
{
	// Cast __m128 (actually storing ints) to __m128i, convert to float
	return _mm_cvtepi32_ps(_mm_castps_si128(a));
}

PX_FORCE_INLINE VecU32V U4LoadXYZW(PxU32 x, PxU32 y, PxU32 z, PxU32 w)
{
__m128i v = _mm_set_epi32((int)w, (int)z, (int)y, (int)x);
return _mm_castsi128_ps(v); // Store as __m128 for compatibility
}
```

- [ ] AP: Stop sending certain messages about files compiled, to the builders (profile with sleepy)
- [ ] AP: Don't call GetNextPendingJob as part of IsIdle(), optimize it somehow to ask directly maybe?
- [ ] AP: GetNextPendingJob -> IsInQueue s a hot spot, it looks like QMap::Contains uses findnode -> lowerBound -> LessThan operator, which is super expensive
  due to AssetProcessor::QueueElementID::operator<	Asset Processor	C:\o3de-repos\o3de\Code\Tools\AssetProcessor\native\resourcecompiler\RCCommon.cpp	72	0x7ff77ed71285
  absolute path compare is expensive.  Its probably because we have no way of skipping this check if we already escalated its dependencies.
- [ ] Editor splash: "Asset processor working" showing when its counting down already.  Show some activity
- [ ] fix the fasset browsers search, something is super broken about how it treats folders.
- [ ] AssetBrowser: fix gems to be all at the same node level, not "C: / .. //" etc nonsense.
- [ ] Make some o3de reference models in stl, dae, obj, gltf2, and fbx.
- [ ] getting started on GitHub docs needs an update.
- [ ] "requests yanked" warning (requests library needs security update)
```
WARNING: The candidate selected for download or install is a yanked version: 'requests' candidate (version 2.32.0 at https://files.pythonhosted.org/packages/24/e8/09e8d662a9675a4e4f5dd7a8e6127b463a091d2703ed931a64aa66d00065/requests-2.32.0-py3-none-any.whl (from https://pypi.org/simple/requests/) (requires-python:>=3.8))
Reason for being yanked: Yanked due to conflicts with CVE-2024-35195 mitigation
```
- [ ] why does it take such a long time to open big script canvases?  Anything easy?
- [ ] Import messup, need to figure out how to fix the user settings freezing the "assimp use root" setting.
- [ ] Investigate no hot reload for fbx https://github.com/o3de/o3de/issues/3612
- [ ] Improve AP display for `Builder is new or has changed` to specify exactly whats going on (is it new?  how did it change?)
     - [ ] See if we can improve the cases where there's no real change to avoid slice rebuild.
- [ ] Fix AP wait on startup first time
  - [ ] fix display of recount on splash screen
  - [ ] Eliminateuse of qtconcurrent
  - [ ] Lots of connection sends to builders about jobs starting, finishing, copy files starting, finishing...
  - [ ] Why does analyzing queue build up so high after it hits 0 and why does that then take so long to empty?
  - [ ] why are copy jobs slow?  network saturation ? 
  - [ ] .ts can be sync-compiled, does not need to be critical, but it should be high prior.

- [ ] Usability, maybe make qt number fields accept . even in , locales.
- [ ] eliminate all GHA-AR problems 
 - [ ] (test_parallel_batched_1_pass_1_fail_1_crash)
  - [ ] test_batched_1_pass_1_fail_1_crash
- [ ] camera speed issue

- [ ] Builder ASAN
- [ ] Figure a better way to assign assets in lua
- [ ] ap zombies on linux
- [ ] installer
- [ ] remove boto from requirements.txt
- [ ] resurrect the gpu tests for atom?
- [ ] test pong tutorial?
- [ ] Fix android!  it shouldn't be packing all assets
- [ ] Why does `server` not use `server` assets anymore?  set reg doesn't set it... assetprocessor does not make it.


- [ ] add more modifiers and maybe check the URDF importer?  Modifier as in "import target coord system" modifier in FBX settings:
```
->DataElement(AZ::Edit::UIHandlers::ComboBox, &CoordinateSystemRule::m_targetCoordinateSystem,
    "Facing direction",
    "Change the direction the actor/motion will face by applying a post transformation to the data.")
    ->EnumAttribute(CoordinateSystem::ZUpNegativeYForward, "Do nothing")
    ->EnumAttribute(CoordinateSystem::ZUpPositiveYForward, "Rotate 180 degrees around the up axis")
    ->Attribute(AZ::Edit::Attributes::Visibility, &CoordinateSystemRule::GetBasicVisibility)
    ->Attribute(AZ::Edit::Attributes::ChangeNotify, AZ::Edit::PropertyRefreshLevels::AttributesAndValues)
->DataElement("NodeListSelection", &CoordinateSystemRule::m_originNodeName,
```
-----------

### on hold
- [ ] Bug: https://github.com/o3de/o3de/issues/19503 - Add Component button in Inspector adds the same components twice
  * CNR on Windows, test on linux
- [ ] Bug: https://github.com/o3de/o3de/issues/19575 - Unable to enter asset into components using dialog box
  * Need clarification on bug
- [ ] Bug: https://github.com/o3de/o3de/issues/19521 - EBus Events with bool return type return nil in Lua
  * CNR on Windows, possibly test on linux

### DONE (25.10, 25.04)
- [x] Make it always say "using o3de from ..." in configure
  - It does.  But I'm adding more information.
- [x] ROSBOT (crash on reload after reprocess)
- [x] why the higher cache ops in ccache in profile? replicate the pipeline.
- [x]  Fix space in folder names
- [x] Fix installer o3de.sh to de-symlink
- [x] remove chm Code\Legacy\CrySystem\ConsoleHelpGen.cpp
- [x] restricted issue (don't REQUIRE restricted and dont look at other projects)
- [x] android setup fix for latest gradle and whatever
- [x] eliminate all cmake errors on configure
- [x] DONE https://github.com/o3de/o3de/issues/19015 (no change notify for containers)
- [x] DONE  https://github.com/o3de/o3de/issues/17610 - dont trigger copy move on asset browser back to same place
     - [X] While you're at it, fix the drag action sensitivity for ab
- [x] DONE Make sure space transforms in import of STL and others actually do something.
  - they work fine, but more modifiers could be useful with better names "Rotate 180

- [x] CLOSED https://github.com/o3de/o3de/pull/18875 - slice builder -> lyshine
- [x] DONE - AP FIXES
  - [x] Investigate the reason why escalation isn't working
  - [x] Reduce max cpu by 2 and reserve them for critical and escalated (escalated first). Make sure escalated sorts above critical (its NEEDED NOW)
  - [x] Watch out for sync compile coming from or being used in a builder application.
  - [x] shader jobs fail:  - [ ] 6/9/2025 1:54 PM | ERROR | origin: AssetBuilder | ShaderVariantListBuilder: Error during CreateJobs: Shader doesn't exist yet
  - [x] AP Batch should use all cpus
- [x] DONE  Fix cloth

- [x] DONE Switch miniaudio with the real deal.
  - [x] Make sure ogg vorbis files actually play, something used to be weird about ability to use them in some Enum.
- [x] DONE  Figure out why pending could get stuck!
- [x] DONE revert the view resizing timer code.
- [x] AP Builder exe crashes and restarts (some way of archiving those logs or breaking on crash or something)
  - [x] This could actually just be jobs being cancelled.  Investigate.  (Result: It was just jobs being cancelled, not a crash)

### DONE - 26.05
- [x] Figure out the situation at https://www.reddit.com/r/O3DE/comments/1q8inmh/python_installing_error_windows/ to do with installing python
   - Was defaulting to CYGWIN cmake.
- [x] Try VS 2026 - it has to work since vs2022 is no longer available
- [x] Move openmesh to our own clone.
- [x] Fix up the inconsistent fast math defines and settings.
- [x] android setup fix for latest gradle and whatever (again)
- [x] Fix diffuse global GI
- [x] Diffuse probe grid crashes, investigate.
- [x] Upgrade to latest VS 2022 - no issues in 25.10 or 25.10.1
- [x] Add new raytracing visualization modes (irradiance, emission)
- [x] Fix seedlists for atom and diffuse probe grid
- [x] AssetBundler Issue:  Cannot serialize rules properly, so rules can't actually work.
- [x] Particle Gem:  Fix initial asset builds.
- [x] Particle Gem:  Fix crash on inheritance spawns.
- [x] Particle Gem:  Ensure seedlist exists IF it needs to.
- [x] Deprecate legacy CryParticle code, preloadlibs, and related (legacy feature, causes a regex to be present in ap)
- [x] Figure out the heirarchical activation stuff by reading / ingesting multiplayer gem code and seeing how it works.
- [x] DEFUNCT - make an EGAC - https://discord.com/channels/805939474655346758/1426268617124614175 
   * We no longer need an EGAC, the hierarchy-driven activation PR solves this issue on its own.
- [x] Re-add the progress shield. fix_assetprocessor_on_demand_processing branchname.
   - branch: fix_assetprocessor_on_demand_processing  (contains all the stuff)
- [x] fix error popup on initial build about shaders don't exist yet 
- [x] Qt6 - Fix drag and drop in EmotionFX parameter window
- [x] Update PM to use ninja and cmake from the install package preferentially over PATH, if available
- [x] Add an output in the cmake script that says WHERE its using cmake from, if possible (path to binary?)
- [x] Make CMAKE use the new policy regarding sub-builds for FetchCONtent so it speeds things up
- [x] Can we remove CryTextureSquisher?  
   - NOT YET :)
- [x] Generic Asset Builder for automatic build of generic assets and dependency discovery. 
- [x] Update Generic ASset docs.  Or write one if they don't exist.
- [x] Fix Monolithic Release builds
- [x] CMake on windows warns if Ninja is not being used on a script only project
- [x] CMake now reports the target system (ie, Windows)
- [x]  RecastNavigation was causing problems with assimp and static library / shared library.
- [x] (submitted to stabilization) I think resizing the viewport on vulkan is crashy again!
- [x] Fixed issue with latest cmake and path directory casing.
- [x] fix https://github.com/o3de/o3de/issues/19579 (compute queue)
- [x] could not repro - Meshes, actors, other assets fail to assign via asset browser, when choosing browse button if they're in a gem
    - [x] (PR UPLOADED) (related) typing it manually causes a crash!
    - Seems like only INVALID actors/meshes/etc fail to assign.
- [x] (in PR) Investigate https://github.com/o3de/o3de/issues/19529 FIXES actor crash https://github.com/o3de/o3de/pull/19646
- [x] (learn) wth is ANARI (khronos)
- [x] https://github.com/o3de/o3de/pull/19365 - Assimp as fetch package, help out with this
  - Assimp as fetchpackage seems to be broken on clang - find a solution - or revert.
- [x] v-hacd - change defaults to 8 hulls, 4 min length, 400,000 voxels. 
- [x] Fix OpenParticleSystem dependency builder crash https://github.com/o3de/o3de/pull/19665
- [x] Fix Spurious `[Error] (Prefab) - 'Levels/Graphics/base_empty/base_empty.prefab' lacks 'Entities' container.
- [x] Case sensitivity issue with RecastNavigation
- [x] Bug: Why does newspaperdeliverygame run at 20fps until alt tabbed?
- [x] newspaper game slow runspeed investigate.
- [x] Clean builds fail due to missing particle dependency (prewarm for example) on material.
- [x] In PR: Particle System Docs!
- [x] Particle Bug:  Icon is incorrect on toolbar / missing.

### DONE - 26.10
- [x] Particle BusAPI - make sure restart/stop/resume works
- [x] Particle - buffer overflow ribbons
- [x] Fix lingering entities in multiplayer, deep dive into activation.
- [x] Fix potential deadlock in AP when jobs are cancelled
- [x] Fixed a null pointer dereference in track view
- [x] Fix an issue where it would crash on shutdown if you had the Asset Import Settings (FBX, USD) open
- [x] Fix a crash / memory corruption that can occur if the inspector is open with a search filter string present and it is closed.
- [x] https://github.com/o3de/o3de/issues/19842 Diffuse Probe Grid not saving settings
- [x] Fixed DPE issue causing asserts/crashes on change notify callbacks.
- [x] Harden the Undo Redo API to more easily find errors (and then fix any found!)
- [x] can we fix https://github.com/lumbermixalot/RenderJoy
  * It needs to bump to ask for Pyside6 instead of pyside2.
- [x] Test the SaveData System, make sure its working right.
  * Can't really repro any issue. NMI
- [x] Bug: Vulkan material editor cannot modify material properties.
  *CNR , NMI
- [x] Prevent spin box edit ctrl from causing itself to be dirty each tick
- [x] Prevent status bar icon from rebuilding itself every 500ms
- [x] Improvement: Help with Qt6