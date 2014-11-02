This is a more or less complete list of features implemented in the terminology plugin. We assume general knowledge about how to use Eclipse.

### Preliminaries
The main terminology model defines language, grammar information, product ids etc. that may be used in the terminology's entries. The elements thus defined are then referenced in the entries and terms via their id. Many of the editor's features make use of these cross references, e.g. hover, navigation or rename refactoring.

Many of the features described below are customizable via the editor's preference page (main category "Terminology"). You can open it via the Eclipse menu or the editor's context menu. Some changes require rebuilding a project before taking effect.

All keybindings given below assume a Mac environment. cmd usually translates to ctrl on other systems. The keybindings can be configured as usual.

## Search
There is a terminology specific search dialog (cmd-F3) or Navigate->Terminology search menu item. You can use it for finding terms. The search results can be influenced as follows:
* Matches are narrowed down via a search pattern. Wildcards are * for an arbitrary number of characters, ? for exactly one. The term itself is always matched against the pattern.
* If the corresponding boxes are checked, the search pattern is matched against the definition of an entry or the usage information of the term as well
* Only terms with the selected status are retrieved (i.e. at least one of the status should be checked).
* Customer/product selection (if enabled) are interpreted as follows.
 * If no customer/product is selected, no filtering is done. That is, if no customer is selected, all terms matching the rest of the criteria are shown, the term's customer information is ignored completely.
 * If a customer is selected, a match must reference at least one of the selected ones. The same is true for the customer selection. (That is, if both customers and products are selected, a match must reference one of the customers and one of the products)

## Information
### Folding
An entry's meta data, complete term definitions and Feedback blocks (multi-line strings) can be folded. The left editor ruler contains corresponding symbols. In the ruler context menu you find a folding sub-menu, where you can collapse all terms of the file, for example. In the folding preference page you can define which regions should be folded on opening the editor.

### Outline and Quick outline
The outline view gives you a sortable overview of all terms per language. A term's image represents its status (preferred green, permitted yellow, superseded grey, rejected red). Editor and outline can be linked, i.e. when selecting an outline entry the corresponding term is revealed and vice versa.

The quick outline is opened via the editor's context menu or cmd-o. It provides a quick way of filtering terms defined in the current file (entering a prefix/substring of the term). * is the wildcard for an arbitrary number of characters, ? represents exactly one character.

### Hover
Hovering over cross references shows you the corresponding display names defined in the main terminology file. Hovering over an entry id shows a summary of that entry (definition, terms). Hovering over a term shows the term's attributes (which is helpful if the term region is folded).

### Highlighting
Xtext's default highlighting for strings, comments and keywords is extended by the possibility to highlight definitions and (preferred) terms. Colors etc. can be configured via the syntax coloring preference page.

## Navigation etc.
The following elements of an entry are references: entry status, author, term language, grammar information, customers, products. They have to be defined in the main terminology file, otherwise an error is raised.
* with F3 jumps to the definition of an element
* shift-cmd-g searches for all references to an element
* alt-cmd-r allows to rename an element (and all its references)

## Code Completion
Code completion is invoked by ctrl-space. Keywords and referrable elements are proposed in the appropriate places. When using code completion for related entries, you can also start writing a term. When selecting a proposal, the text is replaced by the appropriate entry id.

There are code templates for _entry_ and _term_. Templates insert not only a single item but a complete structure. Using (shift and) tabulator, you can navigate between variable parts of the template. The preference page allows to add, modify or delete templates.

##Auto formatter
With shift-cmd-f you can auto format a file (or a selected region).

## Validation
Validation is primarily interesting for those actually maintaining the terminology. Hence, it is turned off by default. Via the preference page, error levels for different type of issues can be configured. The following issues are checked
* each entry has at most one preferred term per language
* each entry has at least one preferred term per language (`@MissingPreferredTermOK(nl, jp)` allows to suppress this validation for the selected languages for the annotated entry)
* entry ids must be unique per terminology
* the same term may exist only once (`@DuplicateOK` allows to suppress this validation for the annotated term)
* an entry must have a non-empty definition
* related entries must reference each other (both ways)

## Export
Term definitions can be exported into different formats. The compiler preference page automatically shows all known exporters which you can (de)activate individually. Activated exporters are invoked automatically during a project build (i.e. on saving a file, if automatic build is turned on).
You can add your own export format by deploying a plugin implementing the corresponding extension point. You find three example exporters in the repository (tbx, wiki, csv, json/html).