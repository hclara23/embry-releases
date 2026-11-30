# Embry releases

This repository holds the Windows installers for **Embry**, the assistant that lives on your PC,
and the signed update notices (`latest.json`) that installed copies check.

Download the newest installer from [Releases](../../releases/latest).

Each `latest.json` is signed with Embry's publisher key. Embry refuses a notice or an installer
that doesn't match that signature, so a file changed anywhere along the way is never installed.
