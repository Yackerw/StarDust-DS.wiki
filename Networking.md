# Design paradigms
Host is always node 0 for clients. Clients do not technically have any knowledge of each other besides whether or not they're connected to the host. This means they can not directly send packets to each other, for example.

When allocating clients for the host to have, bear in mind the host themself technically occupy a client slot. So, for example, 4 clients means you can have the server plus 3 connected clients.

Networking is disabled by default in the build. To enable it, swap out the ARM9 makefile for the MakefileNetwork file, and uncomment #define STARDUST_NETWORK in sdsocket.h.

# Functions
InitializeNetworking() - argument 1 is the maximum number of clients that can connect. Argument 2 is the maximum number of "important" packets that can be remembered at once. If more are sent than can be held, the connection will be terminated. How many you need will depend on your game, just bear in mind RAM goes up exponentially as you increase both of these. Does a lot of boilerplate initialization and also initialized defaultNetInstance. Must be called even if you use your own NetworkInstance.

CreateNetworkInstance() - argument 1 is the maximum number of clients that can connect. Argument 2 is the maximum number of "important" packets that can be remembered at once. If more are sent than can be held, the connection will be terminated. Returns a NetworkInstance pointer. In most cases, you will probably find defaultNetInstance to be able to handle all you need and won't need this function.

RegisterPacketType() - argument 1 is a function pointer to the callback function for when you receive a packet of the new type. For this function pointer, it expects the following arguments:
argument 1 - pointer to the data
argument 2 - size of data received
argument 3 - client node that sent the data
argument 4 - the NetworkInstance the packet was received on
the second argument for RegisterPacketType itself is the NetworkInstance to register it on. Returns the identifier for the new packet type linked to the callback.

DestroyNetworkingInstance() - only argument is the NetworkInstance to destroy. Completely free()s it. Be sure to call StopNetworking on it before this if it's active!!

StopNetworking() - only argument is the NetworkInstance to stop. Disconnects it from any and all networking functionality.

StartNetworking() - argument 1 is whether or not to start as the host. Argument 2 is the string IP address to connect to if client. Argument 3 is the port to host on or the port of the host if you're the client. Argument 4 is the NetworkInstance to start the connection on.

UpdateNetworking() - argument 1 is the network instance to use. Argument 2 is the time since this function was last called. Typically you would call it once per frame and use delta time. This is automatically called for defaultNetInstance by the engine.

PacketSendAll() - argument 1 is the pointer to data to be sent. Argument 2 is the length of the data to be sent. Argument 3 is the packet identifier returned by RegisterPacketType. Argument 4 marks whether or not the packet is "important" -- "important" packets are ensured to be received and ensured to be received in the same order as they were sent relative to other "important" packets. Non-important packets can be dropped or received out of order. Important packets have higher overhead, and are not suitable to be used for every single packet. Use discretion when deciding which type to use. Argument 5 is the NetworkInstance to send from. Sends to all clients if host, if client simply sends to the host.

PacketSend() - argument 1 is the pointer to data to be sent. Argument 2 is the length of the data to be sent. Argument 3 is the packet identifier returned by RegisterPacketType. Argument 4 marks whether or not the packet is "important" -- "important" packets are ensured to be received and ensured to be received in the same order as they were sent relative to other "important" packets. Non-important packets can be dropped or received out of order. Important packets have higher overhead, and are not suitable to be used for every single packet. Use discretion when deciding which type to use. Argument 5 is the client node to send to. If node is not 0 as client, no packet will be sent to host. Argument 5 is the NetworkInstance to send from.

CloseConn() - closes the connection to a client, or to the host. Argument 1 is the node to disconnect, argument 2 is the reason (this is mostly up to user input for you to define custom disconnection reasons--only 0 is used by the built in networking functions), argument 3 is the NetworkInstance to use.

SyncObjectPacketSend() - sends a packet to be associated with a networked object. Argument 1 is the object. Argument 2 is the data to send. Argument 3 is the length of the data. Argument 4 is the "type" of the packet--this is just used to help you differentiate between what data is being parsed when receiving it. Argument 5 is whether or not the packet is "important"--see PacketSendAll or PacketSend.


# Global values
defaultNetInstance - this is the default networking instance used by the engine. You are free to create others, but object related networking functions will expect to use this one, so it's recommended to use this one.

# Structs

## NetworkInstance
For the most part, you don't need to worry about this struct. You mostly just pass it into networking functions, with a few exceptions:

int maxClients - indicates how many clients it can hold. DO NOT WRITE TO THIS

bool host - indicates whether or not you're the host of the session

bool* clientsUsed - indicates which client slots are connected to.

int clientNode - indicates which node you are as a client. Set to -1 if you are host.

bool active - indicates whether or not this instance is active and functional at all. If set to false, assume it's in single player mode.

void (*gameLayerJoinSend)(int, NetworkInstance*) - function pointer that's executed when a client connects to the host, from the hosts perspective. Argument 1 is the node of the client that connected, argument 2 is the NetworkInstance the connection occurred on.

void (*gameLayerJoinReceive)(NetworkInstance*) - function pointer that's executed when a client connects to the host, from the connecting clients perspective. Argument 1 is the NetworkInstance connected on.

void (*gameLayerJoinOthers)(int, NetworkInstance*) - function pointer that's executed when a client connects to the host, from the clients not involved in the connection transaction perspective. Argument 1 is the node connected, argument 2 is the NetworkInstance it occurred on.

void (*gameLayerDisconnect)(int, int, NetworkInstance*) - argument 1 is the node disconnected, argument 2 is the reason, argument 3 is the NetworkInstance it occurred on. Occurs for server and all clients.