---
title: Drive Backup - Privacy Policy
permalink: /privacy/
layout: page
comments: false
---
This policy covers Drive Backup, a personal backup tool used only by the owner of this site.

**What it accesses.** The tool uses the Google Drive `drive.file` scope. It can only access files it has created in the owner's own Google Drive. It cannot see any other files.

**How data is handled.** Backups are encrypted by restic on the owner's computer before upload. Google Drive only ever receives encrypted data. The sign-in token and the encryption keys stay on the owner's computer.

**Sharing.** No data is shared with anyone, sold, used for advertising, or used for any purpose other than storing and restoring the owner's backups. No data is sent to the site author's servers or to any third party other than Google Drive itself.

**Limited Use.** Drive Backup's use and transfer of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Retention and deletion.** Backup files stay in the owner's Drive until the owner deletes them. Deleting them from Drive removes them.

**Revoking access.** Access can be removed at any time at https://myaccount.google.com/permissions (choose the app, then "Delete all connections"). It can also be removed by deleting the rclone remote on the computer.

Back to [Drive Backup](/drive-backup/).
