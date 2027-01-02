# Immich notes

What the service relies on in Immich, as of 3.3.1. A point belongs here only if
the code or the docs would be wrong without it. On an Immich upgrade, check each
one again.

**Verified** means that the behaviour was seen on a running instance. The other
points come from the server source (`server/src/...` at the `v3.3.1` tag), or
from a test that was not recorded. Test one before you build something new on
it.

## Where to look

- The API reference site is a JavaScript app and fetches as an empty page. Use
  the OpenAPI spec instead:
  https://raw.githubusercontent.com/immich-app/immich/main/open-api/immich-openapi-specs.json.
  Each path has an `x-immich-permission` field that names the API key scope it
  needs.
- For what the spec leaves out, such as job order and what extraction
  overwrites, read the server source.

## Access rules (`utils/access.ts`)

- An asset can be read and downloaded by its owner, by anyone on an album that
  holds it, and by a partner of the owner. So a member's key reads family
  assets, and the caller must check the owner. Verified for a partner.
- Edits, asset files (so the sidecar) and the per-asset metadata store are
  owner-only. That is why the move reads with the member's key and writes with
  the family's.
- To add an asset to an album, a user must be owner or editor of the album, and
  owner of the asset or a partner of its owner. This is why the family
  partner-shares with every member: it lets a member put a family copy into
  their own album. Verified.
- An editor can remove their own asset from an album. This needs the
  `albumAsset.delete` permission, and the asset stays in its other albums.
  Verified.
- `GET /albums?assetId=` lists only the albums that the caller is on. A partner
  can put an asset into an album that its owner can't see, so the move asks with
  every participant's key. Verified.
- Queue endpoints (`/queues`) are admin-only, so the queue check needs an admin
  key.
- Workflows belong to a user and fire only for that user's assets.
- `GET /api-keys/me` needs no permission, so the startup check can always read
  a key's own permissions. Verified.

## Refusals

- `GET /assets/{id}` answers 400, "Not found or no asset.read access", both for
  an id that does not exist and for an asset the key cannot read. The service
  takes a 400 to mean "not this member's", and any other failure as an error.
  Verified.
- Adding to an album without access answers 400, "Not found or no
  albumAsset.create access", and adds nothing. Removing without access answers
  the same way for `albumAsset.delete`. The move takes either to mean "try the
  next key". Verified.
- Removing an asset that is not in the album gives `success: false` with the
  error `not_found`, and changes nothing. Verified.

## Per-asset metadata store (`/assets/{id}/metadata`)

- Each asset has a key-value store that accepts any key. The owner reads and
  writes it with `asset.read` and `asset.update`. The service's `ifl` entry is
  the one record of which original a family copy came from.
- The store of a trashed asset stays readable. The move reads the `ifl` entry
  of a trashed family copy before it restores that copy. Verified.

## Sidecar (`services/metadata.service.ts`)

- Immich writes an XMP sidecar when the description, date, location, rating or
  tags change. It holds only the fields the user edited, plus the tag list
  (`TagsList`).
- On extraction, every sidecar value wins over the file's own. A date in the
  sidecar drops the embedded dates, and `TagsList` wins over
  `hierarchicalSubject` and `subject`. Verified.
- Extraction never rewrites the sidecar.
- An edit does not change the asset's `updatedAt`. The sidecar job does, seconds
  later. So the settle period cannot show that a sidecar is current. The moved
  tag can: a sidecar that holds the tag is newer than every edit made before the
  tag went on.
- An edit made after the tag went on reaches the family copy only if Immich
  wrote it before the move read the sidecar. This happens when a member edits
  during a move. It also happens when the original already has the tag, after a
  move that stopped partway or because the member uses the same tag name, since
  no new write is triggered. Immich has no call that writes the sidecar again,
  so the service accepts this limit.

## Uploads (`services/asset-media.service.ts`)

