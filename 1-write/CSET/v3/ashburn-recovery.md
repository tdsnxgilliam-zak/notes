# Ashburn filesystem recovery

The filesystem is the only broken dependency. Request Central, IDP ingest, reseller attach, and AI are still running. Email persistence and PO handoff fail because both need a file-service `fileId`, produced by promoting an IDP `pvFileId` through file-service.

## What is actually broken

Mail still ingests, and IDP still assigns a `pvFileId` to the `.eml` and its attachments. The next step, persistence, calls file-service (`GET /api/transfer/file/{pvFileId}`) to exchange that handle for a permanent `fileId`. That call is failing, so Request Central records are created or updated without the email or attachments.

PO handoff never starts in that state. It runs only when `messageFileIds` or `emlFileId` contains at least one `fileId`. With neither present, it sets `poHandoffStatus` to `rejected` and `poHandoffRejectReason` to `missing_file_id`, without calling `idpRequestCentralCiscoPO`. It still posts this action note: “The workflow call failed and the quote needs to be manually created.” That note is also used for a real workflow failure. During this outage, it means the file was missing; it does not mean someone must create the quote by hand.

These runs do not retry. A rejected handoff is finished.

## During the outage

1. **Record the start time.** Recovery covers every run from that timestamp until persistence succeeds again.
2. **Keep unaffected work running.** Keep Request Central reads, writes, and updates running, along with reseller matching. If possible, pause the persistence-and-attach step and PO handoff without stopping ingest. If they keep running, treat every run in the outage window as incomplete, and do not act on the failure note.
3. **Do not create quotes manually from the note.** Do not re-ingest mail that already has a `pvFileId`, and do not call the PO workflow until a `fileId` exists; it will reject again.
4. **Notify the business.** Email attachments and PO fulfillment are delayed. Case updates and reseller matching continue. Records from this window may be missing files until backfill.

## Restore, in this order

1. **Restore file-service and prove one file.** Take a `pvFileId` from a message ingested during the outage. Persist it, then confirm that downloading by `fileId` returns the bytes. If the `pvFileId` no longer resolves, the volume holding IDP files was also lost. Those messages need to be re-fetched from the mailbox, not replayed through persistence. Ingest reporting `OK` only means new mail is still parsing.
2. **Backfill attachments.** For requests created or updated during the outage window, persist the `.eml` and attachments, then attach only files not already on the request. Persistence sets `persistStatus` to `error` or `missing_file_id` when it fails; replay those rows.
3. **Replay PO handoff after file IDs exist.** Replay runs where `newPoInformation` was set and `poHandoffRejectReason` is `missing_file_id`. Leave rejects for a missing reseller or request ID alone. After a successful replay, add a short note to the same action saying the quote handoff was completed after filesystem recovery, so staff do not also create the quote by hand.
4. **Release the hold.** New mail should persist, attach, and hand off without intervention. Then monitor workflows marked `OK` that read files later, including AI steps that open attachments. They may pass the status check and fail only when they try to access a file.

## Exit criteria

- A new email persists and attaches, and its Request Central request shows the file.
- A PO handoff in the same situation returns `poHandoffStatus` of `accepted`.
- A sample of requests from the outage window has its files, and a sample of `missing_file_id` rejects has either been replayed or explicitly queued.
- The counts of requests with no files and `missing_file_id` rejects are no longer growing.

Manual quote creation is the fallback only when a replay still has no `pvFileId` to persist, or persistence succeeds but the PO call still rejects.
