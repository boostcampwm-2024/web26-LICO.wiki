hls.js 라이브러리를 사용하면서 버퍼링, 에러처리, 화질설정, hls 설정 등을 할 수 있는 useHls 훅을 구현했습니다.

### 버퍼링

```jsx
const [isBuffering, setIsBuffering] = useState(false);
```

useState를 통한 상태로 버퍼링을 관리합니다. 

```jsx
const setupVideoListeners = () => {
      if (!videoElement) return;

      videoElement.addEventListener('waiting', () => handleBuffering(true));
      videoElement.addEventListener('playing', () => handleBuffering(false));
    };
```

video의 `waiting` `playing` 이벤트를 통해 버퍼링 상태를 설정합니다.

```jsx
{isBuffering && isPlaying && <LoadingSpinner />}
```

`isBufffering` 을 활용하여 LoadingSpinner 등을 사용할 수 있습니다.

### 에러 처리

```jsx
export declare enum ErrorTypes {
    NETWORK_ERROR = "networkError",
    MEDIA_ERROR = "mediaError",
    KEY_SYSTEM_ERROR = "keySystemError",
    MUX_ERROR = "muxError",
    OTHER_ERROR = "otherError"
}
```

hls.js 에서 정의된 ErrorType 입니다.

```jsx
        hlsInstance.on(Hls.Events.ERROR, (_event, data) => {
          if (data.fatal) {
            switch (data.type) {
              case Hls.ErrorTypes.NETWORK_ERROR:
                hlsInstance?.startLoad();
                setError(new Error('Network error occurred'));
                break;
              case Hls.ErrorTypes.MEDIA_ERROR:
                hlsInstance?.recoverMediaError();
                setError(new Error('Media error occurred'));
                break;
              default:
                hlsInstance?.destroy();
                setError(new Error('Fatal error occurred'));
                break;
            }
          }
        });
```

이벤트 기반으로 에러를 감지하고 처리합니다. 

`NETWORK_ERROR` : 서버 연결 실패, 타임아웃, HTTP 요청 실패 등 네트워크 관련 에러입니다.

`MEDIA_ERROR` : 코덱 지원 문제, 손상된 파일, 재생 실패 등 브라우저 미디어 플레이어 관련 에러입니다.

Hls 스트리밍에서 빈번하게 발생하는 두 에러를 우선 처리합니다. 

### 화질설정

```jsx
  export interface HLSQuality {
  level: number;
  height: number;
  width: number;
  bitrate: number;
}

const [currentQuality, setCurrentQuality] = useState<number>(-1);
const [qualities, setQualities] = useState<HLSQuality[]>([]);
```

useState 상태를 통해 화질을 관리합니다.

`currentQuality` : 현재 선택된 화질

`qualities` : m3u8에 정의된 화질 관련 정보

```jsx
hlsInstance.on(Hls.Events.MANIFEST_PARSED, (_, data) => {
          const availableQualities = data.levels.map((level, index) => ({
            level: index,
            height: level.height,
            width: level.width,
            bitrate: level.bitrate,
          }));
          setQualities(availableQualities);
        });
```

MANIFEST_PARSED 이벤트가 발생하면 화질 설정에 필요한 `level` , `height` , `width` , `bitrate` 를 추출합니다.

```jsx
//Master Manifest
#EXTM3U
#EXT-X-VERSION:3

# 저화질 스트림 (360p)
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
stream_360p.m3u8

# 중화질 스트림 (480p)
#EXT-X-STREAM-INF:BANDWIDTH=1400000,RESOLUTION=842x480
stream_480p.m3u8

# 고화질 스트림 (720p)
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1280x720
stream_720p.m3u8

# Full HD 스트림 (1080p)
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
stream_1080p.m3u8

//Manifest
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10
#EXT-X-MEDIA-SEQUENCE:0

#EXTINF:10.0,
segment1.ts
#EXTINF:10.0,
segment2.ts
#EXTINF:10.0,
segment3.ts
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a5381892-fcf6-455c-97bd-7a926ddf8b38/4b4730e6-dd1d-47d0-aea0-f75a2f60f4f9/image.png)

level이 0이 가장 저화질, 높아질수록 고화질을 뜻합니다.

level : -1 은 '자동'을 뜻합니다.

여러 화질/해상도 버전의 정보를 포함하고 있는 Master Manifest을 따라 자동으로 화질을 설정하게 됩니다.