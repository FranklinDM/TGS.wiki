Please report bugs which are not listed here via the issue tracker. Thanks in advance! But please make sure that it's really a bug of TGS and post usable and meaningful information.

### Conflicts with other add-ons
These conflicts will be fixed with v1.0.8 (still under development).
> ### Tab Kit 2 (Tracked in [#56](https://github.com/FranklinDM/TGS/issues/56))
> When using TGS in conjunction with [Tab Kit 2](http://addons.palemoon.org/addon/tabkit2/) and you want to place the sidebar on the right side of the browser, you have to configure it in all these extensions.
> * TGS Options:
>   * View > Sidebar > The Good 'ol Sidebar Options... > General > Appearance > Orientation > Show sidebar on right side
> * Tab Kit 2 Options:
>   * Tab Bar > Panels > The sidebar should be shown along the right edge of the window
> ### Vertical Tabs (Fixed in [12c438](https://github.com/FranklinDM/TGS/commit/12c438c9e6568ac911b8e4602f8e5f9bff906f45/))
> When using TGS in conjunction with Vertical Tabs and you placed the tabs at the right side of the browser, the equivalent setting of TGS will work contrary. 

### Issues browser-side or of other extensions which affects The Good 'ol Sidebar
* The TGS Toolbar and the sidebar are not themed by many Personas themes. This can't be fixed by TGS. The developers of the Personas themes had to define a background-color. You can define a custom background image, color, or make the persona background repeat by having a look at this [post](https://forum.palemoon.org/viewtopic.php?f=46&t=16750#p123549).