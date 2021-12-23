# Settings
In order to edit settings you need to go into the code. Don't worry, this will guide you through every step.

## Getting into the code
First, click on the Tampermonkey extension. Then open the dashboard

![Click on the Dashboard](https://i.ibb.co/LtNbvmF/Screenshot-2021-12-23-1-04-17-AM.png)

Next scroll down on the "Installed Userscripts" tab until you see "Scratch Profile Search,"  and click it.

Now that you have it open, all you need to focus on is the line containing "const settings"(line 17)

## Editing the settings
Now that you're in, you just need to edit the settings.

Here's an explanation of every setting.

* `stylesheet`, this is if the styling will be added, making it look like the rest of Scratch. Setting it to `true` means the stylesheet will be added, `false` means it will not.
* `autosortbynew`, this makes it so that it will only *ever* sort the projects by newest. `true` means projects always sort by most recently posted, `false` means it can be changed between oldest and newest.
* `stylesheetSettings`, this defines the stylesheet.