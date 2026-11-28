# Empty SurfaceMap construction leaks its temporary buffers

[Documentation](Home) | [Engine](Petz-Engine) | [Bugs](Petz-Engine#bugs)

The original SurfaceMap constructor loses the temporary buffers it makes for missing inputs, which leaks 13,312 bytes each time the Editor builds its empty map. This page gives the evidence in the original program, the port's correction and the checks that verify it.

The original dimensions-based SurfaceMap constructor `0x4eaee0..0x4eafed`
allocates a zero-filled buffer for each missing pixel or horizon input. It then
calls `0x4eb230`, which copies those inputs into three separately owned buffers.
The constructor returns immediately after that call and loses the temporary
allocation addresses. Destroying the map releases its copies but cannot recover
the lost inputs. Creating the Editor's 96-by-128 map with all three inputs absent
therefore leaks 13,312 bytes each time.

[SurfaceMap construction](https://github.com/PetzReframed/Reframed/blob/main/web/petz/native-surface-map-allocation.js) releases
only its privately allocated inputs after the setter completes successfully.
Supplied buffers remain owned by the caller. Allocation order, dimensions,
copied pixels and horizon values retain their original behavior.

[Regression tests](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/native-surface-map-allocation.test.mjs) cover every
combination of supplied and missing inputs and twenty Editor-size construction
and destruction cycles with zero remaining allocations. The
[original source check](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/test_native_editor_custom_scene.py) pins both
complete bodies, the six allocation calls and the constructor's immediate return
after copying. The correction changes resource ownership only; gameplay data
and `.pet`, `.dog` and `.cat` formats are unchanged.
