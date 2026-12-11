# 🎄 DINANARARO Christmas Bell Party ☃️

여러 사람이 초대 링크로 함께 사용하는 크리스마스 파티 공동 기획 페이지입니다.

## 포함 기능
- 아이디어 등록 및 댓글
- 전체 예산 목표와 예상/실제 지출 항목 관리
- 최종 확정 목록 및 완료 체크
- Supabase Realtime을 통한 변경사항 자동 반영
- 별도 회원가입 없이 링크로 참여

## 1. Supabase 데이터베이스 만들기
1. https://supabase.com 에서 무료 프로젝트를 만듭니다.
2. 프로젝트가 준비되면 왼쪽의 **SQL Editor**를 엽니다.
3. 이 폴더의 `supabase_setup.sql` 내용을 붙여넣고 **Run**을 누릅니다.
4. 프로젝트의 **Project Settings → API**에서 Project URL과 `anon` 또는 `publishable` 키를 복사합니다.
   - `service_role` 또는 secret key는 절대 웹페이지에 넣지 마세요.

## 2. 웹페이지에 연결 정보 입력하기
1. `index.html`을 텍스트 편집기로 엽니다.
2. 파일 아래쪽 스크립트에서 다음 두 줄을 찾습니다.
   - `const SUPABASE_URL = "YOUR_SUPABASE_URL";`
   - `const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";`
3. 각각 Supabase의 Project URL과 anon/publishable 키로 바꾸고 저장합니다.

## 3. 인터넷에 게시하기 (Netlify 예시)
1. https://app.netlify.com/drop 에 접속합니다.
2. 수정한 `index.html`이 들어 있는 폴더를 업로드합니다.
3. Netlify가 생성한 사이트 주소를 복사해 파티 멤버에게 공유합니다.
4. 폴더를 수정한 뒤에는 같은 사이트에 새 버전을 다시 배포하면 됩니다.

`index.html` 하나만으로도 웹사이트가 실행되므로 별도 빌드 과정은 없습니다.

## 보안 및 운영상 주의
- 현재 구성은 **링크를 가진 누구나 읽기·추가·수정할 수 있는 공개형 보드**입니다. 링크가 다른 사람에게 전달되면 그 사람도 접근할 수 있습니다.
- 비밀번호, 전화번호, 주소, 결제정보 등 민감한 개인정보를 올리지 마세요.
- 공개형 보드는 신뢰하는 파티 참가자끼리 쓰는 용도입니다. 악의적인 방문자가 내용을 변경할 수 있으므로 중요한 정보의 유일한 보관 장소로 사용하지 마세요.
- 이 설정은 게시물 삭제 기능을 제공하지 않습니다. 실수로 올린 항목은 Supabase Table Editor에서 관리자가 정리할 수 있습니다.
- Supabase의 무료 요금제 한도와 서비스 정책은 변경될 수 있습니다.
- `anon`/publishable 키는 브라우저에 노출되는 공개 키입니다. 데이터 보호는 SQL의 RLS 정책으로 처리합니다. `service_role`/secret 키는 절대 공개하지 마세요.

## 문제 해결
- 연결 오류: URL과 anon/publishable 키가 정확한지 확인하세요.
- 테이블 오류: `supabase_setup.sql` 전체를 SQL Editor에서 다시 실행하세요.
- 변경이 다른 기기에 보이지 않음: Supabase Realtime에 테이블이 추가되었는지 확인하고 페이지를 새로고침하세요.
