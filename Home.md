## What is this project about?
I intend to make a CRUD Generator for Playframework2 (2.2.0) and Scala.

* It's inspired by [CATO](http://www.catocrudgenerator.com/), but uses PlayFramework2 features (Scala and the play template system instead of PHP/Smarty).
* This is a PlayFramework2/Scala/Slick app that generates PlayFramework2/Scala/Slick apps! using [this play-slick plugin](https://github.com/freekh/play-slick) **into your filesystem, at the path defined in the app**.
* From Metadata DB (Not from introspecting an existing DB!):
App -> (Id, name, full_path)
Module -> (Id, name, app_id)
Field -> (Id, name, module_id)
* Inmutable objects (Case clases) as Model and basic DB operations (findById, save, edit, update, delete, provided by Slick)
* Views provided: List, Edit, Create and Detail.
* Forms, routes, messages.
* Requires a DB ([Compatible with Slick](http://slick.typesafe.com/doc/1.0.1/introduction.html#supported-database-systems))

## Using Grator
***
* [Setup](https://github.com/geckopeb/grator/wiki/Setup)
* [Using Grator](https://github.com/geckopeb/grator/wiki/First-time-using-Grator)

**Status of the project**: At this point the project generates code for the app and modules, provides basic functionality.

## The missing parts
* Adding fields to the generated modules.
* Add more field types (at least those provided by Play).
* Filters for the listview.
* Tests (app and generated app)
* Refactor the app.
* Add a field and regenerate 

## Tradeoff: macros vs templates
Code is generated from standard play templates, this aproach is simpler than using macros, but the generated app may not compile, even if the template does.



