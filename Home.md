com.onpositive.pictureviewer - Image/picture viewer plugin for Eclipse

_By OnPositive_

_Pavel Petrochenko_

_Dmitry Karpenko_

## Features

 * View image files (*.png, *.gif etc.) as a gallery - from either your workspace or your current target platform
 * Filter images by file name
 * Copy images (using Ctrl+C/Copy action) to some location inside your Eclipse workspace, as well as outside it - using your File Manager/file browser

[[https://github.com/32kda/com.onpositive.pictureviewer/blob/master/img/Screenshot_pictureviewer.png|alt=octocat]]

## Installation

Please use the following update site URL to install Pictureviewer plugin into Eclipse: https://32kda.github.io/com.onpositive.pictureviewer/ If installation fails - you can try removing com.onpositive.pictureviewer.jar from %eclipse installation%/plugins folder and launching Eclipse from console, using eclipse -clean command. After that - try to install it using update site above, as usual.

## Usage
You can open view using Window->Show view...-> Other>Pictures/Images Viewer.
View has two tabs, for Target Platform and Workspace images, image category name corresponds to containing bundle name.
You can use filter string in the top part of the view to filter images by file name.
Use Ctrl+C or context menu to copy selected image. You can paste it as file into Eclipse (Project/Package Exporer), as well as into file manager. Image name and path within plugin would be pasted if pasting into text editor.

## License

Plug-in is licensed under [EPL](https://www.eclipse.org/legal/epl-v10.html)