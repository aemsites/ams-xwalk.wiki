Update: as of 2026-02-06T08:41:07-05:00, I've convinced a UE eng to open SITES-40239 for us.

Original idea:

- Create a custom version of the "Image" UE component that can be used in place of the OOTB one; this means being able to use it inside any block. Ideally it will have a way to link an image, author a link title, allow a mobile and desktop version of images picked from the AEM DAM with their own alt text, which creates a custom srcset accordingly. (hopefully the picker will pull from the AEMaaCS DAM when on an AEMaaCS author like the current one does?)

- Secondarily, finish the custom image component (see my open ticket in World Bank) that will pick from Dynamic Media and/or AEMaaCS. 