<br>
This page displays the main commands for using the telescopes with the terminal

***
### General

<pre>
show_telescopes()
    
>>> [&lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb2f7d0>,
     &lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb400d0>, ...]

</pre>
Shows all available telescopes

<pre>
choose_telescopes(telescopes)
>>> <em>telescopename</em> is now active
    ...
</pre>

Choose the telescopes you want to use by passing a string (name of telescope) or a list (list of telescope names)

<pre>
active_telescopes()
    
>>> [&lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb2f7d0>,
     &lt;katpoint.Antenna '<em>telescopename</em>' diam=0.0m at 0x7f465cb400d0>, ...]
</pre>

