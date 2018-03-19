
# API benchmark
Here we will describe the API calls the app is doing against the server

# Index
<dl>
  <dt>Login</dt>
  <dd>1. User login call.


  Blocking level: Priority Low, but user is totally blocked as expected, Fast.
  
  - The user needs the server response to login again if the credentials was wrong, or to continue with the next step(pull) before use the app.


  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#login)

  </dd>
  <dd>2. Pull


  Blocking level: Priority Low but user is blocked as expected, Slowest.
  
  - its the first action after login and is treated with a progress fragment. The user needs to wait to use the application, but it is expected)
  - Using a very bad conection(GSM+Poor) the app was blocked with the follow exception:

`
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.controllers.metadata.MetaDataController.updateProgram(MetaDataController.java:751)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.controllers.metadata.MetaDataController.getProgramDataFromServer(MetaDataController.java:731)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.controllers.metadata.MetaDataController.updateMetaDataItems(MetaDataController.java:644)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.controllers.metadata.MetaDataController.loadMetaData(MetaDataController.java:622)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.controllers.LoadingController.loadMetaData(LoadingController.java:127)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.controllers.LoadingController.loadInitialData(LoadingController.java:107)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.controllers.DhisService$11.execute(DhisService.java:210)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.job.NetworkJob.inBackground(NetworkJob.java:51)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.job.NetworkJob.inBackground(NetworkJob.java:38)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.job.Job.doInBackground(Job.java:60)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at org.hisp.dhis.android.sdk.job.Job.doInBackground(Job.java:36)
03-19 05:32:19.455 4126-4203/org.hisp.dhis.android.eventcapture_dev W/System.err:     at android.os.AsyncTask$2.call(AsyncTask.java:333)`

  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#pull-metadata)

  </dd>
</dl>

<dl>
  <dt>Actions</dt>
  <dd>* Update Event


  Blocking level: None. Fast.

  - The update is in background and the app works 100%


  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#update-event)

</dd>
  <dd>* Swipe down or Sync button on settings


  Blocking level: Low. Slow

 - In the case of the capture fragment, the application does not show any event from the server for the selected program 
 until this action ends, but the user can use the application

 - In the case of the settings fragment, the application displays a progress message and a progress bar, and the sync and 
 logout buttons are blocked until the action ends.


  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#swipe-down-or-sync-button-on-settings)

</dd>
</dd>
  <dd>* Sync remotely remove events


  Blocking level: Low. Very fast.

 - In the case of the settings fragment, the application displays a progress message and a progress bar, and the sync and 
 logout buttons are blocked until the action ends.

  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#sync-remotely-remove-events)

</dd>
</dd>
  <dd>* Automatic sync repeteable (1 min, 15 min, 1 hour)

  Blocking level: See "Swipe down or Sync button on settings" action.

  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#automatic-sync-repeteable-1-min-15-min-1-hour)

</dd>
</dd>
  <dd>* Post event clicking in the diskette.


  Blocking level: None. Fast.

  - The update is in background and the app works 100%


  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#post-event-clicking-in-the-diskette)

</dd>
</dd>
  <dd>* Sync multiple events using swipe down.


  Blocking level: None. Fast.
  - The update is in background and the app works 100%

  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#sync-multiple-events-using-swipe-down)

</dd>
</dd>
  <dd>* Force close and open the app.


  Blocking level: None. Fast.

  - The update is in background and the app works 100%


  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#force-close-and-open-the-app)

</dd>
</dd>
  <dd>* Remove event


  Blocking level: None. Fast.

  - The update is in background and the app works 100%


  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#remove-event)

</dd>
</dl>



# Login:

https://play.dhis2.org/android-previous1/api/23/me/?fields=id,created,lastUpdated,name,displayName,firstName,surname,gender,birthday,introduction,education,employer,interests,jobTitle,languages,email,phoneNumber,teiSearchOrganisationUnits[id],organisationUnits[id]


# Pull metadata:

https://play.dhis2.org/android-previous1/api/system/info/


 https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]]

---

- For each program:

Example program uid: q04UBOqq3rp

 https://play.dhis2.org/android-previous1/api/programs/q04UBOqq3rp?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits


---

https://play.dhis2.org/android-previous1/api/optionSets.json?fields=*,options[*]

 https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]

 https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]

 https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]

https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]

 https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]

 https://play.dhis2.org/android-previous1/api/system/info/

---

Pull of events:

