# ChillCAD Privacy Policy

Last updated: December 26, 2026

ChillCAD is developed by **Hippo Games**. This policy describes how the app handles information. Features and data handling can vary by app version and platform.

Contact: [hippogamesunity@gmail.com](mailto:hippogamesunity@gmail.com).

## Projects and local files

No account is required for modeling, local saving, import, or export. These functions work offline. Projects, previews, settings, recovery data, and backups are stored on your device.

Saving a project does not by itself upload it to us. The error diagnostics and optional project transfers described below can send model data. Opening or importing a file reads the file you choose. Exporting or sharing sends a copy to your chosen destination, which handles it under its own policy.

## Analytics and error diagnostics

ChillCAD uses **AppAnalytics**, our own service hosted at **hippogames.dev**, to understand usage and improve reliability. Analytics starts automatically in app builds; there is currently no in-app opt-out. Offline records may be queued and sent later.

We process:

- A randomly generated installation identifier, session timestamps, and foreground duration. The identifier is not an advertising ID or hardware serial number.
- App version, operating system, device model, processor, memory, graphics, and screen information.
- Tool usage, primitive types, import/export formats, and review/update dialog interactions.
- Error messages, stack traces, timestamps, and technical context. Messages or traces may contain file names or paths involved in a failure.
- IP addresses and approximate country, region, and city derived by our server from the IP address. We do not request GPS location for analytics.

Ordinary usage events do not include project names, paths, geometry, sketch contents, or imported/exported file contents.

**Some geometry or primitive-generation errors automatically include a diagnostic ZIP, up to 10 MiB.** It can contain the geometry involved in the failed operation, object transforms and Solid/Hole/Mask roles, shape parameters, generator definitions, and text entered into an affected shape. These archives exclude project names, file paths, unrelated objects, editing history, and screenshots. An operation involving an entire model can therefore include that model's geometry. Failed or oversized attachment capture falls back to a text report.

We do not collect advertising identifiers or use this information for personalized advertising. Analytics does not request access to contacts, camera, microphone, or precise device location.

## Optional project transfer

Starting a **One-time code** transfer uploads an archive containing the project name, model, saved editing state, and a preview if available. The service also receives the code, IP address, and request metadata.

The code works once, for up to **10 minutes**. Anyone with the code can redeem it. The archive is removed from active transfer storage before the download response is sent. Unclaimed archives become inaccessible after expiry and are deleted when the service next processes a transfer; they may remain stored longer if no further transfer occurs. Capacity limits can remove archives earlier.

A recipient's downloaded copy remains on their device until they delete it. Transfer logs are separate from archives and have no fixed automatic deletion period imposed by the transfer application.

## Optional AI connection

On supported desktop builds, enabling **MCP** lets local software inspect and change your project, request images, and read or export files through the app. It is disabled by default and accepts connections only from the same computer.

An AI client may send the information it reads to its provider. That processing is subject to the client's and provider's policies. Disable the MCP server in settings to stop access.

## Recipients, storage, and deletion

Hippo Games and our hosting providers process analytics, diagnostics, and transfers. We do not sell your personal information or use your projects for advertising. Providers may process data in other countries. We may disclose information where legally required or necessary to protect the service from misuse.

Local projects remain until removed. Trash retains recoverable copies for **30 days**, then removes them when cleanup runs; you can delete them permanently sooner. Backups can retain older copies until their storage limit removes them. Exported files, recipient copies, and operating-system backups must be managed separately.

Local analytics, report, and attachment queues expire records after **seven days**; storage limits may remove records or reject new attachments earlier. This local queue limit and the transfer-code lifetime do not define retention of uploaded analytics, diagnostics, or service logs. Uploaded records may remain on our servers unless removed through service administration or a deletion request. Uninstalling the app or clearing its local storage does not delete data already sent to a server.

If you contact us, we receive your email, message, and attachments and retain them to handle your request and follow-up, or longer where legally required.

For access, correction, or deletion requests, email [hippogamesunity@gmail.com](mailto:hippogamesunity@gmail.com). Additional technical information may be needed to locate an installation or transfer. We cannot retrieve or delete files held only on your device or by other recipients. Depending on your location, you may have additional privacy rights, including a right to complain to your local data protection authority.

## Security and updates

Analytics and project transfers use HTTPS. Local files are protected by your operating system's app-storage controls. Keep devices and transfer codes secure; no storage or transfer method guarantees absolute security.

We will revise this policy and its date when our practices change, and communicate material changes as required by applicable law.
