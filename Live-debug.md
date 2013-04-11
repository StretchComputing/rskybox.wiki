## Stream Entity
* created for each live debug session.
* used during debug session and afterwards as a historical record.
* attributes: createdDate, memberId, endUserId, status (init | open | closed)

## Packet Entity
* No Packet Entity. Packet only stored in memcache.

## Use Case
1. Member creates stream. Specifies endUser via email@address
2. rSkybox creates Stream entity.
3. endUser activates live debug. Get Stream API called to get streamId
4. rSkybox agent accumulates logs for five seconds. Logs concatenated, delimited and compressed and placed into a packet.
5. rSkybox agent calls Create Packet API to send packet to server.
6. rSkybox keeps sequential packet count in memcache with streamId as the key. Packet stored in memcache using streamId<sequential_count> as the key.
7. member's rSkybox client polls every seven seconds via Get Packet List API.
8. rSkybox returns all pending packets and then deletes them from memcache. Stream status is also returned since stream may terminate at any time. Packet count is decremented as appropriate.
9. member's rSkybox client decompresses the packets, deserializes them and displays them.

### Alternate Flows
* if packet count on server exceeds 60, rSkybox auto terminates the stream.
* if packet count constant for X minutes, rSkybox auto terminates the stream via CRON job
