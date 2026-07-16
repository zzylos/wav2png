# wav2png

![wav2png screenshot](readme-preview.png)

## what is wav2png?

wav2png is a really simple audio to png to audio converter i built as an experiment.

## how does it work?

it simply converts the audio to a color value and places that pixel on the image. 

the first sample is:  
x: 0, y: 0  
the second  
x: 1, y: 0

currently the stride is 3000 pixels. meaning the width of the image will never exceed that. we are limted by the size that the browser supports for canvas although there may be a more clever solution there.

## channels & formats

in "stereo (both)" mode both audio channels are packed into a single image: the left channel fills the top half and the right channel fills the bottom half. converting the image back to audio splits it in half again and writes a stereo `.wav`. you can also pick "left" or "right" to work with a single channel (mono), like the original behaviour.

decoding is done with the browser's `AudioContext`, so besides `.wav` you can drop in `.mp3`, `.flac`, `.ogg`, `.m4a` and any other format your browser can decode. the output is always a `.wav` file.

## can i contribute?

sure. if you have an idea or found a bug and would like to add it submit a pr.