
# API benchmark
Here we will describe the API calls the app is doing against the server

# Index
<dl>
  <dt>Login</dt>
  <dd>1. User login call.

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#login)

  </dd>
  <dd>2. Pull

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#pull-organisation-units-and-dataset-list)

  </dd>
</dl>

<dl>
  <dt>Actions</dt>
  <dd>* Open new dataset

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#open-new-dataset)

</dd>
  <dd>* Save and push dataset

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#save-and-push-dataset)

</dd>
</dd>
  <dd>* First click or sync profile

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#first-click-on-profile-or-click-on-profile-sync-button)

</dd>
</dd>
  <dd>* Save profile

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#save-profile)

</dd>
</dd>
  <dd>* Sync dashboard

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#sync-dashboard)

</dd>
</dd>
  <dd>* Reopen app

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#reopen-app)

</dd>
</dd>
  <dd>* Post offline datasets:

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#post-offline-datasets)

</dd>
</dl>



# Login:

https://play.dhis2.org/android-previous1/api/23/me/?fields=id,created,lastUpdated,name,displayName,firstName,surname,gender,birthday,introduction,education,employer,interests,jobTitle,languages,email,phoneNumber,teiSearchOrganisationUnits[id],organisationUnits[id]


# Pull metadata:

https://play.dhis2.org/android-previous1/api/system/info/


 https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]]

---

- For each program:

params:

program uid: q04UBOqq3rp

 https://play.dhis2.org/android-previous1/api/programs/q04UBOqq3rp?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits


---

https://play.dhis2.org/android-previous1/api/optionSets.json?fields=*,options[*]