for each program and orgunit 

Example program uid: VBqh0ynB2wv

Example organisation uid: DiszpKrYNg8

 https://play.dhis2.org/android-previous1/api/events?page=0&program=VBqh0ynB2wv&orgUnit=DiszpKrYNg8&pageSize=50&fields=[:all]


# Actions


# Update event

---

Method PUT

Url: https://play.dhis2.org/android-previous1/api/events/SsLQnHOelRQ

Body (Example without changes):
```
{
	"created": "2017-07-20T17:42:11.635",
	"lastUpdated": "2017-07-20T17:42:11.635",
	"dataValues": [],
	"dueDate": "2017-07-20T17:42:11.600",
	"event": "SsLQnHOelRQ",
	"eventDate": "2017-07-20T00:00:00.000",
	"orgUnit": "DiszpKrYNg8",
	"program": "lxAQ7Zs9VYR",
	"programStage": "dBwrot7S420",
	"status": "ACTIVE",
	"coordinate": {
		"latitude": 0.0,
		"longitude": 0.0
	}
}
```

Body (Example with changes):

```
{
	"created": "2017-04-24T14:03:08.933",
	"lastUpdated": "2017-04-24T14:03:08.933",
	"dataValues": [{
		"value": "15-19 years",
		"dataElement": "Dv7iIitX44Y",
		"providedElsewhere": false,
		"storedBy": "system"
	}, {
		"value": "Primary school",
		"dataElement": "DvrjjquRrvF",
		"providedElsewhere": false,
		"storedBy": "system"
	}, {
		"value": "Informal",
		"dataElement": "UuL3eX8KJHY",
		"providedElsewhere": false,
		"storedBy": "system"
	}, {
		"value": "HIV prevention",
		"dataElement": "deQEw93Vr4j",
		"providedElsewhere": false,
		"storedBy": "system"
	}, {
		"value": "Malaria preventation",
		"dataElement": "f3Rn9XPEQuv",
		"providedElsewhere": false,
		"storedBy": "system"
	}, {
		"value": "123",
		"dataElement": "lsJCUffec9h",
		"providedElsewhere": false,
		"storedBy": "system"
	}],
	"event": "xmqrawVQZez",
	"eventDate": "2017-04-07T00:00:00.000",
	"orgUnit": "DiszpKrYNg8",
	"program": "q04UBOqq3rp",
	"programStage": "pSllsjpfLH2",
	"status": "ACTIVE",
	"coordinate": {
		"latitude": 8.4549686,
		"longitude": -11.88074
	}
}
```
Only upload the modified datavalues

---

https://play.dhis2.org/android-previous1/api/events/SsLQnHOelRQ?fields=created,lastUpdated

# Swipe down or Sync button on settings

If the user have some locally deleted event:

for each locally deleted event
---

Method Delete

Url: https://play.dhis2.org/android-previous1/api/events/onXW2DQHRGS

---

https://play.dhis2.org/android-previous1/api/system/info/


 https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]]

---

- For each program:

Example program uid: q04UBOqq3rp

 https://play.dhis2.org/android-previous1/api/programs/q04UBOqq3rp?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits


---
The value "2017-07-20T18:21:45.924Z" is the last updated date.

 https://play.dhis2.org/android-previous1/api/optionSets?paging=false&fields=*,options[*]&filter=lastUpdated:gt:2017-07-20T18:21:45.924Z

 https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T18:21:45.924Z

 https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T18:21:45.924Z

 https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T18:21:45.924Z

 https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T18:21:45.924Z

 https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T18:21:45.924Z

 https://play.dhis2.org/android-previous1/api/system/info/

for each program and orgunit:

 https://play.dhis2.org/android-previous1/api/events?page=0&program=VBqh0ynB2wv&orgUnit=DiszpKrYNg8&pageSize=50&fields=[:all]


# Sync remotely remove events

for each program and orgunit:

Example Program: VBqh0ynB2wv

Example orgUnit: DiszpKrYNg8

 https://play.dhis2.org/android-previous1/api/events?program=VBqh0ynB2wv&orgUnit=DiszpKrYNg8&fields=[event]&skipPaging=true

# Automatic sync repeteable (1 min, 15 min, 1 hour)

https://play.dhis2.org/android-previous1/api/system/info/
 
Example last updated: 2017-07-20T19:02:49.337Z

