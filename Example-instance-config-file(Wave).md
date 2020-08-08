<pre>
general:
  instanceName: test
  visitsperhour: 2
  grouplives: 1
  playerOwnInventory: true
  instancesType: Waves
  groupsize: 1
  groupminsize: 1
commands:
  start:
    '0': 'give %player% diamond_axe 1'
  win:
    '0': 'give %player% iron_shovel 2'
  lose:
    '0': 'give %player% diamond_shovel 3'
task:
  '0':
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
  '1':
    cooldown: 5.0
    type: CreatureWave
    autostart: true
    monster:
      '0':
        name: zombie
        amount: 2
        spawnpointid: 1
  '2':
    cooldown: 5.0
    type: Event
    autostart: true
    eventtype: ChangePlayerSpawn
    spawnid: 1
  '3':
    cooldown: 5.0
    type: Event
    autostart: true
    eventtype: SendMessage
    text: 'lululululu'
    actionbar: true
  '4':
    cooldown: 5.0
    type: Event
    autostart: true
    eventtype: ExecuteCommand
    playercommand: true
    command: 'give %player% dirt 1'
  '5':
    cooldown: 15.0
    type: CreatureWave
    autostart: true
    monster:
      '0':
        name: zombie
        amount: 2
        spawnpointid: 1
repetitive:
  '0':
    type: SpawnCreature
    timer: 10.0
    monster: zombie
    amount: 1
    spawnpointid: 0
  '1':
    type: SendMassage
    timer: 60.0
    text: 'lululululu'
    actionbar: true
  '2':
    type: ExecuteCommand
    timer: 60.0
    playercommand: true
    command: 'give %player% dirt 1'
trigger:
  '0':
    type: OnCreatureDeath
    singleuse: false
    #if costum name else  ''
    creaturename: ''
    creaturetype: 'Zombie'
    #subregionid in instance or main if general region yml
    regionid: main
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '1':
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
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '3':
    type: OnRegionLeave
    singleuse: false
    regionid: 0
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '4':
    type: OnBlockClick
    singleuse: false
    posid: 0
    rightclick: true
    material: Stone
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '5':
    type: OnClickWithItem
    singleuse: false
    posid: 1
    rightclick: true
    customitem: true
    airclick: true
    #if custom the first lore line will check
    lore1: 'wululu'
    material: Stone
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '6':
    type: OnLeverChange
    singleuse: false
    powered: true
    posid: 2
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '7':
    type: OnPressurePlateActivate
    singleuse: false
    posid: 3
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '8':
    type: OnButtonClick
    singleuse: false
    posid: 4
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
  '9':
    type: OnChat
    singleuse: false
    regionid: main
    text: 'schnitzel'
    effect: 
	presetid: 0
        timer: 1
        #if no pos -1
	posid: 0
</pre>