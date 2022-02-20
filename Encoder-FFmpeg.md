# FFmpeg Encoders
These are all settings shared between all encoders implemented via FFmpeg.

## Settings
All FFmpeg Encoder options have a default value that just accepts whatever FFmpeg thinks the default should be. For number fields, the default value can either be achieved with -1 or 0. This is due to a limitation of the libOBS properties format not allowing us to create complex user friendly UIs.

### FFmpeg Options
#### Custom Settings
Allows you to specify settings in the format `-key=value -key=value` to enhance or override settings shown in the UI. The settings available to you to configure is everything of the used encoder plus everything defined by AVCodecContext.

#### Number of Threads (`-threads`) 
Specifies the _maximum_ number of threads that an Encoder may use, if it has threading capabilities. This option will be hidden for encoders which don't use threads or manage their own threads entirely.

#### GPU (`-gpu`)
Change which GPU is used for the encoding process. Only the default GPU (-1) is supported for zero-copy encoding, and values above -1 select that GPU index. GPU order might not match the order in which they are installed in the system due to the Operating System and the Driver changing the order.