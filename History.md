[[To Do]]s that are done get moved to this page.

* 🌱 = task / new feature
* 🧹 = housekeeping
* 🎨 = design
* 🐞 = bug
* 💡 = idea
* 🔍 = investigate
* ⚡ = test related
* 🔧 = development setup related

## Reviews
- [x] https://dhis2.atlassian.net/browse/DHIS2-8967

## Backports
- [x] https://github.com/dhis2/dhis2-core/pull/13627

## Ideas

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