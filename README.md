# Cloth Computer — 화면 (React)

실제 착용 스타일 사진에서 착용 상품으로 바로 이어지는 의류 쇼핑몰 **Cloth Computer**의 화면입니다.
부천대학교 컴퓨터소프트웨어과 졸업작품 (2024.03 ~ 2024.12, 2인 팀)

> 서버(Spring Boot) 저장소 → [Kimkm03/Shopping-server](https://github.com/Kimkm03/Shopping-server)
> ERD · API · 트러블슈팅은 서버 저장소 README에 정리했습니다.

## 팀 구성 · 역할

| 이름 | 역할 |
|---|---|
| 강민태 (팀장) | React 화면 설계 · 구성 |
| 김경모 | Spring Boot 서버 구현, 화면에 API 연결 (Axios), PortOne 결제 연동 |

## 화면

| 메인 | 스타일 코디 상세 (착용 상품 연결) |
|---|---|
| ![메인](docs/screens/Main.png) | ![스타일 코디 상세](docs/screens/stylecodidetail.png) |
| **상품 상세** | **장바구니** |
| ![상품 상세](docs/screens/product.png) | ![장바구니](docs/screens/Basket.png) |

## 주요 화면 구성

| 구분 | 화면 |
|---|---|
| 상품 | 메인, 신상품 · 인기상품, OUTER · TOP · BOTTOM, 검색, 상품 상세 |
| 스타일 | 스타일 목록 · 필터(성별 · 계절 · TPO · 색상), 코디 상세 |
| 주문 | 장바구니, 주문 · 결제(PortOne), 배송 조회 |
| 회원 | 회원가입 · 로그인, 마이페이지, 회원정보 수정, 관심상품, 문의 · 리뷰 작성 |
| 관리자 | 금일 현황, 주문 · 회원 · 상품 · 문의 · 리뷰 관리 |

## 기술 스택

| 구분 | 기술 |
|---|---|
| 화면 | React 18, React Router 6, Axios |
| 결제 | PortOne 브라우저 SDK |
| 기타 | Font Awesome, react-daum-postcode(주소 검색) |

## 실행 방법

1. 서버([Shopping-server](https://github.com/Kimkm03/Shopping-server))를 먼저 실행한다. (`http://localhost:8000/shopping`)
2. 화면을 실행한다. (`http://localhost:3000`)

   ```bash
   npm install
   npm start
   ```

## 폴더 구조

```
src
├── Components   # 헤더 · 푸터 · 결제 버튼 등 공통 부품
└── Page         # 화면별 컴포넌트 (Main, Product, Basket, Payment, Mypage, Management …)
```
