# mididings community Wiki
## This fork vs the original

The original mididings was created by Dominic Sacré and last maintained
in 2015. It remains available at [dsacre/mididings](https://github.com/dsacre/mididings)
for historical reference, but is no longer actively developed.

**If you are starting a new project or looking for a working installation,
please use the community fork: [mididings/mididings](https://github.com/mididings/mididings)**

The community fork provides:

- Full Python 3 support (tested and maintained)
- Modern build system using Meson and `pyproject.toml`
- Replacement of the unmaintained `pyliblo` with `pyliblo3`
- Unified bug fixes gathered from various forks over the years
- Up-to-date documentation built with Sphinx and the Furo theme
- Active community on [Discourse](https://mididings.discourse.group)

The API remains fully compatible and existing patches and scripts written for the original mididings will continue to work.

---

# Please feel free to add links to the lists below
* [Installation](https://github.com/mididings/mididings/wiki/Installing-mididings-(Community-Version))
* [Documentation](https://mididings.github.io/mididings/)

## 🆕 Web Application (Backend / Frontend) 
* [stagedings](https://github.com/mididings/stagedings) 
  * stagedings is a Web Application (frontend+backend) that allow navigation in scenes and subscenes in mididings powered by FastAPI.
  * You should use this application rather than the ***livedings*** user interface.

## Scripts and snippets

* [included mididings examples](https://github.com/mididings/mididings/blob/master/doc/examples)
* [mididings_jack_transport.py](http://leyoy.free.fr/mididings_jack_transport.py.txt)
* [mididings-midi-osc.py](https://pastebin.com/T1RdAaBW) - Korg nanoKONTROL2 to Non Mixer ([about](https://forum.level1techs.com/t/kde-neon-linux-daw-setup/113258))
* [Novation Launchkey to Qtractor](http://www.rncbc.org/drupal/node/1787)
* [Novation Launchpad S](https://github.com/m4773rcl0ud/launchpaddings)
* [seq24 Launchpad mapper](https://github.com/Excds/seq24-launchpad-mapper)
* [Yamaha One Touch chord alike](https://linuxmusicians.com/viewtopic.php?t=14877)
* [Scene switch callback support](https://gist.github.com/MaurizioB/260d831fb5ebcc666130368e027c1529)
* [Mididings Arpeggiator](https://github.com/webpolis/mididings-arpeggiator) (doesn't work with stable 20120419)

## Larger setups
* https://github.com/orlammd/Sebkha-Chott_Setup
* https://github.com/stefets/mdg
  * A mididings script generator with extensions for mpg123, Philips Hue, Spotify, Requests, VLC Player.

## Videos

* [Tobi Wulff: Control All Your Programs with MIDI Controllers](https://www.youtube.com/watch?v=p2CsRZoatc8) @ Kiwi PyCon 2014

## A Discourse portal is under construction, use this portal instead the Google Group mailing list
* [Discourse](https://mididings.discourse.group)

## Google groups (Not recommended for new posts)
* [Mailing List](https://groups.google.com/g/mididings)
* Use this group for historical reference, do new post on Discourse
