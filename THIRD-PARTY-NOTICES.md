# 오픈소스 구성 요소 및 라이선스 고지

캐릭터 메이커 1.0.17 Windows x64 배포본에 사용된 외부 구성 요소에 대한 안내입니다. 아래 라이선스는 각 구성 요소에 적용됩니다.

## 실행 환경

| 구성 요소 | 라이선스 및 소스 |
| --- | --- |
| Electron 45.5.0 | [공식 배포본](https://github.com/electron/electron/releases/tag/v45.5.0) · [MIT 라이선스](https://github.com/electron/electron/blob/v45.5.0/LICENSE) · [소스](https://github.com/electron/electron/tree/v45.5.0) |
| Chromium 156.0.8078.109 | [Chromium 소스](https://chromium.googlesource.com/chromium/src/+/refs/tags/156.0.8078.109/) · [Electron의 Chromium 패치](https://github.com/electron/electron/tree/v45.5.0/patches/chromium) |
| Node.js 24.22.3 | [Node.js 소스와 라이선스](https://github.com/nodejs/node/tree/v24.22.3) · [Electron의 Node.js 패치](https://github.com/electron/electron/tree/v45.5.0/patches/node) |
| FFmpeg | [Chromium에서 사용하는 FFmpeg 소스](https://chromium.googlesource.com/chromium/third_party/ffmpeg/+/9db86ce5b5b454dfc96c435f9f0723012980c37f/) · [소스 압축 파일](https://chromium.googlesource.com/chromium/third_party/ffmpeg/+archive/9db86ce5b5b454dfc96c435f9f0723012980c37f.tar.gz) |

설치 폴더에 `LICENSE.electron.txt`와 `LICENSES.chromium.html`이 함께 제공됩니다. Chromium과 해당 구성 요소의 저작권 표시 및 개별 라이선스는 `LICENSES.chromium.html`에서 확인할 수 있습니다.

이 프로그램은 Electron에서 제공하는 FFmpeg 동적 라이브러리(`ffmpeg.dll`)를 사용합니다. 이 라이브러리에는 [GNU LGPL 2.1 이상](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.en.html)이 적용됩니다. 해당 라이브러리의 수정, 호환되는 버전으로의 교체, 수정본 디버깅을 위한 역공학 등 라이선스가 허용하는 권리는 유지됩니다. 소스 버전은 [Electron의 의존성 명세](https://github.com/electron/electron/blob/v45.5.0/DEPS)와 [Chromium의 의존성 명세](https://chromium.googlesource.com/chromium/src/+/refs/tags/156.0.8078.109/DEPS)를 참조하세요.

## 앱 라이브러리

설치 파일은 Agent Client Protocol SDK, Anthropic SDK, Model Context Protocol SDK, Busboy, Diff, fflate, Zod 등의 라이브러리를 포함합니다. 각 패키지에 포함된 고지는 `resources/app.asar`의 `node_modules` 아래 해당 패키지의 `LICENSE` 파일에 있습니다. 다음은 화면에 포함된 React 계열 라이브러리와 Standard Webhooks의 고지입니다.

### React 19.3.1, React DOM 19.3.1, Scheduler 0.28.0

    MIT License

    Copyright (c) Meta Platforms, Inc. and affiliates.

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.

### Standard Webhooks 1.3.0

[Standard Webhooks JavaScript 라이선스](https://github.com/standard-webhooks/standard-webhooks/blob/main/libraries/javascript/LICENSE)

    MIT License

    Copyright (c) 2023 Standard Webhooks

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.

### pngjs 7.0.0

[소스](https://github.com/pngjs/pngjs) · MIT

pngjs original work Copyright (c) 2015 Luke Page & Original Contributors
pngjs derived work Copyright (c) 2012 Kuba Niegowski

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