- The `filename` form field applies to every multipart part, so Immich checks
  the sidecar as a `.jpg` and rejects it. The service sends no `filename`, and
  each part names itself.
- The `checksum` of an uploaded asset is the base64 SHA-1 of its original file.
  The move compares it with the file it downloaded. Verified.
- The duplicate check is per owner and counts trashed assets. Uploading a moved
  photo again does nothing until the member's trash is emptied.
- `POST /assets/bulk-upload-check` says whether an account has a checksum, and
  whether that asset is trashed.
- The edits endpoint refuses an asset until extraction has set its dimensions, a
  few seconds after upload.
- `duration` is an integer in milliseconds, in the response and in the upload.
  It is null for a still image. Verified.

## Jobs

- There is no job status for one asset. `exifInfo` appears on the asset once
  extraction has run. `hasMetadata` and `resized` are constants and say nothing.
- Queued jobs run on a trashed asset too (`repositories/asset-job.repository.ts`),
  so trashing a re-upload quickly saves Immich no work.

## Trash and albums

- `DELETE /assets` with `force: false` only trashes. The purge comes later, on
  the server's retention setting. A trashed asset keeps its place in its albums.
- `POST /trash/restore/assets` brings an asset back with its albums and
  metadata. Verified for the albums.
- A restore changes `updatedAt`, so the move waits for `settle_seconds` again.
  Verified.
- A restore does not start the upload workflow, so the webhook hears nothing.
  Verified.
- A trashed asset can be removed from an album and stays in the trash. The
  asset's owner can do it as an editor or on their own album, and an album's
  owner can do it to another member's asset. Verified.

## External libraries (`services/library.service.ts`)

- `libraryId` is set on an asset in an external library and null on an uploaded
  one. A search by album returns it. Verified.
- The `checksum` of such an asset is the SHA-1 of `path:` and the file's path,
  not of the file. Verified.
- Such an asset can go into an album like any other, and stays with its owner.
  Verified.

## Search

- A metadata search returns partners' assets too, so callers filter by owner.
- A search by album with the family's key returns each member's asset with its
  `visibility` and `livePhotoVideoId`, hidden and archived ones included.
  Verified.
- It does not return a locked asset, even to its owner. Immich refuses to add a
  locked asset to an album. Verified.

## Workflows and the webhook (`services/workflow-execution.service.ts`, `packages/plugin-core`)

- No trigger exists for adding to an album or sharing one, so the service polls
  for those (issue 8).
- The "Trigger Webhook" action (`immich-plugin-core#webhook`) takes `url`,
  `method`, `headerName` and `headerValue`, and can call any host. It posts
  `{type, trigger, data: {asset}}`, where the asset has at least `id` and
  `ownerId`. Immich does not wait for the result. The service treats both ids as
  hints and reads the asset again with the owner's key. Verified from upload to
  trash.

## Mobile and web apps

[for-members.md](for-members.md) tells members where to find these settings.

- On the phone, partners are on the Library tab, and "Show in timeline" is on
  the partner's page. On the web, that switch is under Account Settings, Partner
  Sharing.
- "Sync remote deletions" is under Settings, Advanced, on Android 12 or later
  only. iOS has no equivalent.

## Faces and people (`services/person.service.ts`)

The service does nothing with faces. These points say what a family copy gets
without its help.

- A cluster group pools recognition across its accounts. A face in a new upload
  joins the person group that another account already has, with no people share
  and no second recognition run. Verified with direct uploads, not with a copy
  that the move made.
- If detection runs after a photo was edited in Immich, the face boxes are wrong,
  and the earlier faces lose their people (immich-app/immich issue 32499).
  Verified. The move applies edits soon after the upload, so a copy is exposed
  to this when the machine learning queue is long.

## Upstream

These are the upstream gaps the service exists to work around. Check them before
you assume that one is still open.

- No transfer of ownership: discussions 7885, 13334, 23776
- The phone uploads a photo again after the purge: issue 23897, discussion 4282
