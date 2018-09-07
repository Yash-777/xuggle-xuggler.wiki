While rendering the video in video tag facing the problem

Error Msg: Video can’t be played because the file is corrupt.
```java
writer.addVideoStream(0, 0, ICodec.ID.CODEC_ID_MPEG4, screenBounds.width, screenBounds.height);
```
To over come this issue use ICodec value as `H264`.
```java
writer.addVideoStream(0, 0, ICodec.ID.CODEC_ID_H264, screenBounds.width, screenBounds.height);
```