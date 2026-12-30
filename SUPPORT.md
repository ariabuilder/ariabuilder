# Keeping a project you opened in Aria desktop

Aria edited the Astro project on your computer. You can keep working in that same folder without opening Aria or exporting your site.

1. Save your changes and quit Aria. Make a private backup of the whole project folder, including hidden files and any work you haven’t committed.
2. Check that the backup includes `.aria/` if it exists. Aria stored CMS entries in `.aria/cms/entries/`, revisions in `.aria/cms/revisions/`, and project settings and design metadata elsewhere in `.aria/`. The preview’s site export ZIP leaves out revision history.
3. Open the folder in your editor. Run the project’s usual development and build commands and check your pages, content and media before removing any files.

If you created an API key just for Aria’s AI tools, you can revoke it with the provider. The app stored saved credentials separately from the project.

The prototype is no longer maintained. Support and issue triage have ended.
