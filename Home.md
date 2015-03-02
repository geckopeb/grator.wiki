## What is this project about?
I intend to make a CRUD Generator for Playframework2 (2.3.8) and Scala.

* It's inspired by [CATO](http://www.catocrudgenerator.com/), but uses PlayFramework2 features (Scala and the play template system instead of PHP/Smarty).
* This is a PlayFramework2/Scala/Slick app that generates PlayFramework2/Scala/Slick apps! 
* It uses [this play-slick plugin](https://github.com/freekh/play-slick) 
* Code is placed in the filesystem on the given path.
* It generates code from a Metadata DB.
* It generates inmutable objects (Case clases) as Model.
* It provides basic DB operations: findById, save, edit, update, delete.
* Views provided: List, Edit, Create and Detail.
* Fields supported: String, Int, Boolean, Id[Long], RelatedField(1toN Relationship).
* Forms, routes, messages.
* Requires a DB ([Compatible with Slick](http://slick.typesafe.com/doc/1.0.1/introduction.html#supported-database-systems))

## Using Grator
***
* [Setup](https://github.com/geckopeb/grator/wiki/Setup)
* [Using Grator](https://github.com/geckopeb/grator/wiki/First-time-using-Grator)

**Status of the project**: At this point the project generates code for the app, modules and fields, providing basic functionality.

## Pending features
* Form validations.
* Add more field types.
* Relationships.
* Filters.
* Tests (app and generated app)
* Custom actions for detail and list view.

## Tradeoff: macros vs templates
Code is generated from standard play templates, this aproach is simpler than using macros, but the generated app may not compile, even if the template does.

## [Regeneration Issue](https://github.com/geckopeb/grator/wiki/Regeneration-Issue)

## Roadmap -TODO
[Roadmap](https://github.com/geckopeb/grator/wiki/Roadmap)


