<br>
This page displays the main commands for using the telescopes with the terminal

* [General](#general)
* [Moving ](#moving)
* [Tracking](#tracking)
* [Observation Modes](#observation-modes)
* [Data Acquisition](#data-acquisition)
* [Quit](#quit)

---
# General

<pre>
In [1]: show_telescopes()
    
[&lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb2f7d0>,
 &lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb400d0>, ...]

</pre>
Returns all available telescopes.

##
<pre>
In [1]: choose_telescopes(telescopes)

<em>telescopename</em> is now active
    ...
</pre>

Choose the telescopes you want to use by passing a string (name of telescope) or a list (list of telescope names).
By passing no parameter, all telescopes get chosen.

#
<pre>
In [1]: active_telescopes()
    
[&lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb2f7d0>,
 &lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb400d0>, ...]
</pre>

Returns all chosen telescopes.

#

    In [1]: position()
    
    [[Timestamp(1544190552.899899), 18.000800000000027, 90.1244062419911],
    [Timestamp(1544190552.899947), 18.000099999999975, 90.11435580228853]]

Returns the current position of all telescopes

#
    halt_telescopes()

Halts the current movement of the telesocpes.

#

    clear_halt()

Clears the telescope halt

#

    clear_fault(rollover)

If there's a fault in the control program you can clear it by calling this function and passing a list of the rollover counter for each telescopes.



    window()

Shows a gui with the telescopes' position and the PLC status

---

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

---

# Tracking

Main function to do observations. Starts a new track for a given time. If there is already an observation running, the track gets put into a queue. When all observations are done, the telescopes move back into home position.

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

* #### kwargs
  parameters for the corresponding [observation mode](#observation-modes)

#

    current_track()

returns the current track and its parameters, if available

#

    pending_tracks()

returns the queued tracks and its parameters, if available

#

    stop_track()

stops the current track and waits until `continue_track()` gets called. Then the next track gets started

#

    stop_all_tracks()

stops current track, deletes all tracks in the queue and moves telescopes back to home position

#

    delete_track(num)

deletes the track on position *'num'* in the queue

---

## Observation Modes
* ### Raster
  Moves telescopes through a raster
  * rasterLines <br>
    int: number if lines
  * firstAz <br>
    bool: move first in azimuth or elevation <br>
    example for a raster with rasterLines=3.<br>
       <pre>&nbsp;True:   1 2 3       False   1 6 7
             6 5 4               2 5 8
             7 8 9               3 4 9</pre>
  * observationDuration <br>
    duration of the raster (should be the same as the duration of the track)

* ### Lissajous
  moves telescopes along a lissajous curve
  * omegaAz = 3, omegaEl = 2: <br> 
    int or float: circuit frequency of azimuth/elevation

  * phiAz = 0 ,phiEl = 0:<br> float
    Phase shift in azimuth

* ### Pong
  Moves telescopes along a pong figure
  * startAz = 0, startEl = 0:<br>
  float: The start position in azimuth/elevation off the target
  
  * startAngle:<br> 
    float: The start angle. It is zero in positive azimuth direction. The angle is counted positive counter clockwise.

  * velocity = 1:<br>
    float: The velocity of the track. Azimuth and elevation velocity is the cosine and sine of this value.

* ### Lines
  Moves telescopes along a line of given points
  * linepoints <br>
    list: a list which contains lists with azel points off the target. <br>(format: [[az1, el1], [az2, el2], ...])

* ### Examples <br>
  <pre>
  mode = mapping('Pong', 15, 15)
  mode = mapping('Lissajous', 20, 20, omegaAz = 4, omegaEl = 3)
  mode = mapping('Lines', linepoints=[[0, 0],[-5, 10], [0, 20], [5, 10], [0, 0]])
  </pre>

---

# Data Acquisition

     start_daq(name)

Saves the position of the telescopes to a hdf file periodically to the group called *'name'*. If no name is passed, the name of the group will be 'HH:MM:SS_positions'. The time is the start time.

There will be one hdf file for each day with the name 'positions_YYYY_MM_DD.h5'. 


    stop_daq()

stops the current data acquisition.

---

# Quit

It is recommended to quit the control program by using one of the following commands:
* `quit_tel()`
* `quit()`
* `exit()`

They all do the same: Move telescopes into home position, close the modbus connection and exit the python/ipython client

