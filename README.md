# 경제 지표 대시보드

한국은행 선행지수 순환변동치와 달러인덱스(DXY)를 비교 분석하는 Streamlit 대시보드입니다.

## 사전 준비
1. [한국은행 경제통계시스템(ECOS) OpenAPI](https://ecos.bok.or.kr/api/#/)에서 인증키(API KEY)를 발급받습니다.
2. 프로젝트 루트에 `.env` 파일을 생성하고 발급받은 API 키를 다음과 같이 입력합니다.
   ```env
   ECOS_API_KEY=당신의_API_키
   ```

## 실행 방법
```bash
# 1. 패키지 설치
pip install -r requirements.txt

# 2. 애플리케이션 실행
streamlit run app.py
```
