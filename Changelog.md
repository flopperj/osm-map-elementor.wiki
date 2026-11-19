Checkout what's new with OSM map widget for Elementor.

## Version 1.6.0
- NEW: Map Center setting. Keep "Midpoint of markers", choose "Fit all markers" to zoom and center the map so every visible marker fits (Zoom Level becomes the closest it zooms in), or enter custom center coordinates. Existing maps keep their current center. Thanks to [@skonebeke](https://profiles.wordpress.org/skonebeke/), [@herondino](https://profiles.wordpress.org/herondino/) and [@giamox](https://profiles.wordpress.org/giamox/).
- NEW: Shapes as markers. Set a marker's Type to Rectangle (two opposite corners), Circle (center and radius in meters), Polygon or Line (one "lat, long" point per line), or paste GeoJSON; shapes have their own border and fill colors and the same popups, tooltips and buttons as markers. Thanks to [@ms-lepol](https://github.com/ms-lepol).
- NEW: Routes. Set a marker's Type to Route and enter a start, an end and optional stops to draw the driving, walking or cycling route along roads and paths, with optional start and end markers and distance and time in the popup. Routes need a Geoapify API key in the plugin settings; your server fetches each route once and caches it. Without a key the route is drawn as a dashed straight line. Maps with road routes credit Geoapify. Thanks to [@Phoenix-Ignited-Tech](https://github.com/Phoenix-Ignited-Tech).
- NEW: Markers from posts. Set Marker Source to Posts to show a marker for each published post of a chosen type, using coordinates from custom fields such as ACF fields. Thanks to [@samben28](https://profiles.wordpress.org/samben28/) and [@scatata](https://profiles.wordpress.org/scatata/).
- IMPROVEMENT: The map's scripts and styles (Leaflet, Mapbox GL, Font Awesome) load only on pages with an OSM Map widget, and the plugin no longer adds jQuery to every page. Sites that need the assets everywhere can return true from the `osm_map_elementor_load_assets_on_every_page` filter. Thanks to [@ausdemnichts](https://profiles.wordpress.org/ausdemnichts/).
- IMPROVEMENT: Font Awesome markers have an accessible name for screen readers and keyboard users, taken from the marker title. Thanks to [@letiziam2024](https://profiles.wordpress.org/letiziam2024/).

## Version 1.5.1
- FIX: HTML in a marker's Description shows as formatting again instead of as text. Descriptions allow the same HTML as post content, so scripts, event handlers and javascript: links are removed. Text inside angle brackets, such as an email address in `<>`, is treated as markup and removed, so write `&lt;` for a literal `<`. Thanks to [@fastnormal](https://profiles.wordpress.org/fastnormal/) and [@tdebaillon](https://profiles.wordpress.org/tdebaillon/).
- SECURITY: The map's script now receives only the zoom levels and breakpoints it uses, instead of every widget setting, so a marker's unfiltered Description no longer appears in the page source.
- FIX: Maps that start hidden, such as in Elementor tabs, accordions or popups, now load their tiles and center correctly when they appear instead of staying grey. Thanks to [@blackspiral](https://profiles.wordpress.org/blackspiral/) and [@designstuuv](https://profiles.wordpress.org/designstuuv/).
- FIX: The map fills the available width in a row (flexbox) container instead of collapsing to zero width. A width set in the widget's Advanced settings still takes priority. Thanks to [@ag13](https://profiles.wordpress.org/ag13/).
- IMPROVEMENT: OSM Carto tiles load from tile.openstreetmap.org, as OpenStreetMap recommends, instead of the old a/b/c subdomains.

## Version 1.5.0
- NEW: Marker Size setting for the Default and Font Awesome marker icons. It scales the whole marker from 25% to 200%, and popups and tooltips follow the new size. Existing maps keep their current marker size. The Font Awesome Icon Size setting now scales together with the pin. Thanks to [@xanhcloud24](https://github.com/xanhcloud24).

## Version 1.4.1
- IMPROVEMENT: Links that open in a new tab, such as map attributions and settings page links, now use rel="noopener noreferrer". The marker button uses rel="noopener" when it opens a new tab. Thanks to [@frapsd](https://github.com/frapsd).

## Version 1.4.0
- COMPAT: Tested with WordPress 7.1 and Elementor 4.4.
- REQUIREMENTS: WordPress 6.8+, PHP 7.4+ and Elementor 3.30+.
- FIX: Fatal error on PHP 8 when a marker has invalid coordinates. Such markers are now skipped.
- FIX: Tablet and mobile zoom levels now apply.
- FIX: Saving the settings page redirects correctly and shows the confirmation notice.
- SECURITY: Marker button links only allow http, https, mailto and tel URLs, and the link target is restricted to the same or a new tab.
- SECURITY: Marker titles in the Elementor panel are escaped, and tile and API key settings are encoded for the script context.
- IMPROVEMENT: Updated Font Awesome to 6.7.2 and mapbox-gl to 1.13.3, and removed unused library files to reduce the plugin size.
- IMPROVEMENT: Map scripts are added with WordPress script APIs.
- IMPROVEMENT: The text domain is now `osm-map-elementor`, so existing translations of the plugin can be loaded. Several notices were reworded and need re-translating.

## Version 1.3.1
- SECURITY: Fixed stored XSS vulnerability in Button URL field
- SECURITY: Added proper input sanitization and output escaping for all user inputs
- SECURITY: Fixed Open Redirect vulnerability in admin settings
- SECURITY: Added CSRF protection with nonce verification
- SECURITY: Fixed unescaped output in JavaScript contexts
- SECURITY: Added comprehensive array key validation to prevent PHP warnings
- IMPROVEMENT: Added proper version parameters to all enqueued scripts and styles
- IMPROVEMENT: Set scripts to load in footer for better performance
- IMPROVEMENT: Enhanced error handling and defensive programming practices
- IMPROVEMENT: Updated tested WordPress version to 6.6
- BUGFIX: Fixed undefined array key warnings for zoom and height settings
- BUGFIX: Fixed null value access warnings in marker processing
- BUGFIX: Improved form action URL handling with proper fallbacks

## Version 1.3.0
- Security Update ([Information](https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/osm-map-elementor/osm-map-widget-for-elementor-122-authenticated-contributor-stored-cross-site-scripting-via-id-parameter))
- Code Optimization
- Tested up to Wordpress 6.5.4

## Version 1.2.2
- Tested up to Wordpress 6.4.3
- Fix Map not show in front-end

## Version 1.2.1
- Remove & Fix Deprecated code
- Update readme.txt 

## Version 1.2
Map Tiles Optimization

Tested up to Wordpress 6.4
- Plugin Requires now Elementor Version 3.5
- Changing the Font Awesome file path (Version number removed)

Update Assets
- Update Leaflet to 1.9.4
- Update Font Awesome to 6.4.2

Elementor Deprecations
- Fix Elementor Deprecations

## Version 1.1
Tested up to Wordpress 6.1.1
- Change ACT Innovate to Plugin Contributors
- Change URL to Plugin Contributors

Update Assets [@QuoterMusic](https://github.com/QuoterMusic)
- Update Leaflet to 1.9.3
- Update Font Awesome to 6.2.1

Elementor Deprecations [@QuoterMusic](https://github.com/QuoterMusic)
- Fix Deprecated Function
- Plugin Requires now Elementor Version 3.2+

Enable Dynamic Content / ACF  [@Horrizon2k](https://github.com/Horrizon2k)
- Add Dynamic Arguments to the Fields

## Version 1.0.11
**Behavior**
- Added Static Popup Label (with and without Close Button)

**Marker Title**
- Added Title Alignment Option

**New Free Map Tiles**
- Added Stamen Toner
- Added Stamen Terrain
- Added Stamen Watercolor

**GDPR Support**

The plugin supports Tiles Proxy for OpenStreetMap
You only need to set the Tiles (caching) url as Custom Map Tile URL.
The CSS and JS files are not needed as they are already included in OSM Map Widget for Elementor.

Updates by [Niklas Meyer](https://github.com/QuoterMusic)

## Version 1.0.10
- Custom OSM Servers in the Settings by [Niklas Meyer](https://github.com/QuoterMusic)

## Version 1.0.9
- Resolved deprecated calls/references

## Version 1.0.8
- Fixed parse error that was introduced by an unnecessary space in source code.
- **NEW:** Added ability to open marker links on the same window or new tab/window
<img src="https://raw.githubusercontent.com/flopperj/osm-map-elementor/master/assets/button_url_target.jpg" width="250px" height="auto" />

## Version 1.0.7
- **NEW:** Set different zoom levels for mobile/tablet viewport

## Version 1.0.6
- **NEW:** Zoom Control toggle
- **NEW:** Scroll Zoom toggle
- **NEW:** Pan control toggle
<img src="https://raw.githubusercontent.com/flopperj/osm-map-elementor/master/assets/zoom_pan_controls.jpg" width="250px" height="auto" />

- **NEW:** tooltip / popup behavior for markers
<img src="https://raw.githubusercontent.com/flopperj/osm-map-elementor/master/assets/marker_behavior.jpg" width="250px" height="auto" />

- Bugfix to accent / apostrophes in title or descriptions breaking marker renderings
- Use Nairobi, Kenya as default city on map creation.
- Bugfix to maps not rendering while on Safari due to js dependencies loading at later times.

## Version 1.0.5
- jQuery dependency bugfix
- Bugfix on php `array_key_exists` warning that previously popped up on pages with OSM map widget
- **NEW:** Introduced visibility toggle for markers
<img src="https://raw.githubusercontent.com/flopperj/osm-map-elementor/master/assets/marker_visibility_toggle.jpg" width="250px" height="auto" />


## Version 1.0.4
- **NEW:** Can now add custom marker icons. Available Icon types: **Default**, **Font Awesome** and **Custom Image**.
- **NEW:** The default map (or map without coordinates) will show a marker pinned on the map based on the client browser's IP address.
- Added margin and padding controls on marker popup content description.

## Version 1.0.3
- Added better default styling for map markers

## Version 1.0.2
- Added more styling controls for markers.
- Fixed issue where button could not show up if description wasn't added

## Version 1.0.1
New:
 - Introduced OSM map widget for Elementor
 - Added ability to add multiple markers to the map.
 - Added ability to use custom map tiles through integration with Mapbox and Geoapify