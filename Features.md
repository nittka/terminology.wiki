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

There are code templates for _Entry_ and _Term_. Templates insert not only a single item but a complete structure. Using (shift) tabulator, you can navigate between variable parts of the template. The preference page (Window->Preferences->Terminology->Templates or via the context menu within the Terminology editor) allows to add, modify or delete templates. Be sure to make heavy use of this feature as it will speed up editing your terminology.

### Template example
Assume your terms do not generally need products. so your templates for _Entry_ and _Term_ do not include them; but if there are products, then there are mostly one or two. You can use regular code completion for keyword and then the products... or you can create templates that greatly reduce the number of necessary keystrokes. Here is how you could define a template for a list of two products (result: `Products p1, p2`). On the templates preference page create a new template with the following properties.

* Name: p2
* Context: Keyword 'Products'
* Automatically insert: checked
* Description: inserts two products
* Pattern: Products ${product1:CrossReference('Term.products')}, ${product2:CrossReference('Term.products')}

The context is the place in the file where the template is applicable. You don't want the products template to be proposed if only a new entry is syntactically valid. This template is valid wherever the keyword `Products` is valid. In the proposals list, template proposals have a green bullet and are displayed using the pattern `name - description`.

Automatic insertion causes the template to be applied immediately if it is the only possible proposal. This is where the chosen name comes in handy! If you type `p2` (which is no valid syntax as `Products` is the expected keyword) and invoke code completion, the above template is applied as it is the only applicable proposal.

The pattern is the text inserted if the template is applied. The above pattern makes use of variables (`${variableName}`). Using (shift) tabulator you can navigate between variables when applying a template and type additional text not provided by the template. The same replacement text will be used for all occurrences of the same variable. In the above pattern `product1` and `product2` are the two variables. `:CrossReference('Term.products')` tells the framework to show a dropdown list of elements that are valid cross references for products in a term rather than leaving the text to be inserted completely up to the user.

For one product, use p1 as template name, adapt the description and leave out the comma and the second variable in the pattern. For three, adapt name and description and add append comma and a third variable (be sure to use product3 as variable name), and so on. If you now edit a term and want to add products, you know how many you need, type `p<number>` and invoke code completion. If in your use case the same product combinations occur frequently, write a template with the fixed text rather than using variables.

You can do the same for customers, in which case the context is `Keyword 'Customers'` and the cross reference type is `'Term.customers'`.

##Auto formatter
With shift-cmd-f you can auto format a file (or a selected region).

## Validation
Validation is primarily interesting for those actually maintaining the terminology. Hence, it is turned off by default. Via the preference page, error levels for different type of issues can be configured. The following issues are checked
* each entry has at most one preferred term per language
* each entry has at least one preferred term per language
 * `@MissingPreferredTermOK(nl, jp)` allows to suppress this validation for the selected languages for the annotated entry
 * an option allows globally disabling this check so that languages not used in an entry at all do not raise an issue
* entry ids must be unique per terminology
* the same term may exist only once within the same language (`@DuplicateOK` allows to suppress this validation for the annotated term)
* an entry must have a non-empty definition
* related entries must reference each other (both ways)

## Export
Term definitions can be exported into different formats. The compiler preference page automatically shows all known exporters which you can (de)activate individually. Activated exporters are invoked automatically during a project build (i.e. on saving a file, if automatic build is turned on).
You can add your own export format by deploying a plugin implementing the corresponding extension point. You find three example exporters in the repository (tbx, wiki, csv, json/html).