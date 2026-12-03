The XBVR embedded MCP Server uses an open standard to allow access to AI Tools, e.g. Claude Desktop, ChatGpt desktop, Unsloth, to access and Update data and perform tasks in XBVR.  The server does not do everything, but does provide a wide range of options.

Tools provided by the Mcp Server for Ai tools are: 


| Read Only Tool | Purpose |
| :--- | :---: | 
| list_scenes | Filter scenes by cast, tags, sites, dates, download state, watched, volume, playlist, raw SQL and more, with sorting and paging |
| bleve_search_scenes | Full-text Bleve query (title, description, site, cast, released, duration, added) or lookup by StashDB scene URL |
| list_actors | Filter actors by attributes, age, height, weight, ratings, scene counts, sites and lists |
| list_files | Files filtered by matched/unmatched, resolution, bitrate, framerate, dates |
| list_sites | Sites/scrapers |
| list_volumes | Storage volumes |
| list_playlists | Saved scene or actor playlists |
| get_scene_filters | Valid cast, tag, site, release-month and attribute values for list_scenes |
| get_actor_filters | Valid cast, site and attribute values for list_actors |

| Write/Action Tool | Purpose |
| :--- | :---: | 
set_scene_flag | Set or toggle watchlist, favourite, trailerlist, needs_update, watched, is_hidden or wishlist on scenes
set_actor_flag | The same flags on an actor
set_scene_ratings | Star ratings from 0 to 5 in half-star steps
set_scene_tags | Add or remove tags
match_file | Match a file record to a scene
scan_volumes | Scan all volumes or one for new files
scrape_sites | Run all scrapers or one

Note: you should be able to ask your AI tool what is currently available eg
* can you get a list of tools from the XBVR Mcp server
* what options are available to list scenes and what can be displayed

Setup
To configure your MCP server options within XBVR go to Options/Advanced/MCP Server
By default the Mcp server in Xbvr is disabled, just click Enable MCP Server to start it, not restart of XBVR is required
By default only Read Only tools are available when the MCP Server is enabled