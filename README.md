# Aprendiz Inteligente × Dot Pad — 연동 데모

파라나주 교육청(SEED-PR) 학습 플랫폼 *Aprendiz Inteligente*의 콘텐츠를 **점자 + 촉각 그래픽**으로 변환해 **Dot Pad**에 출력하는 통합 데모입니다. **DotPad SDK 3.0.0**을 실제로 사용합니다.

## 라이브 데모
`https://baekjunjoo.github.io/aprendiz-dotpad/`

> 활성화: 저장소 **Settings → Pages → Source: Deploy from a branch → `main` / `root`**

## 구성
- `index.html` — Aprendiz 강의 화면 + Dot Pad 변환 패널 (SDK 연동)
- `DotPadSDK-3.0.0.js`, `DotPadSDK-3.0.0.d.ts` — Dot Pad SDK
- `page_10.dtms` — 실제 촉각 페이지 샘플(dotpad320, 300바이트 graphic hex)

## 동작
1. 우측 하단 **◈ Dot Pad 출력** → 패널 열기
2. **Dot Pad (SDK · BLE)** 선택 → **기기 연결** (`DotPadScanner.startBleScan` → `connectBleDevice`)
3. **▶ 변환·출력**: 텍스트 → 점자 `displayTextData`, 도해(SVG) → 촉각 비트맵 `displayGraphicData`
4. **＋ .dtms 출력**: 실제 촉각 페이지의 graphic hex 직접 출력
5. 키 입력: `setCallBack` (패닝으로 점자 페이지 이동)

기기 없이 보려면 **Mock** 모드.

## 요구사항
- 실기기 출력: **Chrome/Edge + HTTPS**(GitHub Pages면 충족). Web Bluetooth + ES modules.

## 참고
- 포르투갈어 점자는 PoC(grade-1 라틴) — 운영 시 검증된 점자 엔진 권장.
- GraphicMode의 물리 핀↔도트 비트 매핑은 첫 실기기 테스트에서 확인 권장(어긋나면 `DOTS` 배열 조정).
- Aprendiz 화면은 관찰 기반 재현이며 SDK는 Dot Inc. 자산입니다.
