# Changelog

All notable changes to uSync.Complete for Umbraco 18, newest first.

## 18.5.0

Brings the 17.7.2 and 17.8.0 changes to Umbraco 18.

- New: trusted servers. A Publisher server can accept pushes and pulls from a list of named servers, each set up from the new Trusted tab in the Publisher section. Sites with no trusted servers set work as before
- New: the Info tab for content and media has a Publisher box showing how the item compares with each push server, and a dependencies box listing what would go with it, with links to each item
- New: a Check button on the server Sync view shows what differs between this site and the server before you sync
- New: pushing a page or media item from the recycle bin sends it as a delete, so the item is removed on the target. Media goes to the target's recycle bin
- New: a content push that includes config brings the page's relations from custom relation types with it
- New: user sync keeps an API user's kind and key. An optional `IncludeClientCredentials` setting, off by default, also syncs their client credentials
- New: JSON schema files for the Publisher and Exporter settings, so appsettings.json gets completion and descriptions
- Push, pull and export runs write less to the database at each step, so long runs finish sooner and their history takes up less space
- Publisher reports say when the receiving site's views are compiled into its build, and leave view files out, as copying them has no effect there
- Push and Pull now show for namespaced entity types, such as Umbraco Commerce's countries and store settings
- Pushing to a server without a Publisher licence now shows a clear message
- The compare tab now shows for media opened by key
- Fix: Publisher's dependency lists stay current after items are moved, relations change, or data types change
- For developers: `UserSerializer`'s constructor takes two more parameters (`IServiceScopeFactory`, `IConfiguration`)
- Updated to uSync 18.3.4 and Jumoo.Processing 18.4.2

## 18.4.1

- Publisher keeps long changed values (block lists, rich text and so on) shortened while a push or pull is running, so large pushes stay quick and use less memory. The change details dialog fetches the full values when you open an item, including for approvers reviewing a request
- Once a push or pull has finished, values that were shortened are listed as they are, under "Shortened values", rather than compared
- For developers: long values in the `Details` of `uSyncPublisherActionCompletedNotification`'s `Actions` can now be shortened. The same goes for the reports an approval keeps once its run has finished
- Fix: a pull that needs approval now applies when "Delete missing" is on
- Fix: an approval whose run fails no longer shows its changes as made
- Updated to Jumoo.Processing 18.3.4

## 18.4.0

- New: the change details dialog on the Publisher, Exporter, snapshot, restore point and TimeMachine rollback reports has a Side by side tab. It previews the item from what's being synced (the sync pack, snapshot, restore point or rollback) rather than the site's uSync folders. Pushes preview on the target server, when the target supports it
- The dialog's tabs are now Side by side, Web page and Details. Both sides are labelled Current and Incoming, with the site's name, and the incoming side is on the left
- New: the licence page can get a one-off 60 day temporary licence for keys from older versions of uSync.Complete, while you upgrade
- New: a "Content & Media" server template, for sites that deploy settings and files with uSync and source control. It is first in the list and selected by default when you add a server
- The "Content & Media & Settings" server template is now called "Everything", and a new server set up from it includes settings and files in its pushes and pulls. Servers you have already set up keep their settings
- New: "Include shared values", an option on language limited pushes and pulls. The report also says when shared values were not compared
- Pushing or pulling a document, media or member type now always includes its compositions, whether or not "Include dependencies" is on
- Approvals only apply to content, media and member pushes and pulls. Pushing or pulling settings from the Settings tree no longer waits for approval
- Publisher's language step now says that content that doesn't vary by language is sent in full when only some languages are selected
- The backoffice screens now show an error when a request fails
- The `MaxRequestBodySize` setting (Publisher and Exporter) now applies on IIS as well as Kestrel, so large pushes and uploads on IIS only need `maxAllowedContentLength` raised in web.config
- For developers: `uSyncPublisherActionCompletedNotification` is raised on the server that started a push or pull when it finishes. It has the target server, the user, the items pushed and the per-item results. `uSyncPublisher.Pipelines.Publish` gives the Publisher pipeline's alias for code handling `PipelineFinishedNotification`
- Fix: a settings push or pull only sends the website folders for the file types you pick, so pushing stylesheets no longer sends `Views`
- Fix: items pushed from the Sync Queue are removed from the queue once an approval goes through, or when the target already has them
- Fix: a root push with "Delete missing" ticked now deletes from the target when `AllowDeletingOfOrphanedItemsFromRoot` is set, and only for the orphan types
- Fix: a full push no longer sends values for unpublished cultures
- Fix: a push to a site in Production mode no longer lists website file changes the site won't apply. The report shows a note when files are different instead
- Fix: the Web page tab says when an item doesn't exist on the other site yet, and the Side by side tab says when it can't preview an item, instead of not appearing
- Updated to Jumoo.Processing 18.3.2 and uSync 18.3.1

