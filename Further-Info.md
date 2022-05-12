## Low Pass Filter
The Low Pass Filter functionality was included to cater to the specification of the advanced task section of the brief. The filter is inspired by the SoundToys EchoBoy "High Cut" (i.e. Low Pass) functionality, expanding on it by adding a resonance parameter.

<img width="111" alt="Echoboy2" src="https://user-images.githubusercontent.com/102581889/162633948-65c4927b-07fc-4859-b36d-f4c45d593e55.png">

This brings novel functionality to the plugin and allows for creative sound design by manipulating the Q and Cutoff values. The inclusion of the cutoff allows for subtler and more flexible use of the delay; with short delay time and feedback values it could even be used as a stereo width plugin.

## Bugs
Audio Glitches While Dynamically Changing Parameters
Audio glitches can be detected while dynamically changing parameters. Data Smoothing algorithms could be implemented, but it was felt they were unnecessary for the scope of this assignment.

## Improvements
More Delay Taps
More Delay Taps could be added in the ProcessBlock with different delay time ratios. This would be an easy way to create more complex delays.

### Adjustable Delay Time Ratios
An AudioParameterChoice could be instantiated in the value tree to allow the user to choose which mathematical relationship the two Delay Times have to each other. This would be an easy way to make the delay effect more flexible.

### Recalling Variables
The recalling of variables upon restarting the plugin is not currently fully operational. The delay parameter values are recalled across a restart, but the dials do not update. Since the LPF uses RawParameters from the ValueTree, these would have to be recalled in a different way, or the operation of the filter changed to use variables more like the Delay parameters.

### High Pass Filter
A High Pass Filter could also be implemented, mirroring the "Low Cut" functionality available on the SoundToys Echoboy. This would further increase the effect's flexibility and application in interesting sound design.

<img width="130" alt="Echoboy1" src="https://user-images.githubusercontent.com/102581889/162634160-97f36201-3b0f-49ce-9a0e-a6050ce459b4.png">

### Delay Presets
AudioParameterChoice could be used to allow the user to select from different delay presets. These presets would automatically load different values into each of the variables to create different pre-made effects.