# MCP warning lost its title bar

The warning before starting MCP opened with a plain heading and a large close button next to the text. The sidebar's negative header margins extended beyond the dialog's narrower frame and caused horizontal scrolling.

The [editor](https://github.com/PetzReframed/Reframed/blob/main/desktop/src/asset-editor.js) shares the classic caption and close button between the sidebar and the warning. Only the sidebar extends its caption into the side padding. In short windows the warning text scrolls above the agreement and buttons.

The [browser check](https://github.com/PetzReframed/Reframed/blob/main/tests/petz/check_browser_asset_editor.py) checks the caption background, the close button position and the dialog width before exercising the agreement and dismissal controls.
