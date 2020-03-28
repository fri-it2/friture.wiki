**What to do Friture**

* [ ] [develop dynamic `SAMPLING_RATE`](https://github.com/fri-it2/friture/blob/master/friture/audiobackend.py)
* [ ] kakšen učinek ima izbira okna (windows Hahn ,...)-window
* [ ] the highest sample rate 192 kHz (how recognize)

About sound card and sampling: Average sound at PC (year 2020)card cuts signal at 20kHz on other side not not allow sampling over 48kHz.

Imamo filtre, ki jih sestavimo iz kondenzatorjev in tuljav. Kondenzatorji in tuljave hranijo energijo in se nikoli ne izpraznijo do ničle(e^-x). Takim filtrov rečemo filtri z neskončnim odziov(FIR). (visoko prepustno sito). Imajo povratno vezavo.

Filtri z končnim odzivom pa nimajo povratne vezave.(IIR)

[Nyquist–Shannon sampling theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem)
http://gonzalopla.com/tag/frequency-spectrum-graph/
**Nyquist-Shannonov izrek**:
Da lahko rekonstruiramo signal brez napake, mora biti frekvenca frekvenca vzorčenja dvakrat večja od največje frekvence, ki je vsebovana v signalu. Če je frekvenca višja, vidimo odboje.

**Človek**:
Ker s sluhom ne zaznamo sprememb v faznem spektru, je pri frekvenčni analizi dovolj, da opazujemo le amplitudni spekter, ne pa razlike v faznem sprektru. Informacijo v zvoku ‘nosi’ le amplitudni spekter.

**Pretvorba v frekvenčni prostor**
* Fourierjeva vrsta: 
vsak periodičen signal lahko opišemo s kombinacijo 
sinusnih nihanj različnih period (frekvenc).  
* Fourierjeva transformacija: Fourierjevo
 analizo lahko uporabimo tudi za neperiodične 
signale, kjer predpostavimo, da je perioda neskončna. 
 
**Kako sprogramiram Fourierjeva transformacijo(FFT)**
* okno(ima)
* FFT naredi na svojem vhodu: vzame končno število vzorcev
* povprečenje

```
>>> from scipy.io.wavfile import write
>>> import sounddevice as sd

>>> fs = 5000
>>> myrecord1= sd.rec(int(second * fs),samplerate=fs, channels=1)
>>> sd.wait()
>>> plt.plot(myrecord1)
[<matplotlib.lines.Line2D object at 0x7fcf79282c10>]
>>> plt.show()
>>> fs = 192000
>>> myrecord1= sd.rec(int(second * fs),samplerate=fs, channels=1)
>>> sd.wait()
>>> plt.plot(myrecord1)
[<matplotlib.lines.Line2D object at 0x7fcf791cc0d0>]
>>> plt.show()

```
[Play and recording sound in python](https://realpython.com/playing-and-recording-sound-python/)
https://medium.com/quick-code/python-audio-spectrum-analyser-6a3c54ad950
