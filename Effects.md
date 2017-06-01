* **00xy** Arpreggio
* **01xx** Portamento up
* **02xx** Portamento down
* **03xx** Portamento to note
* **04xy** Vibrato
* **08xy** Stereo pan
    * _x_ = left, _y_ = right
* **0Bxx** Pattern loop (works only on last pattern)
* **0Dxx** Pattern break
* **0Fxx** Playback speed
* **10xx** Delay note _xx_ frames
* **20xy** Noise mode (overrides instrument noise envelope)
    * _x_ = Noise feedback, _y_ = Chn3 pitch
* **FFxx** Chip register write
    