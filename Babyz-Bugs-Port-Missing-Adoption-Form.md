# An imported baby could lose its stock appearance without a code

[Documentation](Home) | [Babyz](Babyz) | [Bugs](Babyz#bugs)

An original save can have an empty or unreadable adoption code and still carry the name of its stock form. Import used the appearance selected for the current baby and skipped the saved variation and colors.

The [layout reader](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-layout.mjs) checks both appearance records and the complete save layout. It accepts one `[Little one]` section with a single filename. The [form lookup](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/save-copy.mjs) recognizes the sixteen stock names and gives the header code precedence. No file is opened by that name. If the hint is missing, ambiguous or unknown, the house still offers the selected appearance.

The [import tests](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) generate babies, change the preview, restore a backup and check that downloading leaves the code empty. The [original resource comparison](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/test_installed_adoption.py) checks the filename for each stock form.
