# NOTES

When building the DMG, use:

`./configure --with-boost-system=boost_system-mt`

that should fix the error where the executable would fail when installed on machines without boost. It's an error in the configure scripts ignoring the boost_system-mt library when linking which results in `make deploy` thinking the library already exists in the DMG.
