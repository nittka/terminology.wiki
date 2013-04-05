The terminology plugin was created using the Xtext framework. On this page, I want to list some of the (non-standard) modifications made as inspiration for those having to implement a similar functionality. I don't claim my solutions to be the recommended way for doing things.

## Search Dialog
The built in "Find model elements" has some drawbacks for the terminology use case. It is not per se restricted to terms (it finds all indexed model elements, other Xtext plugins may be installed, other models in the workspace), it closes on double clicking a search results (what the term you selected was not the one you looked for), it does not allow to define further search criteria (search also in definition, restrict search to terms for a particular customer).

This is why took the code of the open model element search and adapted it to create a richer search dialog for terminology search only. The code is in the search package of the UI plugin.

## Export
By default there is one generator/compiler per xtext language which is provided along with the language. For the terminology use case it should be easily possible to
* have different export formats (csv, wiki)
* (de)activate them individually
* easily adapt an export format without having to touch the main plugins

The main plugin provides an extension point that may be implemented by your own exporter plugins (3 examples are available in the repository - csv, wiki, tbx). If deployed in the running eclipse, they will be automatically available in the compiler preference page (for activating) and will be called when building a terminology file (if activated).
For now, the corresponding class is instantiated via its constructor, so you may not use injection.

See the schema definition in the language infrastructure plugin, the class TerminologyGeneratorParticipant, the generator package and the *BuilderPreference* classes in the UI plugin.

My comment about "implementation recommendation" applies to the exporter modifications in particular. In its current state it is intended to work well enough not to be elegant.

## Validation and Folding
As for the Xturtle editor, I implemented customizable folding (regions to be collapsed on editor startup) and validation (error levels). The current version of Xtend2 may be another source of inspiration for making the corresponding preference pages look even nicer. If I have time, I may refactor the code correspondingly.

## Index
In order to make the search dialog work properly, some extra information had to be put into the index. I consider modifications to the default implementation to be standard nowadays, but if you look for examples here is another one. TerminologyResourceDescriptionStrategy

## Sorting
When the main user of the plugin kept nagging about the sorting (upper case, lower case, umlaut), I learned that there are useful java libraries for that. So I use them for the outline sorting as well (TerminologyOutlineSorter in the UI plugin).