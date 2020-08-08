Can add to all instance types.
subregionid in instance.yml or main if general instance region 
posid define in the instance.yml
### List:
    OnCreatureDeath
    OnPlayerDeath
    OnRegionEnter
    OnRegionLeave
    OnChat
    OnBlockClick
    OnClickWithItem
    OnLeverChange
    OnPressurePlateActivate
    OnButtonClick
### Implementation:
<pre>
trigger:
  '0':
    type: 
  '1':
    type: 
</pre>
### OnCreatureDeath:<br/>
<pre>
    type: OnCreatureDeath
    singleuse: false
    #if costum name else  ''
    creaturename: ''
    creaturetype: 'Zombie'
    regionid: main
    effect: 
	presetid: 0 
</pre>
### OnPlayerDeath:<br/>
<pre>
    type: OnPlayerDeath
    singleuse: false
    regionid: main
    effect: 
	presetid: 0
</pre>
### OnRegionEnter:<br/>
<pre>
    type: OnRegionEnter
    singleuse: false
    regionid: 0
    effect: 
	presetid: 0
</pre>
### OnRegionLeave:<br/>
<pre>
    type: OnRegionLeave
    singleuse: false
    regionid: 0
</pre>
### OnBlockClick:<br/>
<pre>
    type: OnBlockClick
    singleuse: false
    posid: 0
    rightclick: true
    material: Stone
    effect: 
	presetid: 0
</pre>
### OnClickWithItem:<br/>
<pre>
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
</pre>
### OnLeverChange:<br/>
<pre>
    type: OnLeverChange
    singleuse: false
    powered: true
    posid: 2
    effect: 
	presetid: 0
</pre>
### OnPressurePlateActivate:<br/>
<pre>
    type: OnPressurePlateActivate
    singleuse: false
    posid: 3
    effect: 
	presetid: 0
</pre>
### OnButtonClick:<br/>
<pre>
    type: OnButtonClick
    singleuse: false
    posid: 4
    effect: 
	presetid: 0
</pre>
### OnChat:<br/>
<pre>
    type: OnChat
    singleuse: false
    regionid: main
    text: 'schnitzel'
    effect: 
	presetid: 0
</pre>