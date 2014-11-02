The `sample.terminology` project contains a small terminology with two subjects.
It allows you to explore the syntax and the editor functions.

## Terminology definition syntax

Global information about your terminology like authors, subjects, languages etc. are collected in one central file. Many of the definitions consist of an id (used for cross references) and a display string (used for hovers, in the exporters etc.)

The header of a terminology file looks like this

	Terminology Example "The Example terminology"
	Definitions

Subjects (categories) allow you to divide your terminology into topic-based chunks and keep file sizes more manageable. For example, you may want to store concepts relating to the GUI apart from business terms

	Subjects
		ctrl "UI controls",
		app "general application concepts"

You can define your own set of entry status (work is finished, further research is necessary, language X still missing...).
This is important for the manager of the terminology, but also for the normal user as it indicates how reliable the entry content is.
Each status must be mapped to a "TBX"-status (we do not use it directly to allow a more fine grained distinction, e.g. different reasons for "unfinished")

	Status
		OK "OK" _OK,
		todo "unfinished" unfinished

You declare the languages of the terms you will be collecting in the terminology (typically, each entry will have one preferred term per language).

	Languages 
		de "German",
		en "English"

The grammatical information is composed of an id and display string and additional "TBX" information (part of speech, gender and number); use code completion to get the full list of choices.

	Gr
		n "neuter noun" _noun neuter singular,
		fpl "feminine plural noun" _noun feminine plural,
		adv "adverb" adverb,
		vi "intransitive verb" intransitive_verb

The list of authors is used in the entry's meta data. Currently, only the author's name (no additional information such as e-Mail address) is supported

	Authors
		brm "Mary Brown",
		smj "John Smith"

Terms can be marked as being specific to certain products or customers. The declaration of products and customers has the standard format of id and display string.

	Products
		web "Browser",
		office "Office application"

	Customers
	inhouseOnly "for internal communication only",
	c1 "customer with own non-standardized terminology"

This concludes the global definition of a terminology. All entries belonging to one of the subjects are then collected in one .terms-file whose header is `Subject <terminologyId>.<subjectId>`.

## Entry syntax

Each entry (concept) has a unique id and meta data about its status and authors as well as a definition.
The definition source and a list of related entries are optional.

	Entry app0001 {
		Metadata {
			Status OK
			created brm 2013-03-27
			modified smj 2013-04-05
		}
		Definition "a placeholder for variable content in a serial letter"

		RelatedEntries ctrl0739

Within each entry, there is a list of terms associated with the concept. For each term the status, language and grammatical information must be provided. Usage information, products, customers are optional.

		Term "Seriendruckfeld"
			Status permitted
			Language de
			Gr n
			Usage "informal"
			Products office
			Customers inhouseOnly

		...
		
		Term "merge field"
			Status preferred
			Language en
			Gr noun
			Products office
	}