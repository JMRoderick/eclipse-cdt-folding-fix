# Eclipse CDT Code-Folding Stability Fix

> **Download Prebuilt JARs:** Grab the ready-to-install `.jar` plugins from the [**Latest Release**](https://github.com) page (or build from the `.patch` files below).

Patches for **Eclipse Platform (`4.38` / `R4_38`)** and **Eclipse CDT (`12.3.0` / `CDT_12_3_0`)** that prevent collapsed C/C++ functions from unexpectedly unfolding during routine editing.

## Problems Solved
1. **Deleting blank lines above folded functions (`Backspace`):** Prevents `ProjectionDocument` from treating a deletion immediately above a collapsed function as overlapping its hidden region.
2. **Inserting newlines or shifting offsets (`Enter` / `Backspace`):** Stops `ProjectionViewer` and `ProjectionAnnotationModel` from calling `expand()` on surrounding blocks during background reconciler offset shifts, while keeping manual gutter clicks (`+`) and `Ctrl+/` (`Toggle Folding`) working.
3. **Incomplete syntax mid-edit (unclosed `{` braces):** Pauses `DefaultCFoldingStructureProvider` updates while `fAST == null` or syntax errors exist, preserving active folds until valid syntax is restored.
4. **Stale gutter `+`/`-` folding icons when inserting or editing lines:** Forces `ProjectionViewer` to redraw the vertical ruler on `UpdateDocumentListener.documentChanged()` and after `catchupWithProjectionAnnotationModel()` so gutter folding markers stay aligned with shifted line numbers immediately without requiring a scroll event.

5. **Preprocessor `#if 0` branch folding & startup stability:** Prevents newly typed or pasted `#if 0 ... #endif` blocks from self-closing, preserves collapsed state on shifted `#if 0` blocks and functions during unclosed quotes (`'`) or braces (`{`), and ensures inactive `#if 0` blocks open collapsed on startup.

## Included Files
* `eclipse-folding-platform.patch` — Modifies `ProjectionDocument.java` (`org.eclipse.text`), `ProjectionViewer.java`, and `ProjectionAnnotationModel.java` (`org.eclipse.jface.text`).
* `eclipse-folding-cdt.patch` — Modifies `DefaultCFoldingStructureProvider.java` (`org.eclipse.cdt.ui`).
* `LICENSE` — Full text of the Eclipse Public License 2.0 (EPL-2.0).

## Scope & Caveats

* **Editor Target:** Designed for CDT's classic **C/C++ Editor** (`org.eclipse.cdt.ui`). Files opened in the Generic Text Editor (LSP/`clangd`) use a separate folding provider.
* **Version Qualifiers:** The patches bump bundle micro-versions (`org.eclipse.text` -> `3.14.901`, `org.eclipse.jface.text` -> `3.32.7`, `org.eclipse.cdt.ui` -> `9.1.1`) so Equinox P2 recognizes them as upgrades over m4.38` / `12.3.0`.
  - **What a bundle is:** In Eclipse, a "bundle" is a modular `.jar` plugin file that packages compiled Java classes and a `MANIFEST.MF` metadata file.
  - **What Equinox P2 is:** Equinox P2 (*Provisioning Platform*) is Eclipse's built-in package and update manager that resolves version numbers and installs plugins.

## Before You Start (Back Up Your Eclipse Installation)

* **Find your Eclipse installation folder (`<eclipse-install-dir>`):** This is the folder containing `<eclipse-install-dir>/plugins/` and `<eclipse-install-dir>/configuration/`.
  - **Linux / macOS folder lookup:** `dirname "$(readlink -f "$(which eclipse)")"`
  - **Windows (PowerShell) folder lookup:** `(Get-Command eclipse.exe).Source | Split-Path`
  - **Inside Eclipse (Any OS);** Open **Help > About Eclipse IDE Installation Details > Configuration** and check `eclipse.home.location`.
* **Back up your Eclipse installation:** Copy the entire `<eclipse-install-dir>` folder (or at a minimum, back up `<eclipse-install-dir>/configuration/org.eclipse.equinox.simpleconfigurator/bundles.info`) before making any changes.
* **Record your starting configuration:** Inside Eclipse, open **Help > About Eclipse IDE Installation Details > Installation History** and note the timestamp of your current configuration so you know exactly which one to revert to later.

## Prerequisites
* **Java 21+** (tested with OpenJDK / Temurin 25)
* **Apache Maven 3.9+** (Tycho builds automatically from source)

## Building from Source

These steps compile the three patched Eclipse plugin `.jar` files from source:

* Clone the matching upstream tags:
  `git clone --depth 1 --branch R4_38 https://github.com/eclipse-platform/eclipse.platform.ui.git`
  `git clone --depth 1 --branch CDT_12_3_0 https://github.com/eclipse-cdt/cdt.git`
* Apply both patches:
  `git -C eclipse.platform.ui apply /path/to/eclipse-folding-platform.patch`
  `git -C cdt apply /path/to/eclipse-folding-cdt.patch`
* Build the three `_jar` files with Maven/Tycho (requires a clean git working tree or local commit):
  `mvn -f eclipse.platform.ui/pom.xml package -pl bundles/org.eclipse.text,bundles/org.eclipse.jface.text -am -DskipTests -Dtycho.apitools.generate.skip=true -Dtycho.baselineReplace=none`
  `mvn -f cdt/pom.xml package -pl core/org.eclipse.cdt.ui -am -DskipTests -Dtycho.apitools.generate.skip=true -Dtycho.baselineReplace=none`
* Locate the three compiled `.jar` files in the `target/` directories:
  - `eclipse.platform.ui/bundles/org.eclipse.text/target/org.eclipse.text-3.14.901*-SNAPSHOT.jar`
  - `eclipse.platform.ui/bundles/org.eclipse.jface.text/target/org.eclipse.jface.text-3.32.7*-SNAPSHOT.jar`
  - `cdt/core/org.eclipse.cdt.ui/target/org.eclipse.cdt.ui-9.1.1*-SNAPSHOT.jar`

## Installing into an Existing Eclipse 4.38 Installation

* Close Eclipse completely before modifying any files.
* Create a `<eclipse-install-dir>/dropins/folding-fix/plugins` directory inside your Eclipse installation folder.
* Copy the three built `.jar` files (`org.eclipse.text_*.jar`, `org.eclipse.jface.text_*.jar`, and `org.eclipse.cdt.ui_*.jar`) into `<eclipse-install-dir>/dropins/folding-fix/plugins/`.
* Open `<eclipse-install-dir>/configuration/org.eclipse.equinox.simpleconfigurator/bundles.info` inside your Eclipse folder.
* Update the `org.eclipse.text`, `org.eclipse.jface.text`, and `org.eclipse.cdt.ui` lines to point to their new version numbers and `<eclipse-install-dir>/dropins/folding-fix/plugins/` paths (removing any duplicate entries for those three bundles):

  **EXAMPLE OF THE LINE EDITING:**

  **Before:**
  ```text
  org.eclipse.text,3.14.900.v20251117-0654,plugins/org.eclipse.text_3.14.900.v20251117-0654.jar,4,false
  org.eclipse.jface.text,3.32.0.v20251121-0645,plugins/org.eclipse.jface.text_3.32.0.v20251121-0645.jar,4,false
  org.eclipse.cdt.ui,9.1.0.202511252200,plugins/org.eclipse.cdt.ui_9.1.0.202511252200.jar,4,false
  ```

  **After:**
  ```text
  org.eclipse.text,3.14.901.v20261226-0724,dropins/folding-fix/plugins/org.eclipse.text_3.14.901.v20261226-0724.jar,4,false
  org.eclipse.jface.text,3.32.7.v20261227-1356,dropins/folding-fix/plugins/org.eclipse.jface.text_3.32.7.v20261227-1356.jar,4,false
  org.eclipse.cdt.ui,9.1.1.202612271352,dropins/folding-fix/plugins/org.eclipse.cdt.ui_9.1.1.202612271352.jar,4,false
  ```
* **Delete the cached OSGi runtime folders:**
  - `<eclipse-install-dir>/configuration/org.eclipse.osgi`
  - `<eclipse-install-dir>/configuration/org.eclipse.core.runtime`
  - `<eclipse-install-dir>/configuration/org.eclipse.update`

  OSGi (*Open Services Gateway initiative*) is Eclipse's modular plugin engine. Deleting its cached metadata forces Eclipse to re-read your updated `<eclipse-install-dir>/configuration/org.eclipse.equinox.simpleconfigurator/bundles.info` and load the new `.jar` files cleanly.
* Launch Eclipse once from the terminal using the `-clean` flag (`<eclipse-install-dir>/eclipse -clean`).

## Reverting to Stock Eclipse

* Close Eclipse completely.
* Delete `<eclipse-install-dir>/dropins/folding-fix/`.
* Restore your backed-up `<eclipse-install-dir>/configuration/org.eclipse.equinox.simpleconfigurator/bundles.info` file (or restore your full Eclipse folder backup).
* Delete the three cached OSGi runtime folders (`<eclipse-install-dir>/configuration/org.eclipse.osgi`, `<eclipse-install-dir>/configuration/org.eclipse.core.runtime`, and `<eclipse-install-dir>/configuration/org.eclipse.update`).
* Launch Eclipse once with the `-clean` flag (`<eclipse-install-dir>/eclipse -clean`).
* *(Optional — if installed via Equinox P2 instead of `<eclipse-install-dir>/dropins/`)*: Open **Help > Installation Details > Installation History**, select the configuration timestamp recorded in **Before Installing**, and click **Revert**.

## Call-Site & Impact Audit
A codebase-wide caller audit across `eclipse.platform.ui` and `cdt` confirmed that all modifications are confined to internal implementation methods with no public API changes or unintended side effects:

1. **`ProjectionAnnotationModel` & `ProjectionViewer` (`expandAll` / `modifyAnnotations`):**
   * User-initiated expand actions—gutter `+` clicks, keyboard expand (`Ctrl+Numpad_Add`), `Ctrl+/` (`Toggle Folding`), navigating to compiler errors/search matches (`exposeModelRange`), and direct edits inside a hidden region (`handleVisibleDocumentChanged`)—all route through `expand()`, `expandAll()`, or `toggleExpansionState()`, which set `fAllowExpand = true` and continue to unfold normally.
   * Background CDT reconciler updates route exclusively through `modifyAnnotations()`, which sets `fAllowExpand = false` to prevent unintended unfolding during offset shifts.
2. **`ProjectionViewer` (`catchupWithProjectionAnnotationModel` / `processDeletions` / `processChanges`):**
   * All three methods are `private` to `ProjectionViewer`; no external classes or subclasses call them directly.
3. **`ProjectionDocument` (`ChildDocument` & `ProjectionDocumentManager`):**
   * `ChildDocument` is the only subclass of `ProjectionDocument` in `org.eclipse.text`. The boundary-overlap fix preserves existing public API signatures across both standard code folding and segmented sub-documents.
4. **`DefaultCFoldingStructureProvider`:**
   * Confined to the internal `org.eclipse.cdt.internal.ui.text.folding` package implementing `ICFoldingStructureProvider`, with no external callers or extension points affected.

## Disclaimer & License
I used an AI and about 36 hours to trace this bug down. It works on my machine, but we will need some guinea pigs to test if this patch is stable on other machines.
These patches are provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or contributors be liable for any claim, damages, data loss, or other liability arising from applying, building, or using these modifications with Eclipse IDE. Back up your Eclipse installation and workspace before modifying or replacing core plugins.

Distributed under the [Eclipse Public License 2.0 (EPL-2.0)](https://eclipse.org).
