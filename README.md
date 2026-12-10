# uSync.Complete

[![uSync.Complete versions](https://releases.jumoo.co.uk/badges/versions/uSync.Complete.svg)](https://releases.jumoo.co.uk/package.html?name=uSync.Complete)
[![uSync.Complete downloads](https://releases.jumoo.co.uk/badges/downloads/uSync.Complete.svg)](https://www.nuget.org/packages/uSync.Complete)

This is the public issue tracker for uSync.Complete. The source code is private, so bug reports, questions and feature requests all come here.

uSync.Complete is the paid add-on for [uSync](https://github.com/Jumoo/uSync). It lets you and your editors move content and settings between Umbraco sites from inside the backoffice.

- [Report a bug](https://github.com/Jumoo/uSync.Complete.Issues/issues/new?template=bug_report.yml)
- [Ask for a feature](https://github.com/Jumoo/uSync.Complete.Issues/issues/new?template=feature_request.yml)
- [Documentation](https://docs.jumoo.co.uk/usync/category/usynccomplete)
- [Product page and pricing](https://jumoo.co.uk/usync/complete/)

![Pushing a page to another site with uSync.Publisher](Assets/publisher-publish-overlay.gif)

## What's in it

| Package | What it does |
| --- | --- |
| [uSync.Publisher](https://www.nuget.org/packages/uSync.Publisher) | Push and pull content, media and settings between Umbraco sites |
| [uSync.Exporter](https://www.nuget.org/packages/uSync.Exporter) | Export settings and content to sync packs, and import them on another site |
| [uSync.Snapshots](https://www.nuget.org/packages/uSync.Snapshots) | Take point-in-time snapshots of a site and move only what changed |
| [uSync.TimeMachine](https://www.nuget.org/packages/uSync.TimeMachine) | A timeline of the changes made to a site, with rollback. Off until you turn it on |
| [uSync.PeopleEdition](https://www.nuget.org/packages/uSync.PeopleEdition) | Sync users, user groups, members and member groups |
| [uSync.Files](https://www.nuget.org/packages/uSync.Files) | Sync partial views, scripts and stylesheets |

Restore points come with all of them. Take one by hand before a big change, or have one made before a push, pull or sync pack import, and put the site back if something goes wrong. [uSync.Complete.Restore.Azure](https://www.nuget.org/packages/uSync.Complete.Restore.Azure) keeps restore points in Azure Blob storage.

## Install

```
dotnet add package uSync.Complete
```

That brings in every package above, and uSync itself. Everything works without a licence for 60 days. After that you need a [licence](https://jumoo.co.uk/usync/buy/).

## Versions

uSync.Complete follows the Umbraco major version.

| Umbraco | uSync.Complete |
| --- | --- |
| 18 | 18.x |
| 17 | 17.x |

Support dates for each version are on the [Jumoo support lifecycle](https://docs.jumoo.co.uk/SupportLifecycles) page.

What changed in each release: [v17 changelog](CHANGELOG-V17.md), [v18 changelog](CHANGELOG-V18.md), [v19 changelog](CHANGELOG-V19.md).

## Before you open an issue

- Search the [open and closed issues](https://github.com/Jumoo/uSync.Complete.Issues/issues?q=is%3Aissue) first. Someone may have hit it already.
- Include your Umbraco, uSync and uSync.Complete versions. A lot of bugs only show up on some of them.
- Issues with the free uSync packages go to the [uSync repo](https://github.com/Jumoo/uSync/issues).
- Security problems go by email, not here. See [SECURITY.md](SECURITY.md).

More in [CONTRIBUTING.md](CONTRIBUTING.md).

---

uSync.Complete is made by [Jumoo](https://jumoo.co.uk).
