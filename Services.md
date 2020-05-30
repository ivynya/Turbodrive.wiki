# Services

This page explains the role of each .service file in Turbodrive.

## DataService

The data service's role is to interface with all outgoing APIs as well as the local cache of data. It should provide a clean abstraction from handling the raw data, allowing individual components to "subscribe" to the data they require. It uses an instance of StorageService to cache data received.

Components should primarily be using `subscribe` methods to get data, as these methods abstract API access and cache into one method requiring a callback function to handle onDidChange events. The callback will always fire on initialization with cached data or API data. A `forceUpdate` parameter is provided to force checking updates on initialization, essentially allowing the callback to fire up to twice, once for cached data and again for API data (if changes are found). This is intended to be used by components where recent data is a necessity.

However, `update` methods are exposed to allow manual refreshing of data. These methods are the same that are used internally and will trigger watchers to update data if changes are found.

## StorageService

This service abstracts caching from the application. It should allow data to be managed regardless of platform by providing get, has, set, update, and watch methods for various storage mediums.

Currently, it only accesses electron-store for Electron. 