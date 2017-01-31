# Exercise 7

In this exercise we will investigate how to set up a new theme for a project module, how to change the theming context and how to attach the new theme to the site.

## Adding an new design theme

1. Create a new theme css
    1. In Visual Studio open the `Sitecore.Demo.Group` solution
    1. In the Visual Studio Task Runner, run the "Auto-Publish-Css" task
    1. Add a "SCSS Style Sheet (SASS)" called "Sweden" to `/Project/Sitecore.Demo.Group/styles`
    1. Right click the `Sweden.scss` file and compile it using the Visual Studio Web Compiler
    1. Notice how the Visual Studio Task Runner has published the css file to the website
2. Override the 