## 18.3.0

Approvals and the Sync Queue for uSync.Publisher.

- New: approvals. A server can require approval for content pushes and pulls to and from it. The push or pull stops after the report until someone in the server's approver groups approves or declines it. Turn it on with "Require approval" on the server's Permissions view
- When a push or pull is approved, it is sent again and the target re-checked before anything is applied, showing anything that changed since the request was made
- New: an Approvals dashboard in the Content section, with the requests waiting for you, the requests you have made, and their history. It only appears when approvals are in use
- New: approvers are emailed when a request needs them, and requesters when theirs is decided or fails, when SMTP is configured. Each email can be overridden with a template in `~/uSync/emails/`. Sites can also handle `PublisherApprovalRequestedNotification`, `PublisherApprovalDecidedNotification` and `PublisherApprovalFinishedNotification` to send them elsewhere
- New: the Sync Queue. Turn on "Allow queuing" on a server's Permissions view and items get an "Add to queue" action. Each user has their own queue, shown on the new Sync Queue dashboard in the Content section, and the items in it can be pushed together
- New: a single-call background API. `POST Publisher/Start` and `POST Exporter/Start` run a push, pull or export in the background. `GET Exporter/Download/{id}` downloads the finished export
- New: background runs that are queued, scheduled or running can be cancelled from the Background screen
- Publisher no longer sends a media file when the target server already has an identical copy at the same path. The media item is still synced
- The first step of a push or pull now says it is finding items, and how many it found
- The push, pull and add to queue actions sit in their own section of the actions menu
- Fix: the push dialog no longer collapses to nothing in Safari 26.4
- Fix: progress during a push or pull updates as items are processed again
- Fix: import failures are now shown in the push and pull result
- Fix: pushing from the content editor no longer goes ahead when you cancel the save and publish step
- Fix: importing user groups exported from Umbraco 13 keeps their permissions
- Fix: push and pull no longer fail on some hosts with "The converter for derived type 'System.Collections.IDictionary' does not support metadata writes or reads"
- Fix: the TimeMachine timeline refreshes when you come back to it
- Fix: the Background screen shows its process and queue lists again
- Updated to Jumoo.Processing 18.3.0 and uSync 18.2.0
- Plus some smaller fixes

## 18.2.0

Brings the 17.5.0 changes to Umbraco 18. Load-balancing support for Publisher, better content and media browsers, and uSync.TimeMachine.

- New: uSync.TimeMachine records a timeline of the changes made to the site, grouped into events, and any of them can be rolled back. It is off by default. Turn it on with `uSync:TimeMachine:Enabled`
- Publisher now works with load-balanced targets. A session that moves between servers partway through a push or pull is detected and reported, rather than failing later with an unrelated looking error
- New: `uSync:Publisher:Settings:AffinityFailFast` (off by default) stops a push or pull as soon as a session moves between servers
- New: `uSync:WorkingFolder:Path` sets where uSync keeps its working files, so every server in a load-balanced site can share the same working folder
- New: the Publisher content and media browsers have a list view alongside the grid, and every item shows whether it is in sync, out of sync or missing on the other server
- New: the Publisher browsers page through large folders, sort by name, type or last update, and search the current folder by name. Refreshing the page keeps your place
- New: an optional server identifier in the backoffice header shows which server you are logged into, using that server's name, icon and colour. Clicking it lists the servers you can push to or pull from, with their status and a link to the same page on each
- New: "Sort servers" on the Publisher node in the uSync tree sets the order servers appear in the tree and wherever you pick a server
- New: a "Server json" button on the servers dashboard shows the current server setup as json, ready to save as `usync-servers.json` to set up servers on a new install
- Servers added through the Add server dialog start with a random colour and the server identifier turned on
- Publisher sends sync packs between servers in parts, so big pushes and pulls no longer run into the request timeout, and a pull reports progress for each part. `uSync:Publisher:Settings:PackChunkSize` and `PackChunkMaxBytes` set the part size
- Exporter downloads are built on disk rather than in memory, so large exports no longer run out of memory
- The server-to-server connection gives up quickly on a server it cannot reach, and the server configuration page warns when it cannot connect
- For developers: polymorphic processing options are now registered with an explicit discriminator, matching Jumoo.Processing. Only relevant if you have your own `IProcessingOptions` implementation
- Fix: the temp folder cleanup job now runs on every server in a load-balanced site
- Fix: creating a restore point or snapshot on a large site no longer hangs when hosted out of process in IIS
- Fix: the Publisher browser and its Compare dialog no longer match every item in a folder against the first changed item
- Fix: Snapshots labels no longer show as raw keys in the backoffice
- Updated to Jumoo.Processing 18.2.0 and uSync 18.1.5
- Plus some smaller fixes