https://play.dhis2.org/android-previous1/api/programs/uy2gU8kT1jF?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits&filter=lastUpdated:gt:2017-07-20T19:02:49.337Z

 https://play.dhis2.org/android-previous1/api/optionSets?paging=false&fields=*,options[*]&filter=lastUpdated:gt:2017-07-20T19:02:49.337Z

https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T19:02:49.337Z

https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T19:02:49.337Z

 https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T19:02:49.337Z

https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T19:02:49.337Z

https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T19:02:49.337Z

 https://play.dhis2.org/android-previous1/api/system/info/

for each program and orgunit:

Example last updated: 2017-07-20T19:08:24.169Z

https://play.dhis2.org/android-previous1/api/events?page=0&program=VBqh0ynB2wv&orgUnit=DiszpKrYNg8&pageSize=50&fields=[:all]&lastUpdated=2017-07-20T19:08:24.169Z


# Post event clicking in the diskette.

Method post.

Url:  https://play.dhis2.org/android-previous1/api/events/

Body:
```
{
	"dataValues": [{
		"value": "true",
		"dataElement": "Ok9OQpitjQr",
		"providedElsewhere": false,
		"storedBy": "android"
	}, {
		"value": "[-122.0840,37.421998]",
		"dataElement": "VPnhio6jQn1",
		"providedElsewhere": false,
		"storedBy": "android"
	}, {
		"value": "true",
		"dataElement": "sWoqcoByYmD",
		"providedElsewhere": false,
		"storedBy": "android"
	}, {
		"value": "12",
		"dataElement": "vANAXwtLwcT",
		"providedElsewhere": false,
		"storedBy": "android"
	}],
	"event": "z0PgbRhurgb",
	"eventDate": "2017-07-20",
	"orgUnit": "DiszpKrYNg8",
	"program": "lxAQ7Zs9VYR",
	"programStage": "dBwrot7S420",
	"status": "ACTIVE",
	"coordinate": {
		"latitude": null,
		"longitude": null
	}
}
```

https://play.dhis2.org/android-previous1/api/events/z0PgbRhurgb?fields=created,lastUpdated

# Sync multiple events using swipe down.

Method post

Url: https://play.dhis2.org/android-previous1/api/events/

Case with two events:
body:

```
{
	"events": [{
		"dataValues": [{
			"value": "[-122.0840,37.421998]",
			"dataElement": "VPnhio6jQn1",
			"providedElsewhere": false,
			"storedBy": "android"
		}, {
			"value": "false",
			"dataElement": "sWoqcoByYmD",
			"providedElsewhere": false,
			"storedBy": "android"
		}, {
			"value": "2",
			"dataElement": "vANAXwtLwcT",
			"providedElsewhere": false,
			"storedBy": "android"
		}],
		"event": "eUduZYjthPE",
		"eventDate": "2017-07-20",
		"orgUnit": "DiszpKrYNg8",
		"program": "lxAQ7Zs9VYR",
		"programStage": "dBwrot7S420",
		"status": "ACTIVE",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}, {
		"dataValues": [{
			"value": "true",
			"dataElement": "Ok9OQpitjQr",
			"providedElsewhere": false,
			"storedBy": "android"
		}, {
			"value": "[-122.0840,37.421998]",
			"dataElement": "VPnhio6jQn1",
			"providedElsewhere": false,
			"storedBy": "android"
		}, {
			"value": "true",
			"dataElement": "sWoqcoByYmD",
			"providedElsewhere": false,
			"storedBy": "android"
		}, {
			"value": "3",
			"dataElement": "vANAXwtLwcT",
			"providedElsewhere": false,
			"storedBy": "android"
		}],
		"event": "ebS2GWmsC0X",
		"eventDate": "2017-07-20",
		"orgUnit": "DiszpKrYNg8",
		"program": "lxAQ7Zs9VYR",
		"programStage": "dBwrot7S420",
		"status": "ACTIVE",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}]
}
``` 

 https://play.dhis2.org/android-previous1/api/system/info/

And continues with the manual sync:

  [Link](https://github.com/EyeSeeTea/dhis2-android-eventcapture/wiki#swipe-down-or-sync-button-on-settings)


# Force close and open the app.

 https://play.dhis2.org/android-previous1/api/system/info/

for each program and orgunit:

https://play.dhis2.org/android-previous1/api/events?page=0&program=VBqh0ynB2wv&orgUnit=DiszpKrYNg8&pageSize=50&fields=[:all]


