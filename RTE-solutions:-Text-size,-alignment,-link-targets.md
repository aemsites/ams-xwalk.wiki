## Problem
Due to the use of markdown, there's no notion of a SPAN element in Edge Delivery Services. Customers are used to being able to choose colors or sizes from a Rick Text Editor dropdown in literally every other CMS out there.

I've considered implementing a system for adding attributes to elements and links, but haven't thought the performance or authoring complexity implications 100%.

## Success criteria

- Create a Xwalk component or solution to better meet customer RTE expectations; links with analytics tracking, link targets (open in new tab, creating anchors), more/better button options and button grouping (priority 1).

This can be an 'innovation project', specifically to use for import scripts. The system we come up with should be able to be potentially mapped to a customer's existing content, so we need to consider how we name everything.

### Images: 
We have an alt text field we could use. Along with the alt text, we need a way to add a link, and possibly a width (which would need to be done using "height" for CLS implications)

### links:
We have a UE link title field. We need a way to set target_blank, button color/theme (primary and secondary aren't cutting it), and alignment (center, left, right). Also consider how this would work for DA and Word/GDocs; is there a link title option in those editors?

Customers always want to be able to select the link target for their URLs. Since we cannot use the target option in the RTE (it only works for headless cases, not Xwalk), but we CAN use the "title" part, I'm thinking we come up with a way to utilize that to indicate the target, but still have the title.

<img width="862" height="641" alt="Image" src="https://github.com/user-attachments/assets/79fe3cd2-5c7c-4894-9110-d8890c1210bc" />

What if we do something like a key-value pair, such as [target,_blank] - if that's in the title, we remove it and set it on the A tag as target="_blank"?
After testing many options, I can confirm only square braces with a comma will not get stripped out of the markdown!

<img width="584" height="111" alt="Image" src="https://github.com/user-attachments/assets/276f78b3-53ab-4973-9014-c400c31ea578" />

### headings: 
This is harder because we have no UE fields we can cannibaliize. To prevent author's misuse of mixing up semantic HTML headings (which they do to change visual size), we need to allow for size (xxs - xxl? or just numbers that are in EM -- relative to the declared element size). Also for alignment (left, center) (which should add !important).
