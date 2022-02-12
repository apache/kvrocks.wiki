Before releasing the cluster mode of Kvrocks, we usually used the pre-sharding way to scale out the capacity like sharding with Twemproxy, and used Redis Sentinel to guarantee the availiability. Although it works well in most scenes since the capacity of Kvrocks was far larger than Redis, it's still trivial to scale-out in-flight, so we decided to implement the cluster mode to make it easier.

There're two main types of Redis cluster solutions in the industry:

* Redis cluster decentralized solution 
* Codis centeralized  solution

For  Redis cluster, the biggest advantage was NOT need to depend on other components, but the shortcoming was also obivious that it's hard to write the right  implementation and not easy to maintaince the cluster topo. Another big issue was Gossip protocol would limit the cluster size. For Codis solution, we need to import the proxy and centeral storage to keep the metadata, the proxy also added extra network communication cost and delay.

In Kvrocks cluster design, we want to integrate advantages btween those solutions, can access Kvrocks without the proxy and scale-out easily.

## Internal Design

Each Kvrocks node can act as Redis node which can offer the cluster topo directly, and the Redis cluster client can also work on Kvrocks cluster without any modifications. The topo was managned by the other control panel component which can avoid the complexity of the Gossip protocol(Redis community takes many years to complete the Gossip on cluster solution).

![Kvrocks cluster](https://user-images.githubusercontent.com/18362176/149512801-fa2fc104-25a2-45d7-bb27-070a6d3c4c1c.png)



 





### Topo Management

Kvrocks uses the [Clusterx SetNodes](https://github.com/KvrocksLabs/kvrocks/pull/302) command to setup the cluster topo, be careful that we should apply the entire topo information to all nodes since nodes didn't communicate between each other. The command is like below:

CLUSTERX SETNODES `$ALL_NODES_INFO` `$VERSION` `FORCE`

-  `$ALL_NODES_INFO`: was the cluster topo information, format: : `$node_id` `$ip` `$port` `$role` `$master_node_id` `$slot_range`
   - `$node_id`: 40 chars string, it represents as the unique id in the cluster
   - `$ip` and  `$port` : the node ip address and the listening port
   - `$role`: node's role, should be one of master or slave
   - `$master_node_id`:  set it to the master node id when current node's role was slave, and set `-` if it's master
   - `slot_range`: slots were served by current node, format can be the range or singe value, like 0-100 200 205 which means slots 0 to 100, 200 and 205 were served by this node
-  `$VERSION`: the topo information version is used to control update the order, the topo information can be updated iff the version is newer than current version
-  `FORCE`: force update the topo information without verifying the version, we can use this flag when the topo information was totally demanged

**Example:**

```shell
CLUSTERX SETNODES
  "67ed2db8d677e59ec4a4cefb06858cf2a1a89fa1 127.0.0.1 30002 master - 5461-10922 16380 16383
    07c37dfeb235213a872192d90877d0cd55635b91 127.0.0.1 30004 slave 67ed2db8d677e59ec4a4cefb06858cf2a1a89fa1"
  1
```

Although Kvrocks can regconize the node id by comparing the `ip`:`port` pair then find out the serving slots, but users may set the ip address to `0.0.0.0` so that we can't match the right topo information. So Kvrocks gives the extra command [CLUSTERX SETNODEID](https://github.com/KvrocksLabs/kvrocks/pull/302 "CLUSTERX SETNODEID command") to set the id. Format is like:

```shell
CLUSTERX SETNODEID $NODE_ID
```

`$NODE_ID`: should be 40 chars unique id in cluster

### Node Management

Kvrocks cluster can be setup as simple as using those cluster commands, we even can write a script to watch and apply cluster changes. Those commands can be integrated into those companies which have it's own cluster solution. Kvrocks also offers the `CLUSTERX VERSION` command to inspect current cluster topo information, the controller can force to update topo informantion when the version was out of date or wrong.

For a complete cluster solution, we need to depend on another controller to manage the topo information, failure detect and failover. Kvrocks team was also developing the offical controller to make the cluster manage and operate eaiser. But the time manual resource was bottleneck, welcome anyone who was instrested in this project to build together.

### Client Access

Users can use Redis Cluster SDK to access the Kvrocks cluster since it's compatible with the Redis cluster solution(Kvrocks supported `CLUSTER NODES` and `CLUSETER SLOTS`  command to response the cluster topo).  Kvrocks also reponses the `MOVED $slot_id $ip:$port` to redirect the target node when the slot was NOT served by current node. You can also use the Redis Cluster Proxy like `redis-cluster-proxy` to hide the cluster topo.

### Deploy And Operate

Users need to self-manage the cluster topo information since Kvrocks controller was still under develping. The deploy steps were below:

1. Deploy Kvrocks nodes
2. Design the kvrocks topo which was mentioned at #Topo Management
3. Set node unique id for each node by using `CLUSTER SETNODEID` command
4. Apply the topo information to all nodes by using `CLUSTER NODES` command

Kvrocks would auto setup the master-slave replication after receiving the setup topo command, and repeats the step 2-4 when we want to switch the node role or number.

 Currently, Kvrocks topo modification was based on full state, that's we need  to sync the full topo information to each node, which may cause high network and cpu cost but it can guarantee the correctness of the cluster. Also, the version based modification can help us to achieve the increment modification if we want to do that, we would offer the way to add, update and delete noes  to make operation easier.

**Cluster Command And Safty**

To gurantee the correctness of client SDK, we rename the CLUSTER comamnd to CLUSTERX to prevent the topo can be modified casually, but we can still use CLUSTER command to fetch the cluster topo informantion.



### Cluster Scaling

Kvrocks data migration was based on the slot instead of the key based like Reids,  we can mirgate one slot to another node at once. Kvrocks storage was based on disk instead of memory, so the key migration may be time cost. Now, controller o DBA can use CLUSTER MIGRATE command to migrate the slot. For more information can see the PR [#430](https://github.com/KvrocksLabs/kvrocks/pull/430).

**Migrate Command**

CLUSTERX SETSLOT `$slot` NODE `$node_id` `$new_version`

* `$slot`: assign which slot to be migrated
* `NODE`:same as the Redis cluster setslot
* `$dest_nodeid`: which node of the slot to be migrated
* `$new_version`: the version of the topo information, noted that the version MUST be newer than the old version, or the node would refuse to apply the modification.

We need to use CLUSTERX MIGRATE command to migrate slot then use CLUSTER SETSLOT to modify the topo information.

## Summary

Kvrocks cluster implementation was compatible with Redis cluster, which users can use the Redis cluster client to access the Kvrocks cluster, also didn't have the extra proxy latency like the Codis solution. By the way, Kvrocks cluster topo management and scaling has alreay finished from the latest version 2.0.6. We will continue improving the visibility, operation and custer mangement, to make the cluster better and easier.

For Kvrocks controller, community was building the offical [controller](https://github.com/KvrocksLabs/kvrocks_controller/tree/develop) to make the cluster managemnt easier. Welcome anyone who was intrested.