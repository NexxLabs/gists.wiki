# Privacy Policy for MD Reader

**Last updated:** 2026-12-17

This privacy policy describes how MD Reader ("the app") handles your information. MD Reader is
developed as an open-source project and is designed to work entirely on your device.

## Summary

MD Reader never uploads your documents and has no user accounts or backend server of its own. It
does use Google's Firebase services to collect crash reports and basic usage statistics, which are
described under "Data collection" below. Nothing else about you is collected.

## Data collection

MD Reader does **not** collect your name, email address, contacts, or the contents, names, or
locations of the documents you open. The app does not require you to sign in, and it does not
communicate with any server operated by its developers.

The app does use two Google Firebase services, which send limited technical data to Google on the
developers' behalf:

- **Firebase Crashlytics (crash reports).** If the app crashes, a report is sent automatically. It
  contains the technical details of the crash (a stack trace), the app version, your device model
  and Android version, the state of the device at the time (such as available memory and storage,
  orientation, and whether the app was in the foreground), how large the open document is (a count of
  characters) and whether it was being read or edited, and a randomly generated installation
  identifier that Crashlytics uses to count how many users a crash affects. The app does not
  deliberately add the contents, names, or locations of your documents to these reports.
- **Firebase Analytics (usage statistics).** The app sends the standard events that Firebase
  Analytics collects automatically, such as first open, sessions, screen views, and app updates,
  along with the app version, your device model, Android version, and language, your approximate
  location (such as country or city) derived from your IP address, and a randomly generated
  app-instance identifier. On devices where it is available and you have not disabled it, this
  also includes your Android advertising ID (the app declares the `AD_ID` permission for this). The
  app defines no custom analytics events of its own, shows no ads, and does not use this ID for
  advertising. You can reset or delete your advertising ID in your device's Android settings.

The app has no in-app switch for either of these. They are used only to find and fix crashes and to
understand general usage of the app; they are not linked to your name or email, and are not sold.

## File access

MD Reader reads Markdown (`.md`) files that you explicitly open, either through the system's file
picker or by opening a `.md` file from another app (e.g., a file manager or email client) that
associates itself with MD Reader.

MD Reader can also edit and save changes back to a file you opened, or create a new file and save
it to a folder you choose. Saving writes only to the exact file or folder you explicitly selected
through Android's file picker — the app never writes anywhere else, and every write happens
entirely on your device. When creating a new file, MD Reader asks once for a folder to save future
new files into (so it isn't asked every time); that folder choice is remembered on your device only
and is never transmitted anywhere.

Files you open or save are never uploaded, copied, or shared off the device by the app.

The app remembers a short list of recently opened files (paths/URIs only, not their content) so
you can quickly reopen them. This list is stored locally on your device and is never transmitted
off the device. You can clear it at any time from Settings.

If you bookmark text in a file, the app keeps the bookmark on your device: which file it is in, where, and
short pieces of the bookmarked text and what surrounds it, so it can be found again. Bookmarks are never
added to the file and are never transmitted off the device. You can
delete them one by one, or all at once by clearing the recent files in Settings.

While you edit, the app keeps a temporary copy of your unsaved changes in its private cache on your
device, so that your work can be offered back to you if the app is closed or crashes before you
save. This copy is never written to your file (nothing reaches your file until you explicitly tap
Save), is never transmitted off the device, and is deleted when you save or discard your changes.

## Internet access

MD Reader requests the `INTERNET` permission for four purposes:

- To load images that a Markdown document references by URL (e.g.,
  `![alt](https://example.com/image.png)`). When a document you open contains such a link, your
  device will make a direct network request to that image's host to display it — the app itself
  does not act as an intermediary and does not log or forward this activity. If a document
  contains no remote image links, the app makes no network requests for this purpose.
- To check Google Play for a newer version of the app, using Google's Play In-App Updates API.
  This check happens automatically each time you open the app, and again if you tap "Check for
  updates" in Settings. It only tells the app whether an update is available and, if you accept
  one, downloads it through the Play Store — it does not send any of your documents, files, or
  settings anywhere. This feature relies on Google Play Services and only works on devices where
  the app was installed from the Play Store; it is subject to Google's own privacy policy for
  Play Services.
- To download the diagram engine from Google Play. Mermaid diagrams in your documents are drawn by
  a copy of the open-source Mermaid library that is delivered separately from the main app
  download, using Google Play's Play Asset Delivery. Google Play starts this download after
  installation, and the app asks Google Play to fetch it again if it is missing (for example, after
  an update or an interrupted download). The download comes from Google Play, not from a server
  operated by the developers, and it sends none of your documents, files, or settings. Like the
  update check, it only works on devices where the app was installed from the Play Store, and it
  is subject to Google's own privacy policy for Google Play.
- To send the crash reports and usage statistics described under "Data collection" to Google's
  Firebase servers.

Diagrams are rendered entirely on your device. The text of a diagram in your document is never
sent anywhere: the component that runs the Mermaid library is a short-lived, invisible, on-device
process that is not allowed to make any network requests of its own, and it is discarded as soon
as the diagram has been drawn.

## Data sharing

MD Reader does not sell your data or share it with advertisers. The only third party that receives
data from the app is Google, which processes the crash reports and usage statistics described above
(through Firebase) as a service provider, and which delivers app updates and the diagram engine
(through Google Play). Google handles that data under its own terms and privacy policies; see
[Privacy and Security in Firebase](https://firebase.google.com/support/privacy). Your documents and
their contents are never part of any of it.

## Data storage and security

Any data the app uses (such as the recent-files list, your display preferences, and temporary
copies of unsaved edits) is stored locally on your device using standard Android storage
mechanisms. It is left out of Android's backups and is not copied when you set up a new phone, so it exists
only on this device. Uninstalling the app removes this data from your device. It does not remove crash
reports and usage statistics that were already sent to Firebase, which Google keeps for a limited
period under its own retention policies.

## Children's privacy

MD Reader is a general-purpose tool and is not directed at children under 13. It does not
knowingly collect personal information from anyone, including children. The technical data
described under "Data collection" is collected in the same way for every user, and the app has no
way of knowing a user's age.

## Changes to this policy

This policy may be updated if the app's functionality changes in a way that affects user privacy
(for example, if network features are extended). Changes will be reflected in this document with
an updated "Last updated" date.

## Contact

If you have questions about this privacy policy, please mail us at [nexxlabs.apps@gmail.com](mailto:nexxlabs.apps@gmail.com)