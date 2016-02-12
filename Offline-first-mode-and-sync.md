We will here explore how we can achieve Offline first support, how the client may operate in Offline mode, f.ex using local storage (such as IndexedDB or localStorage) and later batch sync with server.

We can use [dexie](http://dexie.org/) as a wrapper for [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

Modern web apps can use Service Worker to act more like a native app, in time even using a manifest file to install the app as an app on the device. In addition, a Service Worker can cached the app and allow it to run offline, and thus gain access to cached data from the Offline store and syncing when online.

Interestingly, the Datomic architecture has storage as a service and only uses K/V capability of any underlying database. The rest is handled by external indexes!

The limits on how much data can be stored locally is dependent on Quotas which can be managed via the [Quota API](https://developers.google.com/web/updates/2011/11/Quota-Management-API-Fast-Facts)

The quotas depend on the available storage of the browser device. Even small mobiles come with GBs of storage these days, only set to increase!

Each application has a limitation to have 20% of the available TEMPORARY storage pool (i.e. 20% of 50% of available disk). (Not restricted to 5Mb anymore)
- When TEMPORARY storage quota is exceeded, all the data (incl. AppCache, IndexedDB, WebSQL, File System API) stored for oldest used origin gets deleted .
[Note: since each app can only use up to 20% of the pool, this won’t happen very frequently unless the user has more than 5 active offline apps.]
- If app tries to make a modification which will result in exceeding TEMPORARY storage quota (20% of pool), an error will be thrown.
- Each application can query how much data is stored or how much more space is available for the app by calling `queryUsageAndQuota()` method of Quota API.

More info [here](http://www.html5rocks.com/en/tutorials/offline/quota-research/)