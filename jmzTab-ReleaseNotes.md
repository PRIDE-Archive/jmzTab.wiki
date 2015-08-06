**jmzTab version 3.0.2 - (12. Febreruary 2015)**
  * general refinements and bug fixing
  * removes from the mzTabCLI the need to separate the input and output directory from the file
  * allow parsing the file with the columns in different order to the one define in the specification. Due to this new feature the defaults columns need to be added manually to the factory. Examples:

``` java
MZTabColumnFactory prh = MZTabColumnFactory.getInstance(Section.Protein_Header);
prh.addDefaultStableColumns();
// add other optional columns
prh.addBestSearchEngineScoreOptionalColumn(ProteinColumn.BEST_SEARCH_ENGINE_SCORE, 1);

MZTabColumnFactor peh = MZTabColumnFactory.getInstance(Section.Peptide_Header);
peh.addDefaultStableColumns();
// add other optional columns
peh.addBestSearchEngineScoreOptionalColumn(ProteinColumn.BEST_SEARCH_ENGINE_SCORE, 1);

MZTabColumnFactory psh = MZTabColumnFactory.getInstance(Section.PSM_Header);
psh.addDefaultStableColumns();
// add other optional columns
psh.addSearchEngineScoreOptionalColumn(PSMColumn.SEARCH_ENGINE_SCORE, 1, null);

MZTabColumnFactory smh = MZTabColumnFactory.getInstance(Section.PSM_Header);
smh.addDefaultStableColumns();
// add other optional columns
smh.addSearchEngineScoreOptionalColumn(PSMColumn.SEARCH_ENGINE_SCORE, 1, null);
```

**jmzTab version 3.0.0 - (1. August 2014)**
  * update version of the library to the Specification Document 1.0 RC 5 - (30. June 2014)
  * new modular version of the jmzTab library. This version allows a easier integration in other projects because minimizes the number dependencies per module.
  * first version of mzIdentML converter
  * general refinements and bug fixing
  * update mzTab examples

---

**jmzTab version 2.1.5 - (5. December 2013)**
  * Fixed bugs
  * Add SmallMoleculeTest to generate a mztab file which including small molecule records.
  * Move conf/**.properties to src/resources/conf/**.properties, thus, the jar file will include these property files.
  * Create SearchEngineParam and SearchEngineScoreParam
  * Redefine ConvertProvider class
  * Update mzTab examples

---

**jmzTab version 2.1.4 - (5. November 2013)**
  * update metadata, add id number for some elements.
  * uploaded new mzTab example files (validated with jmzTab)

---

**jmzTab version 2.1.3 - (18. October 2013)**
  * export pride-q to mzTab
  * export PRIDE XML to mzTab

---

**jmzTab version 2.1.2 - (18. September 2013)**
  * Modify MZTabCommandLine and MZTabInspector
  * Allow user exchange the order of columns in table based section.

---

**jmzTab version 2.1.1 - (9. July 2013)**
  * modify table-style section header and record fill based on newest specification.
  * Add MZTabUtilTest and fixed a bug in parsing modification.
  * Add a lots of test cases.

---

**jmzTab version 2.1.0 - (14. Juny 2013)**
  * Reorganized the API package structure based on mzTab specification version 1.0 release candidate 4.
  * implement prideq export mztab

---

**jmzTab version 2.0.5 - (3. April 2013)**
  * Add simple GUI -- MZTabInspector
  * Update wiki documents.

---

**jmzTab version 2.0.4 - (25. March 2013)**
  * Modify MZTabErrorList
  * Modify command line interface
  * Create a MZTabFileChecker, which used to check MZTabFile internal constraints.
  * remove AbstractMZTabRecord to MZTabRecord

---

**jmzTab version 2.0.3 - (21. March 2013)**
  * fixed some bugs in model.
  * fixed command line interface and provide some demo (see demo.bat in testset directory)
  * modify assembly.xml, implement maven package command.

---

**jmzTab version 2.0.2 - (11. March 2013)**
  * modify MZTabFile, make the model package to a independent model.
  * modify MZTabFileParser, parse a text file and generate MZTabFile model.
  * finish PRIDE XML convert to mzTab
  * modify command line interface

---

**jmzTab version 2.0.1 - (4. March 2013)**
  * Enrich the methods of jmztab model.
  * Modify model, add property change listener into Metadata, SubUnit and MZTabColumnFactory. Create a OperationCenter used to operator property change event.
  * Finish MZTabFileMerger

---

**jmzTab version 2.0 - (26. February 2013)**
  * Reorganized the jmzTab API, based on mzTab specification version 1.0 release candidate 2.
  * add load function, load a table line into a record.
  * Rename PeptideRecord --> Peptide, ProteinRecord --> Protein,
  * SmallMoleculeRecord --> SmallMolecule
  * Alter Software, Email check level from error to warn
  * Add Command Line Interface, MZTabCommandLine
  * Add MZTabFile to buffered the tabFile into memory.

---

**jmzTab version 1.0.9 - (18. February 2013)**
  * Added support for the latest version of the mzTab specification:
  * BUGFIX: Fixed null pointer exception when accessing msFiles in a file that doesn't contain any.

---

**jmzTab version 1.0.8 - (21. May 2012)**
  * BUGFIX: Unit.setPublication() checks null values now.

---

**jmzTab version 1.0.7 - (4. May 2012)**
  * **CHANGED NAME**: Changed name from mztab-java to jmzTab. Packages are now uk.ac.ebi.pride.jmztab.
  * NEW FEATURE: Updated library to support mzTab 0.9.2
    * Only uses "NA" to report missing values
    * Added "smiles" and "inchi\_key" columns to the small molecules section.

---
