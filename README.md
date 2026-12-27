# Eclipse CDT Code-Folding Stability Fix

> **Download Prebuilt JARs:** Grab the ready-to-install `.jar` plugins from the [**Latest Release**](https://github.com) page (or build from the `.patch` files below).

Patches for **Eclipse Platform (`4.38` / `R4_38`)** and **Eclipse CDT (`12.3.0` / `CDT_12_3_0`)** that prevent collapsed C/C++ functions from unexpectedly unfolding during routine editing.

## Problems Solved
1. **Deleting blank lines above folded functions (`Backspace`):** Prevents `ProjectionDocument` from treating a deletion immediately above a collapsed function as overlapping its hidden region.
2. **Inserting newlines or shifting offsets (`Enter` / `Backspace`):** Stops `ProjectionViewer` and `ProjectionAnnotationModel` from calling `expand()` on surrounding blocks during background reconciler offset shifts, while keeping manual gutter clicks (`+`) and `Ctrl+/` (`Toggle Folding`) working.
3. **Incomplete syntax mid-edit (unclosed `{` braces):** Pauses `DefaultCFoldingStructureProvider` updates while `fAST == null` or syntax errors exist, preserving active folds until valid syntax is restored.
4. **Stale gutter `+`/`-` folding icons when inserting or editing lines:** Forces `ProjectionViewer` to redraw the vertical ruler on `UpdateDocumentListener.documentChanged()` and after `catchupWithProjectionAnnotationModel()` so gutter folding markers stay aligned with shifted line numbers immediately without requiring a scroll event.

## Included Files
* `eclipse-folding-platform.patch` — Modifies `ProjectionDocument.java` (`org.eclipse.text`), `ProjectionViewer.java`, and `ProjectionAnnotationModel.java` (`org.eclipse.jface.text`).
* `eclipse-folding-cdt.patch` — Modifies `DefaultCFoldingStructureProvider.java` (`org.eclipse.cdt.ui`).
* `LICENSE` — Full text of the Eclipse Public License 2.0 (EPL-2.0).

## Scope & Caveats
* **Editor Target:** Designed for CDT's classic **C/C++ Editor** (`org.eclipse.cdt.ui`). Files opened in the Generic Text Editor (LSP/`clangd`) use a separate folding provider.
* **Version Qualifiers:** The patches bump bundle micro-versions (`org.eclipse.text` -> `3.14.901`, `org.eclipse.jface.text` -> `3.32.7`, `org.eclipse.cdt.ui` -> `9.1.1`) so Equinox P2 recognizes them as upgrades over `4.38` / `12.3.0`.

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

## Prerequisites
* **Java 21+** (tested with OpenJDK / Temurin 25)
* **Apache Maven 3.9+** (Tycho builds automatically from source)

## Building from Source
1. Clone the matching upstream tags:

       git clone --depth 1 --branch R4_38 https://github.com
       git clone --depth 1 --branch CDT_12_3_0 https://github.com

2. Apply the patches:

       git -C eclipse.platform.ui apply /path/to/eclipse-folding-platform.patch
       git -C cdt apply /path/to/eclipse-folding-cdt.patch

3. Build the modified bundles with Maven/Tycho:

       mvn -f eclipse.platform.ui/pom.xml package -pl bundles/org.eclipse.text,bundles/org.eclipse.jface.text -am -DskipTests -Dtycho.apitools.generate.skip=true -Dtycho.baselineReplace=none
       mvn -f cdt/pom.xml package -pl core/org.eclipse.cdt.ui -am -DskipTests -Dtycho.apitools.generate.skip=true -Dtycho.baselineReplace=none

## Installing into an Existing Eclipse 4.38 Installation
*(Close Eclipse before installing.)*

1. **Install `org.eclipse.text` and `org.eclipse.jface.text` via Equinox P2:**

       mkdir -p /tmp/p2-src/plugins
       cp eclipse.platform.ui/bundles/org.eclipse.text/target/org.eclipse.text-*.jar \
          eclipse.platform.ui/bundles/org.eclipse.jface.text/target/org.eclipse.jface.text-*.jar \
          /tmp/p2-src/plugins/

       /path/to/eclipse/eclipse -nosplash --launcher.suppressErrors \
         -application org.eclipse.equinox.p2.publisher.FeaturesAndBundlesPublisher \
         -metadataRepository file:/tmp/p2-repo \
         -artifactRepository file:/tmp/p2-repo \
         -source /tmp/p2-src -compress -publishArtifacts

       /path/to/eclipse/eclipse -nosplash --launcher.suppressErrors \
         -application org.eclipse.equinox.p2.director \
         -repository file:/tmp/p2-repo \
         -installIU org.eclipse.text,org.eclipse.jface.text

2. **Update `DefaultCFoldingStructureProvider` in `org.eclipse.cdt.ui`:**
   Because `org.eclipse.cdt.platform.feature.group` pins `org.eclipse.cdt.ui` to an exact qualifier in root EPP packages, back up `/path/to/eclipse/plugins/org.eclipse.cdt.ui_9.1.0.*.jar` and replace `org/eclipse/cdt/internal/ui/text/folding/DefaultCFoldingStructureProvider*.class` inside it with the compiled classes from `cdt/core/org.eclipse.cdt.ui/target/org.eclipse.cdt.ui-9.1.1-SNAPSHOT.jar`.
3. **Start Eclipse once with `-clean`** to refresh the OSGi class cache.

## Reverting to Stock Eclipse
* Restore your backed-up `org.eclipse.cdt.ui_9.1.0.*.jar.ORIG` file.
* In Eclipse, open **Help > Installation Details > Installation History**, select the configuration prior to installing `org.eclipse.text` / `org.eclipse.jface.text`, and click **Revert**.

## Disclaimer & License
I used an AI and about 36 hours to trace this bug down. It works on my machine, but we will need some guinea pigs to test if this patch is stable on other machines.
These patches are provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or contributors be liable for any claim, damages, data loss, or other liability arising from applying, building, or using these modifications with Eclipse IDE. Back up your Eclipse installation and workspace before modifying or replacing core plugins.

Distributed under the [Eclipse Public License 2.0 (EPL-2.0)](https://eclipse.org).
