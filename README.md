# 몽글 베이커리

빵집 알바 하루로 알아보는 빵 성격 테스트 사이트.

- 사이트: https://bread43.github.io/bread/
- 현재 버전: **ver.0.0.47** (루트 `index.html`) · 16가지 빵 성격 유형

## 폴더 구조

| 경로 | 내용 |
|---|---|
| `index.html` | 지금 사이트에 걸리는 최신 버전 (GitHub Pages가 여는 파일) |
| `media/intro-v.mp4`, `media/intro-h.mp4` | 오프닝 영상(세로·가로). index.html 옆에 꼭 함께 올리기 |
| `media/bgm/*.mp3` | 배경음악 재즈 6곡 (랜덤 재생 · 메뉴에서 고르기) |
| `versions/ver.0.0.x.html` | 버전별 실행 파일 (보관용) |
| `versions/ver.0.0.x.md` | 버전별 기능 명세·변경 사항 |
| `supabase/setup.sql` | 테이블·권한·빵 데이터 (처음 한 번) |
| `supabase/jwt.sql` | `whoami()` 토큰 확인 함수 |
| `supabase/signup.sql` | 아이디 회원가입 함수 |
| `supabase/catalog_fix.sql` | 빵 데이터 표 복구·권한 재설정 |
| `supabase/deco28.sql` | 꾸미기 직원 이름·새 직원 DB 반영 (ver.0.0.28) |
| `supabase/deco29.sql` | 가을 단풍 창문 DB 반영 (ver.0.0.29) |
| `supabase/types16.sql` | 16유형 결과 기록 허용 (ver.0.0.21부터 필요) |

## 버전 규칙

1. 수정할 때마다 번호를 하나 올린다 (`ver.0.0.21`, `ver.0.0.22` …). 번호는 claude.ai 아티팩트 버전과 같게 맞춘다.
2. `versions/`에 `ver.0.0.x.html` + `ver.0.0.x.md`를 한 쌍으로 추가한다.
3. 같은 html을 루트 `index.html`에 덮어쓴다 → 사이트에 반영된다.
4. 사이트 바닥글 맨 앞의 `ver.0.0.x` 표시로 배포가 됐는지 확인한다.

## 보안

- 사이트에는 Supabase **publishable(anon) 키**만 들어 있다. 공개돼도 되는 키다.
- `service_role` / secret 키는 절대 이 저장소에 올리지 않는다.
