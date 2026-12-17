# exercizer

* Licence : AGPL V3 - Copyright Région Hauts-de-France (ex Picardie), Edifice

* Développeur(s) : The coding machine, Edifice

* Financeur(s) :  Région Hauts-de-France (ex Picardie), Département Seine et Marne, Edifice
	
* Description : l'application "Exercices et évaluations" permet de créer des sujets, de les distribuer aux élèves, de suivre le rendu, de récupérer et de corriger les copies. 2 types de sujets peuvent être créés :

    * Sujet à rendre : permet de programmer une remise de devoir sous forme de fichier et de suivre le rendu des élèves. Elle permet également de déposer des corrections collectives et individuelles sous forme de fichier.
    * Sujet interactif : permet de construire et distribuer une évaluation en créant des questions auxquels les élèves pourront répondre en ligne. Les copies seront corrigées automatiquement et/ou manuellement, suivant le type de questions choisies : QCM, textes à trous, association d’idées, mise en ordre...


# Technical documentation

## Build

<pre>
		./build.sh init clean install
</pre>

The build runs in Docker (npm + gulp frontend, then Maven backend). `init` writes the `.env` and `build.compose.yaml` used by the other commands.

## Deploy to ent-core


## Configuration

In the file `/exercizer/deployment/exercizer/conf.json.template` :


Declare the application :
<pre>
    {
      "name": "fr.openent~exercizer~${exercizerVersion}",
      "config": {
        "main" : "fr.openent.exercizer.Exercizer",
        "port" : 8105,
        "app-name" : "Exercices et évaluations",
    	"app-address" : "/exercizer",
    	"app-icon" : "exercizer-large",
        "app-type" : "END_USER",
        "sql" : true,
        "mongodb" : false,
        "host": "${host}",
        "ssl" : $ssl,
        "auto-redeploy": false,
        "userbook-host": "${host}",
        "integration-mode" : "HTTP",
        "app-registry.port" : 8012,
        "mode" : "${mode}",
        "entcore.port" : 8009
      }
    }
</pre>

`scheduledNotificationCron` (Quartz expression, default `0 0 4 * * ?`) is optional and can be added to the config to change when scheduled-subject notifications are sent.


There is no route to declare anymore: in the springboard, Traefik sends `/exercizer` to the module, which vertx-service-launcher registers automatically (prefix taken from `path-prefix`, or else from the lowercased `main` class name).

## Add a grain named 'new_grain'

### Create folder new_grain

Create folder new_grain in `src/main/resources/public/ts/app/components/grain/`
Create four sub folders in folder new_grain

#### Sub folder directive

Create 3 directives :

* editNewGrain.ts : for the creation and the edition of the grain by the teacher
* performNewGrain.ts : for the perform by the student
* viewNewGrain.ts : for the view of the copy (correction and post-correction)

#### Sub folder models

Create 2 models :

* NewGrainCustomCopyDate.ts : custom data link to the grain copy
* NewGrainCustomDate.ts : custom data link to the grain

#### Sub folder services

Create 1 service :
* NewGrainService.ts : service link to the grain implements IAutomaticCorrection

#### Sub folder templates

Create 3 templates :

* edit-new-grain.html : for the creation and the edition of the grain by the teacher
* perform-new-grain.html : for the perform by the student
* view-new-grain.html : for the view of the copy (correction and post-correction)

### Database

In table exercizer.grain_type add a row for the new grain
By creating a patch SQL in  \exercizer\src\main\resources\sql

```
(42, 'new-grain', 'NewGrain', 'new-grain', true),
```

Columns :

* id (auto-increment)
* name
* public name
* illustration
* is in list (should be true)

### Modification code

#### GrainTypeService.ts

Modification function

* instantiateCustomData (switch)
* instantiateCustomCopyData (switch)

#### edit-subject.html

Modification html

* After comment : ```<!-- SWITCH GRAIN --> ``` , add in the switch

```
<div data-ng-switch-when="42">
    <edit-new-grain data-grain="grain"></edit-new-grain>
</div>
```

#### GrainCopyService.ts

In `src/main/resources/public/ts/app/services/GrainCopyService.ts`, modify the method

* `createFromGrainScheduled` (switch) : specific part between grain-data and grain-copy_data

#### subject-perform-copy-display-current-grain-copy.html

Modification html

* Add in the switch

```
<div data-ng-switch-when="42">
    <perform-new-grain data-grain-copy="currentGrainCopy"></perform-new-grain>
</div>
```


#### subject-view-copy-grain-copy-list.html

Modification html

* Add in the switch

```
<div data-ng-switch-when="42">
    <view-new-grain data-grain-scheduled="getGrainScheduled(grainCopy)"
                      data-grain-copy="grainCopy"
                      data-is-teacher="isTeacher">
    </view-new-grain>
</div>
```

## Rights

#### Enseignant

* exercizer.view
* exercizer.folder.list
* exercizer.folder.persist
* exercizer.grain.copy.list
* exercizer.grain.scheduled.list
* exercizer.grain.type.list
* exercizer.subject.simple.download.library
* exercizer.subject.duplicate.library
* exercizer.subject.import
* exercizer.subject.list
* exercizer.subject.list.all
* exercizer.subject.persist
* exercizer.subject.copy.list
* exercizer.subject.copy.list.by.subject.scheduled.list
* exercizer.subject.scheduled.list
* exercizer.subject.scheduled.list.by.subject.copy.list
* exercizer.subject.count.for.library
* exercizer.subject.list.for.library
* exercizer.subject.lesson.level.list
* exercizer.subject.lesson.level.list.by.subject.id.list
* exercizer.subject.library.grain.list
* exercizer.subject.lesson.type.list
* exercizer.subject.lesson.type.list.by.subject.id.list
* exercizer.subject.tag.list
* exercizer.subject.tag.list.by.subject.id
* exercizer.subject.tag.persist
* exercizer.subject.list.all

#### Eleve

* exercizer.view
* exercizer.grain.copy.list
* exercizer.grain.scheduled.list
* exercizer.grain.type.list
* exercizer.subject.copy.list
* exercizer.subject.scheduled.list
* exercizer.subject.scheduled.list.by.subject.copy.list
* exercizer.subject.list.all
