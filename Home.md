## Wiki pages for projects
So that we can all contribute to better and faster site migrations, we can add ideas for things developers can work on independently. Once we've fleshed out an idea (with problem statement, success criteria), it can be made into a proper issue to create a branch against.


## Practice repos for ExMod
These were set up from https://github.com/adobe-rnd/aem-block-collection-xwalk (but the sites don't have to be Xwalk-based).

Your DA authoring link will be https://da.live/#/aemdemos/poc-XX .



| repo addresses                     | Dev name | Site URL                                                                     | Type  | Notes                                                                           |
| ---------------------------------- | -------- | ---------------------------------------------------------------------------- | ----- | ------------------------------------------------------------------------------- |
| https://github.com/aemdemos/poc-mh | Matt H   | [https://www.royalnavy.mod.uk/careers](https://www.royalnavy.mod.uk/careers) | Xwalk | Only careers. 300 pgs                                                           |
| https://github.com/aemdemos/poc-ro | Ross O   | recruitment.raf.mod.uk                                                       | Xwalk | 154 pages                                                                       |
| https://github.com/aemdemos/poc-st | Swapna T | jobs.army.mod.uk                                                             | xwalk | 610 pgs.                                                                        |
| https://github.com/aemdemos/poc-tm | Tyler M  | zelis.com                                                                    | DA    | https://www.zelis.com/sitemap_index.xml around 400 URLs. WP, lottie animations. |
| https://github.com/aemdemos/poc-jb | Josh B   | nationwide.co.uk                                                             | DA    | 508 pages                                                                       |
| https://github.com/aemdemos/poc-er | Evan R   | https://www.landrover-egypt.com/en                                           | DA    | 268 pages per https://www.landrover-egypt.com/en/sitemap.xml .                  |
| https://github.com/aemdemos/poc-ba | Bogdan A | vodafone.es<br>www.aig.co.jp/sonpo                                           | Xwalk | commerce. 501 pages.                                                            |
| https://github.com/aemdemos/poc-ip | Iustin P | https://www.lowi.es/ <br>https://www.americanhome.co.jp/                     | xwalk | commerce. 437 pages.                                                            |
| https://github.com/aemdemos/poc-el | Elena L  | lumen.com<br>                                                                | DA    | 600 pages                                                                       |
| https://github.com/aemdemos/poc-df | Dave F.  | [http://verdeyalife.com/](http://verdeyalife.com/)                           | Xwalk | 6 pages                                                                         |
|                                    |          |                                                                              |       |                                                                                 |



## Getting started
Most people will need to start with this DA version, as Xwalk access has been limited.

https://wiki.corp.adobe.com/display/AEMSites/Experience+Modernization+-+Getting+Started -- Start at number 2. (If you don't already have access, request access to aemcoder.io via the aem-agent-experience-modernization-users Slack channel. This channel is also where you go for help.)

https://wiki.corp.adobe.com/display/AEMSites/Experience+Modernization+Agent+-+Prompting+Guide - prompting guide

Iustin and Bogdan have access to Xwalk (https://wiki.corp.adobe.com/pages/viewpage.action?pageId=3722554900) but can start on DA.

## Starting guidelines
- Create issues first, even simple ones, like 'migrate the home page'. ALL YOU NEED IS THE HOMEPAGE FOR NOW.
- Push up your content first, before doing a PR with the code. This way you can check page contents, and have a before-after link.
- Then do a PR based on that (it will have a branch link which allows LH scores, people to review).
- First PR can be reviewed by Dave and/or Charity so we can catch any larger issues.
- When bug issues are made, ExMod is aware of the issues, and you don't have to regurgitate everything as a prompt.
- It can see screenshots and read all details in a ticket.


### What to look for in reviews?
- Check for missing content.
- Check for CSS mobile-first breakpoints, and all code that belongs to each breakpoint is ONLY in that breakpoint. 
- For JS, can a function reused or be extracted as utility?
- If issues are found, the requester goes back to ExMod to remedy before committing again for another review.
- After we have some pages done, we should be checking if "is this authorable"?

## Progress examples
### Meet Kumar tried 3 sites home pages for DA

<img width="911" height="690" alt="image" src="https://github.com/user-attachments/assets/b41cc49d-b3aa-4239-a0fc-a6270e7925da" />

### Then he converted one to Xwalk
<img width="1032" height="654" alt="image" src="https://github.com/user-attachments/assets/065adbd8-ac1d-4f89-81a4-75b6d0b230d2" />


## Other resources
TALEND api tester Chrome browser extension - https://chromewebstore.google.com/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm?hl=en-US&utm_source=ext_sidebar
