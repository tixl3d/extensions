# TiXL Extensions Registry

`registry.json` is the list of extensions that TiXL shows in **Settings → Extensions** next to the extensions released
with TiXL itself. The editor reads it from
`https://raw.githubusercontent.com/tixl3d/extensions/main/registry.json`, caches it, and installs the version of
each extension that fits the running editor.

Extensions listed here are **source extensions**: TiXL projects exported with **Share Project** (a `.nupkg` with the
project's `.csproj`, `Symbols/`, `Assets/` and helper code). TiXL compiles them itself when they are installed and
again after editor updates, so a package isn't tied to the TiXL version it was made with.

## Getting an extension listed

Open a pull request that adds an entry to `registry.json`. Every change to the list is reviewed.

1. Give the project its extension id and package details in its `.csproj` (close TiXL first, it rewrites the file
   on save):
   ```xml
   <TixlExtensionId>owner.Name</TixlExtensionId>
   <Title>Shown in the list</Title>
   <Description>One sentence: what it does.</Description>
   <PackageLicenseExpression>MIT</PackageLicenseExpression>
   ```
   The version is the project's `VersionPrefix`.
2. In TiXL, open the context menu of the project in the project list and choose **Share Project**. It writes
   `<id>.<version>.nupkg`.
3. Upload the `.nupkg` somewhere it can be downloaded over https without signing in. On GitHub: a release tagged
   `<ProjectName>-v<version>` (e.g. `CommunityExamples-v1.0.0`), so several extensions can share one repository.
   Never replace a published file: every version gets its own file name.
4. Compute its size and SHA-256 (`sha256sum file.nupkg`, or `Get-FileHash file.nupkg` on Windows).
5. Add an entry with a `versions` list (see below) and open the pull request.

A new version is a pull request that adds an element to `versions`.

## Entry format

```json
{
  "id": "owner.Name",
  "title": "Shown in the list",
  "description": "One sentence: what it does.",
  "author": "owner",
  "licence": "MIT",
  "kind": "source",
  "source": "https://github.com/owner/repository",
  "versions": [
    {
      "version": "1.1.0",
      "minTixlVersion": "4.4",
      "url": "https://github.com/owner/repository/releases/download/v1.1.0/owner.Name.1.1.0.nupkg",
      "size": 18866085,
      "sha256": "…",
      "published": "2026-12-01",
      "notes": "What changed"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | The project's `TixlExtensionId`: `<owner>.<Name>`, where the owner is the publisher (GitHub user or organisation), e.g. `tixl3d.Examples.Community`. It only identifies the package; users see the project's root namespace in the symbol library. Never changes once published. `TiXL.` (in any letter case) is reserved for extensions released with TiXL. |
| `kind` | `source` (the only kind TiXL installs from this list). |
| `tier` | `official` for extensions maintained by the TiXL team; anything else is shown as a community extension, "not maintained by the TiXL team". |
| `licence` | SPDX expression covering the code and the assets. |
| `platforms` | Optional, e.g. `["win-x64"]`. Leave it out for extensions that work everywhere. |
| `maxTixlVersion` | Optional, only for a known incompatibility. `4.4` includes every 4.4.x. |
| `versions[].version` | `major.minor.patch`: major when operators, inputs or outputs were removed, minor when some were added, patch for everything else. |
| `versions[].minTixlVersion` | Oldest TiXL the version works with. |
| `versions[].url` | https download address. Relative addresses resolve against the file they are in. |
| `versions[].yanked` | Set to a reason to withdraw a broken version; TiXL then offers the newest other one. |

TiXL picks the newest version that isn't yanked and whose `minTixlVersion` isn't newer than itself.

## Tracked extensions

Repositories of the TiXL team (`tixl3d/…`) may use `"track": "<url>"` instead of `versions`. TiXL then reads the
versions from an `extension.json` at that address, so publishing a new version needs no pull request here. Keep
that file in the extension's repository next to the project (`<ProjectName>/extension.json`) and track its raw
address on the default branch; a "latest release" link would break as soon as a repository holds two extensions.

```json
{ "id": "owner.Name", "versions": [ { "version": "1.1.0", "minTixlVersion": "4.4", "url": "…", "size": 0, "sha256": "…" } ] }
```

Keep older versions in the list (newest first) so older editors can still install the last version that works for
them, and use absolute per-version URLs. Publishing a version: create the tagged release with the package, then
commit the updated `extension.json`.

## Review checklist

- The id is `<owner>.<Name>`, matches the package's `TixlExtensionId`, and doesn't start with `TiXL.`.
- `track` only for `tixl3d/…` repositories.
- Download URLs are https, permanent, and contain the version.
- Size and SHA-256 match the file.
- The licence is stated and matches the repository.
- Installing it in TiXL works: the operators load and its examples render.
