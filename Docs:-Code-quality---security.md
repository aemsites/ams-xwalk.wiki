(TODO: put the related package.json, eslintrc.js and related files in this repo from IDFC https://github.com/aemsites/idfc/pull/685).

## What was added
- sonarJS v3 with devDependencies, using their default recommended rules by proxy (https://github.com/SonarSource/SonarJS/blob/master/packages/jsts/src/rules/README.md#eslint-rules)

- interlace secure-coding v3, where their default recommended rules needed to be added manually since our repos are still using ESLint 8. Also 2 devDependencies. (https://eslint.interlace.tools/docs/security/plugin-secure-coding/rules)

## Why these
- We need separate plugins for security and better code quality coverage (see https://dev.to/ofri-peretz/sonarjs-has-269-rules-it-still-misses-65-of-security-vulnerabilities-3jh)

- These popular solutions are from reputable sources, they are free, and work with our existing ESLint. That means customers can take over the repos with assurance that the basic quality and security checks are being done along the way. They can choose to keep these solutions with no associated cost (or replace with their own solution).

## How we can use
- While the sonarJS for ESLint plugin adds all findings to the "Problems" tab of your IDE like befor, you'll want to click on the funnel icon and click OFF "show info" to reduce the noise. (the lesser findings will still show as green squiggles in the code, and be represented in the Problems number). As far as warnings go, we only need to be concerned with the CWE or OWASP ones right now.

- And though links to SonarJS rules are shown in the problems tab, we don't have permission to view the contents; so I also recommend you install the IDE extension called "SonarQube".

- This will create another tab called "SonarQube" where you will also want to click the funnel and click the "High severity" option for less noise.  However, the findings shown on the SonarQube tab ARE clickable and they give you a wonderful breakdown of the rule description, potential impacts, etc.

- One thing I've noticed when you have the SonarQube extension installed is that the Problems tab and/or the SonarQube tab might suddenly stop showing problems on your active; it is like they are fighting with each other? So when that happens, I open up a different file and the switch back and I can see the problems again.

## Beware of false positives
- So far it looks like all the high items have been good, but beware of the lesser severity items. The linting is only looking for some pattern matching but can't discern all use-cases. Double check that even simple updates/replacements don't break existing functionality. (e.g.,You might see 20 warnings for replacing "getAttribute" with "dataset", but 8 of those suggestions might break something.)

- Also beware of bleeding edge 'preferences' that SonarQube has. You'll need to check browser compatibility with some things newer than ES2024. (e.g. https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dataset says dataset is "Widely available" because it's been available since July 2015).

