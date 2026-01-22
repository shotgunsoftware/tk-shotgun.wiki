> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-shotgun/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

Welcome to the release notes for this Engine. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.11.1
**2024-Sep-9**

Drop Qt4 compatibility - part 1

# v0.11.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v0.10.2
**2022-Mar-28**

ShotGrid branding updates.

# v0.10.1
**2021-Dec-1**

Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.

# v0.10.0
Rebranded to ShotGrid

# v0.9.0
**2020-Jul-14**

Adds Python 3 compatibility

# v0.8.2
**2018-May-10**

Updated to require core 18.24 for QT5 compatibility.

# v0.8.1
**2018-Apr-13**

Improvements to PySide2 Support.

# v0.8.0
**2017-April-13**

Added support for Pyside2.

# v0.7.0
**2017-Nov-08**

Updated for use with new core metrics

# v0.6.0
**2017-Sep-01**

Allows on-the-fly context changes.

# v0.5.5
**2017-Jul-31**

Adds back in Qt library path clearing, but only for KDE Linux.

# v0.5.4
**2017-Jul-26**

Removes the clearing of Qt library paths introduced in v0.5.3.

*Details:*

This has been removed in favor of a safer and more-targeted implementation of the same in tk-multi-launchapp.

# v0.5.3
**2017-Jun-06**

Fixes crashes on multiple Linux distributions when QT_PLUGINS_PATH is set.

# v0.5.2
**2016-Nov-08**

Updated Shotgun icon

# v0.5.1
Improved logic for indication of a UI present

*Details:*

This changes the meaning of the has_ui property so that it is consistent
with other engines. Previously has_ui would return True as soon as a
valid pyside/pyqt4 was detected. This is inconsistent with other
engines, where has_ui indicates that an active UI is present and
running. This pull request adjusts the shotgun engine so that has_ui
only returns true when a QApplication is actually active in the system.


# v0.5.0
Updated visual style to better match Maya.

*Details:*
This change affects the visual appearance of all apps running in the engine, making their visual appearance much more consistent with the look and feel that you would get inside Maya. Please note that after this upgrade, app UIs will look slightly different.

# v0.4.2
Updated PySide version handling to support very old versions!

# v0.4.1
Updated engine icon.

# v0.4.0
Added support for multi-select style UI apps.

# v0.3.6
Updated PyQt compatibility

# v0.3.5
Now uses the built in QT stylesheet introduced in Core v0.14.28.

# v0.3.4
Updated QT Style Sheet to include a border around text input elements.

# v0.3.3
Better Support for unicode.

# v0.3.2
Fixed a bug where debug logging was supressed from the output despite the debug flag being set.

# v0.3.1
Renames and support for the new name Sgtk.

# v0.3.0
Added PyQt Support.

*Details:*
 * Engine now supports PyQt4 for UIs. This is detected at runtime, and if     
   tank can load PyQt4 from the python system path, it will attempt to use it.
   This is a fallback in case PySide is not found.
 * Better error messages when PySide/PyQt4 is not installed - the engine now
   presents some more polished feedback in the case a UI based app is launched
   but neither PySide nor PyQt exists to handle the UI creation.

# v0.2.3
Fixed a bug which could cause apps raising Exceptions to be stuck in a loop.

# v0.2.2
Minor adjustments to PyQt4

# v0.2.1
Better QT App Support.

# v0.1.4
Added icon.

# v0.1.3
Updated manifest to require core v0.12.5

# v0.1.2
Fixed formatting bugs related to html characters and certain exceptions being raised.

# v0.1.1
Bug 19097: < and > Characters are now html escaped and no longer swallowed in the output.

# v0.1.0
First Release with the new Tank API.

# v0.0.1
Initial release to the App Store.















































