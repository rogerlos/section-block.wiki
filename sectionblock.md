"sectionblock" is a plugin (which can be used as a stand-alone library if desired) which provides two new blocks for WordPress 5's editor:

* **Section** is a container for other blocks. It can be nested, allowing for the creation of relatively complex layouts. It also supports `flex` out of the box.
* **Feature** is inspired by the plugin "Feature a Page Widget". It allows for a flexible way to feature posts or pages from your site. It does not require you to use a post, however, freeing you to use its format for hand-rolled content.

**sectionblock** is also coded with developers in mind and can be used in your own plugins or themes (please see licensing page of this wiki for details):

* The plugin uses JSON configuration arrays to build itself. These arrays can be overwritten easily (though not without the possibility of killing the plugin!). In particular, it's very easy to turn off specific features in either block, or even the blocks themselves.
* Rendering is done server-side, and numerous filters are available to modify the plugin's output.

This is still very much a work in process. I will add a public "release" and submit this to the WP repository when I feel its ready for prime-time.