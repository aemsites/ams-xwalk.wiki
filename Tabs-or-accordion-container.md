Both WB and IDFC projects use the Tabs AEM component the way it was designed -- as a set of containers that can contain other components.
When moving to EDS via Xwalk, this is a "no no" because we don't do nested blocks. So we need a solid solution for this (and also for accordion uses, which is also a set of containers in AEM 6.5).

I found something interesting in the aemsites/ups repo (see tabs + card usage at https://www.ups.com/us/en/healthcare/solutions/coldchain).
They added "nested tabs" via a tab-section in this PR https://github.com/aemsites/ups/pull/578/changes

Draft page: https://main--ups-dev-da--aemsites.aem.live/us/en/drafts/divyanshu/nested-tabs?martech=off
Screenshots in case it gets taken down:


<img width="971" height="420" alt="image" src="https://github.com/user-attachments/assets/01915a8f-d5fe-4aa2-82da-996a5613e554" />
<img width="1461" height="564" alt="image" src="https://github.com/user-attachments/assets/4fc0c32d-f056-4646-8b74-d5dd57934e95" />

<img width="666" height="1441" alt="image" src="https://github.com/user-attachments/assets/e594e589-9679-4287-ae44-9a1d4ef03c8b" />
