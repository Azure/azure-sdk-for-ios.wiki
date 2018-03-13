## Offline Persistence

### Phase 0: Refactor
- Migrate code that can be reused by other SDKs to AzureCore
- Support full Cosmos DB [DocumentDB/SQL API](https://docs.microsoft.com/en-us/rest/api/documentdb/)
- TokenProvider updates to support multiple Auth/Resource Token requirements
- Add [metadata](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.documents.client.resourceresponse-1?view=azure-dotnet) to response object
- [Implement optimistic concurrency control (OCC)](https://docs.microsoft.com/en-us/azure/cosmos-db/faq#how-does-the-sql-api-provide-concurrency) by adding appropriate Headers
    - `If-None-Match` on all GET
    - `If-Modified-Since` on GET (ignored when `If-None-Match` is specified)
    - `If-Match` on PUT and DELETE
- Conflict resolution
    - Latest wins (silent)
    - Mine wins (silent)
    - Manual (callback)

### Phase 1: Data Persistence
- Offline persistence is enabled by default (for all resources)
- User has option to disable offline persistence (for all resources)
- Data is _successfully_ written remotely before caching locally
- Only READING is supported while device is offline, WRITE throws a (useful) error
- Add `fromCache` to response object when returning data from cache (device offline)

### Phase 2: Offline Write
- Add WRITE support when offline
- Queue writes when offline
- Automatically push any local changes as soon as device comes back online
    - Send global notification to let user know data changed

### Phase 3
- User has option to disable offline persistence for collections _only_ (documents would respect parent collection option persistence)

### Phase 4
- Add Time-To-Live (TTL) functionality to improve GET performance for non-volatile data


## Initial Notes

- Cosmos DB [DocumentDB/SQL API](https://docs.microsoft.com/en-us/rest/api/documentdb/) Coverage
- Well-defined auth model (TokenProvider)
- Support multiple Collections (thus multiple tokens)
- Offline caching
- Querying resources
    - Support for "raw" SQL queries (validation?)
    - `Query` type and custom syntax language for chaining together conditions
- Save tokens to Keychain (AzureCore)
- Validate Resource IDs
    - Resource IDs must not exceed 255 characters
- Instantiate using both database name _(auto adding .document.azure)_ or full URL for instances using custom domains
    - `Configure` override that takes database name
    - `Configure` override that takes database URL
- Date format options & defaults
- API for direct access to resources (database name, collection name, etc.) & extensions on instances
- `Document` type to use as a superclass of custom model objects
- `DictionaryDocument` type to support subscript syntax
- Overrides for partition keys
- Paging support for List
- Optimistic concurrency
    - `If-None-Match` on GET
    - `If-Match` on PUT and DELETE
    - `If-Modified-Since` on GET (ignored when `If-None-Match` is specified)
- Offline support
    - Cache everything by default
        - Disk (maybe memory in the future)
        - API for:
            - Opt per document/collection
            - Purge
            - 
        - Cache size limit/expiration
            - Options
    - Syncing/Concurrency Options
        - Latest wins (silent)
        - Mine wins (silent)
        - Manual (callback)
    - Get cached docs
    - Queue changes
    - Flag for transparent sync (agressive, 10 seconds, etc.)
- Document user/master token differences (e.g. create DB, read vs write, etc.)
- For Phase 2/future:
    - Start identifying libs for compatability support
    - Caching (HTTP cache + disk?)
    - Transaction support?
    - Realtime DB (websocket-based connection to support real time push/pull a la Firebase)
