## Add your own export format

The source code of the existing exporters serves as entry point for adding your own export formats.
The tbx and wiki exports are the most straight-forward ones.
Start by modifying those and make sure you see the result of the modifications in the output produced from your terminology.
Once you are sure of the process, you are ready to write your own exporter.
Note that you are not forced to use Xtend, plain java classes are just as fine.

The `plugin.xml` registering your exporter class and the exporter class extending `de.itemis.tooling.terminology.generator.TerminologyGeneratorParticipant` are the central elements of an exporter plugin.

The exporter API is very primitive. The class constructor provides an exporter id for identification, the display name for the preference page and the default output folder.
The one method to implement - `gefFileContents` - is expected to return a list of filename/content pairs. These are then actually written to the file system by the terminology generator infrastructure.

The simplest way to try out your own exporter is as follows
* export it as deployable plug-in (Export->Plug-in Development->Deployable plug-ins and fragments)
* place the resulting jar into the dropins folder of the Eclipse with installed Terminology Editor
* run that Eclipse and make sure the exporter is activated (Terminology-Compiler preference page)

In the future, it will make sense to provide infrastructure to run an exporter headless from a test case.

## Adapt the web search to your needs

An important requirement is making the terminology available to non-Eclipse-users as well.
Have a look at the `terminology.websearch.scaffold` project.
It is based on the jQuery and filter.js projects and provides a simple search dialog for browsing the entire terminology.

In order to try out the search with your terminology
* make sure the json exporter is installed and active
* run a clean build on your terminology
* copy `terms.json` and `terms.html` generated from your terminology and paste them into the `data`-folder of the search page project
* open the `index.html` in a web browser

For minor layout modifications, just adapt the `style.css`.
If you want to reorder items in the search bar, do so by reordering the corresponding `<div>`s in the `index.html`.
If you want further search options or a completely different layout for the entry details, you might have to adapt the json exporter to include the necessary raw data as well as the `terms.js` for the missing search capabilities.