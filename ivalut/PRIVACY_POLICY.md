# iValut Privacy Policy

_Last updated: December 25, 2026_

## Summary

iValut is designed as a local-first vault. The app does not require an account. Vault content is stored on your device, and the app does not operate a service that receives or stores your vault content on a server.

## Information stored on your device

When you use iValut, you may choose to store photos, videos, documents, audio, notes, and password records in the vault. Album and resource details are stored locally. The app also stores local settings such as your language, appearance, profile name, selected avatar, and optional profile image. Your vault PIN verifier and encryption keys are stored using Apple Keychain services.

Vault resource file contents are encrypted with AES-GCM before they are written to the app’s local vault storage. Password AutoFill uses an encrypted local shared store so the iValut app and its AutoFill extension can access saved password records after you authenticate. Profile settings and the optional profile image are stored locally but are not part of the encrypted vault-file store.

## Photos, files, camera, and permissions

You choose which photos, videos, and files to import. Camera access is used when you choose to capture a photo. If you turn on the option to remove imported originals from Photos, iValut requests the required Photos permission and attempts removal only after the vault copy has been saved. You can decline these permissions and continue using features that do not need them.

## Network and sharing

The app’s vault does not sync to iValut servers or a cloud service. iValut does not include advertising or analytics SDKs according to the current project configuration. If you use Password AutoFill, the credential you select is provided by iOS to the website or app where you requested it. That destination then handles the credential under its own privacy practices.

## Retention and deletion

Your vault and profile data remain on your device until you delete them or remove iValut. You can delete individual vault resources or albums from within the app, including permanent deletion from Trash. Removing iValut removes its local app data according to iOS behavior. Data copied or exported outside the app is managed separately in the destination you chose.

## Children

iValut is a general-purpose personal vault and is not designed to collect information from children. Because vault content remains on the device, iValut does not receive that content.

## Changes to this policy

This policy will be updated if the app’s data practices change. The date above indicates the latest revision.

## Contact and support

For help or privacy questions, open an issue in the [iValut GitHub repository](https://github.com/AliAsad-Alpha/ValutX/issues). Do not include your PIN, passwords, private vault content, or other sensitive information in an issue.
