# Overview
The embedded MCP server lets AI tools (e.g. Claude Desktop, Codex) query and update XBVR using the open Model Context Protocol. e.g. Claude Desktop, ChatGPT, Unsloth.  The server does not do everything you can do in XBVR but does provide a wide range of options.

# Available Functions
Tools provided by the MCP Server for Ai tools are: 


| Read Only Tool | Purpose |
| :--- | :--- | 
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
| :--- | :--- | 
| set_scene_flag | Set or toggle watchlist, favourite, trailerlist, needs_update, watched, is_hidden or wishlist on scenes |
| set_actor_flag | The same flags on an actor |
| set_scene_ratings | Star ratings from 0 to 5 in half-star steps |
| set_scene_tags | Add or remove tags |
| match_file | Match a file record to a scene |
| scan_volumes | Scan all volumes or one specific volume for new files |
| scrape_sites | Run all scrapers or one site|

Note: you should be able to ask your AI tool what is currently available e.g.
* can you get a list of tools from the XBVR MCP server
* what options are available to list scenes and what can be displayed

# Setup
## XBVR
To configure your MCP server options within XBVR go to Options/Advanced/MCP Server
* By default the MCP server in XBVR is disabled, just click Enable MCP Server to start it, no restart of XBVR is required
* By default only Read Only tools are available when the MCP Server is enabled
* If you enable Update Tools, you can still disable specific Update tools by putting in a comma separated list in the Disabled Update Tools input. To see the full list of available Update Tools, turn the Read Only Request switch off and on.
* If the Host in links to Actors and Scenes provided by Ai are not accessible, you can override the Hostname:Port in the Alternate Host Xbvr Url input box
* You can optionally enable Bearer Token Authentication, by default it is off. Your AI Tool configuration will need to pass an Authentication Header

## AI Tool
Assuming your XBVR site is via http: rather than https:, you may not be able to configure the MCP server via you AI application's GUI and manually edit the configuration file.  You will probably need to ask Ai tool where it is, config locations vary by AI client.  For http the server will be run through npx, so you may need to install Node.js which include npx.  Example configuration

> ## Claude (claude_desktop_config.json)
Mmerge into any existing mcpServers block. Claude Desktop → Settings → Developer → Edit Config. That file is under %APPDATA%\Claude\ on Windows and ~/Library/Application Support/Claude/ on macOS.
```
{
  "mcpServers": {
    "xbvr": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://192.168.1.3:9999/mcp", "--allow-http"]
    }
  }
}
```
With Authentication on
```
{
  "mcpServers": {
    "xbvr": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://192.168.1.3:9999/mcp", "--header", "Authorization: Bearer ${XBVR_TOKEN}","--allow-http"],
      "env": { "XBVR_TOKEN": "{Your Token Here}" }
    }
  }
}
```

