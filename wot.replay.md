This class aggregates all info about replay.

## Methods
#### getMainPlayerId():int
Returns ID of recording player

#### getPackets(clock:int):int
Returns all packets inside said clock:[wot.replay.packet](wot.replay.packet)[]

#### getPacketsIn(from:float, to:float):[wot.replay.packet](wot.replay.packet)[]
Returns all packets inside specified interval

#### getMap():string
Returns ident of replay map

#### getVehicles():Array
Returns informations about replay vehicles

#### getVehicle(vehicle_id:int):object
Returns informations about vehicle with specified id or null if doesn't exists

#### getPlayerPackets(player_id:int):[wot.replay.packet](wot.replay.packet)[]
Returns all packets, that are owned by specified player

## Variables
#### begin:object
Base info about replay

#### end:object
Replay result (may be null, if replay was incomplete)

#### raw:ArrayBuffer
Raw replay data

#### packets:[wot.replay.packet](wot.replay.packet)[]
All packets of replay ordred by their appearence

#### frames:[wot.replay.packet](wot.replay.packet)[][]
Packets indexed by seconds. Each array contains all packets that ocurred in index second.

#### maxClock:float
Clock of replay end

#### battleStart:float
Clock of battle start

#### mainPlayerName:string
Name of player that recorded this replay