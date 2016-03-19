## Part 1: Melody Creation
Each melody .mat file will load two variables:
* A row cell vector notes, of length 1xN. It contains a list of the notes in the melody (e.g. ’G3’,’B3b’,’G4’,’-’), where ’-’ corresponds to a rest (silent pause).
* A row numeric vector score, of length 1xN. It contains a list of values that indicate the duration of each note or rest, relative to some ﬁxed duration T (In musical terms, the vector contains the number of beats for each note, and T represents the duration of one beat in seconds.)

Make a lookup table in MATLAB to map your notes to actual frequencies in Hz. Assuming that your signal is generated at 8000 samples per second and that the duration of a beat is about 1/2 second, generate each of the three melodies (using a series of sine or cosine signals of various fundamental frequencies and time duration, just as each melody indicates). Be sure to pay attention to the frequencies of the notes, the duration of the notes, as well as the short pauses (rest) between notes (otherwise 2 or 3 consecutive similar notes will sound like one long tone). Once you have a signal vector (a musical piece) that you think accurately represents the music, play the composition using soundsc(). Save your melody into a ’.wav’ ﬁle using the MATLAB command audiowrite().

1. Write a MATLAB function generate melody that takes as input the name of a .mat ﬁle as a character array (e.g. 'melody1.mat'), and generates the corresponding melody and saves it as an ’wav’ ﬁle. We will test this function with new melodies.
2. Plot the time signal of the ﬁrst note of melody1. Make sure your x-axis is properly converted in seconds. Recall that your sampling rate is 8000 samples/sec. 
3. Plot the entire time signal of melody1. Make sure your xaxis is properly converted and labeled in seconds. Recall that your sampling rate is 8000 samples/sec. 
4. Try re-generating the melodies at a faster pace. Instead of the duration of a beat being 1/2 second, make it 1/4 second. Replot the time signal of the ﬁrst note of melody1. Make sure your x-axis is properly converted and labeled in seconds. Recall that your sampling rate is still 8000 samples/sec. Save each of the faster three melodies in new ’.wav’ ﬁles (eg., ’melody1Faster.wav’).

## Part 2: Melody Enrichment - Volume Variation
Typically, when a note is played, the volume rises quickly from zero and then decays over time, depending on how hard the key is struck and how long it is depressed. The variation of the volume over time is typically divided into four segments: Attack, Decay, Sustain, and Release (ADSR). For a given tone, volume changes can be achieved by multiplying the tone by another function called a windowing function. There are many ways to achieve this ADSR variation in volume; you can use a decaying exponential or a combination of ramp and unit step functions, or other, to model ADSR. You can then multiply your tone with the ADSR function. An example of such a function is shown in Figure 2 below:

Experiment with generating a richer sound: give your notes an amplitude variation. Use a volume variation of your choice. You will need to multiple each musical note with the chosen variation that you created.

1. Write a MATLAB function generate melody volume that takes as input the name of a .mat ﬁle (e.g. 'melody1.mat'), as a character array and generates the corresponding melody with some volume variations. The function should save the ﬁnal melody as an ’.wav’ ﬁle, (e.g., ’melody1ADSR.wav’). 
2. Plot the volume variation you implemented. Make sure your x-axis is properly converted and labeled in seconds. Recall that your sampling rate is 8000 samples/sec. 
3. Plot the time signal of the ﬁrst note of melody1 after volume variation. Make sure your x-axis is properly converted and labeled in seconds. Recall that your sampling rate is 8000 samples/sec. 
4. Plot the entire time signal of melody1 after volume variation. Make sure your x-axis is properly converted and labeled in seconds. Recall that your sampling rate is 8000 samples/sec.

## Part 3: Melody Enrichment - Harmonics
While tones are represented by single sinusoids, in real instruments, the vibrations that generate a given note also include harmonic components. The frequency of the note is called the fundamental frequency f0 the nth harmonic is a sinusoid having frequency equal to n times the fundamental frequency: nf0, wheren is an integer. The amplitude, or power, of the harmonic components is generally less than that of the fundamental and decreases with increasing frequency. For each note, adding in some lower-power harmonics makes the note sound richer, whereas a single sinusoid sounds very crisp. 

1. Write a MATLAB function generate melody harmonics that takes as input the name of a .mat ﬁle (e.g. 'melody1.mat') and generates the corresponding melody with rich harmonics for each note. The function should save the ﬁnal melody as an ‘wav’ ﬁle (e.g., ‘melody1Rich.wav’). 
2. Plot the time signal of the ﬁrst note of melody1 using harmonics. Make sure your x-axis is properly converted and labeled in seconds. Recall that your sampling rate is 8000 samples/sec. 
3. Plot the entire time signal of melody1 using harmonics. Make sure your x-axis is properly converted and labeled in seconds. Recall that your sampling rate is 8000 samples/sec.

