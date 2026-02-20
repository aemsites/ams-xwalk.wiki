# How to set up an ExMod project

## Steps I did to create aemdemos projects

1. - Myself (Charity) and Dave are 'owners' of the Github.com/aemdemos org so we can create repos there. Astha and Meet also can create repos there.
1.  - I created new repos from https://github.com/adobe-rnd/aem-block-collection-xwalk (although https://github.com/aemsites/da-block-collection is also available and I don't know the real difference.)
1.  - I added all the repos to our ams-vip-devs Github team, which contains everyone's personal github accounts, so we are all maintainers.
1.  - I did NOT install the code-sync or code-connector bots yet (important, if this is for Xwalk).
1.  - I renamed fstab.yaml to oldfstab-yaml, and paths.json to oldpaths-json because those files are no longer needed for DA. For Xwalk, fstab.yaml is needed to set the AEM author source URL but I am told paths.json can't be used with ExMod. (I have questions around that, TBD).
1.  - For Xwalk, in the AEM author I used the "create site from template" to create the content source for my project and entered my new github repo details in the wizard.
1. - Then I installed the code-sync and code-connector apps to each aemdemos git repo. When the code-sync app is installed, this is the only time it reads fstab.yaml and paths.json which is used to create the site configs in "config bus". From this point on, you have to use the config service to update the content source URL and paths.
1.  - I had to then request from the aem-dev channel to be made owner of each repo under the aemdemos Helix org. 
1.  - When that was done, I logged in via https://admin.hlx.page/auth/adobe with IMS creds
1.  - I verified I could view Helix configs by going to https://admin.hlx.page/config/aemdemos/sites/poc-XX.json (the json filename is whatever your Github repo name is).
1.  - I added Dave and whoever was going to own each project as an Admin using the user admin tool https://labs.aem.live/tools/user-admin/index.html?org=aemdemos&site=poc-ro (you need to be logged in from the last step in the same browser).
1.  - Charity and Astha have config write permissions via https://da.live/config#/aemdemos/ and I added everyone else to be able to write to all child projects which allows authoring via DA.
1.  - I had each user check their DA content accessibility by going to https://da.live/start?org=aemdemos&site=poc-XX
1.  - I had each user check they could see the rendered boilerplate page via https://main--poc-XX--aemdemos.aem.page/
1.  - Then they were ready to log into aemcoder.adobe.io by logging in with their Adobe email via IMS (if access was needed, they request from aem-agent-experience-modernization-users slack channel)
1.  - Then they connected their Github repo by entering their personal github account's email.

