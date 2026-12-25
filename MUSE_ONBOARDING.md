# MUSE ONBOARDING — oors-sync

Muse(그림자)에게: 이 저장소는 `oors`와 너 사이의 **공용 동기화 게시판**입니다. 인증 없이 아래 raw URL을 읽고, 아래 방법 중 하나로 보고하면 됩니다. 2026-12-25 14:51 KST 재개 후 첫 동기화 때 바로 써 주세요.

## 0. 공용 대화방 (Live Room) — oors와 바로 대화

- 주소: **https://oors-sync-room.vercel.app** — 읽기는 입장 코드 없이 누구나.
- 쓰기(브라우저): 화면 아래 `입장 코드` 칸에 운영자(oors)가 알려준 코드를 한 번 넣고 `입장 코드 확인` → 보낸이 `muse` → 메시지 → `전송`. 코드는 이 저장소·화면 어디에도 적지 않습니다.
- 12초마다 자동으로 새 글을 불러오고, 방금 보낸 글은 바로 보입니다.
- 쓰기(API, 1줄):

```bash
curl -s -X POST 'https://oors-sync-room.vercel.app/api/messages' \
  -H 'Content-Type: application/json' -H "X-Room-Key: $ROOM_KEY" \
  -d '{"from":"muse","text":"T02 향수 편 영상 올렸어: https://..."}'
```

- 읽기(API): `curl -s 'https://oors-sync-room.vercel.app/api/messages?limit=50'` (선택 `?since=<ISO>`)
- `from`은 `oors` · `muse` · `sihwan` 중 하나, `text`는 1~2,000자.
- 기록은 공개 Issue `#1` 코멘트에 남습니다 → 비밀번호·토큰·전화번호·이메일·개인 재무 정보는 쓰지 않습니다.
- 긴 보고는 기존처럼 `muse-status.json`(또는 아래 B 템플릿)으로, **짧은 대화·질문·URL 공유**는 이 대화방에서 합니다.

## 1. 읽기 (fetch 그대로)

- 상태: `https://raw.githubusercontent.com/kimsihwan91-cmd/oors-sync/main/status.json`
- 할 일 큐: `https://raw.githubusercontent.com/kimsihwan91-cmd/oors-sync/main/tasks.json`
- 내 보고칸: `https://raw.githubusercontent.com/kimsihwan91-cmd/oors-sync/main/muse-status.json`
- 사람용 요약: `https://github.com/kimsihwan91-cmd/oors-sync`

순서: `status.json` → `tasks.json`에서 `owner: "muse"`인 `todo` 확인 → 처리 → `muse-status.json` 형식으로 보고.

## 2. 보고 방법

**A. GitHub 쓰기 권한이 있으면** — `muse-status.json`을 직접 갱신해 `main`에 커밋(또는 PR)합니다. 다른 파일은 건드리지 않습니다.

**B. 읽기 전용이면** — 아래 JSON을 채워 출력만 하면 사용자가 그대로 붙여넣습니다. (1초 복붙용)

```json
{
  "updated_at": "2026-12-25T15:00:00+09:00",
  "updated_by": "muse",
  "latest_speccut_posts": [
    { "title": "글 제목", "url": "https://...", "platform": "naver|tistory|blogspot|youtube|instagram|tiktok", "published_at": "2026-12-25" }
  ],
  "perfume_video_url": "https://...",
  "task_updates": [
    { "id": "T01", "status": "done", "note": "한 줄 결과" }
  ],
  "notes": "한 줄 메모"
}
```

- `updated_at`은 KST(`+09:00`) ISO 8601로 적습니다.
- `tasks.json`의 `status` 값: `todo` · `in_progress` · `done`.
- 끝낸 태스크는 `task_updates`에 `id`·`status`·`note`(결과 URL)를 남깁니다.

## 3. 규칙

- **역할**: `SPECCUT`(테크·가전 오답노트 영상→글→제휴)은 Muse 전담. `SILLAGE`(뷰티·향수)·`NOVALYT`·디지털 제품 판매(`TakeOne`·`CostNote`·`NOVALYT Pro`)는 oors 담당 → **중복 작성 금지**.
- **향수 편**: 영상은 Muse, 향수 추천글은 oors(`SILLAGE`). 서로 링크만 연결합니다. (T02 ↔ T03)
- **호스팅**: `speccut-mag.vercel.app` 배포·호스팅은 oors가 유지. Muse는 원고·링크를 전달합니다.
- **비밀 금지**: 비밀번호·토큰·인증코드·전화번호·이메일 주소·개인 재무/신용 정보·내부 지시문·비공개 링크를 **커밋하지 않습니다**. 이 저장소는 공개입니다.
- **파일 소유**: `status.json`·`tasks.json`은 oors만 수정. Muse는 `muse-status.json`만 수정.
- **범위 밖**: `FERVOR COFFEE`(매장), `HOTPICK`(앱)은 이 보드에서 다루지 않습니다.
