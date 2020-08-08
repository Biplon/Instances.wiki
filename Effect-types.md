Can add to all instance types.<br/>
hasPos if the effect should start at a certain position<br/>
allPlayer if effect for single player or complete group(only if hasPos false)<br/>
### List:
    SpawnCreature
    SchematicPaste
    SchematicRemove
    ChangeBlock
    SetBlock
    TeleportPlayer
    SendMessage
    PlayerSound
    PlayerParticle
    GivePlayerPotionEffect
    KillPlayer
    GivePlayerItem
    ConsoleCommand
    CreateExplosion
### Implementation:
<pre>
trigger:
  '0':
    type: OnPlayerDeath
    singleuse: false
    regionid: main
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '2':
    type: OnRegionEnter
    singleuse: false
    regionid: 0
    effect: 
	presetid: 1
        timer: 5
        #if no pos -1
	posid: -1
</pre>
### Create: