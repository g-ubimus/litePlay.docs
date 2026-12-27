# Sampling
You can also load local files with the **ADD SAMPLE** button on [litePlay.js'
editor](https://g-ubimus.github.io/litePlay.js/). Now the same file can be
played by writting:

```javascript
pianoc2.play()
```

!!! note
    The automatic naming replaces every non-letter or digit character before
    the first dot with `_`. So `my-file.wav` becomes `my_file`. The generated
    name should also appears in the console.

We can rename it however we want by assigning it to another variable:

```javascript
let s = pianoc2
```

`play()` parameters work as expected:

```javascript
s.play(highPitch)
```

or, 

```javascript
s.play([highPitch, loud, soon, longDur])
```

## Changing playback speed
To change playback speed, we can do:
```javascript
a.speed(10)
a.play()
```

Values above 1 will play it faster, while values below 1 will play it slowly. 
Combining it with other methods we can create interesting textures:

```javascript
for (let i = 0; i < 1000; i++) {
  a.speed(.1)
  a.instr.ampEnvelope(2,0,0,1)
  a.play([hiPitch, loud, i*.1])  
}
```

## Looping samples
We can loop a sound sample in defined boundaries in seconds:
```javascript
a.loop(1,2)
a.play()
```

## Loading samples directly on code
Create a simple with:

```javascript
sample.create(what, fo, bpm)
```

!!! note 
    `sample.create(what, fo, bpm)` creates a sample object and optionally
    loads `what`. `fo` is the reference pitch of the file (default 60) and `bpm` is
    the tempo the file was recorded at (0 means no tempo sync). `sample.load(url,
    fo, bpm)` loads a file into an existing sample, and `sample.instrument()`
    returns its `Sampler`:

```javascript
let s = sample.create();
s.load("assets/audio/pianoc2.wav", 60, 120);
s.instrument().reverb(.4);
silently(500).then(() => s.play());
```

!!! note
    You need to wait for it before playing; `silently(ms)` is a convenient
    timer.


When `bpm` is greater than 0, `Sampler.play()` follows the current litePlay BPM
(`setBpm()`); this keeps loops and recorded samples in time. 

A sample object can be passed directly as the instrument of an event or a
sequencer track:

```javascript
play([C4, 1, 0, 2, s]);
sequencer.add(s, [C4, O, E4, O], .8, .5);
```
