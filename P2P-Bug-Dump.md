As an intro development project in Bisq, I've reviewed the P2PDataStore code, added tests, and refactored it to be more testable. In the process, I've identified bugs and maintainability concerns "code smells" that I wanted to document all in one place so they can be turned into future work or discarded as OK for now. This issue will be the single source for the issues found and fixed as it relates to my work. Once a common issue tracking scheme is available, it can be moved over.

Any available **pull requests** for outstanding issue is listed first and any merged fix is marked with a ~~strikethrough~~.

Bugs:
- **[#3556](https://github.com/bisq-network/bisq/pull/3556)** | [Misuse of remove() instead of removeMailboxData in P2PService](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L1165-L1189)
- **[#3558](https://github.com/bisq-network/bisq/pull/3558)** | [Remove messages with non-increasing sequence numbers are accepted](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L821-L833)
- **[#3558](https://github.com/bisq-network/bisq/pull/3558)** | [Add messages with non-increasing sequence numbers are accepted](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L774-L789)
- **[#3558](https://github.com/bisq-network/bisq/pull/3558)** | [addProtectedStorageEntry() returns true when no state is changed](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L739-L746)
- [Out of order remove messages don't prevent future adds with lower sequence numbers](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L927-L941)
- [Invalid ProtectedStorageEntry (bad receiversPubKey) isn't validated](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L1150-L1162)
- [ProtectedStorageEntrys are not updated on disk (ProtectedDataStore) when the Entry metadata (e.g. createdTimestamp, sequence numbers) changes](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L296-L306)
- [MailboxStoragePayload objects not in a ProtectedMailboxStorageEntry are valid](https://github.com/bisq-network/bisq/blob/c81f8a6da351b4e5d10c67e9b43b9761a086b860/p2p/src/test/java/bisq/network/p2p/storage/payload/ProtectedStorageEntryTest.java#L98-L111)
- [Lost RemoveData messages during GetData context](#lost-remove-getdata)

Maintainability Concerns:

- **[#3587](https://github.com/bisq-network/bisq/pull/3587)** | [Impossible to test code branch without refactoring](https://github.com/bisq-network/bisq/blob/c81f8a6da351b4e5d10c67e9b43b9761a086b860/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageProtectedStorageEntryTest.java#L279-L289)
- **[#3583](https://github.com/bisq-network/bisq/pull/3583)** | [Testing P2PDataStore is very complicated](#unit-testing-is-hard)
- [P2PService API exposes too much beavior](#p2pservice-api)
- [RequestData APIs](#request-data)
- [AddOncePayload](#add-once-payload)
- [Client code accesses internal maps](#client-code-accesses-internal-maps-directly)
- [onBatchRemoveExpiredDataStarted() is brittle](#onBatchRemove)
- [removeInvalidProtectedStorageEntry is brittle](#removeInvalidProtectedStorageEntry)

### Sequence number bugs
Based on the [original design document](https://docs.google.com/document/d/1kdZf1ZaPuj8MmtueBhv0f8ztvnfd8hDJwNO1_TWH4MM/edit?usp=sharing), the system was intended to create incrementing sequence numbers for all new operations for an object. However, the existing code accepted messages with non-increasing sequence numbers leading to incorrect add-after-remove functionality. It also accepted remove() messages with the same sequence number as an add() message which would give an attacker a way to just remove data by rebroadcasting a valid AddMessage as a RemoveMessage.

### Add after remove bug

Based on the [original design document](https://docs.google.com/document/d/1kdZf1ZaPuj8MmtueBhv0f8ztvnfd8hDJwNO1_TWH4MM/edit?usp=sharing) the behavior for misordered add and remove messages:

```
So even in case we get a remove message first (we don’t have the associated data) and get the add message later (with a lower sequence number as it was originally the first message) we can avoid to do an incorrect add operation.
```

But, the code actually just ignores the remove, does not record the sequence number, and the future add will successfully succeed. [Test](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L927-L941)

### onBatchRemove
Having every HashMapChangedListener know about the expire thread breaks encapsulation and requires each consumer to know if they should care about the expire thread in P2PDataStore. Future users (or even existing users) may do unnecessary work by handling each request one-at-a-time.

An alternative would be to change the onAdded & onRemoved calls to return a collection of Entrys instead of just one.

This moves the performance optimization down into the P2PDataStore. The original UI issue was due to sending too many updates quickly when on large update would have worked. The P2PDataStore can fix that internally by batching the removes and just sending them out at once.

This would result in an iteration over a collection of 1 item for other consumers, but I don't expect this to have a major performance impact. It should definitely be tested, though.

### removeInvalidProtectedStorageEntry
Initial Problem: The P2PDataStore may store Entrys that are not removable, but are invalid. The P2PDataStore only allows removes from the owner of data (ProtectedStorageEntry) or receiver (ProtectedMailboxStorageEntry), but there may be invalid objects where the local bisq node is neither the owner or receiver. See [commit](https://github.com/bisq-network/bisq/commit/b976bec492f62cee37cbbcd32bf84e8f52e29cf3) for an example.

Allowing client code (even trusted) to manipulate the internal state breaks encapsulation and has duplicated behavior when there are 2 consumers for the same payload and one consumer uses this backdoor. (each consumer will get an onAdded() followed by onRemoved()) There could be a second use case for this type of invalidation which is the ProtectedMailboxStorageEntry bug identified [here](https://github.com/bisq-network/bisq/blob/1e20961a554de1750df809b50d5f9e95d3ae7391/p2p/src/test/java/bisq/network/p2p/storage/P2PDataStorageTest.java#L1150-L1162).

An alternative would be to have each Payload & Entry type implement an interface that would validate whether or not the Payload is valid.

The Filter would implement it as

```
public boolean Filter::isValid() {
  return verifySignature(this);
}
```
If this is too heavyweight, a sort of blacklist verification method could be implemented in P2PDataStore, but this feels like it puts too much client knowledge in the P2PDataStore.

```
public boolean shouldKeepEntry(ProtectedStorageEntry Entry) {
  ProtectedStoragePayload protectedStoragePayload = entry.getProtectedStoragePayload();
  if (protectedStoragePayload instanceof Filter) {
    return verifySignature(payload);
  } else if (...) {
    ...
  }
}

```

There are two technical concerns with the above solutions.

This new validation check would need to be run on every message at startup from disk AND on each add() call to make sure invalid objects are removed. In addition, any shared validation between this interface and the actual client signal handlers would be duplicate work. Maybe the model would be that the signal handlers are only called with objects that have returned true() from their isValid method?

### ProtectedStorageEntry Leakage
The ProtectedStorageEntry object is really an implementation detail of how a payload is stored, the access rights, and how it is broadcast to the network. But, client listeners actually receive Entry objects and have to parse them for specific payloads types.

A cleaner model would be to have the client code register for specific Payload types instead of all Entry objects. They would now receive the Payload type in the handler instead of the wrapper Entry.

```
public ClientFooObjectClass() {
  p2PService.addPayloadListener(this, FooObject.class);
}

public void onAdded(FooObject foo) {
  // process payload
}
```

This would remove the boilerplate that is used in every client handler right now:
```
if (entry.getProtectedStoragePayload() instanceof FooObject) {
  ProtectedStoragePayload data = entry.getProtectedStoragePayload();
  // process data
}
```

It also allows you to optimize the per-message overhead by only signaling listeners that register for a specific payload instead of calling every listener and having most discard the Payload.

More instrumentation and/or profiling can be done here to understand the real overhead and benefit.

### P2PService API
The P2PService API allows client code to set information such as isDataOwner and reBroadcast which could cause bugs if misused. 

```
public boolean addPersistableNetworkPayload(PersistableNetworkPayload payload, boolean reBroadcast);
public boolean addProtectedStorageEntry(ProtectedStoragePayload protectedStoragePayload, boolean isDataOwner);
public boolean refreshTTL(ProtectedStoragePayload protectedStoragePayload, boolean isDataOwner);
public boolean removeData(ProtectedStoragePayload protectedStoragePayload, boolean isDataOwner);

```

isDataOwner: all users of P2PService own the data they are either adding/removing/or refreshing. The isDataOwner flag is an implementation detail of how many nodes are available for broadcast and is always true. It should be removed from the P2PService interface.

reBroadcast: This is used by callers who want to improve the propagation of their already existing payload objects. Instead of overloading add() with a new flag, a new API should exist that will do exactly what they want:

```
// Republish an existing payload to the network. Used to increase propagation for objects that need a wide distribution.
boolean rePublish(PersistableNetworkPayload payload);
```

Cleaning it up will have a few benefits:

1.  Easier to audit code. For example, in [PublishTradeStatistics.java](https://github.com/bisq-network/bisq/blob/d00179c9244ddfaeab96b927bf61a94acd9d83b1/core/src/main/java/bisq/core/trade/protocol/tasks/PublishTradeStatistics.java#L88). Does this data exist already or is it new? You can't tell from the usage and it may be a misuse of the reBroadcast flag.
2. The tests are easier to write and validate because the contracts are more robust. One API is for NEW objects, the other is for EXISTING objects.
3. Future users of the P2PServive API won't accidentally make a mistake by not publishing their data wide enough (isDataOwner == false).

### Request Data

The current RequestData path requires the RequestDataHandler to access the internal data of P2PDataStore to build the request and response payloads. It also does all the work of iterating through GetDataResponse messages to add the data to the P2PDataStore. This makes it incredibly hard to test because you have to mock out the entire connection stack, future usage, and dependencies when all you really care about are generating and apply Entry deltas.

I propose that additional APIs are added to the P2PDataStore that can be easily tested and would be used by the RequestData code. This would allow the initialization path to be tested and separates responsibility between the RequestDataManager/Handler and the P2PDataStore itself.
```
/**
 * Returns a GetDataRequest message that can be used to fetch missing data from this
 * P2PDataStore.
 */
public GetDataRequest buildDataRequest() {
 // iterate through maps... generate key sets... build message
}

/**
 * Applies a GetDataResposne message from a peer node updating the internal state
 *  with the contents. Includes optimizations and unsafe operations that are valid only
 *  due to the GetData context.
 */
public void applyGetDataResponse(GetDataResponse response) {
  // iterate through maps... apply deltas
}
```

This will make tests of the initialization path easy to write since it can just use a local P2PDataStore object and disregard the entire connection/handler code.

### Lost Remove GetData
```
            // We collect the keys of the PersistableNetworkPayload items so we exclude them in our request.
            // PersistedStoragePayload items don't get removed, so we don't have an issue with the case that
            // an object gets removed in between PreliminaryGetDataRequest and the GetUpdatedDataRequest and we would
            // miss that event if we do not load the full set or use some delta handling.
```

This code originally just handled non-removable Entrys, but with the addition of removable Entrys a bug was created that this comment foreshadowed. If a RemoveData message is broadcast to the network AFTER PreliminaryGetDataRequest, but before GetUpdatedDataRequest, the node requesting updates will never remove the data.

More thought and design work would be needed to fix this issue.

### AddOncePayload

After reviewing and testing this code, my suspicion is that the code added to fix Mailbox Entrys that were re-added may have been caused by the other add-after-remove bugs that were found. It is a non-persistable map and doesn't protect nodes on restart if a duplicate message appears. This indicates a bug somewhere else so it would be good to get to the bottom of it and document this feature more or remove it.

### Client code accesses internal maps directly

There are a few client callers that iterate through the internal data maps of P2PDataStore either through P2PDataStore::getMap(), P2PDataStore::getAppendOnlyDataStoreMap(), P2PDataStore::getProtectedDataStoreMap, or P2PService::getDataMap().

The P2PDataStore already exposes an interface for receiving updates to the internal data that should be used to maintain a map of relevant data for client code. This indicates a bug somewhere else and is a code smell. Instead, the P2PDataStore should not allow client code to iterate through the internal map. It should guarantee that all updates will go to the listeners and the listeners just use that interface.

The one common usage is `onAllServicesInitialized` where client code registers as a listener and grabs all internal data. This guarantees that it will have all the data available with no races. This should just be changed to:

```
/**
 * Retrieves all current payload data and registers for all future updates.
 */
Collection<PersistableNetworkPayload> P2PDataStore::addAppendOnlyDataStoreListener();

/**
 * Retrieves all current payload data and registers for all future updates.
 */
Collection<ProtectedStorageEntry> P2PDataStore::addHashmapChangedListener();
```

This removes the access to internal data and gives all client code what they want, a safe way to subscribe to all future events and get all current data for their internal mirrored map.

### Unit testing is hard
The P2PDataStore relied on internal static methods to check the state of ProtectedStorageEntrys and make policy decisions. So, in order to test the behavior you had to instantiate an entire P2PDataStore, understand how it verified Signature or PubKey mismatches, construct an Entry, then pass the Entry through the public interfaces and verify the state changes. This required the test code to know too much about the internal behavior in order to make sure all the branches were covered.

Instead, the ProtectedStorageEntry objects should be unit tested for behavior such as "is this item valid for an add operation?" and the P2PDataStore should be unit tested for behavior such as "if an item is valid for add() what state to we update?"

[The result of this refactor](https://github.com/bisq-network/bisq/pull/3583) allowed cleaner unit tests of both ProtectedStorageEntry and P2PDataStore as well as deduplicating the Mailbox & Non-Mailbox remove paths.