## 18.1.4

- New: you can pick which servers to sync settings to with Sync Servers, instead of always syncing all of them
- New: push and pull actions for Members and Member Groups
- New: Delete shows in the Publisher server workspace's actions menu
- Fix: syncing settings to one server no longer removes the other servers from the receiving server's list
- Fix: the member group picker in Exporter now adds the selected member groups to the export
- Fix: public access settings now sync after content
- Updated to uSync 18.1.4
- Plus some smaller fixes

## 18.1.3

Brings the 17.4.0 and 17.4.2 performance and restore point work to Umbraco 18.

- Working out what needs to sync is much faster on large sites, with far fewer database queries and less memory used during pushes, pulls, exports and imports
- New: a background job removes temporary pack folders left behind when a push is interrupted, for example by a restart. Controlled by `uSync:TempFolderCleanup:Enabled` (default `true`) and `uSync:TempFolderCleanup:CutOffHours` (default `24`)
- New: `uSync:Publisher:Settings:RestorePointIncludeMedia` (default `false`). Restore points created on request from a remote server no longer copy the whole media library before every push. Turn this on if you need to roll media back too
- New: the restore point cleanup job removes working folders left behind by runs that never finished. Controlled by `uSync:Restore:Settings:KeepWorkingFoldersForHours` (default 24, `0` turns it off)
- The two Publisher temp folder health checks have been removed. The background job above replaces them
- Fix: server-to-server requests honour `uSync:Publisher:Settings:RequestTimeout` again. Set it to `0` for no limit
- Fix: restore point archives are built on disk instead of in memory, so large sites no longer run out of memory
- Fix: the restore point working folder is only deleted once its archive is stored
- Fix: `uSync:Restore:Settings:RestoreGroups` now applies when a restore point is created and restored, not just when it is reported on. The default is now `All`
- Fix: one slow media write no longer holds up every media import after it
- Fix: a push with several pages of files no longer sends the whole file set on every page
- Fix: media items renamed then imported are no longer left behind under their old file names
- Fix: when more than one configured replacement pattern matches a file, all of the replacements are now applied
- Updated to uSync 18.1.3

## 18.1.1

- Fix: Cancel on the "unsaved changes" dialog when pushing now stops the push. The dialog offers Cancel, Ignore and push the saved version, or Save and Publish locally
- Updated to uSync 18.1.2 and Jumoo.Processing 18.1.1

## 18.1.0

- New: a per-server setting to hide the Compare tab, for target sites that can't be shown in the Compare view. The change view then opens on Details
- New: restore point compression runs in the background, so creating a restore point returns as soon as the snapshot is taken. The restore point dashboard shows a Pending, Complete or Failed status, and Restore is available once a point is Complete
- Fix: the scheduled publish date from the push dialog now lands at the right time on servers in a timezone other than UTC

## 18.0.3

Maintenance release. Updated to uSync 18.0.3.

## 18.0.2

- Fix: after a pull from a server, an open content editor refreshes to show the pulled content
- Updated to uSync 18.0.2 and Jumoo.Processing 18.0.1
- Plus some smaller fixes

## 18.0.1

- Fix: the licence status shows on the licence dashboard again
- Plus some smaller layout fixes

## 18.0.0

The first release for Umbraco 18 and .NET 10.

- New: Library (Elements) syncing. Publisher can push and pull Library Elements, and Exporter has an Element picker for sync packs
- Elements are synced with their containing folders, so the Library structure is kept on the receiving site
- New: an Element picker that works like the document picker, with dependency tracking for Elements
- New: the server sync page includes the Library section
- The backoffice screens are rebuilt for the Umbraco 18 backoffice
- Requires Umbraco 18 and uSync 18
- Plus some smaller fixes
