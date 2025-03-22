## General requirements

In order to use the Terminology Editor, you need an Eclipse with Xtext and the Terminology features installed.
The old plugin version 1.2.0 requires Xtext 2.4 (runtime) or later and runs with Eclipse versions 2021-12 and earlier.
For newer Eclipse versions use the editor plugin version 2.0.0.
You can either install the necessary features separately using the update sites given below or use the [Oomph Installer](https://wiki.eclipse.org/Eclipse_Oomph_Installer "Oomph installer"), selecting the project setup appropriate for your use case.

I recommend using the Oomph installer.
Oomph is cool. It is an extremely useful tool for managing your Eclipse installations (including personal preferences you would have to apply to every new workspace).
Even projects whose setup files are not maintained by the Oomph team can now be installed very easily.

On the project selection page of the installation wizard, select a main catalog (e.g. github), click on the green plus (add setup) in the upper right corner and paste the setup uri given below. This will add the project to your local project catalog.

### Using the Terminology editor

Use this [project setup](https://raw.githubusercontent.com/nittka/terminology/master/terminologyUse.setup) for an Oomph installation. Choose the editor only branch or the editor and exporters branch depending on whether you want the exporters.

Or install
* an Xtext Redistributable from the [Xtext update site](http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/)
* the terminology editor (and possibly the exporter) feature from the [Terminology update site](https://raw.githubusercontent.com/nittka/terminology/master/de.itemis.tooling.terminology.updatesite/site.xml)

### Trying out a first terminology

In either case, it makes sense to import the `sample.terminology` and `terminology.websearch.scaffold` projects from the [Terminology Project archive](https://github.com/nittka/terminology/archive/master.zip) to get a brief overview over the syntax of the terminology files and play around with the editor features.

When installing the editor via Oomph, the zip's contents are copied to your workspace location (`terminologyPluginsFromGithub/terminology-master`) and the sample projects are automatically imported.
In order to prevent automatic imports after removing the projects from your workspace (without deleting the disk content), rename the `terminology-master` folder.

If you did not install the editor via Oomph, downlad the project archive zip, use `File->Import ...->General->Existing Projects into Workspace`, then choose `Select archive file` pointing to the downloaded `master.zip`. Deselect all but the last two projects (of course you can also look at the source code of the various other plugins; in particular if you want to write your own exporter).

### Developing the Terminology editor

If you want to modify the Terminology editor itself, you need an Xtext SDK not only the runtime components.
It can be downloaded from the same Update site.
As the Oomph developer setup has not been updated yet, I recommend using the Eclipse Installer selecting "Eclipse IDE for Java and DSL Developers" (2021-06 or later) which includes the Xtext SDK.
Clone the Terminology repository and import the projects.
You can use the MWE-launch described below or start a maven build in the parent project.

A working [Terminology Editor Developer setup](https://raw.githubusercontent.com/nittka/terminology/master/terminologyDev.setup) would
* install all the necessary plugins (including antlr and Wiki-Editor)
* clone the Git repository
* import the projects into the workspace

Once the installation is complete, you have to run `Project->clean` and generate the Xtext artifacts manually. Choose `Run->Run Configurations...->Mwe2 Launch->Generate Language Infrastructure` or run `Run as->Generate Xtext Artifacts` on the terminology Grammar file (`Terminoloy.xtext` in the `de.itemis.tooling.terminology` package in the project of the same name). After the generation is complete, there should be no errors in the workspace. Currently, this step cannot be included properly in the Oomph setup procedure.

The developer setup redirects itself to the local copy, so that modifications to the setup can also be tested locally before committing the changes.