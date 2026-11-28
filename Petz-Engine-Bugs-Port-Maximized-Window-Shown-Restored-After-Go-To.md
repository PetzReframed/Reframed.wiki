# A maximized window was shown restored again after every Go To

[Documentation](Home) | [Engine](Petz-Engine) | [Bugs](Petz-Engine#bugs)

The port never sent WM_WINDOWPOSCHANGED, so the Area did not record a maximized window, and the window was shown restored again after every Go To. This page gives the failure and its cause.

The port did not send WM_WINDOWPOSCHANGED before, so a
maximized window was shown restored again after every Go To.
