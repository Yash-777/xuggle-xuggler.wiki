While rendering the video in video tag facing the problem

Error Msg: Video can’t be played because the file is corrupt.
```java
writer.addVideoStream(0, 0, ICodec.ID.CODEC_ID_MPEG4, screenBounds.width, screenBounds.height);
```
To over come this issue use ICodec value as `H264`.
```java
writer.addVideoStream(0, 0, ICodec.ID.CODEC_ID_H264, screenBounds.width, screenBounds.height);
```

---

```java
writer.addVideoStream(0, 0, ICodec.ID.CODEC_ID_H264, screenBounds.width, screenBounds.height);
```
Error due to resolution `width=1600;height=`**`769;`** or `width=`**`1225;`**`height=736;` Form [here](https://github.com/artclarke/xuggle-xuggler/issues/24#issuecomment-160243488) i have observed that resolution must be even-number(0,2,4...) like `1024x768, 1280x800, 1366x768`.
```
an error occurred: could not open stream com.xuggle.xuggler.IStream@473797056
[index:0;id:0;streamcoder:com.xuggle.xuggler.IStreamCoder@473797152
  [codec=com.xuggle.xuggler.ICodec@473797488
    [type=CODEC_TYPE_VIDEO;id=CODEC_ID_H264;name=libx264;];
  time base=1/1000000;frame rate=0/0;pixel type=YUV420P;width=1600;height=769;
  ]
;framerate:0/0;timebase:1/90000;direction:OUTBOUND;
]: Operation not permitted
```