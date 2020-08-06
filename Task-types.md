### Task type for instance type Wave <br/>

**Implementation**:
<pre>
task:
  '0':
    cooldown: 0.0
    type: 
  '1':
    cooldown: 0.0
    type: 
</pre>
**CreatureWave**: Spawn Creature on specific spawnpoints <br/>
<pre>
    cooldown: 0.0
    type: CreatureWave
    autostart: true
    monster:
      '0':
        name: zombie
        amount: 1
        spawnpointid: 0
      '1':
        name: zombie
        amount: 2
        spawnpointid: 1
</pre>
**Event**:<br/>
ChangePlayerSpawn:
<pre>
    cooldown: 5.0
    type: Event
    autostart: true
    eventtype: ChangePlayerSpawn
    spawnid: 1
</pre>
SendMessage:
<pre>
    cooldown: 5.0
    type: Event
    autostart: true
    eventtype: SendMessage
    text: 'lululululu'
    actionbar: true
</pre>
ExecuteCommand:
<pre>
    cooldown: 5.0
    type: Event
    autostart: true
    eventtype: ExecuteCommand
    playercommand: true
    command: 'give %player% dirt 1'
</pre>
<br/>