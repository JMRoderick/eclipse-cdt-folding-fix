# Eclipse CDT Code-Folding Stability Fix

Patches for Eclipse Platform (`4.38` / `R4_38`) and Eclipse CDT (`12.3.0`) that stop collapsed C/C++ functions from unexpectedly unfolding during routine editing.

## Problems Solved
1. **Deleting blank lines above folded functions (`Backspace`):** Prevents `ProjectionDocument` from treating a deletion immediately above a collapsed function as overlapping the hidden region.
2. **Inserting newlines or shifting offsets (`Enter` / `Backspace`):** Stops `ProjectionViewer` and `ProjectionAnnotationModel` from calling `expand()` on surrounding blocks during background reconciler offset shifts, while keeping manual gutter clicks (`+`) and `Ctrl+/` (`Toggle Folding`) working.
3. **Incomplete syntax mid-edit (unclosed `{` braces):** Pauses `DefaultCFoldingStructureProvider` updates while `fAST == null` or syntax errors exist, preserving active folds until valid syntax is restored.

## Included Patches
* `eclipse-folding-platform.patch` — Modifies `ProjectionDocument.java` (`org.eclipse.text`), `ProjectionViewer.java`, and `ProjectionAnnotationModel.java` (`org.eclipse.jface.text`).
* `eclipse-folding-cdt.patch` — Modifies `DefaultCFoldingStructureProvider.java` (`org.eclipse.cdt.ui`).

## Applying the Patches
Clone the matching Eclipse source tags (`R4_38` for `eclipse.platform.ui` and `CDT_12_3_0` for `cdt`), apply the patches with `git apply`, and build with Maven/Tycho:

```bash
git -C /path/to/eclipse.platform.ui apply /path/to/eclipse-folding-platform.patch
git -C /path/to/cdt apply /path/to/eclipse-folding-cdt.patch

## Disclaimer & License
These patches are provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or contributors be liable for any claim, damages, data loss, or other liability arising from applying, building, or using these modifications with Eclipse IDE. Back up your Eclipse installation and workspace before modifying or replacing core plugins.

Distributed under the terms of the [Eclipse Public License 2.0 (EPL-2.0)](https://eclipse.org "Eclipse Public License 2.0"), matching the upstream Eclipse Platform and CDT projects.
