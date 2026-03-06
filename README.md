## Code Review

You are reviewing the following code submitted as part of a task to implement an item cache in a highly concurrent application. The anticipated load includes: thousands of reads per second, hundreds of writes per second, tens of concurrent threads.
Your objective is to identify and explain the issues in the implementation that must be addressed before deploying the code to production. Please provide a clear explanation of each issue and its potential impact on production behaviour.

```kotlin
import java.util.concurrent.ConcurrentHashMap

class SimpleCache<K, V> {
    private val cache = ConcurrentHashMap<K, CacheEntry<V>>()
    private val ttlMs = 60000 // 1 minute

    data class CacheEntry<V>(val value: V, val timestamp: Long)

    fun put(key: K, value: V) {
        cache[key] = CacheEntry(value, System.currentTimeMillis())
    }

    fun get(key: K): V? {
        val entry = cache[key]
        if (entry != null) {
            if (System.currentTimeMillis() - entry.timestamp < ttlMs) {
                return entry.value
            }
        }
        return null
    }

    fun size(): Int {
        return cache.size
    }
}
```

### Review

**Issue 1: No eviction of expired entries — memory leak**

`get()` detects that an entry has expired but silently returns `null` without removing the entry from the map. With hundreds of writes per second continuously adding new entries, and nothing ever removing old ones, the cache grows without bound. On a long-running service this will exhaust heap memory and cause an `OutOfMemoryError`. At minimum, `get()` should remove the stale entry it has just read (e.g. `cache.remove(key, entry)` — using the two-argument form to avoid a race with a concurrent `put()`). A more robust solution adds a background cleanup job that periodically purges all expired entries.

**Issue 2: `size()` includes expired entries**

`cache.size` counts every entry in the underlying map, including those whose TTL has already elapsed. This means `size()` overstates the number of live, usable entries. Any caller using `size()` for monitoring, capacity decisions, or correctness checks will receive misleading data. `size()` should count only entries whose TTL has not expired, or its documentation should clearly state that it includes stale entries.

**Issue 3: No upper bound on capacity**

There is no maximum-size constraint. If callers continuously write distinct keys — a realistic pattern under high concurrent load — the map grows indefinitely regardless of TTL. This compounds Issue 1: even if expired entries were cleaned up promptly, a workload with many unique keys can still exhaust memory. A capacity limit with an eviction policy (e.g. LRU) is necessary to make the cache safe for production use.

**Issue 4: `ttlMs` is hardcoded and not configurable**

The 60-second TTL is a compile-time constant. Different deployments, entry types, or callers may require different expiry windows. Accepting `ttlMs` as a constructor parameter would make the class reusable without modification, which also enables straightforward unit testing with a very short TTL.
