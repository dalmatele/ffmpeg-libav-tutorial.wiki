In this document, I'll note some info about how to package H264 frame in RTMP message.

# How to send H264 frame through RTMP

Suppose, we already had an encode H264 frame.

To send it through RTMP protocol, we need to package it into a flv format.

To package a frame into flv format, the first step is put your frame in a AMF video data item, it means you prefix and suffix it with some data base on its NALU content.

This is pseudo code for these steps:
```
if idr 
flv[0] = 0x17 // 0x10 key frame; 0x07 h264 codec id
flv[1] = 0x01 // 0 sequence header; 1 nalu; 2 end of seq
flv[2] = 0 // pres offset
flv[3] = 0 // pres offset
flv[4] = 0 // pres offset
flv[5] = 0 // size
flv[6] = 0 // size cont
flv[7] = 0 // size cont
flv[8] = 0 // size cont

else if coded slice
flv[0] = 0x27
flv[1] = 0x01
flv[2] = 0 // pres offset
flv[3] = 0 // pres offset
flv[4] = 0 // pres offset
flv[5] = 0 // size
flv[6] = 0 // size cont
flv[7] = 0 // size cont
flv[8] = 0 // size cont

else if PPS or SPS
.... skipping this here as its really complicated, this is the h264/AVC configuration data

copy(encoded, 0, flv, 9, encoded.length)

flv[flv.length - 1] = 0
```
Next step is package AMF video data into a RTMP message end send it.
You can see detail in [here](https://stackoverflow.com/questions/25321904/sending-jcodec-h264-encoded-rtmp-message-to-wowza/27558544)

## Frame type in H264

Key frame:

Is the base frame for I-frames.

You can see detail [here](https://en.wikipedia.org/wiki/Key_frame)

Inter frame or I-frame:

Is a frame that is created base on the key frame, it only contains the difference data with key frame

You can see detail in [here](https://en.wikipedia.org/wiki/Inter_frame)

## NAL unit type

See [here](https://yumichan.net/video-processing/video-compression/introduction-to-h264-nal-unit/)

## What is decode delay:

