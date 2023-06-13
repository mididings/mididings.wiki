Welcome to the mididings wiki!

Please feel free to add links to the lists below.

* [Documentation](https://mididings.github.io/mididings/)

## Build procedures
### Useful for new users or users who want to upgrade their obsolete version
* [A 5 steps procedure to build **mididings** with the latest libs](https://github.com/stefets/live-config/wiki)
  * Feel free to contact the maintainer (stefets) for any improvements to its procedure

## Scripts and snippets

* [included mididings examples](https://github.com/mididings/mididings/blob/master/doc/examples)
* [mididings_jack_transport.py](http://leyoy.free.fr/mididings_jack_transport.py.txt)
* [mididings-midi-osc.py](https://pastebin.com/T1RdAaBW) - Korg nanoKONTROL2 to Non Mixer ([about](https://forum.level1techs.com/t/kde-neon-linux-daw-setup/113258))
* [Novation Launchkey to Qtractor](http://www.rncbc.org/drupal/node/1787)
* [Novation Launchpad S](https://github.com/m4773rcl0ud/launchpaddings)
* [seq24 Launchpad mapper](https://github.com/Excds/seq24-launchpad-mapper)
* [Yamaha One Touch chord alike](https://linuxmusicians.com/viewtopic.php?t=14877)
* [Scene switch callback support](https://gist.github.com/MaurizioB/260d831fb5ebcc666130368e027c1529)
* [midi2osc](https://github.com/jean-emmanuel/midi2osc)
* [ALSA MIDI for python-pyo](https://github.com/jean-emmanuel/midivirtualdevice)
* [Mididings Arpeggiator](https://github.com/webpolis/mididings-arpeggiator) (doesn't work with stable 20120419)

## Larger setups

* https://github.com/stefets/live-config 
  * A modular mididings script builder with plugins for mpg123, Philips Hue, Spotify, Requests, VLC Player
    * Feel free to contact the maintainer (stefets) to add your plugins (callable object) in its solution
* https://github.com/orlammd/Sebkha-Chott_Setup
* https://github.com/orlammd/PlagiatSetup
* https://github.com/noedigcode/mididings

## Web interface

* [FlaskDings](https://github.com/stefets/flaskdings) 
  * A modern HTML5 frontend for MIDIDINGS powered by Flask and Flask-SocketIO. It communicate with mididings via OSC protocol. Multiple client browser can connect to the service and they are all refresh in real time using websockets. 
  * On the other hand, it can be use as a standard REST API. The GET methods are a facade to a corresponding OSC call.
* [node-red-flow-mididings](https://github.com/stefets/node-red-flow-mididings) 
  * A limited clone of FlaskDings powered by Node Red using the OSC Node. Note that [FlaskDings](https://github.com/stefets/flaskdings) is the recommended interface. This flow is suitable non programmer users or users who wants to creates their own mididings frontend.

## Videos

* [Tobi Wulff: Control All Your Programs with MIDI Controllers](https://www.youtube.com/watch?v=p2CsRZoatc8) @ Kiwi PyCon 2014



## Google groups

* [Mailing List](https://groups.google.com/g/mididings)