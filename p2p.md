<a id="top"></a>

# **P2P**

**Epic Online Services Interface:** [P2P Interface](https://dev.epicgames.com/docs/game-services/p-2-p)

Send and receive data directly between authenticated users, typically for a multiplayer game's own transport layer. P2P connections are secure by default, using Datagram Transport Layer Security ([DTLS](https://en.wikipedia.org/wiki/Datagram_Transport_Layer_Security)).

## Functions

Provided functions:

* [eos_p2p_send_packet](p2p#eos_p2p_send_packet)
* [eos_p2p_get_next_received_packet_size](p2p#eos_p2p_get_next_received_packet_size)
* [eos_p2p_receive_packet](p2p#eos_p2p_receive_packet)
* [eos_p2p_accept_connection](p2p#eos_p2p_accept_connection)
* [eos_p2p_close_connection](p2p#eos_p2p_close_connection)
* [eos_p2p_close_connections](p2p#eos_p2p_close_connections)
* [eos_p2p_query_nat_type](p2p#eos_p2p_query_nat_type)
* [eos_p2p_get_nat_type](p2p#eos_p2p_get_nat_type)
* [eos_p2p_set_relay_control](p2p#eos_p2p_set_relay_control)
* [eos_p2p_get_relay_control](p2p#eos_p2p_get_relay_control)
* [eos_p2p_set_port_range](p2p#eos_p2p_set_port_range)
* [eos_p2p_get_port_range](p2p#eos_p2p_get_port_range)
* [eos_p2p_set_packet_queue_size](p2p#eos_p2p_set_packet_queue_size)
* [eos_p2p_get_packet_queue_info](p2p#eos_p2p_get_packet_queue_info)
* [eos_p2p_clear_packet_queue](p2p#eos_p2p_clear_packet_queue)
* [eos_p2p_add_notify_peer_connection_request](p2p#eos_p2p_add_notify_peer_connection_request)
* [eos_p2p_remove_notify_peer_connection_request](p2p#eos_p2p_remove_notify_peer_connection_request)
* [eos_p2p_add_notify_peer_connection_established](p2p#eos_p2p_add_notify_peer_connection_established)
* [eos_p2p_remove_notify_peer_connection_established](p2p#eos_p2p_remove_notify_peer_connection_established)
* [eos_p2p_add_notify_peer_connection_interrupted](p2p#eos_p2p_add_notify_peer_connection_interrupted)
* [eos_p2p_remove_notify_peer_connection_interrupted](p2p#eos_p2p_remove_notify_peer_connection_interrupted)
* [eos_p2p_add_notify_peer_connection_closed](p2p#eos_p2p_add_notify_peer_connection_closed)
* [eos_p2p_remove_notify_peer_connection_closed](p2p#eos_p2p_remove_notify_peer_connection_closed)
* [eos_p2p_add_notify_incoming_packet_queue_full](p2p#eos_p2p_add_notify_incoming_packet_queue_full)
* [eos_p2p_remove_notify_incoming_packet_queue_full](p2p#eos_p2p_remove_notify_incoming_packet_queue_full)

## Structs

These are the structs used by this API:

* [EpicP2PReceivedPacket](p2p#epicp2preceivedpacket)
* [EpicP2PQueryNATTypeCallbackInfo](p2p#epicp2pquerynattypecallbackinfo)
* [EpicP2PConnectionRequestCallbackInfo](p2p#epicp2pconnectionrequestcallbackinfo)
* [EpicP2PConnectionEstablishedCallbackInfo](p2p#epicp2pconnectionestablishedcallbackinfo)
* [EpicP2PConnectionInterruptedCallbackInfo](p2p#epicp2pconnectioninterruptedcallbackinfo)
* [EpicP2PConnectionClosedCallbackInfo](p2p#epicp2pconnectionclosedcallbackinfo)
* [EpicP2PPacketQueueInfo](p2p#epicp2ppacketqueueinfo)
* [EpicP2PPortRange](p2p#epicp2pportrange)
* [EpicP2PIncomingPacketQueueFullCallbackInfo](p2p#epicp2pincomingpacketqueuefullcallbackinfo)

## Constants

These are the constants used by this API:

* [EpicNATType](p2p#epicnattype)
* [EpicPacketReliability](p2p#epicpacketreliability)
* [EpicConnectionEstablishedType](p2p#epicconnectionestablishedtype)
* [EpicNetworkConnectionType](p2p#epicnetworkconnectiontype)
* [EpicConnectionClosedReason](p2p#epicconnectionclosedreason)
* [EpicRelayControl](p2p#epicrelaycontrol)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_send_packet

**Epic Online Services Function:** [EOS_P2P_SendPacket](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-send-packet)

Sends a packet to a peer at the specified socket. If there is already an open connection to this peer, the packet is sent immediately; otherwise a connection attempt is made. A `EpicResult.Success` result only means the data was accepted to be queued for sending, not that it has been delivered.

<br>

**Syntax:**

> ```gml
> eos_p2p_send_packet(local_user_id, remote_user_id, socket_name, channel, data, bytes, allow_delayed_delivery, reliability, disable_auto_accept_connection)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user sending this packet.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the peer to send the packet to.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID for the data being sent.|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel associated with this data.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|A buffer holding at least `bytes` bytes to send.|
|bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes from `data` to send. Must not exceed the buffer's length, and must not exceed `EOS_P2P_MAX_PACKET_SIZE`.|
|allow_delayed_delivery|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `false` and there isn't already an established connection to the peer, this packet is dropped instead of being queued while the connection is negotiated.|
|reliability|[EpicPacketReliability](p2p#epicpacketreliability)|The reliability/ordering guarantee for this packet.|
|disable_auto_accept_connection|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, this call won't automatically establish a connection with `remote_user_id` - call [eos_p2p_accept_connection](p2p#eos_p2p_accept_connection) first, or the packet is dropped with `EpicResult.NoConnection`. If `false` (the default), a connection is opened automatically the first time this is called for a given peer.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_get_next_received_packet_size

**Epic Online Services Function:** [EOS_P2P_GetNextReceivedPacketSize](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-get-next-received-packet-size)

Gets the size of the next packet [eos_p2p_receive_packet](p2p#eos_p2p_receive_packet) would return for a particular user, if one is available.

> [!NOTE]
>
>  Returns `-1` if no packet is available, or on error.

<br>

**Syntax:**

> ```gml
> eos_p2p_get_next_received_packet_size(local_user_id, channel)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user receiving the packet.|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel to check, `0`-`255`. Pass a negative value to check for the next packet on any channel.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_receive_packet

**Epic Online Services Function:** [EOS_P2P_ReceivePacket](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-receive-packet)

Reads the next queued packet for the local user into `out_data`, if one exists.

> [!NOTE]
>
>  Returns `undefined` if no packet is available, or if `out_data` doesn't have enough room (starting at `offset`) for the packet's bytes.

<br>

**Syntax:**

> ```gml
> eos_p2p_receive_packet(local_user_id, out_data, max_bytes, offset, channel)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user receiving the packet.|
|out_data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer the packet's bytes are written into.|
|max_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of bytes to request from the SDK for this call. Pass `0` to use `EOS_P2P_MAX_PACKET_SIZE`.|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset in `out_data` to start writing at.|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel to read from, `0`-`255`. Pass a negative value to read the next packet on any channel.|

<br>

**Returns:**

> [EpicP2PReceivedPacket](p2p#epicp2preceivedpacket)

<br>

**Example:**

```gml
var _size = eos_p2p_get_next_received_packet_size(my_id, -1);
if (_size > 0)
{
    var _buf = buffer_create(_size, buffer_fixed, 1);
    var _packet = eos_p2p_receive_packet(my_id, _buf, _size, 0, -1);
    if (!is_undefined(_packet))
    {
        show_debug_message($"Got {_packet.bytes_written} bytes from {_packet.peer_id}");
    }
    buffer_delete(_buf);
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_accept_connection

**Epic Online Services Function:** [EOS_P2P_AcceptConnection](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-accept-connection)

Accepts or requests a connection with a specific peer on a specific socket ID. If the connection wasn't already locally accepted, EOS securely messages the peer and triggers a [eos_p2p_add_notify_peer_connection_request](p2p#eos_p2p_add_notify_peer_connection_request) notification for them. If the remote peer accepts, [eos_p2p_add_notify_peer_connection_established](p2p#eos_p2p_add_notify_peer_connection_established) fires once the connection is ready to send packets. Multiple socket IDs accepted with the same peer share one physical connection.

<br>

**Syntax:**

> ```gml
> eos_p2p_accept_connection(local_user_id, remote_user_id, socket_name)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user accepting the connection.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the remote user.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID of the connection to accept.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_close_connection

**Epic Online Services Function:** [EOS_P2P_CloseConnection](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-close-connection)

Stops receiving packets on a specific socket ID with a specific peer, drops any locally queued packets for it, and - if no other socket ID is using the underlying connection with that peer - closes it. If you want to migrate an existing connection to a new socket ID, call [eos_p2p_accept_connection](p2p#eos_p2p_accept_connection) with the new socket ID before closing the old one, so the shared physical connection isn't torn down prematurely.

> [!NOTE]
>
>  Pass an empty string for `socket_name` to close every socket with `remote_user_id`.

<br>

**Syntax:**

> ```gml
> eos_p2p_close_connection(local_user_id, remote_user_id, socket_name)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user closing the connection.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the remote user to disconnect from.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID of the connection to close, or an empty string for all sockets with this peer.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_close_connections

**Epic Online Services Function:** [EOS_P2P_CloseConnections](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-close-connections)

Closes every open connection using a specific socket ID, across all remote peers.

<br>

**Syntax:**

> ```gml
> eos_p2p_close_connections(local_user_id, socket_name)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user closing the connections.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID of the connections to close.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_query_nat_type

**Epic Online Services Function:** [EOS_P2P_QueryNATType](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-query-nat-type)

Queries the current NAT strictness of the local connection. Once complete, read the result with [eos_p2p_get_nat_type](p2p#eos_p2p_get_nat_type).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_p2p_query_nat_type(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicP2PQueryNATTypeCallbackInfo](p2p#epicp2pquerynattypecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_get_nat_type

**Epic Online Services Function:** [EOS_P2P_GetNATType](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-get-nat-type)

Gets the last NAT type successfully queried with [eos_p2p_query_nat_type](p2p#eos_p2p_query_nat_type).

> [!NOTE]
>
>  Returns `EpicNATType.Unknown` if it hasn't been queried yet.

<br>

**Syntax:**

> ```gml
> eos_p2p_get_nat_type()
> ```

<br>

**Returns:**

> [EpicNATType](p2p#epicnattype)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_set_relay_control

**Epic Online Services Function:** [EOS_P2P_SetRelayControl](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-set-relay-control)

Sets how relay servers are used for P2P connections. This only affects new connections, or existing connections that renegotiate (e.g. after a temporary connectivity outage) - it doesn't apply retroactively to already-established connections. Peers with incompatible relay settings won't be able to connect to each other.

<br>

**Syntax:**

> ```gml
> eos_p2p_set_relay_control(relay_control)
> ```

|Argument|Type|Description|
|----|----|----|
|relay_control|[EpicRelayControl](p2p#epicrelaycontrol)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_get_relay_control

**Epic Online Services Function:** [EOS_P2P_GetRelayControl](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-get-relay-control)

Gets the currently configured relay control setting.

<br>

**Syntax:**

> ```gml
> eos_p2p_get_relay_control()
> ```

<br>

**Returns:**

> [EpicRelayControl](p2p#epicrelaycontrol)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_set_port_range

**Epic Online Services Function:** [EOS_P2P_SetPortRange](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-set-port-range)

Sets the preferred port and fallback range for P2P traffic.

<br>

**Syntax:**

> ```gml
> eos_p2p_set_port_range(port, max_additional_ports_to_try)
> ```

|Argument|Type|Description|
|----|----|----|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The preferred port to use. Default is `7777`. Pass `0` to let the OS choose a port - in that case `max_additional_ports_to_try` must also be `0`.|
|max_additional_ports_to_try|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of additional ports above `port` to try if `port` is unavailable (tried from `port` to `port + max_additional_ports_to_try`). Default is `99`.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_get_port_range

**Epic Online Services Function:** [EOS_P2P_GetPortRange](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-get-port-range)

Gets the currently configured port and additional-ports-to-try count.

<br>

**Syntax:**

> ```gml
> eos_p2p_get_port_range()
> ```

<br>

**Returns:**

> [EpicP2PPortRange](p2p#epicp2pportrange)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_set_packet_queue_size

**Epic Online Services Function:** [EOS_P2P_SetPacketQueueSize](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-set-packet-queue-size)

Sets the maximum size, in bytes, of the incoming and outgoing packet queues. If a queue is shrunk below its current size, already-queued packets are kept, but no new packets can be added until enough are sent or received to make room.

<br>

**Syntax:**

> ```gml
> eos_p2p_set_packet_queue_size(incoming_max_bytes, outgoing_max_bytes)
> ```

|Argument|Type|Description|
|----|----|----|
|incoming_max_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum size in bytes the incoming packet queue may use.|
|outgoing_max_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum size in bytes the outgoing packet queue may use.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_get_packet_queue_info

**Epic Online Services Function:** [EOS_P2P_GetPacketQueueInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-get-packet-queue-info)

Gets the current state of the incoming and outgoing packet queues.

<br>

**Syntax:**

> ```gml
> eos_p2p_get_packet_queue_info()
> ```

<br>

**Returns:**

> [EpicP2PPacketQueueInfo](p2p#epicp2ppacketqueueinfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_clear_packet_queue

**Epic Online Services Function:** [EOS_P2P_ClearPacketQueue](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-clear-packet-queue)

Clears queued incoming and outgoing packets between the local user and a specific peer on a specific socket.

<br>

**Syntax:**

> ```gml
> eos_p2p_clear_packet_queue(local_user_id, remote_user_id, socket_name)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user whose queued packets should be cleared.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID the packets are queued to/from.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket the packets are queued on.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_add_notify_peer_connection_request

**Epic Online Services Function:** [EOS_P2P_AddNotifyPeerConnectionRequest](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-add-notify-peer-connection-request)

Registers to be notified of incoming connection requests on a socket ID (or all socket IDs). The callback only fires for connections that haven't already been accepted. If the network status changes from offline to online, register this again.

> [!NOTE]
>
>  Returns `0` if registration failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_p2p_add_notify_peer_connection_request(local_user_id, socket_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID listening for incoming connection requests.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID to filter on, or an empty string to receive requests for every socket.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a matching connection request arrives.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired every time a matching connection request arrives, for as long as this notification stays registered.

|Key|Type|Description|
|----|----|----|
|result|[EpicP2PConnectionRequestCallbackInfo](p2p#epicp2pconnectionrequestcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_remove_notify_peer_connection_request

**Epic Online Services Function:** [EOS_P2P_RemoveNotifyPeerConnectionRequest](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-remove-notify-peer-connection-request)

Unregisters a notification previously registered with [eos_p2p_add_notify_peer_connection_request](p2p#eos_p2p_add_notify_peer_connection_request).

<br>

**Syntax:**

> ```gml
> eos_p2p_remove_notify_peer_connection_request(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_add_notify_peer_connection_established

**Epic Online Services Function:** [EOS_P2P_AddNotifyPeerConnectionEstablished](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-add-notify-peer-connection-established)

Registers to be notified when a connection is established - the first time it connects, after reconnecting from an interruption, and whenever the underlying network path changes (e.g. direct to relayed or vice versa; a path change is always reported with `EpicConnectionEstablishedType.Reconnection`, even if the connection itself was never interrupted). If the network status changes from offline to online, register this again.

> [!NOTE]
>
>  Returns `0` if registration failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_p2p_add_notify_peer_connection_established(local_user_id, socket_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID listening for this notification.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID to filter on, or an empty string to receive notifications for every socket.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a matching connection is established.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired every time a matching connection is established, for as long as this notification stays registered.

|Key|Type|Description|
|----|----|----|
|result|[EpicP2PConnectionEstablishedCallbackInfo](p2p#epicp2pconnectionestablishedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_remove_notify_peer_connection_established

**Epic Online Services Function:** [EOS_P2P_RemoveNotifyPeerConnectionEstablished](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-remove-notify-peer-connection-established)

Unregisters a notification previously registered with [eos_p2p_add_notify_peer_connection_established](p2p#eos_p2p_add_notify_peer_connection_established).

<br>

**Syntax:**

> ```gml
> eos_p2p_remove_notify_peer_connection_established(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_add_notify_peer_connection_interrupted

**Epic Online Services Function:** [EOS_P2P_AddNotifyPeerConnectionInterrupted](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-add-notify-peer-connection-interrupted)

Registers to be notified when a previously open or pending connection is interrupted. EOS automatically attempts to reestablish it - a successful reconnect fires [eos_p2p_add_notify_peer_connection_established](p2p#eos_p2p_add_notify_peer_connection_established) with `EpicConnectionEstablishedType.Reconnection`; a failed one fires [eos_p2p_add_notify_peer_connection_closed](p2p#eos_p2p_add_notify_peer_connection_closed) instead. Queued packets survive an interruption, but are flushed once the connection actually closes.

> [!NOTE]
>
>  Returns `0` if registration failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_p2p_add_notify_peer_connection_interrupted(local_user_id, socket_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID listening for this notification.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID to filter on, or an empty string to receive notifications for every socket.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a matching connection is interrupted.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired every time a matching connection is interrupted, for as long as this notification stays registered.

|Key|Type|Description|
|----|----|----|
|result|[EpicP2PConnectionInterruptedCallbackInfo](p2p#epicp2pconnectioninterruptedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_remove_notify_peer_connection_interrupted

**Epic Online Services Function:** [EOS_P2P_RemoveNotifyPeerConnectionInterrupted](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-remove-notify-peer-connection-interrupted)

Unregisters a notification previously registered with [eos_p2p_add_notify_peer_connection_interrupted](p2p#eos_p2p_add_notify_peer_connection_interrupted).

<br>

**Syntax:**

> ```gml
> eos_p2p_remove_notify_peer_connection_interrupted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_add_notify_peer_connection_closed

**Epic Online Services Function:** [EOS_P2P_AddNotifyPeerConnectionClosed](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-add-notify-peer-connection-closed)

Registers to be notified when a previously open or pending connection closes. Closing a connection flushes its packets, including reliable ones still in flight.

> [!NOTE]
>
>  Returns `0` if registration failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_p2p_add_notify_peer_connection_closed(local_user_id, socket_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID listening for this notification.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID to filter on, or an empty string to receive notifications for every socket.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a matching connection closes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired every time a matching connection closes, for as long as this notification stays registered.

|Key|Type|Description|
|----|----|----|
|result|[EpicP2PConnectionClosedCallbackInfo](p2p#epicp2pconnectionclosedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_remove_notify_peer_connection_closed

**Epic Online Services Function:** [EOS_P2P_RemoveNotifyPeerConnectionClosed](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-remove-notify-peer-connection-closed)

Unregisters a notification previously registered with [eos_p2p_add_notify_peer_connection_closed](p2p#eos_p2p_add_notify_peer_connection_closed).

<br>

**Syntax:**

> ```gml
> eos_p2p_remove_notify_peer_connection_closed(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_add_notify_incoming_packet_queue_full

**Epic Online Services Function:** [EOS_P2P_AddNotifyIncomingPacketQueueFull](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-add-notify-incoming-packet-queue-full)

Registers to be notified when the incoming packet queue becomes full, giving you a chance to drain it with [eos_p2p_receive_packet](p2p#eos_p2p_receive_packet) before new packets start being silently discarded. If nothing is read and the queue isn't grown via [eos_p2p_set_packet_queue_size](p2p#eos_p2p_set_packet_queue_size), packets received after this fires are dropped until room frees up.

> [!NOTE]
>
>  Returns `0` if registration failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_p2p_add_notify_incoming_packet_queue_full(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time the incoming packet queue becomes full.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired every time the incoming packet queue becomes full, for as long as this notification stays registered.

|Key|Type|Description|
|----|----|----|
|result|[EpicP2PIncomingPacketQueueFullCallbackInfo](p2p#epicp2pincomingpacketqueuefullcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_p2p_remove_notify_incoming_packet_queue_full

**Epic Online Services Function:** [EOS_P2P_RemoveNotifyIncomingPacketQueueFull](https://dev.epicgames.com/docs/api-ref/functions/eos-p-2-p-remove-notify-incoming-packet-queue-full)

Unregisters a notification previously registered with [eos_p2p_add_notify_incoming_packet_queue_full](p2p#eos_p2p_add_notify_incoming_packet_queue_full).

<br>

**Syntax:**

> ```gml
> eos_p2p_remove_notify_incoming_packet_queue_full(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicNATType

**Epic Online Services Enum:** [EOS_ENATType](https://dev.epicgames.com/docs/api-ref/enums/eos-enat-type)

The possible categories of NAT strictness, as reported by [eos_p2p_get_nat_type](p2p#eos_p2p_get_nat_type).

These constants are referenced by the following functions:

* [eos_p2p_get_nat_type](p2p#eos_p2p_get_nat_type)

These constants are referenced by the following structs:

* [EpicP2PQueryNATTypeCallbackInfo](p2p#epicp2pquerynattypecallbackinfo)

<br>

|Member|Description|
|----|----|
|`Unknown`|The NAT type is either unknown (remote) or hasn't been determined yet (local).|
|`Open`|All peers can directly connect to you.|
|`Moderate`|You can directly connect to other Moderate and Open peers.|
|`Strict`|You can only directly connect to Open peers.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPacketReliability

**Epic Online Services Enum:** [EOS_EPacketReliability](https://dev.epicgames.com/docs/api-ref/enums/eos-e-packet-reliability)

Ordered packets are only ordered relative to other ordered packets. Reliable/unreliable and ordered/unordered traffic can share the same socket ID and channel.

These constants are referenced by the following functions:

* [eos_p2p_send_packet](p2p#eos_p2p_send_packet)

<br>

|Member|Description|
|----|----|
|`UnreliableUnordered`|Sent once; may arrive out of order or not at all.|
|`ReliableUnordered`|May be resent; may arrive out of order.|
|`ReliableOrdered`|May be resent; always arrives in order.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectionEstablishedType

**Epic Online Services Enum:** [EOS_EConnectionEstablishedType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-connection-established-type)

These constants are referenced by the following structs:

* [EpicP2PConnectionEstablishedCallbackInfo](p2p#epicp2pconnectionestablishedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`NewConnection`|The connection is brand new.|
|`Reconnection`|The connection was reestablished, or its network path changed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicNetworkConnectionType

**Epic Online Services Enum:** [EOS_ENetworkConnectionType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-network-connection-type)

These constants are referenced by the following structs:

* [EpicP2PConnectionEstablishedCallbackInfo](p2p#epicp2pconnectionestablishedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`NoConnection`|There is no established connection.|
|`DirectConnection`|A direct connection to the peer, over the internet or a local network.|
|`RelayedConnection`|A connection relayed through Epic-provided servers.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectionClosedReason

**Epic Online Services Enum:** [EOS_EConnectionClosedReason](https://dev.epicgames.com/docs/api-ref/enums/eos-e-connection-closed-reason)

These constants are referenced by the following structs:

* [EpicP2PConnectionClosedCallbackInfo](p2p#epicp2pconnectionclosedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`Unknown`|The connection closed for unknown reasons - most notably during application shutdown.|
|`ClosedByLocalUser`|The local user closed the connection via [eos_p2p_close_connection](p2p#eos_p2p_close_connection)/[eos_p2p_close_connections](p2p#eos_p2p_close_connections).|
|`ClosedByPeer`|The remote user gracefully closed the connection.|
|`TimedOut`|The connection was locally accepted but never remotely accepted in time.|
|`TooManyConnections`|The connection was accepted, but couldn't be created due to too many other existing connections.|
|`InvalidMessage`|The remote user sent an invalid message.|
|`InvalidData`|The remote user sent invalid data.|
|`ConnectionFailed`|A connection with the remote user could never be established, due to connectivity issues.|
|`ConnectionClosed`|The connection was accepted and established, but the peer silently went away.|
|`NegotiationFailed`|The connection was locally accepted but negotiation failed - most commonly because the local user went offline or logged out mid-negotiation.|
|`UnexpectedError`|An internal error occurred and the connection couldn't be created or continued.|
|`ConnectionIgnored`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRelayControl

**Epic Online Services Enum:** [EOS_ERelayControl](https://dev.epicgames.com/docs/api-ref/enums/eos-e-relay-control)

Connections between peers with incompatible relay-control settings may succeed in limited scenarios, but should be treated as unreliable.

These constants are referenced by the following functions:

* [eos_p2p_set_relay_control](p2p#eos_p2p_set_relay_control)
* [eos_p2p_get_relay_control](p2p#eos_p2p_get_relay_control)

<br>

|Member|Description|
|----|----|
|`NoRelays`|Never use relay servers. Clients behind restrictive NATs may fail to connect to peers.|
|`AllowRelays`|Try a direct connection first, fall back to a relay server. Default if not changed.|
|`ForceRelays`|Always use relay servers. Adds latency to every connection, but hides IP addresses from peers.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PReceivedPacket

Returned by [eos_p2p_receive_packet](p2p#eos_p2p_receive_packet) when a packet was available and successfully copied into the caller's buffer.

This struct is referenced by the following functions:

* [eos_p2p_receive_packet](p2p#eos_p2p_receive_packet)

<br>

|Member|Type|Description|
|----|----|----|
|peer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the remote user who sent this packet.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID the packet was sent on.|
|channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel the packet was sent on.|
|ok|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the packet was read successfully.|
|bytes_written|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes written into the caller's `out_data` buffer.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PQueryNATTypeCallbackInfo

Passed to the callback of [eos_p2p_query_nat_type](p2p#eos_p2p_query_nat_type).

This struct is referenced by the following functions:

* [eos_p2p_query_nat_type](p2p#eos_p2p_query_nat_type)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|nat_type|[EpicNATType](p2p#epicnattype)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PConnectionRequestCallbackInfo

Passed to the callback of [eos_p2p_add_notify_peer_connection_request](p2p#eos_p2p_add_notify_peer_connection_request).

This struct is referenced by the following functions:

* [eos_p2p_add_notify_peer_connection_request](p2p#eos_p2p_add_notify_peer_connection_request)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user being asked to open a P2P connection.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the remote user requesting the connection.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID the remote user wants to communicate on.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PConnectionEstablishedCallbackInfo

Passed to the callback of [eos_p2p_add_notify_peer_connection_established](p2p#eos_p2p_add_notify_peer_connection_established).

This struct is referenced by the following functions:

* [eos_p2p_add_notify_peer_connection_established](p2p#eos_p2p_add_notify_peer_connection_established)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user being notified.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the remote user this connection is with.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID of the connection.|
|connection_type|[EpicConnectionEstablishedType](p2p#epicconnectionestablishedtype)|Whether this is a new connection or a reconnection.|
|network_type|[EpicNetworkConnectionType](p2p#epicnetworkconnectiontype)|The kind of network path being used.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PConnectionInterruptedCallbackInfo

Passed to the callback of [eos_p2p_add_notify_peer_connection_interrupted](p2p#eos_p2p_add_notify_peer_connection_interrupted).

This struct is referenced by the following functions:

* [eos_p2p_add_notify_peer_connection_interrupted](p2p#eos_p2p_add_notify_peer_connection_interrupted)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user being notified.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the remote user this connection is with.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID of the connection.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PConnectionClosedCallbackInfo

Passed to the callback of [eos_p2p_add_notify_peer_connection_closed](p2p#eos_p2p_add_notify_peer_connection_closed).

This struct is referenced by the following functions:

* [eos_p2p_add_notify_peer_connection_closed](p2p#eos_p2p_add_notify_peer_connection_closed)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user being notified.|
|remote_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the remote user this connection was with.|
|socket_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The socket ID of the connection.|
|reason|[EpicConnectionClosedReason](p2p#epicconnectionclosedreason)|The reason the connection closed, if known.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PPacketQueueInfo

**Epic Online Services Struct:** [EOS_P2P_PacketQueueInfo](https://dev.epicgames.com/docs/api-ref/structs/eos-p-2-p-packet-queue-info)

Returned by [eos_p2p_get_packet_queue_info](p2p#eos_p2p_get_packet_queue_info). It's possible for a `current_size_bytes` value to be larger than its matching `max_size_bytes` if the maximum size changes, or if it was set to unlimited.

This struct is referenced by the following functions:

* [eos_p2p_get_packet_queue_info](p2p#eos_p2p_get_packet_queue_info)

<br>

|Member|Type|Description|
|----|----|----|
|incoming_packet_queue_max_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum size in bytes of the incoming packet queue.|
|incoming_packet_queue_current_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current size in bytes of the incoming packet queue.|
|incoming_packet_queue_current_packet_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current number of queued packets in the incoming packet queue.|
|outgoing_packet_queue_max_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum size in bytes of the outgoing packet queue.|
|outgoing_packet_queue_current_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current size in bytes of the outgoing packet queue.|
|outgoing_packet_queue_current_packet_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current number of queued packets in the outgoing packet queue.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PPortRange

Returned by [eos_p2p_get_port_range](p2p#eos_p2p_get_port_range).

This struct is referenced by the following functions:

* [eos_p2p_get_port_range](p2p#eos_p2p_get_port_range)

<br>

|Member|Type|Description|
|----|----|----|
|port|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The currently configured preferred port.|
|num_additional_ports_to_try|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of ports above `port` that will also be tried if `port` is unavailable.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicP2PIncomingPacketQueueFullCallbackInfo

Passed to the callback of [eos_p2p_add_notify_incoming_packet_queue_full](p2p#eos_p2p_add_notify_incoming_packet_queue_full).

This struct is referenced by the following functions:

* [eos_p2p_add_notify_incoming_packet_queue_full](p2p#eos_p2p_add_notify_incoming_packet_queue_full)

<br>

|Member|Type|Description|
|----|----|----|
|packet_queue_max_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum size in bytes the incoming packet queue is allowed to use.|
|packet_queue_current_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current size in bytes the incoming packet queue is using.|
|overflow_packet_local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is receiving the packet that would overflow the queue.|
|overflow_packet_channel|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel the overflowing packet is for.|
|overflow_packet_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size in bytes of the incoming packet (and related metadata) that would overflow the queue.|

<br>


---
