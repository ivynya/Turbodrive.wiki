# Services

This page explains the role of each .service file in Turbodrive.

## DataService

The data service's role is to interface with all outgoing APIs as well as the local cache of data. It should provide a clean abstraction from handling the raw data, allowing individual components to "subscribe" to the data they require with manipulation functions such as `markRead`. It uses an instance of StorageService to cache data received.

Components should primarily be using `subscribe` methods to get data, as these methods abstract API access and cache into one method. These methods take a callback which is triggered whenever the data changes. The callback will always fire on initialization with cached data or API data. A `forceUpdate` parameter is provided to force checking updates on initialization, essentially allowing the callback to fire up to twice, once for cached data and again for API data (if changes are found). This is intended to be used by components where fresh data is a necessity.

The service also provides `update` methods to allow manual refreshing of data. These methods are the same that are used internally. All update methods use the `StorageService.update(...)` method which will only trigger watchers and subscriptions if the data is changed.

## StorageService

This service abstracts caching from the application. It should allow data to be managed regardless of platform by providing get, has, set, update, and watch methods for various storage mediums.

Ideally, this service should be avoided in favor of the `DataService` which provides access to the API, but in practice it may be more useful to access storage directly.

Currently, it only accesses the electron-store library for Electron. 