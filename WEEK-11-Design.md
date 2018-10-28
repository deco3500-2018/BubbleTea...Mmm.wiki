# Style Finalisation
Originally the plan was to go with a more realistic visual style that relies on images to convey the 'feel' of the app. However, we realised that: 

1. It's hard to source enough high-quality open-license images to be able to cover the app
2. Images are big in file size so loading pages with lots of images is going to be very slow and that would likely impact on the user experience of the app
3. It's time consuming to find images that 'match' with the intended 'feel' and 'image' of the app that we want to convey.

Hence, we decided to try out a different approach using 'flat design', which essentially means that we plan to use vector-based illustrations (in a simple, bright and colourful style), with a gradient background to add personality. As the vector-based illustrations take up comparatively less space (in terms of file size), and are easy to find thanks to many of the free vector icon libraries around, it means that we were able to find more icons in less time and they are also light weight enough that we can add multiple icons and illustrations in a page without having to worry about loading time. 

When planning the shift to flat design, the background was decided to be a gradient that mixed orange and blue as it aligns with the colour palette in our logo. Originally, the gradient background was saved as an image that would be rendered as the `background-image` in the `ons-page` tag. The image that was used originally is: 

![gradient bg](https://i.imgur.com/J738OsHl.png)

However, with a bit of research it was found that it is actually relatively easy to get the gradient working without the need for an image as it could be handled purely with css. So we used the css code structure from [uiGradients](https://uigradients.com/), which essentially sets the background color with a gradient. We simply substituted the colours in the code with our own colour codes. 

`   background: #FFEEEE;  /* fallback for old browsers */
    background: -webkit-linear-gradient(to right, #DDEFBB, #FFEEEE);  /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(to right, #DDEFBB, #FFEEEE); /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, 
    Safari 7+ */`


# UI Revision
**Initial Login and Index pages built using the flat design look**

![login](https://i.imgur.com/YtCNSEzl.png)   ![home](https://i.imgur.com/tbYDIN0l.png)

With these example pages built, it was decided that it does manage to convey the intended 'feel' of the application so the rest of the pages can proceed with being built in the same style. 
