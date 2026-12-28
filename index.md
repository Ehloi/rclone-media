# rclone-media

rclone-media is a personal integration that uses rclone to connect a home media server to Google Drive. It is intended for the operator’s own use.

## Privacy

rclone-media requests access to files it creates or uses in Google Drive. It can read, create, modify, and delete those files. Google stores the files in Drive; rclone stores the Google authorization token in its configuration on the server.

The operator can revoke access in Google Account third-party connections. Revoking access does not automatically delete files stored in Drive.
