### Introducing TENNISBOY jr
TENNISBOY jr is a Ping Pong Delay plugin created using Juce. There are 5 controllable parameters, three for the delay itself and two for an additional Low Pass Filter which affects the delay signal only. The parameter values can be controlled either by moving the dials, or by manually typing in an exact value. The additional LPF functionality was inspired partly by the [soundtoys EchoBoy](https://www.soundtoys.com/product/echoboy/), which has a LPF control affecting the delay signal. However, the TENNISBOY jr biulds on this by including a Resonance control, allowing additional control over the timbre of the LPF delays. With a high Q value, interesting, percussive delay sounds can be created, particularly when processing a sound with a clear transient, such as a drum hit.

![TennisBoy](https://dl.dropbox.com/s/9h8d6xc5h1gm1co/Tennisboy3.png?dl=0)

### How Does it Work?
The TENNISBOY jr employs two separate DelayLine algorithms, one for each of the stereo channels. Samples from these are fed into one another to create the ping pong effect.

A system diagram of the Ping Pong Delay Functionality:

![](https://dl.dropbox.com/s/ga1pdqrs4ephlnk/PingPongDiagram2.png?dl=0)

Two Delay Lines can be seen, with "cross pollination" occurring when the delay signal of each channel is fed back to the other. This creates a bouncing "ping pong" effect between Left and Right channels, fully using the width of the stereo field.

The Low Pass Filter uses an implementation of the IIR filter built into the JUCE library.

Build the plugin using VisualStudio2019, and load the VST3 plugin in Reaper to use.