# Changelog

All notable changes to `@suprsend/react` will be documented in this file.

## [1.7.0] - 2026-12-04

### Added

- `useSuprSendClient().user.setLocation({ lat, lng, accuracy_m, recorded_at?, permission? })` sends the user's location for the active tenant (the `tenantId` passed to `SuprSendProvider`, or the `default` tenant if none is set). `recorded_at` defaults to the current time, and `permission` can be `always`, `while_using`, `denied`, `restricted`, `prompt` or `unknown`. The `LocationPayload` and `LocationPermission` types are exported from `@suprsend/react`. [Read more](docs/events-and-user-methods.md#set-user-location).

### Changed

- Upgraded `@suprsend/react-core` dependency to `^2.6.0`, which in turn upgrades `@suprsend/web-sdk` to `^5.6.0`. See the [react-core 2.6.0 changelog](https://github.com/suprsend/suprsend-react-core/blob/main/CHANGELOG.md#260) and [web-sdk 5.6.0 changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#560) for details.

## [1.6.0] - 2026-11-16

### Added

- `Inbox` and `NotificationFeed` now accept a `showArchiveAll` prop (defaults to `false`). Pass `true` to show an `Archive all` button next to `Mark all as read` in the header. It asks the user to confirm, since archiving can't be undone, then archives all of their notifications in the current tenant. Archiving runs in the background and the feed refreshes once it completes. Style it with `theme.header.archiveAllText` and `theme.archiveAllConfirm`.
- `headerRightComponent` now also receives `archiveAll`. It archives right away without the confirmation, so add your own if you need one.

### Changed

- Upgraded `@suprsend/react-core` dependency to `^2.5.0`, which in turn upgrades `@suprsend/web-sdk` to `^5.5.0`. See the [react-core 2.5.0 changelog](https://github.com/suprsend/suprsend-react-core/blob/main/CHANGELOG.md#250) and [web-sdk 5.5.0 changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#550) for details.

## [1.5.0] - 2026-10-22

### Added

- `Inbox` now accepts a `disconnectWhenHidden` prop (defaults to `true`): disconnects the feed socket after the tab is hidden for 1 minute, and reconnects and refreshes the feed when the tab is visible again. Pass `false` to keep the socket always connected. With `NotificationFeed`, pass it to your own `SuprSendFeedProvider`. [Read more](docs/in-app-feed.md).

### Changed

- Upgraded `@suprsend/react-core` dependency to `^2.4.0`, which in turn upgrades `@suprsend/web-sdk` to `^5.4.0`. See the [react-core 2.4.0 changelog](https://github.com/suprsend/suprsend-react-core/blob/main/CHANGELOG.md#240) and [web-sdk 5.4.0 changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#540) for details.

### Notes

- The feed socket now disconnects by default when the tab stays hidden for over a minute. Pass `disconnectWhenHidden={false}` to keep the previous behaviour.

## [1.4.0] - 2026-10-06

### Added

- `theme.tabs` now accepts CSS for each part of the tabs, so you can set font, spacing and more: `container` (row of tabs), `tab` and `selectedTab` (each tab), `text` and `selectedText` (tab label) and `badge` (unread count badge). Existing color keys keep working, and the new CSS keys take precedence over them. [Read more](docs/customising-feed.md).

## [1.3.0] - 2026-09-22

### Added

- `Inbox` now shows connection status: a dot on the bell and beside the panel title, and a banner in the panel when the feed is connecting, has a connection issue, failed to authenticate or the device is offline. On by default, pass `reachability={false}` to turn it off. With `NotificationFeed`, pass `reachability` to your own `SuprSendFeedProvider`.

### Changed

- Upgraded `@suprsend/react-core` dependency to `^2.3.0`, which in turn upgrades `@suprsend/web-sdk` to `^5.3.0`. See the [react-core 2.3.0 changelog](https://github.com/suprsend/suprsend-react-core/blob/main/CHANGELOG.md#230) and [web-sdk 5.3.0 changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#530) for details.

### Notes

- `Inbox` looks different after this upgrade: a healthy feed shows a small green dot on the bell and beside the panel title. `reachability={false}` restores the previous appearance.

## [1.2.0] - 2026-09-03

### Added

- `SuprSendProvider` now accepts a `pushTokenActionOnTenantChange` prop (`'none' | 'copy' | 'move'`, defaults to `'none'`). It controls what happens to the existing webpush subscription when the `tenantId` prop changes: `copy` attaches it to the new tenant as well, `move` detaches it from the current tenant and attaches it to the new tenant. If the device has no push subscription, the tenant switch still succeeds. See [WebPush](docs/webpush.md#push-subscription-on-tenant-change) for details.
- `SuprSendProvider` now accepts a `tenantChangeHandler` callback, invoked with the `changeTenant` response whenever a `tenantId` prop change switches the active tenant of the identified user. Use it to detect a failed switch, in which case the previous tenant stays active.

### Changed

- Upgraded `@suprsend/react-core` dependency to `^2.2.0`, which in turn upgrades `@suprsend/web-sdk` to `^5.2.0`. See the [react-core 2.2.0 changelog](https://github.com/suprsend/suprsend-react-core/blob/main/CHANGELOG.md#220) and [web-sdk 5.2.0 changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#520) for details.

### Notes

- No changes are needed if you don't use webpush with multiple tenants.

## [1.1.0] - 2026-08-20

### Changed

- Upgraded `@suprsend/react-core` dependency to `^2.1.0`, which in turn upgrades `@suprsend/web-sdk` to `^5.1.0`. The changes in this release come from the web-sdk, see the [web-sdk 5.1.0 changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#510) for details.

### Notes

- No integration changes are needed.

## [1.0.0] - 2026-08-07

### Added

- Tenant scoping support for multi-tenant workspaces. No changes are needed if your workspace doesn't use multiple tenants.
- `SuprSendProvider` now accepts a `tenantId` prop that scopes the identified user's events, preferences and feed to that tenant. The `tenantId` must match `scope.tenant_id` in the `userToken` payload, else authentication raises a scoping error. Changing the `tenantId` prop switches the active tenant of the identified user.

### Changed

- Upgraded `@suprsend/react-core` to `^2.0.0`, adding the tenant scoping support. See its [changelog](https://github.com/suprsend/suprsend-react-core/blob/main/CHANGELOG.md) for details.
- `Inbox` no longer defaults its `tenantId` prop to `default`. When `tenantId` is not passed, the inbox feed now follows the active tenant set on `SuprSendProvider` (falling back to the `default` tenant) and re-initializes automatically whenever the active tenant changes. Passing `tenantId` to `Inbox` pins the feed to that tenant — it takes priority over the active tenant and the feed ignores later tenant changes on the provider.

### Notes

- Previously fetched preferences keep the tenant they were fetched with. Call `getPreferences` again after a tenant change to load the new tenant's data.
