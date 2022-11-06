**Figure 1**

_Sheet music written by Johann Sebastian Bach._

![](https://andrewlawrenceking.files.wordpress.com/2020/06/anna-magdalena-bach-minuet.png)

_Note._ _Menuet_ c. 1725, from _Vrai mouvement – Introduction to French Baroque dance-music_, 2020, Andrew Lawrence-King (https://andrewlawrenceking.com/2020/06/02/vraie-mouvement-introduction-to-french-baroque-dance-music/)
 





## Music as Sound
[Sound](http://www.cs.toronto.edu/~gpenn/csc401/soundASR.pdf) – specifically music – is created by [vibration](https://www.collinsdictionary.com/dictionary/english/vibration) from a string, a drum face, a chime, or even a reed. This vibration causes the surrounding air to move, making a [wave](https://www.physicsclassroom.com/class/waves/Lesson-1/What-is-a-Wave) that travels to the ear. The [frequency](https://www.qrg.northwestern.edu/projects/vss/docs/communications/1-what-is-frequency.html) of the wave as it contacts the eardrum determines the perception of [pitch](https://hellomusictheory.com/learn/pitch/). (Reitman, 2021) Strings are a good example to use for the nature of vibration and pitch – which result from variability in length, thickness, and tension. The up and down motion – or oscillation – of the strings is measured in cycles per second (cps) or Hertz (Hz). The vibration of a string immobilized only at its ends is its [fundamental frequency](https://www.teachmeaudio.com/recording/sound-reproduction/fundamental-harmonic-frequencies). This is the “lowest” sound to emanate from the string. If the string is held still at its midpoint and plucked again, the frequency is doubled while the [wavelength](https://scied.ucar.edu/learning-zone/atmosphere/wavelength) is halved. The sound produced is a higher pitch and the difference between the two pitches is an [octave](https://hellomusictheory.com/learn/octaves/). (Matsumoto, 2020)

**Figure 2**

_The difference in harmonics and pitch shown by the change in frequency and wavelength._

![](https://i.stack.imgur.com/pA0iS.jpg)

_Note._ From _Building-an-electronic-guitar-digital-sound-synthesizer-using-a-programmable-SoC_, 2014, Embedded staff (http://www.embedded.com/design/real-world-applications/4428811/2/Building-an-electronic-guitar-digital-sound-synthesizer-using-a-programmable-SoC)


## What is a scale?
Western [musical scales](https://www.earmaster.com/wiki/music-memos/what-are-scales-in-music.html) have two important characteristics: 
* They begin and end with two pitches that are an octave apart – the frequency of the first [note](https://www.simplifyingtheory.com/music-note/) is half that of the last note.
* The entire octave is equally divided into twelve steps.

The mathematics of the scales is calculated as follows:
Let P<sub>0</sub> be the frequency of the first note in a scale. Each half-step movement to the next note requires a fixed ratio increase (represented by _r_ as a decimal percentage).

The second note in the frequency is represented as: 
P<sub>1</sub> = P<sub>0</sub>(1+_r_).

Proceeding to the next note - a half-step up - the previous value is multiplied by the same multiplier:
 
P<sub>2</sub> = P<sub>1</sub>(1+_r_) = P<sub>0</sub>(1+_r_)(1+_r_) = P<sub>0</sub>(1+_r_)<sup>2</sup>

Subsequent note changes follow an exponential growth pattern:

P<sub>3</sub> = P<sub>0</sub>(1+_r_)<sup>3</sup>

P<sub>4</sub> = P<sub>0</sub>(1+_r_)<sup>4</sup>

12 half-steps - or [semitones](https://hellomusictheory.com/learn/semitones-tones/) (Vox-Pop, 2021) - on a musical scale constitute an octave and double the frequency:

P<sub>12</sub> = P<sub>0</sub>(1+_r_)<sup>12</sup> = 2P<sub>0</sub>

Algebraic calculation of _r_ is a fixed ratio between half-steps of ~1.059463. (Matsumoto, 2020)


## Major-Minor Tonality

**Figure 3**

_Table showing the composition of the major and minor keys._

![](http://tarynborckyband.weebly.com/uploads/8/8/1/7/88176856/d9650c3c4bd60defffeabf8e5a4d2ebb_orig.jpg)

_Note_. From _Major and minor scales_, 2016,  Taryn Borcky (http://tarynborckyband.weebly.com/uploads/8/8/1/7/88176856/d9650c3c4bd60defffeabf8e5a4d2ebb_orig.jpg) 

Musically, a scale is simply the twelve notes of an octave. Each of the major and minor scales has seven notes - or [tones](https://www.musicalexpert.org/what-is-a-musical-tone.htm) - plus the "root" note of the next octave. Between these notes are seven intervals - five tone intervals and two semitone intervals. This type of scale is also referred to as [diatonic](https://www.pianoscales.org/diatonic.html). A song or piece of music is built around a certain scale - or [key](https://www.studybass.com/lessons/harmony/keys-in-music/). (Jones, 2020) This is also the [tonality](https://www.schoolofcomposition.com/what-is-tonality-in-music/) of the piece. (Essential Humanities, 2010) The placement of the semitone intervals within a scale determines whether it is major or minor. (Jones, 2020) The following two diagrams of piano keys show the difference between the C-Major and C-Minor scales.

**Figure 4**

_Piano keys marked with red dots denoting the keys in the C-Major scale_.

![](https://liveaspects.com/wp-content/uploads/2020/11/MajorScale-1024x561.jpg?ezimgfmt=ng:webp/ngcb1) 

_Note_. From _The formula to major-minor scales_, 2020, Benjamin Jones (https://liveaspects.com/the-formula-to-major-minor-scales/)

**Figure 5**

_Piano keys marked with red dots denoting the keys in the C-Minor scale_.

![](https://liveaspects.com/wp-content/uploads/2020/11/MinorScale-1024x561.jpg?ezimgfmt=ng:webp/ngcb1)

_Note_. From _The formula to major-minor scales_, 2020, Benjamin Jones (https://liveaspects.com/the-formula-to-major-minor-scales/) 

## Scales in the 17th and 18th Centuries (CE)

**Figure 6**

_A portrait of Johann Sebastian Bach_.

![](https://upload.wikimedia.org/wikipedia/commons/6/6a/Johann_Sebastian_Bach.jpg)

_Note_. _Johann Sebastian Bach_ by Elias Gottlob Haussmann, 1748, from _Bach as mathemmatician_, 2021, D. Bailey (https://upload.wikimedia.org/wikipedia/commons/6/6a/Johann_Sebastian_Bach.jpg)

The major and minor (diatonic) scales used today were perfected during the Baroque era (~1600 – 1750 CE). The myriad of developments in mathematics during the same time were intertwined with musical composition. (Vox-Pop, 2021) An example is the mathematical correlation between notes and pitch. As demonstrated above, octaves are “separated by a factor of two”. The fifth interval of an octave has the ratio 3/2. The half-step progressions “separated in ratio by the twelfth root of two” – 1.059463 – comprise the [“tempered” music scale](http://hyperphysics.gsu.edu/hbase/Music/et.html) of Baroque music. (Bailey, 2021) Composers like Bach made copious use of major and minor tonality, and “tone-semitone” formulas facilitated the creation of pieces such as [_The Well-Tempered Clavier_](https://www.youtube.com/watch?v=1osi_pQcUdM) in 1722. In it, Bach used all 24 major and minor keys. (Vox-Pop, 2021) 


## References

Bailey, D. (2021, June 4). _Bach as mathematician_. Math Scholar. https://mathscholar.org/2021/06/bach-as-mathematician/

Essential Humanities. (n.d.). _Tonality_. Essential Humanities. http://www.essential-humanities.net/art-supplementary/tonality/

Jones, B. (2020, November 30). _The formula to major and minor scales_. Live Aspects. https://liveaspects.com/the-formula-to-major-minor-scales/

Matsumoto, S. (2020, September 12). _Musical scales_. LibreTexts. https://math.libretexts.org/Courses/College_of_the_Canyons/Math_100%3A_Liberal_Arts_Mathematics_(Saburo_Matsumoto)/07%3A_Mathematics_and_the_Arts/7.03%3A_Musical_Scales  

Reitman, B. (2021, May 12). _The mathematical nature of musical scales_. Cantor's Paradise. https://borisreitman.medium.com/the-nature-of-musical-sound-39bf974e63b1

Vox-Pop Music Institute. (2021, June 6). _Music and maths: relationship_. Vox-Pop. https://www.voxpopmusicinstitute.org/post/choosing-the-right-lighting-fixtures-for-your-concert-hall

