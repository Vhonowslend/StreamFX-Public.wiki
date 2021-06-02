# FFmpeg Encoders
These are all settings shared between all encoders implemented via FFmpeg.

## Settings
All FFmpeg Encoder options have a default value that just accepts whatever FFmpeg thinks the default should be. For number fields, the default value can either be achieved with -1 or 0. This is due to a limitation of the libOBS properties format not allowing us to create complex user friendly UIs.

### FFmpeg Options
#### Custom Settings
Allows you to specify overrides of settings in the format `-key=value -key=value`. For the most part, this enables you to directly copy and paste an FFmpeg encoder command line into this field.

#### Number of Threads
Specifies the _maximum_ number of threads that an Encoder may use, if it has threading capabilities. This option will be hidden for encoders which don't use threads or manage their own threads entirely.

#### GPU
Change which GPU is used for the encoding process. Only the default GPU (-1) is supported for zero-copy encoding, and values above -1 select that GPU index. GPU order might not match the order in which they are installed in the system due to the Operating System and the Driver changing the order.

#### Override Color Format
Select which Color Format is used when submitting frames to the encoder. Changing this field from "Automatic" disables zero-copy encoding, and values other than "Automatic" are dangerous and destructive.

#### Standard Compliance
For certain encoders, allows selecting just how much the encoder will stick to the actual specification. Some encoders have experimental features that are not officially part of the specification for the codec yet, which can be enabled with this switch.
