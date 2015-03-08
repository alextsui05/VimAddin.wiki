Welcome to the VimAddin wiki!

Usage
-----
When you install the addin, the vi modes toggle in Preferences > Text Editor > Behavior will trigger the text editor to use the addin. This is a beta version, so it might not work without a restart after toggling...

Features
-----

The feature set currently in this addin includes everything in the MonoDevelop core vi modes addin as of version 5. In addition, the following have been implemented:

* [Repeated actions by murphyslaw480](https://github.com/mono/monodevelop/pull/293) has been merged into this addin.
* G - Goto line [count] navigates to the specified line number.
* Context mark - jump to the last caret position with [`].
* [[Repeat last action]] by pressing [.].

Missing Features
-----
* 0 should go to beginning of line, just like $ goes to end of line
* Block selection - this may be easier approached by working with mhutch's new vi mode rework.
* Ctrl+F in vim actually should page down. How can we manage key bindings between the IDE and VimAddin?
* Add the ones you care about here.
* gt and gT should switch tabs.
* :sort should sort lines alphabetically
* Ctrl+R for redo
* :b <substring> to open a tab with a file name matching the substring

License
-----
This addin is licensed under the [MIT license](http://opensource.org/licenses/MIT).