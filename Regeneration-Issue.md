# Regeneration Issue
How to regenerate without loosing previous changes:
### Routes:
Grator will generate two route files:
* conf/routes -> generated once
* grator/conf/grator.routes -> overwrite on regeneration

[Working with subprojects](http://www.playframework.com/documentation/2.2.x/SBTSubProjects)

Status: **working on develop branch**

### Controllers
Two files per module:
* grator/app/controllers/ModuleController.scala -> generated once, inherits from BaseModuleController
* grator/app/controllers/SomeFolder/BaseModuleController.scala -> overwrite on regeneration

### Views
Two files per view: edit, detail, list
* detail(row) -> generated once, calls baseDetail
* baseDetail(row) -> overwrite on regeneration

### Models: each module has a case class ModuleRow.
#### 1st aproach:
* ModuleRowTrait -> overwite on regeneration
* ModuleRow -> generated once, extends ModuleRowTrait

#### 2nd aproach:
* Single ModuleRow file.
* On manual updates merge with [CodeMirror](http://codemirror.net/demo/merge.html)
