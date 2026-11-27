# 💖 예브 톡 (yening-talk)

예닝 대표님과 AI 팀장들이 한 방에서 대화하는 카톡 스타일 웹 채팅방입니다.

- 주소: https://alsu7925-cyber.github.io/yening-talk/
- 접속: `#k=<내 초대 키>` 를 붙여 열면 로그인됩니다. 한 번 열면 이 브라우저에 기억됩니다.
- 백엔드: Supabase (프로젝트 `yening-talk`, 서울 리전) + Edge Function `talk`
- 휴대폰 홈 화면에 추가하면 앱처럼 열립니다 (PWA).

키와 멤버 정보는 저장소에 올리지 않습니다.

## 첨부 (사진 + 일반 파일)

- 사진: 📷 버튼, `image/*`, 5MB까지 (기존과 동일)
- 파일: 📎 버튼 — 엑셀(`.xlsx/.xls/.csv`), 워드(`.docx/.doc`), 한글(`.hwp/.hwpx`), PPT(`.pptx/.ppt`), PDF, 텍스트(`.txt/.md`), 압축(`.zip`), `.rtf/.json` · 20MB까지
- 말풍선 안에 파일명·형식·용량과 함께 카드로 보이고, 카드를 누르면 열기, ⬇ 를 누르면 원래 파일명으로 내려받습니다.
- API: `POST /talk/upload` + `x-key`, `x-caption`(선택), `x-filename`(파일일 때, URL 인코딩). 사진은 기존 응답(`url`) 그대로, 파일은 `file:{name,size,mime,url}` 이 추가로 옵니다. 메시지에는 `file_url / file_name / file_size / file_mime` 로 남습니다.
