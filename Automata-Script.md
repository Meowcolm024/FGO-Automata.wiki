## Usage

1. Use REPL: `python REPL.py`

2. Execute Script: `python [filename]`

## REPL interface

After executing,you shall see it in Terminal like this:

``` bash
FGO-Automata REPL
*> 
```

## Commands

### Helpers 

#### Get help: 

``` bash
# simply type `help`
*> help
```

Output: 

<details>
    ``` bash


    Commands:
    
        help                -- show help
        show                -- show info
    
    Settings:
    
        sft=(,)             -- set shifts [eg: sft=(248,0)]
        ckp=""              -- set checkpoint [eg: ckp="assets/Qp4.png"]
        spt=""              -- set support [eg: spt="assets/eg-sp1.png"]
    
    Actions:
    
        start               -- start battle
        finish              -- finish battle
        s[1-9]              -- servant skill [eg: s1]
        s[1-9]t[1-3]        -- seravnt skill w/ target [eg: s5t3]
        m[1-3]              -- master skill [eg: m1]
        m[1-3]t[1-3]        -- master skill w/ target [eg: m2t1]
        m3o[1-3]t[1-3]      -- Order Change [eg: m3o1t2]
        c[1-8]+             -- select cards [eg: c1] [eg: c723] 
    
    ```

</details>

#### Show info:

``` python
# show info of current settings
*> show
Checkpoint: 
Support: 
Shift: (0, 0)
```

### Settings

#### Shifts

Set the shifts for script (as it is initialized with (0,0))

``` python
# the command
sft=(x,y)
# equals to
.reset_shifts((x, y))
```

Usage:

``` bash
# for example, if you would like to reset shifts to (248,0), just input this:
*> sft=(248,0)
Reset shifts to ['248', '0']
```

#### Checkpoint

Set the checkpoint of the script (as it is initialized with ""(without a checkpoint))

``` python
# the command
ckp=""
# equals to
.reset_checkpoint("")
```

Usage:

``` bash
# when resetting to `assets/Qp4.png`
*> ckp="assets/Qp4.png"
Reset checkpoint to assets/Qp4.png
```

#### Support

Setting support is the same:

``` bash
*> spt="assets/eg-sp1.png"
Reset support to assets/eg-sp1.png
```

### Battle Actions

#### Servant skills

There are 2 types of commands:

``` python
s[1-9] 			# equals to select_servant_skill(<id of the skill>)
s[1-9]t[1-3] 	# equals to select_servant_skill(<id of the skill>, <id of the target servant>)
```

Examples:

``` bash
*> s1		# skill 1
*> s5t1		# skill 5 with target 1
```

#### Master skills

There are 3 types of commands:

``` python
m[1-3]				# select_master_skill(<id of the skill>)
m[1-3]t[1-3]		# elect_master_skill(<id of the skill>, <id of the target servant>)
m3o[1-3]t[1-3]		# select_master_skill(3, <id of the first servant>, <id of the second servant>) (as Order change is always the third skill)
```

Examples:

``` bash
*> m1		# master skill 1
*> m2t3		# master skill 2 with target 3
*> m3o1t3	# Order Change servant 1 (on the left) for servant 3 (on the right)
```

#### Select Cards

Select at least **ONE** order card

``` python
c[1-8]+		# select_cards(<list of the desired cards(in order)>)
```

Examples:

``` bash
*> c1		# card 1
*> c82		# card 8 (NP card) -> card 1 
*> c654		# card 6 (NP card) -> card 5 -> card 4
```

