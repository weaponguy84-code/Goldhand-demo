# 금손 차트 데모 (Lightweight Charts 기반 샘플)

코인 유튜브 「금손의 비트코인」 구독자용으로 만든 **단일 HTML 암호화폐 차트 샘플 데모**입니다.
브라우저에서 바로 열 수 있으며, 별도 서버·설치·로그인이 필요 없습니다.

- 라이브 데모: <https://weaponguy84-code.github.io/Goldhand-demo/>
- 저장소: <https://github.com/weaponguy84-code/Goldhand-demo>
- 파일: [`index.html`](index.html) (단일 파일, 빌드 불필요)

## 주요 기능

- **지원 마켓 / 주기**: BTC/USDT · ETH/USDT · SOL/USDT, 15m · 1h · 4h · 1d
- **데이터**: 바이낸스 공개 REST·WebSocket API (차단되거나 응답이 없으면 합성 300봉으로 자동 폴백)
- **지표 11종**: EMA(20/50/100/200), MA(5/10/20/60/120/240), HMA(9), 일목균형표, VWAP, 볼린저밴드, MA 크로스오버, SFP, 거래량, RSI(14), MACD
  - 지표 설정 모달에서 각 지표의 기간·설정값을 바꾸고 한 번에 켜고 끌 수 있습니다.
- **작도 도구**: 추세선·수평선·피보나치 되돌림(7레벨)·하모닉 XABCD·롱/숏 손익비·브러시·텍스트·측정 자 등
- **즐겨찾기 작도 바(v3)**: 자주 쓰는 작도 17종을 담은 이동 가능한 플로팅 바(데스크톱에서는 드래그, 모바일에서는 하단 가로 스크롤), 위치 저장
- **v3 신규 작도 13종**: 형광펜, 반직선, 양방향 연장선, 수평 반직선, 평행 채널, 추세 기반 피보나치 확장(11레벨), 피보나치 팬, 봉 패턴 복사, 사각형, 고정 구간 매물대(FRVP·POC·VAH/VAL 70%), 날짜·가격 범위 박스, 경로 화살표, 말풍선
- 작도·설정은 브라우저 `localStorage`에 자동 저장됩니다.

## 기술 스택 및 라이선스 고지

- 차트 엔진: [TradingView Lightweight Charts™](https://www.tradingview.com/lightweight-charts/) **v4.2.3**, [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) — Copyright (c) TradingView, Inc.
  - 본 페이지는 Apache 2.0 라이선스에 따라 Lightweight Charts를 사용하며, TradingView와 제휴·후원·보증 관계가 없습니다.
  - `Lightweight Charts™`는 TradingView, Inc.의 상표입니다.
  - 고지 의무 이행을 위해 소스 상단의 라이선스 주석을 제거하지 마세요.
- 데이터: 바이낸스 공개 API (비공식 이용, 거래소 정책에 따라 변경·중단될 수 있음)

## 면책 고지

> 본 페이지는 **투자 권유·자문이 아닌 샘플 데모**입니다. 표시되는 시세·지표·작도는 정보 제공과 기능 시연 목적일 뿐이며, 매매 판단과 그 결과에 대한 책임은 이용자 본인에게 있습니다. 본 데모는 유사투자자문업 신고 대상이 아닌 무료 기술 시연용 페이지입니다.

## 로컬에서 열기

`index.html`을 브라우저로 열면 바로 동작합니다. CDN(jsDelivr / unpkg, lightweight-charts)과 바이낸스 API 접근을 위해 인터넷 연결이 필요합니다.
