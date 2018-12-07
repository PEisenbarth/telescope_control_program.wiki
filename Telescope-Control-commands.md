<br>
This page displays the main commands for using the telescopes with the terminal

* [General](#general)
* [Moving ](#moving)
* [Tracking](#tracking)

***
# General

<pre>
show_telescopes()
    
>>> [&lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb2f7d0>,
     &lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb400d0>, ...]

</pre>
Shows all available telescopes.
<br><br>
##
<pre>
choose_telescopes(telescopes)
>>> <em>telescopename</em> is now active
    ...
</pre>

Choose the telescopes you want to use by passing a string (name of telescope) or a list (list of telescope names).
By passing no parameter, all telescopes get chosen.
<br><br>
#
<pre>
active_telescopes()
    
>>> [&lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb2f7d0>,
     &lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb400d0>, ...]
</pre>

Shows all chosen telescopes.
<br><br>
#

    halt_telescopes()

Halts the current movement of the telesocpes.
<br><br>
#

    clear_halt()

Clears the telescope halt
<br><br>
#

    clear_fault(rollover)

If there's a fault in the control program you can clear it by calling this function and passing a list of the rollover counter for each telescopes.
<br><br>


***
# Moving

    move(az,el)

Moves the telescopes to a given position and stays there. Therefore are different parameters possible:

* #### Ephem Body
  az: string, format 'coord.system, coord1, coord2' which gets converted to an object off class 'ephem.Body'
  * Body types <br>
    'azel', 'radec', 'gal'<br><br>
  **e.g.** `move('gal, 110:30:00, 0')`


* #### Azimuth, Elevation
  az, el: float <br><br>
  **e.g.** `move(350.5, 45.0)`

* #### Right Ascension, Elevation
  az: string with format 'HH:MM:SS'<br>
  el: string with format 'deg:min:sec' or float (decimal degrees)<br><br>
  **e.g.** `move('10:36:20', '40:10:00')`

* #### Target
  az: string (name of the target)<br>
  el: None<br><br>
  **e.g.** `move('Sun')`

#
     home()

Moves telescopes to home position (azimuth:18˚, elevation:90˚)

#
    
    safety()

Moves telescopes into safety position (Elevation 90˚ at their current azimuth)

# Tracking

    track(target, duration=2, GoOff=None, startTime=None, mode=None)

* #### target
  * str: targetname
  * str: [Ephem Body](#ephem-body)

* #### duration
  Duration of the observation in minutes

* #### GoOff
  list: [az_arm_length, el_arm_length]<br>
  Do a cross over the target. 

* #### startTime
  str: Time at which the telescopes start the observation (format: 'HH:MM:SS' or 'YYYY_MM_DD HH:MM:SS')

* #### mode
  object of class '*ObservationMode*'

#

    mode = mapping(mode, az_frame, el_frame, *args, **kwargs)

* #### mode
  Name of the [observation mode](#observation-modes)

* #### az_frame, el_frame
  size of the frame in degrees

* args, kwargs
  parameters for the corresponding [observation mode](#observation-modes)

### Observation Modes
