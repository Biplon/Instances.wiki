Can add to all instance types.
subregionid in instance.yml or main if general instance region 
posid define in the instance.yml
### Implementation:
<pre>
trigger:
  '0':
    type: 
  '1':
    type: 
</pre>
### OnCreatureDeath:<br/>
    type: OnCreatureDeath
    singleuse: false
    #if costum name else  ''
    creaturename: ''
    creaturetype: 'Zombie'
    regionid: main
    effect: 
	presetid: 0 
### OnPlayerDeath:<br/>
    type: OnPlayerDeath
    singleuse: false
    regionid: main
    effect: 
	presetid: 0
### OnRegionEnter:<br/>
    type: OnRegionEnter
    singleuse: false
    regionid: 0
    effect: 
	presetid: 0
### OnRegionLeave:<br/>
    type: OnRegionLeave
    singleuse: false
    regionid: 0
### OnBlockClick:<br/>
    type: OnBlockClick
    singleuse: false
    posid: 0
    rightclick: true
    material: Stone
    effect: 
	presetid: 0
### OnClickWithItem:<br/>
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
### OnLeverChange:<br/>
    type: OnLeverChange
    singleuse: false
    powered: true
    posid: 2
    effect: 
	presetid: 0
### OnPressurePlateActivate:<br/>
    type: OnPressurePlateActivate
    singleuse: false
    posid: 3
    effect: 
	presetid: 0
### OnButtonClick:<br/>
    type: OnButtonClick
    singleuse: false
    posid: 4
    effect: 
	presetid: 0
### OnChat:<br/>
    type: OnChat
    singleuse: false
    regionid: main
    text: 'schnitzel'
    effect: 
	presetid: 0
