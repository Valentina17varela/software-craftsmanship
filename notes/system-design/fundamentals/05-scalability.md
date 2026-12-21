# Scalability

## What it is

Scalability is the ability to handle more load by adding resources. You scale **compute** (servers that process requests) and **storage** (where data lives) differently.

## Vertical vs horizontal

```mermaid
flowchart LR
    subgraph V["Vertical: bigger machine"]
        S1["Server<br/>4 CPU, 16 GB"] --> S2["Server<br/>32 CPU, 256 GB"]
    end
    subgraph H["Horizontal: more machines"]
        LB[Load balancer] --> A1[Server 1]
        LB --> A2[Server 2]
        LB --> A3[Server 3]
    end
```

| | Vertical | Horizontal |
|---|---|---|
| **How** | Bigger CPU, RAM, disk | More machines behind a [load balancer](../building-blocks/load-balancers.md) |
| **Limit** | Hardware ceiling; single point of failure | Coordination, data consistency |
| **Use for compute** | Good first step; simple | Default for stateless services |
| **Use for storage** | Limited (a single Postgres handles a few TB) | Requires [sharding](#sharding) |

> [!NOTE]
> Scale stateless compute horizontally behind a load balancer. Scale storage horizontally only when the numbers justify it.

## Scaling compute

Stateless services can be copied freely. Keep state (sessions, connections) out of the app servers, or in a shared store such as [Redis](../building-blocks/distributed-cache.md), so any server can handle any request.

## Scaling storage

Storage has three levers, in the order to try them:

1. **Indexes and query tuning** (see [04-storage.md](./04-storage.md))
2. **Read replicas and caches** (see [06-replication-and-fault-tolerance.md](./06-replication-and-fault-tolerance.md))
3. **Sharding:** split data across independent databases

```mermaid
flowchart TD
    I["1. Indexes + query tuning"] --> R["2. Read replicas + cache"]
    R --> S["3. Sharding"]
    S -. "only when capacity math<br/>shows you need it" .- NOTE[" "]
```

<br>

## Caching

A cache is just a temporary storage that keeps recently used data handy so you can get it much faster next time so most reads skip the database.

Reading a user profile from Postgres may take about 50 ms, while Redis takes about 1 ms. The cost is invalidation and failure handling.

### Where to cache

- Read-heavy workload
- Expensive queries
- High database CPU
- Latency requirements

| Layer | What it holds | When to use |
|---|---|---|
| **External** ([Redis](../building-blocks/distributed-cache.md), Memcached) | Data shared by all app servers | Default answer for high-traffic reads |
| **CDN** ([cdn.md](../building-blocks/cdn.md)) | Static media, close to users | Media at scale. Example: 250-300 ms from Virginia to India without a CDN, 20-40 ms from a nearby edge |
| **Client-side** | Browser HTTP cache, mobile local storage | Offline use or repeated downloads. The backend has little control, so invalidation is harder |
| **In-process** | Small hot values: config, feature flags, rate-limit counters | Optimization after an external cache, never a replacement. Each instance has its own copy |

1. **External Cache:** Is a standalone cache service that your application talks to over the network. You store frequently accessed data in something like Redis or Memcached so you do not have to hit the database every time.

    External caches scale well because every application server can share the same cache. They also support eviction policies like LRU and expiration via TTL so your memory footprint stays controlled.

<center>
<img src="../resources/external_caching.png" width="500"/>
</center>

2. **CDN (Content Delivery Network):** geographically distributed network of servers that caches content close to users. Instead of every request traveling to your origin server, a CDN stores copies of your content at edge servers around the world.

    How it works:
    - A user requests an image from your app.
    - The request goes to the nearest CDN edge server.
    - If the image is cached there, it is returned immediately.
    - If not, the CDN fetches it from your origin server, stores it, and returns it.
    - Future users in that region get the image instantly from the CDN.

<center>
<img src="../resources/cdn_caching.png" width="500"/>
</center>

3. **Client-Side Caching:** Client-side caching stores data close to the requester to avoid unnecessary network calls. This usually means the user's device, like a browser (HTTP cache, localStorage) or mobile app using local memory or on-device storage.

    But it can also mean caching within a client library. For example, Redis clients cache cluster metadata like which nodes are in the cluster and which slots are assigned to them. That way, the client can route requests directly to the right node without querying the cluster on every operation.

<center>
<img src="../resources/client_side_caching.png" width="500"/>
</center>

4. **In-Process Caching:** if your service keeps requesting the same small pieces of data again and again, store them in a local cache inside the process. Reads from local memory are even faster than reads from Redis because they avoid any network call.

    This light-weight form of caching makes sense for small pieces of data that are requested frequently like:
    - Configuration values
    - Feature flags
    - Small reference datasets
    - Hot keys
    - Rate limiting counters
    - Precomputed values

> [!NOTE]
> In-process caching is blazing fast, but it comes with obvious limitations. Each instance of your application has its own cache, so cached data is not shared across servers. If one instance updates or invalidates a cached value, the others will not know

<center>
<img src="../resources/inprocess_caching.png" width="500"/>
</center>


### Cache Architectures

| Pattern | How it works | Trade-off | Use when |
|---|---|---|---|
| **Cache-aside** | App checks the cache; on a miss it reads the DB, stores the result, and returns it | Keeps the cache lean; a miss adds latency | Default in interviews |
| **Write-through** | Writes go to the cache, which synchronously writes the DB before acknowledging | Slower writes; can cache data never read; dual-write failures are possible | Reads must always be fresh and slower writes are acceptable |
| **Write-behind** | Writes go to the cache, which flushes to the DB asynchronously | Very fast writes; data is lost if the cache crashes before flushing | High write throughput with eventual consistency (analytics, metrics) |
| **Read-through** | The cache fetches from the DB on a miss | Centralizes logic; needs a caching library or service | Rarely in interviews, except for CDN-like infrastructure |

1. **Cache-aside (Lazy Loading):** Cache-aside only caches data when needed, which keeps the cache lean. The downside is that a cache miss causes extra latency.
    - Application checks the cache.
    - If the data is there, return it.
    - If not, fetch from the database, store it in the cache, and return it.

<center>
<img src="../resources/cache-aside.png" width="500"/>
</center>

2. **Write-through:** The application writes only to the cache. The cache then synchronously writes to the database before returning to the application. The write operation does not complete until both the cache and database are updated.

    In practice, this requires a cache implementation that supports write-through, like a caching library with a data store plugin. When you write to the cache, the library handles calling your database write logic before acknowledging the write. Redis itself does not natively support write-through, so you need application code or a framework to implement this pattern.

> [!NOTE]
> Use this when reads must always return fresh data and your system can tolerate slightly slower writes.

<center>
<img src="../resources/write-through.png" width="500"/>
</center>

3. **Write-behind:** the application writes only to the cache. The cache batches and writes the data to the database asynchronously in the background.

    This makes writes very fast, but introduces risk. If the cache crashes before flushing, you can lose data. This is best for workloads where occasional data loss is acceptable.

> [!NOTE]
> Use this when you need high write throughput and eventual consistency is acceptable. Common in analytics and metrics pipelines

<center>
<img src="../resources/write_behind.png" width="500"/>
</center>

4. **Read-through:** Your application never talks to the database directly. On a cache miss, the cache itself fetches from the database, stores the data, and returns it.

    This centralizes caching logic but adds complexity and usually requires a specialized caching library or service.

<center>
<img src="../resources/read_through.png" width="500"/>
</center>

### Eviction policies

- **LRU (Least Recently Used):** evicts the least recently used item. The default in many systems.

```python
#Example implementation

#Double linked list and hash table
class Node:
    def __init__(self, key, val):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:

    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {}

        self.oldest = Node(0, 0)
        self.latest = Node(0, 0)
        self.oldest.next = self.latest
        self.latest.prev = self.oldest
        

    def get(self, key: int) -> int:
        if key in self.cache:
            self.remove(self.cache[key])
            self.insert(self.cache[key])
            return self.cache[key].val
        return -1

    def remove(self, node):
        prev, next = node.prev, node.next
        prev.next = next
        next.prev = prev
    
    def insert(self, node):
        prev, next = self.latest.prev, self.latest
        prev.next = next.prev = node
        node.next = next
        node.prev = prev

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.remove(self.cache[key])
        self.cache[key] = Node(key, value)
        self.insert(self.cache[key])

        if len(self.cache) > self.cap:
            lru = self.oldest.next
            self.remove(lru)
            del self.cache[lru.key]
        
```

- **LFU (Least Frequently Used):** evicts the least frequently used item. Good when some keys stay popular, such as trending videos.
- **FIFO (First In First Out):** evicts the oldest insertion and ignores usage. Rarely used beyond simple layers.
- **TTL (Time To Live):** an expiration time per key, not an eviction policy by itself. Combine it with LRU or LFU. Required when data must refresh, such as API responses or session tokens.

### Common caching problems

1. **Cache stampede (thundering herd):** a popular key expires and many requests rebuild it at once. 

    How to handle it:
    - Request coalescing (single flight): Allow only one request to rebuild the cache while others wait for the result. This is the most effective solution.
    - Cache warming: Refresh popular keys proactively before they expire. This only helps when using TTL-based expiration. If you invalidate cache on writes instead, warming does not prevent stampedes.

<center>
<img src="../resources/cache_stampede.png" width="500"/>
</center>

2. **Consistency:** the DB is written first, so the cache can serve stale data for a while. 

    How to handle it:
    - Cache invalidation on writes: Delete the cache entry after updating the database so it gets repopulated with fresh data.
    - Short TTLs for stale tolerance: Let slightly stale data live temporarily if eventual consistency is acceptable.
    - Accept eventual consistency: For feeds, metrics, and analytics, a short delay is usually fine.

<center>
<img src="../resources/cache_consistency.png" width="500"/>
</center>

3. **Hot keys:** one key gets extreme traffic, such as a celebrity profile, and overloads one node even with a high hit rate. 

    How to handle it:
    - Replicate hot keys: Store the same value on multiple cache nodes and load balance reads across them.
    - Add a local fallback cache: Keep extremely hot values in-process to avoid pounding Redis.
    - Apply rate limiting: Slow down abusive traffic patterns on specific keys

    See [virtual nodes do not fix hot keys](#virtual-nodes-do-not-fix-hot-keys) and [scaling-reads](../patterns/scaling-reads.md).

<center>
<img src="../resources/hot_keys.png" width="500"/>
</center>


### Caching in an interview

1. Name the bottleneck with numbers, for example "500 DB reads per second at 30 ms each".
2. Decide what to cache: data that is read often, changes rarely, and is expensive to fetch.
3. Choose a pattern. Default to cache-aside.
4. Set eviction: LRU with a TTL.
5. Address the downside: how you invalidate on writes, and what happens if Redis fails (fall back to the DB with circuit breakers).


<br>

## Sharding

Sharding splits data across multiple independent servers. Reasons: storage limit, write throughput, or read load replicas cannot absorb.

Partitioning and sharding are often used interchangeably. Strictly, partitioning splits a table inside one database instance (horizontal: rows per partition, such as one partition per year of orders; vertical: columns per partition). Sharding splits data across machines. Be clear whether your data lives on one machine or many.

When you decide to shard, you need to make two decisions that work together:
- **What to shard by:** The field or column you use to split the data. It defines how the data is grouped.
- **How to distribute it:** The rule for assigning those groups to shards. It defines how the data is distributed across machines.

### Choosing a good shard key

- **High cardinality:** many unique values. A boolean key gives at most two shards.
- **Even distribution:** a country key fails when 90% of users are in the US. Creation timestamps send all new writes to the newest shard.
- **Aligns with queries:** the main queries should hit one shard. `user_id` for a user-centric app and `order_id` for orders are good keys. `is_premium` and `created_at` are bad ones.

### Sharding strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Hash** | `hash(key) % N` | Even distribution; avoids hot spots | Adding shards moves most keys (see [consistent hashing](#consistent-hashing)) |
| **Range** | Key ranges per shard (A-F, G-M, ...) | Good for range queries; natural for multi-tenant SaaS | Hot spots if one range gets most traffic |
| **Directory** | Lookup table maps key to shard | Flexible | Extra lookup on every request; rarely worth it |


1. Hash based: Hash sharding uses a hash function to evenly distribute records across shards. The big advantage of hash-based sharding is even distribution. Since the hash function scrambles the input values, new users get distributed evenly across all shards.

    The downside shows up when you need to add or remove shards. If you go from 4 shards to 5, the modulo operation changes from % 4 to % 5, which means almost every record maps to a different shard. You have to move massive amounts of data around. ( This is where consistent hashing comes in)

```
shard = hash(user_id) % 4

User 42  → hash(42) % 4 = Shard 2
User 99  → hash(99) % 4 = Shard 3
User 123 → hash(123) % 4 = Shard 1
```

2. Range based: Range sharding is the most straightforward. It just groups records by a continuous range of values. The main advantage of range-based sharding is simplicity and support for efficient range scans. If you need all orders between user IDs 500K and 600K, you only hit one shard.
```
Shard 1 → User IDs 1–1M
Shard 2 → User IDs 1M–2M
Shard 3 → User IDs 2M–3M
```

3. Directory based: uses a lookup table to decide where each record lives. Instead of using a formula, you store shard assignments in a mapping table or service.

    The power of directory-based sharding is flexibility. If a particular user generates tons of traffic, you can move them to a dedicated shard. If you need to rebalance load, you just update the mapping table. You can implement complex sharding logic that would be impossible with a simple hash function.

    The downside is that every single request requires a lookup. Before you can query user data, you have to ask the directory service which shard that user lives on. This adds latency to every request and makes the directory service a critical dependency. If the directory goes down, your entire system stops working even if all the data shards are healthy.

```
user_to_shard
---------------
User 15   → Shard 1
User 87   → Shard 4
User 204  → Shard 2
```

### Problems sharding creates

```mermaid
flowchart LR
    SH[Sharding] --> P1["Cross-shard transactions<br/>are hard"]
    SH --> P2["Hot spots<br/>one shard gets most traffic"]
    SH --> P3["Resharding<br/>moving data is expensive"]
```

- **Cross-shard transactions:** a single-database transaction cannot span shards. Design shard boundaries so each user's data lives on one shard. When you must coordinate, use [sagas](../patterns/multi-step-processes.md) with compensating actions (for example, refund User A if crediting User B fails). Two-phase commit is the textbook answer, but production systems avoid it because it is slow and can stall when a participant fails. Eventual consistency is fine for denormalized counts such as follower totals.
- **Hot spots:** one celebrity's shard gets hammered while others sit idle. Mitigate by isolating hot keys on dedicated shards, using compound keys (for example, `hash(user_id + date)`), or splitting shards automatically (MongoDB's balancer does this; Vitess resharding is operator-driven). Detect hot spots by comparing latency, CPU, and request volume per shard.
- **Cross-shard queries:** a global query such as "top 10 posts" hits every shard. Cache its result for a few minutes, denormalize the data onto the user's shard, or precompute it with a background job. Accept the cost only for rare queries.
- **Resharding:** adding a shard means moving a lot of data. Consistent hashing limits how much moves.

<center>
<img src="../resources/hot_spot.png" width="500"/>
</center>

<center>
<img src="../resources/cross_shard.png" width="500"/>
</center>

> [!NOTE]
> Do not shard early. A well-tuned single database with replicas handles much more than most people expect. Do the capacity math first. For example, 10K writes per second and 100 GB of data usually do not need sharding. Then name the shard key and its trade-off: fast for X queries, slow for Y queries.

#### How to solve it?

1. **Design to avoid cross-shard transactions:** This is the best solution. If you shard users by user_id, keep all of a user's data on their shard. Account balance, transaction history, profile information, all on one shard. Now all your transactions are single-shard transactions, which are fast and reliable.

2. **Use sagas for multi-shard operations:** When you absolutely need to coordinate across shards, use the saga pattern. Break the operation into a sequence of independent steps, each with a compensating action. If step 3 fails, you run compensating actions for steps 2 and 1 to undo the work. This gives you eventual consistency without the fragility of 2PC.

```
For example, transferring money between users on different shards:
Deduct money from User A's account (shard 1)
Add money to User B's account (shard 2)
If step 2 fails, refund User A (compensating action)
```

3. **Accept eventual consistency:** For many operations, strict consistency isn't required. If you're updating a user's follower count and that count is denormalized across multiple shards for fast profile lookups, it's fine if some shards show different counts for a few seconds. Eventually all shards will converge to the correct number. This is much simpler than coordinating a distributed transaction, and for most applications, a brief period of inconsistency is acceptable.

### Sharding in modern databases

You rarely implement sharding yourself. The distribution mechanisms differ:

- **Cassandra** uses a partitioner (Murmur3 by default) with virtual nodes, a form of consistent hashing.
- **DynamoDB** hashes the partition key to route items and splits partitions as they grow. It does not expose a ring.
- **MongoDB** shards on range-based chunks of the shard key (or of a hashed key). A balancer splits and migrates chunks. This is not consistent hashing.
- **Vitess** and **Citus** sit in front of MySQL or PostgreSQL to route queries and handle resharding. **Aurora** and **Spanner** offer distributed SQL.

### Sharding in interviews

Bring up sharding only after you show that one database is not enough:

- **Storage:** "500M users with 5 KB each is 2.5 TB. A single Postgres can hold that, but 10x growth needs sharding."
- **Write throughput:** "50K writes per second at peak is more than one database handles."
- **Read throughput:** "Even with replicas, 100M daily active users make the read load too high for one primary."

Then propose a shard key from the access patterns ("most queries are scoped to one user, so `user_id`"), a distribution strategy ("hash the `user_id`"), the trade-off ("trending across all users needs every shard, so we precompute it"), and how you will grow ("start with 64 shards and use consistent hashing so adding shards moves little data"). The most common mistake is sharding before proving it is necessary.

## Consistent hashing

### The problem

With `hash(key) % N`, changing N (adding or removing a server) remaps almost every key. With millions of cache entries, that is a disaster.

<center>
<img src="../resources/consistent_hashing_1.png" width="500"/>
</center>

<center>
<img src="../resources/consistent_hashing_2.png" width="500"/>
</center>


### The idea

Place both servers and keys on a ring. A key belongs to the first server found going clockwise.

<center>
<img src="../resources/consistent_hashing_3.png" width="500"/>
</center>

- **Add a server:** only the keys between the new server and its predecessor move.
- **Remove a server:** only its keys move to the next server clockwise.
- Result: about 10% of keys move when adding one server to a 10-server cluster, instead of about 90% with modulo hashing.

<center>
<img src="../resources/consistent_hashing_4.png" width="500"/>
</center>

Where it is used: Memcached (cache nodes), Cassandra and DynamoDB (sharding), some load balancers, and CDNs.

Redis Cluster does not use a ring. It splits the key space into 16,384 hash slots (`CRC16(key) mod 16384`) and assigns slot ranges to nodes. That is simpler to reason about but needs more coordination when rebalancing.

> [!NOTE]
> You rarely need to explain the algorithm. Describe the outcome: "we'll use consistent hashing to distribute keys across cache nodes so adding a node does not move most of the data." Bring it up when discussing elastic scaling.

### Virtual nodes do not fix hot keys

Virtual nodes spread keys evenly, but they do not spread traffic. A concert that gets 100x the reads of other events still overloads one node. The fixes are:

<center>
<img src="../resources/consistent_hashing_5.png" width="500"/>
</center>

- **Read replicas** for popular keys, with reads load-balanced across them (the most common fix).
- **Key salting:** append a suffix such as `taylor-swift-{0..9}` so the key lands on several nodes, then aggregate the reads.
- **Adaptive rebalancing:** move key ranges off overloaded nodes. DynamoDB does this automatically.

In an interview, say it this way: virtual nodes prevent structural imbalance (uneven key distribution), while replication and salting prevent workload imbalance (uneven traffic).

### Data movement in practice

Consistent hashing decides where data lives. It does not move data when a node fails. Systems usually promote a replica instead: DynamoDB replicates each partition across three availability zones, and Cassandra replicates to N consecutive nodes on the ring. Data moves only during planned membership changes, and even then only a bounded fraction of keys moves.

Most interviews need one sentence: "DynamoDB or Cassandra uses consistent hashing under the hood." Go deeper only for infrastructure questions, such as designing a distributed database, cache, or message broker.


## Scaling reads and writes

| Workload | Typical first steps |
|---|---|
| **Reads** (10:1 to 100:1 ratio common) | Indexes, denormalization, read replicas, [distributed cache](../building-blocks/distributed-cache.md), [CDN](../building-blocks/cdn.md). See [scaling-reads](../patterns/scaling-reads.md). |
| **Writes** | Batching, [queues](../building-blocks/queues.md) to absorb bursts, sharding, vertical partitioning. See [scaling-writes](../patterns/scaling-writes.md). |

## From the books

**Consistent hashing details** (Alex Xu, Ch. 5):
- Modulo hashing (`hash(key) % N`) remaps almost every key when N changes. Consistent hashing remaps only about k/n keys on average (k keys, n slots).
- **Virtual nodes:** each physical server owns many points on the ring. This evens out partition sizes. More virtual nodes mean a smaller standard deviation of load, at the cost of more metadata. A server with more capacity gets more virtual nodes.
- Adding a server takes keys from its clockwise neighbor only. Removing a server hands its keys to the next server clockwise.
- It also reduces hot spots, because popular keys are spread across servers.

**Partitioning schemes** (DDIA, Ch. 6):
- **Key-range partitioning** keeps keys sorted, so range queries are efficient, but sequential keys (for example, timestamps) can create hot spots.
- **Hash partitioning** spreads load evenly, but range queries across partitions become scatter-gather.
- **Secondary indexes:** *document-partitioned* (local) indexes make writes touch one partition but reads scatter to all. *term-partitioned* (global) indexes make reads hit one partition but writes touch several.
- Fixed number of partitions per node, rebalanced by moving whole partitions, is a common way to add or remove nodes.

## Common mistakes

- Sharding at 500 GB or when the database is far from its limits.
- Choosing a shard key that makes the main query a scatter-gather across all shards.
- Scaling compute vertically when stateless horizontal scaling is simpler.
- Assuming resharding is free.
- Adding a cache before identifying the database bottleneck, or without a plan for invalidation.
- Using an in-process cache as the only cache layer. Each instance keeps its own copy, so updates don't reach the others.
- Believing consistent hashing balances traffic. It balances keys; hot keys need replication or salting.

## Example decision

The app servers are stateless, so scale them horizontally behind a load balancer. The database handles our write volume with headroom, so add read replicas and a Redis cache first. Shard by `user_id` only if the capacity math shows we pass the single-node limit, and use consistent hashing so resharding moves minimal data.

## Related

- [Storage](./04-storage.md)
- [Replication and fault tolerance](./06-replication-and-fault-tolerance.md)
- [Scaling reads](../patterns/scaling-reads.md)
- [Scaling writes](../patterns/scaling-writes.md)
- [Distributed cache](../building-blocks/distributed-cache.md)

## Sources

- Hello Interview, [Core Concepts: Sharding](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts)
- Hello Interview, [Core Concepts: Consistent Hashing](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts)
- Hello Interview, [Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching)
- Hello Interview, [Sharding](https://www.hellointerview.com/learn/system-design/core-concepts/sharding)
- Hello Interview, [Consistent Hashing](https://www.hellointerview.com/learn/system-design/core-concepts/consistent-hashing)

