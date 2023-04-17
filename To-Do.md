This is just meant to track my personal TODOs related to the DHIS2 project.

### In Review
- [ ] https://dhis2.atlassian.net/browse/DHIS2-8967

### Backports
- [ ] https://github.com/dhis2/dhis2-core/pull/13627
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



----

* 🌱 = task / new feature
* 🧹 = housekeeping
* 🎨 = design
* 🐞 = bug
* 💡 = idea
* 🔍 = investigate
* ⚡ = test related
* 🔧 = development setup related

# Done
- [x] 🧹 use lombok in `ImportOptions` (dxf2)
- [x] 🔧 IDE extract method 
- [x] 🌱 json-tree: support accessing invididual elements or members without parsing all in that parent
- [x] 🌱 wording change, see comment in https://github.com/dhis2/dhis2-core/pull/10613
- [ ] 🔧 ~~json-tree: set end index for elements and members when parsing all of them anyhow~~ (already works like that)
- [x] 🔧 json-tree: Cache complex data structures when accessed?
relative path based on their own path and the search path
- [x] 🐞 json-tree: `JsonList` an co may throw exception for `stream()` and similar if the collection property does not exist - is this consistent or should that be empty?
- [x] 💡 json-tree: Replace `new JsonDocument(...)` with new method `JsonNode.of` ?
- [x] 💡 json-tree: Can `JsonNode` have a `get(String path)`? Leafs know there is nothing, non-leafts have the node map and can compute the 
- [x] 🌱 start using json-tree in e2e
- [x] 🌱 translations for data integrity checks
- [x] 🧹 clean `HibernateIdentifiableObjectStore#getByCode` and similar so that those without `User` can call those with user using the "current" user
- [x] 🌱 add parameter to `startingStage` to configure per stage if process should continue when items or stage fails
- [x] 🌱 log `JobProgress`
- [x] 🐞 only run `Notifier` clean once in `NotifierJobProgress`
- [x] 🐞 relax assert for test https://github.com/dhis2/dhis2-core/blob/master/dhis-2/dhis-support/dhis-support-system/src/test/java/org/hisp/dhis/system/notification/NotifierTest.java#L213 (more issues - needs backport to 2.38)
- [x] 🌱 replace (instead of append) forwarded Notifier "items" level messages from `JobProgress`
- [x] 🐞 stop `JobProgress` forward to `Notifier` for items (`master`, `2.38`, `2.38.0`)
- [x] 🐞 Gist API user filtering: https://jira.dhis2.org/browse/DHIS2-12972
- [x] 🔧 IDE SQL logging

