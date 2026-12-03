# Overview
The XBVR embedded MCP Server uses an open standard to allow access by AI Tools, e.g. Claude Desktop, ChatGpt desktop, Unsloth, to access, update data and perform tasks in XBVR.  The server does not do everything you can do in Xbvr but does provide a wide range of options.

# Available Functions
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

# Setup
## XBVR
To configure your MCP server options within XBVR go to Options/Advanced/MCP Server
* By default the Mcp server in Xbvr is disabled, just click Enable MCP Server to start it, not restart of XBVR is required
* By default only Read Only tools are available when the MCP Server is enabled
* If you enable Update Tools, you can still disable specific Update tools by putting in a comma separated list in the Disabled Update Tools input. To see the full list of available Update Tools, turn the Read Only Request switch off and on.
* If the Host in links to Actors and Scenes provided by Ai are not accessible, you can override the Hostname:Post in the Alternate Host Xbvr Url input box

## AI Tool
Assuming your Xbvr site is via http: rather than https:, you may not be able to configure the Mcp server via you AI application Gui and manually edit the configuration file.  You will probably need to ask Ai tool where it is, I can't tell where they all are.  For http the server will be run through npx, so you may need to install that as well.  Example configuration
`
> ## Claude (claude_desktop_config.json)
`

```
   "xbvr-docker-mcp": {
       "command": "npx",
       "args": [
         "-y",
         "mcp-remote",
         "http://192.168.1.3:9999/mcp",
         "--allow-http"
       ]
     }
```

> ## ChatGpt (config.toml)
```
[mcp_servers.xbvr_docker_mcp]
command = "npx"
args = ["-y", "mcp-remote", "http://192.168.1.3:9999/mcp", "--allow-http"]
```

# Hints
* You should be able to ask your AI tool, what is tools are available, what arguments can be accepted and what output fields you can ask for.  Context size in AI tools is a real limit to how much data they can process, so only fields you requested or ones the Ai tool may think are useful (based on your question) are returned.
* The Mcp server uses the same filters available via the UI, so you can ask for scenes the Have Cuepoints.  You may need to prompt the A to use them or it may write it's own sql filter.
* You can ask/suggest the AI to use a Saved Search (playlist) for Scenes and Actors.  This can often be better than the AI trying to work out what filters to use for complex request or write its own Sql syntax to filter the scenes
* A xbvr_url field is available for Actors and Scenes that is a Url that will display that Actor or Scene in the Xbvr Page
* If you set a project for XBVR queries, you can setup instructions such as 
> * when displaying the scene title, make it a hyperlink using a link to the scene using the scenes xbvr_url
> * when displaying the actor name, make it a hyperlink using a link to the actor using the actors xbvr_url
> * when displaying the scenes site field, make it a hyperlink using the member_url field, if blank use the scene_url field
> * etc
* The power of Ai means you don't have to be exact with what you ask but sometimes been more specific will help, e.g. if you ask for scenes with 3 actors, do you actually want 3 or more and a good example where you may want to remind it to try using the available scene attribute filters