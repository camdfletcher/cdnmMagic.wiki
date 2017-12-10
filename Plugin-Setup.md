<p align="center"><img src="https://i.imgur.com/a7KoLRc.png"/></p>

# Plugin Setup and Installation 📦 

1. Download the JAR file from the [Releases](https://github.com/codenameflip/cdnmMagic/releases) page
2. Drag-n-drop the file into your server's plugins folder
3. Restart the server
4. **Voilà** It's that simple.

### What now? ❓ 

You're all set! You may now [begin using the API](https://github.com/codenameflip/cdnmMagic/wiki/Components) in your own plugins.
Make sure the plugin is **LOADED** on the server before yours, to accomplish this I recommend you specify that your plugin has `depends: [cdnmMagic]` in it's `plugin.yml`

### What do I do with the plugin? 🤔 

The plugin is shipped with a few built in items for testing purposes; they're not designed to be used out of the box. It's HIGHLY recommended that you implement your own items into the game using the API.

You can access these items using `/giveMagicItem (player) (item id) (amount)`