We will here explore how we can achieve Offline first support, how the client may operate in Offline mode, f.ex using local storage (such as IndexedDB or localStorage) and later batch sync with server.

We can use [dexie](http://dexie.org/) as a wrapper for [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

Interestingly, the Datomic architecture has storage as a service and only uses K/V capability of any underlying database. The rest is handled by external indexes!