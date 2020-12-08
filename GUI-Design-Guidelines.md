While the GUI of kapps by design does not give any restrictions, there are a number of reasonable best practices that one can follow for usability. These are outlined here.

## Exit

kapps currently does not provide any frame, home button, or similar. This is chosen to maximize the space on the already low resolution display and give full freedom to the developer. However, this also means that by default, there is no way to exit an app, if the developer does not actively program it.
You should thus make sure to include some sort of exit button to close the app. This button may use the Launcher command (`Launcher().toURL()`) or statically link to "/", which in turns is mapped by kapps to the Launcher command.

## Stylesheet

There is a very minimal CSS stylesheet provided in /core/res/base.css, which you may use for similar looks.

## Icons

All default kapps use [Material Design Icons](https://materialdesignicons.com/) (MDI). These are excellent icons, in black and white, working perfectly on the E Ink display. Make sure to chose the right DPI for your application though. For Launcher icons, the included applications use a 96dpi icon with 144 by 144 pixels. You can find these on MDI, by downloading the "Icon Package" for "Android 5.x" and selecting the *_black_48dp.png from the drawable-xxhdpi folder.

## Buttons

Do not use normal HTML buttons for your pages. Not only are these rendered in Windows 95 look, but also, when having multiple buttons on one page, the animation of the webbrowser, showing a button press is always shown on the last button on the page, no matter which button is pressed. This can be very confusing to the user.

Instead, the basic CSS stylesheet in /core/res/basic.css provides a very basic button class that you can use to style your links by adding `class="button"` to their declaration. These are the buttons used e.g., in Installer, Uninstaller, and Notifications app.