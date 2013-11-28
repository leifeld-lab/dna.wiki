### [1.31](https://github.com/leifeld/dna/releases/tag/1.31) (2013-10-07)

* New feature: New ``subtract`` option for the ``agreement`` field in the network export window. If ``subtract`` is selected, ``combined`` ties will be added to the network and ``conflict`` ties will be deduced from the network. The result is a signed, valued graph with negative values representing more conflict than agreement between actors and with positive values representing more agreement than conflict. In visone, for example, all negative ties can be selected and removed in the attribute manager. In rDNA, ``agreement = 'subtract'`` will activate the new option.

### [1.30](https://github.com/leifeld/dna/releases/tag/1.30) (2012-09-23)

* Bugfix: Regular expressions were not loaded when a .dna file was opened. Fixing [issue #37](https://github.com/leifeld/dna/issues/37).
* Bugfix: In the statement list (both in the sidebar and in the exported .csv list), the text was shifted by a couple of words when specific escape sequences were present in the text. Fixing [issue #36](https://github.com/leifeld/dna/issues/36).

### [1.29](https://github.com/leifeld/dna/releases/tag/1.29) (2011-10-16)

* Bugfix: Running dna.network() and related rDNA methods multiple times is now possible. There was a memory/garbage collection problem. Fixing [issue #34](https://github.com/leifeld/dna/issues/34).
* Bugfix: The include isolates option was broken, causing multiple problems in DNA (e.g. with graphML export) and rDNA ("index out of bounds" exception). Fixing [issue #32](https://github.com/leifeld/dna/issues/32) and [issue #33](https://github.com/leifeld/dna/issues/33).

### 1.28 (2011-09-11)

* Enhancement: Statement frequencies of actors are now exported as attributes to graphML files. Fixing [issue #29](https://github.com/leifeld/dna/issues/29).
* Bugfix: The graphML export was broken whenever the name of at least one actor contained an apostrophe. Fixing [issue #30](https://github.com/leifeld/dna/issues/30).
* Bugfix: When time series statistics were exported, the number of actors was erroneously printed to the command line. Fixing [issue #28](https://github.com/leifeld/dna/issues/28).
* Bugfix: The dna.gui() method was fixed because many DNA features did not work when DNA was started from within R. Fixing [issue #31](https://github.com/leifeld/dna/issues/31).
* Bugfix: The lambda attenuation parameter was erroneously fixed at a value of 0.1.

### 1.27 (2011-04-13)

* New feature: Combinations of statement filters are now possible. Fixing [issue #25](https://github.com/leifeld/dna/issues/25).
* New feature: ignore.agreement option for the attenuation algorithm (both in DNA and rDNA).
* Enhancement: DNA remembers current working directory or last folder used (only within the current session). Fixing [issue #23](https://github.com/leifeld/dna/issues/23).
* Bugfix: DNA does not exit anymore after pressing cancel when closing a file or quitting DNA. Fixing [issue #27](https://github.com/leifeld/dna/issues/27).

### 1.26 (2011-04-04)

* New feature: The attenuation algorithm was modified: instead of adding inverse durations between statements to the edge weight, an exponential decay function with decay constant lambda is used. Added lambda parameter setting to the custom export options panel. Fixing [issue #3](https://github.com/leifeld/dna/issues/3).
* New feature: When normalizing edge weights in the time window algorithm, a parameter alpha can be set, which multiplies edge weights by a constant. Previously, the alpha constant was fixed at 100.
* Enhancement: The congruence and time window algorithms are much faster than before. Fixing [issue #24](https://github.com/leifeld/dna/issues/24).
* Enhancement: Loading .dna files is faster, especially for large files.
* Enhancement: Network export is slightly faster in general. Fixing [issue #24](https://github.com/leifeld/dna/issues/24).
* Bugfix: After using the attenuation algorithm, graphML files have arrow heads for edges.

### 1.25 (2011-03-18)

* New feature: dna.categories() method in rDNA.
* New feature: Added verbose, invert.persons, invert.organizations, and invert.categories arguments to dna.network() and dna.timeseries() in rDNA.
* Bugfix: ``Include lists`` in the time series statistics component had no effect in DNA.
* Bugfix: Normalization did not work when exporting networks (neither in DNA nor in rDNA).
* Bugfix: Fixed ``separate.actors`` argument in the dna.timeseries() method in rDNA.

### 1.24 (2010-11-23)

* Bugfix: Recode function caused an exception when either the person, organization or category list in the statement popup window was empty.
* Enhancement: The time series statistics component was rewritten to make it compatible with rDNA.

### 1.23 (2010-11-17)

* New feature: R bindings. DNA can be integrated into the statistical programming environment R via the R package rDNA.
* Enhancement: Actors and concepts are now put in quotation marks when being exported to a CSV file.
* Enhancement: The search field within articles listens to enter key presses.
* Enhancement: Menu item ``Exit`` was added to the file menu.
* Bugfix: Exporting actor attributes caused an exception when there were actors without an associated actor type.
* Bugfix: The New Article window was not scrollable.

### 1.22 (2010-09-17)

* Bugfix: Under some circumstances, statements could not be removed anymore.
* Bugfix: Removing an unused actor from the organization or person attribute manager and subsequently clicking on another actor's entry sometimes caused an exception.
* Bugfix: When closing a file, the regular expressions were not cleared in the sidebar.
* New feature: Document statistics are shown in the sidebar.

### 1.21 (2010-08-23)

* New feature: Attributes can be entered for persons and organizations. These attributes include the type of actor (including a color), an alias name or description, and additional notes.
* New feature: CSV export facility for attributes of actors.
* Enhancement: GraphML export (for visone) has been rewritten. It now includes colors, shapes and actor attributes.
* Enhancement: The combo box for actor or category selection in a statement popup has been improved. Overwriting entries is more intuitive, and colors can be used to show the type of actor.
* Enhancement: Exporting a list of all statements is now possible from the Export menu (used to be in the Network export window).

### 1.20 (2010-07-17)

* Bugfix: prohibit two concurrent search threads at the same time.
* Bugfix: disable search button while searching.
* Bugfix: saving upon close sometimes killed the current file.
* Bugfix: regular expressions are now directly highlighted after adding them.
* Enhancement: statement filter takes less space.
* Enhancement: statement list has been replaced by a sidebar where many functions now reside.
* Enhancement: toolbar replaced by a menu.
* Enhancement: collapsible full-text search panel at the bottom of the main window.

### 1.19 (2010-06-15)

* New feature: Full-text search function across articles.
* New feature: SONIA algorithm for the dynamic visualization of affiliation networks.
* Enhancement: DNA can try to repair corrupt .dna files automatically.
* Enhancement: Resizable layout. DNA can now be run in full-screen mode.
* Bugfix: after clicking on ``show all statements``, one can now open and import files without exceptions being displayed.

### 1.18 (2010-06-05)

* New feature: Within-actor contradiction report.
* New feature: Keyword filter in the "import articles" function.
* New feature: Affiliation networks can be exported as CSV lists, a nodelist format.
* Enhancement: Added a progress bar for the "import articles" function.
* Bugfix: The ``import articles`` function imported the wrong articles.

### 1.17 (2010-02-28)

* New feature: Search function inside articles (in the upper right corner of the DNA window).
* Enhancement: Added an improved progress bar to the network export window.
* Enhancement: Error messages on the terminal are now shown in red color.
* Enhancement: The progress log in the network export window was replaced by more detailed progress messages on the terminal.
* Enhancement: The text window does not jump to the bottom anymore after inserting or removing statements.
* Bugfix: Spaces are not replaced by underscores anymore during DL file export.
* Bugfix: The ``import articles`` function was broken in version 1.16.
* Bugfix: The "out of memory" error message now works properly.
* Bugfix: Now displaying a more detailed error message when DNA can't open a file.
* Bugfix: The network export window is now loaded faster than before.

### 1.16 (2010-02-23)

* Enhancement: More flexible recode window with wildcards and more flexible statement selection.
* New feature: Regular expressions highlighter (can highlight keywords in the text).
* New feature: Progress bars are displayed when saving or loading big files.
* Bugfix: A message is now displayed when Java runs out of memory (i.e. Java Heap Space Error).
* Bugfix: A graphical error during the network export has been fixed. There is now a new status message log.
* The DL edgelist file format has been removed.

### 1.15 (2009-01-31)

* The affiliation algorithm has been modified: If the ``combined`` option is selected in the ``agreement`` panel, multiplex networks are now created.
* Swap actor fields option added to the recode function.

### 1.14 (2009-11-30)

* Enhancement: The combo boxes for actors and categories in the statement tooltips now have an autocomplete function. The corresponding list items are automatically selected if you enter some characters.

### 1.13 (2009-10-30)

* ``Ignore duplicates`` option for the co-occurrence and affiliation algorithm.
* ``Include isolates`` option for the affiliation algorithm.

### 1.12 (2009-10-25)

* SONIA export filter.
* Article import function.
* Statement ID regex filter.

### 1.11 (2009-09-22)

* Export component for time series/frequency statistics.

### 1.10 (2009-09-17)

* Statement recoding component.
* Export option for isolates in the co-occurrence algorithm.

### 1.09 (2009-09-05)

* Rewritten coding module.
* New data structure with statements saved separately from the text.
* Statement list in a sidebar.
* Statement filters.

### 1.08 (2009-08-02)

* Bugfix: CSV list export was corrupt.

### 1.07 (2009-07-15)

* Bugfix: Filtering hidden control sequences in article.
* Improved edgelist export.

### 1.06 (2009-07-04)

* Redesigned export window.
* Commetrix export filter.
* Exclude lists in the network export window.

### 1.05 (2009-06-21)

* Many small improvements in the coding window.
* GraphML labels embedded.

### 1.04 (2009-06-18)

* Bugfix: Now preventing users from inserting ``<``, ``>``, and ``"`` into the text window.

### 1.03 (2009-06-03)

* Export filters for CSV matrix and DL fullmatrix.

### 1.02 (2009-05-28)

* Bugfix: Support for Eastern languages was corrupt on non-Unix systems.

### 1.01 (2009-04-17)

* Bugfix: Export window was not opened when the range of dates was < 20.

### 1.00 (2009-04-16)

* First Public Release of the Discourse Network Analyzer