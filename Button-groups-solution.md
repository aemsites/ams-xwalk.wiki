This can also be a block party submission.

## Problem
Edge Delivery Services converts a linked P element to a button, but OOTB the buttons will be solitary an on a new line.

### Customers often have these use cases:
- when there are (at least) 2 buttons as siblings, they want them to flex/be next to each other when the container is wide enough.
- These buttons often include small text on top (like IDFC) or below (like SlingTV) the button for "disclaimer text". That text should be included as if it is part of the button, if it exists. There may be a mix of button only AND button with disclaimer text as siblings, and they should be included in the flex group.

<img width="969" height="601" alt="image" src="https://github.com/user-attachments/assets/84e47e6e-1f60-4ec7-84ad-0dea03e9ecea" />


- The disclaimer text might also be a link (like to a modal), which actually makes it a button too.

<img width="389" height="118" alt="image" src="https://github.com/user-attachments/assets/fdf4c3ca-bc4a-4ae2-af7d-4998b0356d49" />
<img width="689" height="209" alt="image" src="https://github.com/user-attachments/assets/2a43dc3c-f459-4600-9176-ca8c25840c49" />

## Success criteria

- This should be authorable via the default text block/default text content, so the solution works for traditional document authoring as well as with the UE.

### Some example solutions
- For Sling, we put disclaimer text/link in subscript and made rules for when a `p > sub` or `a > p > sub` was the sibling of a .button-container.
- For IDFC, they were not linking their disclaimer text, so we made a rule to make both the button and the text as a superscript if we wanted to group them (then added overriding CSS to undo the button text as superscript style).