> ## ChatGPT (config.toml)
```
[mcp_servers.xbvr_docker_mcp]
command = "npx"
args = ["-y", "mcp-remote", "http://192.168.1.3:9999/mcp", "--allow-http"]
```
ChatGPT with Token
```
[mcp_servers.xbvr_docker_mcp]
command = "npx"
args = ["-y", "mcp-remote", "http://192.168.1.3:9999/mcp", "--header", "Authorization: Bearer ${XBVR_TOKEN}","--allow-http"]
env = { XBVR_TOKEN = "YOUR_TOKEN HERE" }
```
# Hints
* You should be able to ask your AI tool, what tools are available, what arguments can be accepted and what output fields you can ask for.  Context size in AI tools is a real limit to how much data they can process, so only fields you requested or ones the Ai tool may think are useful (based on your question) are returned.
* The MCP server uses the same filters available via the UI, so you can ask for scenes the Have Cuepoints.  You may need to prompt the AI to use them or it may write it's own SQL filter.
* You can ask/suggest the AI to use a Saved Search (playlist) for Scenes and Actors.  This can often be better than the AI trying to work out what filters to use for complex request or write its own Sql syntax to filter the scenes
* A xbvr_url field is available for Actors and Scenes that is a Url that will display that Actor or Scene in the XBVR Page
* If you set a project in your AI tool for XBVR queries, you can setup instructions that should be considered every time you make a query without have to keep repeating then, e.g. 
> * when displaying the scene title, make it a hyperlink using a link to the scene using the scenes xbvr_url
> * when displaying the actor name, make it a hyperlink using a link to the actor using the actors xbvr_url
> * when displaying the scenes site field, make it a hyperlink using the members_url field, if blank use the scene_url field
> * scene sort option added_desc, added_asc and the scene field added_date refer to when a File was added to a scene, not when the scene was added
> * etc
* The power of Ai means you don't have to be exact with what you ask but sometimes being more specific will help, e.g. if you ask for scenes with 3 actors, do you actually want 3 or more and a good example where you may want to remind it to try using the available scene attribute filters
* When dealing with scenes, the added date is when a file was added to the scenes, created is when the scenes was added to XBVR. A good example about been specific
> You can request field from related table, eg asking for cast.name from scenes will return the actors name.  To get a list try asking somethin g like 
```
can you get me a list of the cuepoints data available using the description of the fields argument on the list_scenes tool
```
* Larger queries could full up you AIs context windows, particularly on free plans.  Tools that could send a large amount of data support paging. These tools accept a limit and offset argument.  If you AI tool does not revert to these automatically, you could specifically ask. Most AI tools should also understand, give me the first 100 scenes, give me the next 100.
* To request the same filtering as the Tabs on the Scenes pages, use argument dlState valid values are any(excluding hidden), available(IsAvailable and IsAccessible not hidden), downloaded(IsAvailable not hidden), missing(not IsAvailable and not hidden), hidden
* You can also search scenes using the Bleve search used by Quick Find/? shortcut key and in File Matching.  This is probably more useful for queries on the Synopsis contents.  If you need to be certain which tool is used, ask for list_scenes for the normal Scene filter available on the Scene Web Page and bleve_search_scenes.  By default the Quick Find search in XBVR only return the best 25 matches, you can request more from the AI
* By default filtering on Sites, Cast, Attributes, etc is an OR operation, eg Actor1 OR Actor 2.  To specify something has to exist use a plus sign + and to exclude it use a exclamation mark !.  This is very close AND/OR logic but not exactly the same in some case.  Think MUST HAVE and MUST NOT have. i.e. scenes with Actor1, +Actor2, +Actor3, !Actor4 would be scenes that may or may not have Actor1, must have Actor2, must have Actor3, must not have Actor4.  In these complex cases you will probably have to remind your AI about the + and ! or even spell out exactly which to use.  Alternatively, you could create a Saved Search in XBVR to match what you want and ask the AI to use that playlist (internal name for Saved Searches).  You can use the Saved Searches with other options, eg you could ask to list scenes from 18VR using the Favourite playlist.

# Safety notes
* setting scene or actor flags will toggle the current value by default, it would be best to specifically better to ask it to be true or false, eg don't just ask to set the watchlist flag, ask to set the watchlist flag to true
* you can do bulk updates and that can be dangerous. Keeping backups when doing bulk updates would be strongly recommended. eg you can ask to list all scenes created today (note I didn't ask added, that's files see above).  Then you next ask to set the Needs Update flag to true.  Now did it just update all the scenes created today, or all the scenes.  In my experience it would do all the scenes from today, which is probably what you want, but technically you didn't actually say just todays.
* The only Undo function for updates is called Restore your Backup
* If the /mcp endpoint has no authentication, so it shouldn't be exposed beyond the LAN

# Examples
* "List Unwatched 4K scenes added in the last 30 days, newest first, 20 max."
* "List Actors with at least 5 available scenes and an average scene rating of 4 or higher."
* "List Scenes with cuepoints on site X that I haven't watched."
* "List Files with low bitrate that are still unmatched."
* "Can you list actors with a cup size less than C"
* "Can you scrape slr originals", "Now try DarkRoomVR"
* "There should be a playlist for something like needs reviewing, can you find it and tell me what it selects" (I have a complex Saved Search for scenes I haven't reviewed)
* "What scenes where created today for an Actor I have marked as a Favourite", after reviewing the list "Add a download tag to those scenes"
* "Do a file scan on xbvr", a little time later... "are any files unmatched", "can you suggest matches", "all those matches look good, please match them"

For examples that are taking a while, I would cancel the query and add a hint like, check the scene filter valid bitrate

# Troubleshooting
Server not responding
> * Have you turn it on in XBVR, it is off by default
> * npx not found (Node isn't installed).
> * The --allow-http flag is needed for non-HTTPS.
* Restart the client after editing the config.
* Test the endpoint from the client machine (curl http://host:9999/mcp).  If running it should just say Method not allowed, if you simply did a GET request.
* Links in AI replies to scenes or actors are wrong, so set the Alternate Host URL under Options/Advanced/MCP Server to the reachable XBVR web address.
* If using local Open Source Models, ensure the model has good tool and reasoning capabilities 
