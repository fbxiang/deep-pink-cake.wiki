# Sonic Visualizer
sv interface for visualization of music, plot directly from python.

## communication
`sv.get_sv_port` - get the port sonic visualiser is running on.

`sv.send_message` - send OSC message to sonic visualiser.

## Plotting
`sv.waveplot` - plot sound array in sonic visualiser.

`sv.spectrogram` - plot sound spectrogram in sonic visualiser.

`sv.export_labels` - export time labels as a sv readable file. (sv does not have support for opening label by external control)