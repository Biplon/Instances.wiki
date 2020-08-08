Can add to all instance types.<br/>
Timer in sec.<br/>

### Implementation:
<pre>
repetitive:
  '0':
    type:
  '1':
    type: 
</pre>
### SpawnCreature:<br/>
    type: SpawnCreature
    timer: 10.0
    monster: zombie
    amount: 1
    spawnpointid: 0
### SendMassage(all player in instance group):<br/>
    type: SendMassage
    timer: 60.0
    actionbar: true
    text: 'lululululu'
### ExecuteCommand(all player in instance group):<br/>
    type: ExecuteCommand
    timer: 60.0
    playercommand: true #false send console command
    command: 'give %player% dirt 1'
