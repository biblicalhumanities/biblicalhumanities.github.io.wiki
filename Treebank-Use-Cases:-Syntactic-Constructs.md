We are currently evaluating treebanks and treebank models for the Greek New Testament, looking for the best way to create and maintain a set of treebanks. We are using this page to catalog issues that we identify in displaying and querying syntactic constructs, comparing solutions taken by existing treebanks.

For a list of existing treebanks, see [Nine Kinds of Ancient Greek Treebanks](http://jonathanrobie.biblicalhumanities.org/blog/2017/12/20/treebanks-for-ancient-greek/).

# General requirements

We want our syntax trees to satisfy the following requirements:

- Easy to read 
- Easy to compare multiple interpretations of the same text
- Can be created and maintained with reasonable effort (either by using something that already exists or leveraging existing tools and datasets)
- Can quickly be used to create treebanks for new editions
- Adequately represent the relationships among sentence components
- Easily queried using languages like XPath / XQuery
- Easily processed using standard scripting languages and programming languages
- Suitable for displays that are useful for Bible translation environments, such as interlinear display
- Suitable for annotation tools

# Word order

At least one representation must describe the syntax while presenting the text in sentence order for both queries and display.  Note that some of the most popular treebanks do not have this property, which is in tension with the next requirement.  See [Nine Kinds of Ancient Greek Treebanks](http://jonathanrobie.biblicalhumanities.org/blog/2017/12/20/treebanks-for-ancient-greek/) for one example of this tension.

# Constituent structure

At least one representation must correctly describe the relationships among constituents in a way that is directly accessible to queries (without using recursive algorithms).  If more than one representation is needed, all representations should be created from the same source.

# Annotation

Words, sentences, references, and intermediate structures must be able to carry IDs that can be used for annotations.

# Simple sentences should be simple

# Complex sentences should still be readable

# Discontinuous Constituents

Matt 1:20 τὸ γὰρ ἐν αὐτῇ γεννηθὲν ἐκ πνεύματός ἐστιν ἁγίου·

# Verbs of Perception and Expression

Mark.8.5 καὶ ἠρώτα αὐτούς· πόσους ἔχετε ἄρτους; οἱ δὲ εἶπαν· ἑπτά.

Mark.11.3 καὶ ἐάν τις ὑμῖν εἴπῃ Τί ποιεῖτε τοῦτο; εἴπατε Ὁ Κύριος αὐτοῦ χρείαν ἔχει, καὶ εὐθὺς αὐτὸν ἀποστέλλει πάλιν ὧδε.

# Articles that govern more than one nominal

Acts 4:18 καὶ καλέσαντες αὐτοὺς παρήγγειλαν τὸ καθόλου μὴ φθέγγεσθαι μηδὲ διδάσκειν ἐπὶ τῷ ὀνόματι τοῦ Ἰησοῦ.

# Scope of Negation

# Participles:  Supplemental

# Participles: Circumstantial

# Participles: Absolute

# Ellipsis

# Coordination

See [https://jktauber.com/2017/05/24/comparing-analyses-herodotus/](https://jktauber.com/2017/05/24/comparing-analyses-herodotus/).

# Relative Clauses

# Adjuncts (time, manner, purpose, place, etc.)
