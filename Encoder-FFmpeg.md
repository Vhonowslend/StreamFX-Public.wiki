# FFmpeg Encoders
These are all settings shared between all encoders implemented via FFmpeg.

## Settings
All FFmpeg Encoder options have a default value that just accepts whatever FFmpeg thinks the default should be. For number fields, the default value can either be achieved with -1 or 0. This is due to a limitation of the libOBS properties format not allowing us to create complex user friendly UIs.

### FFmpeg Options
#### Custom Settings
Specify settings in the format `-key=value -key=value` here to either enhance or override settings provided with the UI. Values can include spaces if the value is surrounded by double quotes (`-key="value value"`). This can allow supporting unusual FFmpeg versions, but generally is recommended against. Available settings here are those provided by the AVCodecContext and the chosen encoder in question.

#### Number of Threads (`-threads`) 
The ideal number of threads to use for an encoder if the encoder support this feature. As this is a soft limit, encoders may opt to exceed the set value at will.

#### GPU (`-gpu`)
If the encoder is Hardware Accelerated and supports multi-GPU encoding, allows choosing which GPU the encoder will run on. The default of `-1` will pick the GPU that OBS Studio is running on and shares the DirectX or OpenGL context with the encoder, thus allowing for zero-copy encoding. Anything else will pick GPUs in an undeterminable order, usually set by either the Operating System or the Drivers.