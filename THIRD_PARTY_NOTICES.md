# Third-party notices — preliminary inventory

Not a complete license notice or authorization to distribute. Publication remains blocked until exact bundled versions, modules, license texts, copyright notices and applicable source/relinking obligations are verified.

Build requirements identify PySide6 (Qt for Python), mss, NumPy and Pillow. Packaging uses PyInstaller and Inno Setup; Python runtime and transitive libraries may also be included. Verify actual binary inventory rather than assuming requirements equal contents. Qt/PySide6 licensing requires particular attention to LGPL/GPL module selection, corresponding source availability and library replacement rights. Audit all artwork, icons, fonts and other assets for provenance and redistribution permission. No claim of completed compliance is made.

## Artwork provenance

The maintainer confirms that the project artwork was created using ChatGPT or project-owned generation scripts, rather than obtained from external websites or other creators. This is a provenance declaration, not independent legal clearance. Third-party game trademarks and any recognizable third-party protected elements remain subject to applicable rights.

## Evidence-only RC1 package inventory — 30 November 2026

A private Windows evidence-only build inspected 298 application files and the versions of 22 distributions installed in the build environment. This is **not** an inventory of 22 libraries necessarily shipped. The packaged Qt DLLs identified were Qt6Core, Qt6Gui, Qt6Network, Qt6OpenGL, Qt6Svg and Qt6Widgets, with bindings/plugins. Also identified were Python 3.14, NumPy 2.5.5 with OpenBLAS, OpenSSL 3 DLLs, SQLite and Windows runtime libraries.

**Outstanding legal materials:** the collected PySide6/Shiboken wheel metadata included a commercial-license reference only; that reference is **not** a paid license grant. The open-source Qt LGPLv3/GPLv3 texts, module-specific third-party notices, verified corresponding source distribution and library-replacement procedure remain to be finalized before any release. OpenSSL, NumPy/OpenBLAS, Python and other native dependencies also need exact applicable notices verified. The packed Python code and preflight binary have not received complete privacy/security audits.

Official references for follow-up: [Qt licensing obligations](https://www.qt.io/development/open-source-lgpl-obligations), [Qt module licensing](https://doc.qt.io/qt-6.12/licensing.html), [Qt third-party components](https://doc.qt.io/qt-6/licenses-used-in-qt.html), [Qt for Python licensing](https://doc.qt.io/qtforpython-6/licenses.html), [OpenSSL license](https://www.openssl-library.org/source/license/).

No binaries have been published. A Firefox unsafe-download warning for build #12 remains unresolved; nothing here is a malware clearance.
