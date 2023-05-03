This is just meant to track my personal TODOs related to the DHIS2 project.

* 🌱 = task / new feature
* 🧹 = housekeeping
* 🎨 = design
* 🐞 = bug
* 💡 = idea
* 🔍 = investigate
* ⚡ = test related
* 🔧 = development setup related

## Investigate
- [ ] 🐞 https://dhis2.atlassian.net/browse/DHIS2-14838 (see https://github.com/dhis2/dhis2-core/pull/12568)
- [ ] 🐞 https://github.com/dhis2/dhis2-core/blob/master/dhis-2/dhis-services/dhis-service-core/src/main/java/org/hisp/dhis/jsonpatch/JsonPatchManager.java#L92

## In Review


## Backports

- [ ] https://github.com/dhis2/dhis2-core/pull/13605

## Ideas

- [ ] 🐞 `JsonValue`: `isArray()` on `[[]]` throws exception when node does not exist?
- [ ] 🌱 Gist API: make `empty` and `!empty` filters on `attributeValues` work
- [ ] 💡 Gist API: create object by array index, for example here id and name of the options would be merged into an object (should be opt-in via parameter flag) https://play.dhis2.org/dev/api/optionSets/gist?fields=id,name,options[id,name]
- [ ] 🌱 presentation about generics, reflection and type erasure
- [ ] 🌱 presentation about java module system
- [ ] 🌱 add note to release notes of 2.40 that indicator groups now have a `groupSets` instead of `indicatorGroupSet` https://github.com/dhis2/dhis2-core/pull/12071
- [ ] 🌱 metadata API: allow attribute IDs be used nested
- [ ] 💡 Gist API: allow search by display name - either by creating special SQL or by adding a general post-DB filter phase
- [ ] 🌱 reattempt JSON stream reader? https://github.com/dhis2/dhis2-core/pull/9574
- [ ] 🔍 can SQL used by `org.hisp.dhis.reservedvalue.ReservedValueService#removeUsedOrExpiredReservations` be improved?
- [ ] 🐞 sync jobs message resolver needs to handle web message envelope (2.38.0+)
- [ ] 🌱 fill in gaps in job parameters documentation
- [ ] 💡 add possibility to get time information on `JobProgress` current process/stage/item runtime?
- [ ] 💡 Gist API: in filters expand `IdentifiableObject` property names without `.id` to name including `.id`
- [ ] 🧹 introduce an interface for use of `SyncUtils` to allow make the processing unit testable, add such tests



