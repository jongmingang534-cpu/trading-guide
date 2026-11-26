# 📱 투자 노트 (Trading Note)

초보자 눈높이의 **투자 학습 + 모의투자** 앱입니다. **웹(휴대폰·PC)** 과 **안드로이드 APK** 두 가지로 쓸 수 있고, 둘은 같은 `index.html` 하나로 동작합니다.

- 🌐 웹에서 바로 열기: **https://jongmingang534-cpu.github.io/trading-guide/**
- 📦 안드로이드 APK: [Releases](https://github.com/jongmingang534-cpu/trading-guide/releases/latest) 의 `trading-guide.apk` (Actions 아티팩트 `trading-guide-apk` 도 있음)

> 이 앱은 **학습용**입니다. 시세는 학습을 위해 만든 가상 데이터이고 실제 시장 가격과 무관합니다. 특정 종목 추천이나 수익 보장이 아닙니다.

## 4개 탭

| 탭 | 내용 |
| --- | --- |
| 📊 모의투자 | 가상 시드 **10,000,000원**(localStorage 저장 · 초기화 버튼), 가상 종목 5개(국내 급등주 패턴 3 + 코인 2), 캔들·거래량·이평선 차트 **재생/일시정지/+1봉/속도(0.5·1·2·4×)**, 시장가 매수·매도(10/25/50/100% 비중), **손절가·목표가 자동 청산**, 평단가·평가손익·거래 기록·승률 |
| 📈 그래프 | 캔들(양봉·음봉·윗꼬리·아랫꼬리), 거래량 급증 구간, 이평선 5·20·60 정배열, 돌파·눌림목 진입점, 손절·분할매도 타점을 SVG 도해로 설명 |
| ⚡ 단타·체크 | 단타(스캘핑·데이) vs 스윙/장타 비교(장점·단점·적합한 사람·손절 원칙) + 진입 전 10개 체크리스트(저장) |
| 💸 입출금·계산 | 해외거래소 정상 소액 입출금 5단계(본인 명의 확인 → 트래블룰 → 코인·네트워크 → 주소·태그 → 소액 테스트), 선물 리스크 안내, **비중·손익비 계산기**, **레버리지 청산가 계산기** |

## 구성

```
index.html                                     # 웹 앱 (Pages 배포 대상, 단일 파일 · 외부 의존성 0)
android/                                       # 안드로이드 WebView 래퍼 (com.kangjongmin.tradingguide)
  app/src/main/assets/index.html               # 위 파일과 동일한 사본 (오프라인 실행)
  app/src/main/java/com/kangjongmin/tradingguide/MainActivity.java
.github/workflows/build-apk.yml                # main 푸시 시 debug APK 자동 빌드 + Release 첨부
```

## APK 빌드

`main` 브랜치에 푸시하면 GitHub Actions가 JDK 17 + Gradle 8.7로 `assembleDebug`를 실행하고,
`trading-guide.apk` 아티팩트와 Release(`v1.0.0`)를 만듭니다.

APK는 **debug 서명**이라 설치할 때 "출처를 알 수 없는 앱 설치" 허용이 필요합니다.
