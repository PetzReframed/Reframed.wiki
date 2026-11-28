# Portraits were drawn without the native full depth sort

[Documentation](Home) | [Interface](Petz-Interface) | [Bugs](Petz-Interface#bugs)

During portrait capture the renderer read the Ballz `+78e8` byte as zero while a separate JavaScript property held one, so portraits were drawn without the native full sort. This page gives the failure and its measured effect on a pig's and a bunny's portrait.

Before the correction, the renderer read zero while
the unrelated JavaScript `flag78e8` property held one. Forcing the native
full-sort path in the isolated diagnostic changed 400 Pig pixels and 121
Bunny pixels. This restores original behavior, not an original-game bug fix.
