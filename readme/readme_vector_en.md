![Vector](../assets/vector.png)

[Home](../README.md) · [Catalog](./readme_en.md) · [Русский](./readme_vector_ru.md)

## Vector 3.2.0

Search the catalog, browse collections and install Hotaru modules. [Telegram channel @GoyMods](https://t.me/GoyMods).

### Installation

Update Hotaru to the [SDK package and approval update](https://github.com/HotaruProject/Hotaru/commit/2cb833c2ce10683cf8d8e41062c7d42a8e9d871c) or newer, then send this command in Telegram.

```
.ld https://raw.githubusercontent.com/sepiol026-wq/GoyModules/main/vector.hmod
```

### Collections

`.vecdl <link or slug>` downloads up to 100 Hotaru modules concurrently. Review the permissions across pages. One approval covers the whole batch. Declining starts no modules. Vector lists failed activations and keeps successful installations.

On the website, choose a Hotaru collection and select Install all. For direct downloads, use `.ld <https-url> <https-url>` in Hotaru. Check the Vector setting `max_batch` if you previously set a lower limit.

### Commands

- `.vector [query]` opens the catalog or search results.
- `.vecdl [slug or URL]` loads a collection.
- `.vecme` shows your profile.
- `.vecupdate [-f]` checks for Vector updates.

Replace the dot with your Hotaru prefix if you have changed it.

### Installing and removing modules

Choose Install on the module card. Hotaru shows the requested permissions. When you approve or decline, Vector returns to the card. For installations started on the website, Vector receives the outcome through the API.

To remove a module installed through Vector, choose Remove module on its card and confirm. Your settings are preserved.

Both SDK packages and Hotaru source files in `.hmod` format are supported. Heroku `.py` files require Heroku.
