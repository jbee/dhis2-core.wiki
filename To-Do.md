This is just meant to track my personal TODOs related to the DHIS2 project.

- [ ] 🌱 replace (instead of append) forwarded Notifier "items" level messages from `JobProgress`
- [ ] 🌱 log `JobProgress`
- [ ] 🌱 add parameter to `startingStage` to configure per stage if process should continue when items or stage fails
- [ ] 🌱 fill in gaps in job parameters documentation
- [ ] 💡 add possibility to get time information on `JobProgress` current process/stage/item runtime?
- [ ] 🌱 start using json-tree in e2e
- [ ] 💡 Gist API: in filters expand `IdentifiableObject` property names without `.id` to name including `.id`
- [ ] 🧹 introduce an interface for use of `SyncUtils` to allow make the processing unit testable, add such tests
- [ ] 🔧 IDE extract method 
- [ ] 🌱 translations for data integrity checks

- [x] 🐞 stop `JobProgress` forward to `Notifier` for items (`master`, `2.38`, `2.38.0`)
- [x] 🐞 Gist API user filtering: https://jira.dhis2.org/browse/DHIS2-12972
- [x] 🔧 IDE SQL logging

----

* 🌱 = task / new feature
* 🧹 = housekeeping
* 🎨 = design
* 🐞 = bug
* 💡 = idea
* ⚡ = test related
* 🔧 = development setup related