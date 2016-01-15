Simplifies playing replay by hiding packets behind simple events

## Events
This class uses [wot.player.event](wot.player.event) class to represent events. Use attach(function) to add handler, remove(function) to remove handler
#### onPacket(packet:[wot.replay.packet](wot.replay.packet))
#### onPlayerPosition(player_id:int, [X,Y,Z])
#### onPlayerRotation(player_id:int, [X,Y,Z])
#### onPlayerHealth(player_id:int, health:int)
#### onPlayerTurretRotation(player_id:int, angle:float)
#### onPlayerGunRotation(player_id:int, angle:float)
#### onPlayerSpotted(player_id:int)
#### onPlayerUnspotted(player_id:int)
#### onPlayerDamaged(player_id:int, damager_id:int, result_health:int)

## Variables

#### clock:float
#### lastClock:float
#### state:ENUM('stopped', 'playing')

## Methods

#### setReplay(replay:wot.replay):void

#### seek(clock:float):void

#### tick(clock:float):void

