# Grator Roadmap

## Regeneration Issue
How to regenerate without loosing previous changes:
### Routes:
grator will generate two route files:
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

### Models
