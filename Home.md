# CatalogExpert Wiki
 
 Welcome to the **CatalogExpert** wiki.
 
 CatalogExpert is an App Definitions Explorer for searching Microsoft Teams app definitions, inspecting capabilities, and reviewing configured entitlements. Use it to browse the catalog, build property-based queries, compare matching definition variants, and export results.
 
 ## Getting started
 
 To run the explorer locally, install **Node.js 22.12 or later**, then run:
 
     git clone https://github.com/gauravkeshre/catalogexpert.git
     cd catalogexpert
     npm ci
     npm run dev
 
 Open the local URL printed by Vite.
 
 The initial catalog load requires network access and permission from the remote server. The explorer does not read local credentials or provide Microsoft sign-in.
 
 ## Explore the catalog
 
 | Workspace | What you can do |
 |---|---|
 | **Library** | Browse apps, search the catalog, and explore preset-query tiles. |
 | **Advanced** | Build editable property-based queries using conditions and nested logical groups. |
 | **Entitlement** | Inspect configured entitlement states and their reference information. |
 | **Settings** | Adjust display preferences, ring visibility, and muted app-detail properties. |
 
 ### Start with a preset
 
 The default Library tiles cover **Custom Engine Agents**, **Declarative Agents**, **Bots**, **Tabs**, **Bot Only Apps**, and **Message Extensions**.
 
 Select an app preview to inspect it, or choose **View all** to open the matching query in Advanced. Additional presets and browser-saved queries are available through the preset picker.
 
 ### Build a query
 
 Use **Simple** mode for conditions combined with AND. Switch to **Advanced** mode for AND, OR, and nested groups, including exclusion groups.
 
 Choose **Run query** to apply your conditions. Draft edits do not change existing results until you run them. Save named queries to reuse them in the same browser.
 
 ### Inspect and export
 
 App details include **Summary**, **Versions**, **Entitlements**, **Definition**, **Technical**, and **JSON** tabs.
 
 Export all matching apps as either a **Full dump** or **Selected fields** containing App Name, App ID, and/or Developer. Exports include the complete matching result set, not just the current page.
 
 ## Catalog data and refresh
 
 Catalog data is cached in IndexedDB in your browser. Reloads reuse the saved catalog; the cache does not expire automatically.
 
 Choose **Refresh** to request updated catalog data. Failed refreshes retain the previous data. App images may still require network access.
 
 Saved queries and display preferences are browser-local. Clearing browser storage can remove cached data and preferences.
 
 ## Important distinctions
 
 - Ring visibility is a display setting; use the ring filter to restrict results.
 - Muting properties affects display, not queries, exports, or cached source data. It is not a security control.
 - Configured entitlement states are not proof of effective authorization for a particular user or tenant.
 - **Prompt to query** is currently a placeholder and does not generate queries or call an AI service.
 
 ## Project resources
 
 - [Source repository](https://github.com/gauravkeshre/catalogexpert)
 - [Detailed usage and development guide](https://github.com/gauravkeshre/catalogexpert/blob/HEAD/README.md)
 - [Changelog](https://github.com/gauravkeshre/catalogexpert/blob/HEAD/CHANGELOG.md)
 - [Report an issue](https://github.com/gauravkeshre/catalogexpert/issues)

## CATEX documentation

[Browse the CATEX knowledge base](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX) for product requirements, architecture decisions, design screenshots, development audits, deployment, and research. Use the sidebar to navigate by topic.
