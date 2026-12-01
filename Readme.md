# 🏠 쏠집모아 (SolZipMoa) - Backend

부동산 조각 투자(STO) 서비스의 거래·청약·자산 관리 기능을 제공하는 FastAPI 기반 백엔드입니다.

## Tech Stack

`FastAPI` `Python` `MySQL` `Redis` `WebSocket` `APScheduler`

## Features

- 부동산 및 매물 정보 API
- 사용자 인증 및 주문 가능 금액 조회
- 토큰 매수·매도 주문 및 취소
- WebSocket 기반 실시간 주문 데이터 처리
- Redis Listener 기반 이벤트 처리
- 주기적인 주문 매칭 스케줄러
- 청약 결과 및 보유 자산 관리
- 뉴스·투자정보·GPT 연동 API

## Structure

```text
FastAPI
 ├─ Apartments / Buildings
 ├─ User / Auth
 ├─ Orders / Order Matching
 ├─ Subscriptions / Ownerships
 ├─ WebSocket
 └─ External APIs / Redis
```

## Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Swagger: `/docs`
