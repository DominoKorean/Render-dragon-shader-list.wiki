# MaterialBinLoader
렌더링을 위해 리소스팩에서 .material.bin 파일을 로드합니다.

## 사용법
1. APK에서 libminecraftpe.so를 추출합니다.
2. [릴리즈](https://github.com/ddf8196/MaterialBinLoader/releases/latest)에서 해당 버전과 아키텍처의 .so 파일을 다운로드하거나 수동으로 컴파일합니다.
3. `patchelf --add-needed libmaterialbinloader-버전-아키텍처.so libminecraftpe.so`를 실행합니다.
4. 수정된 libminecraftpe.so와 libmaterialbinloader-버전-아키텍처.so를 다시 APK에 패키징합니다.
5. 서명하고 설치합니다.

## 파일 위치
.material.bin 파일을 리소스팩의 renderer/materials/ 디렉터리에 배치합니다 (assets 디렉터리 구조와 동일).

## 컴파일
1. [Android NDK](https://developer.android.google.cn/ndk/downloads/index.html)를 설치합니다.
2. `./build.bat`를 실행합니다.
