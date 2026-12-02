# 산울림 청년 퀘스트

8비트 게임 스타일의 청년 활동 성향 테스트 페이지입니다. 8개 스테이지에 답하면 **청소년활동가 · 산울림 청년크루 · 청년 동아리** 중 하나의 클래스가 나오고, 결과에 맞는 모집 링크로 연결됩니다.

| 결과 | 연결되는 곳 |
|---|---|
| 청년 동아리 (모집 중) | ① 2027 청년 동아리 모집 공고(노션) ② 산울림 청년 활동 정보 신청서(구글폼) |
| 청소년활동가 · 산울림 청년크루 (모집 예정) | 산울림 청년 활동 정보 신청서(구글폼) + "지금 모집 중인 청년 동아리" 사이드 퀘스트 |

모든 화면 아래에 산울림청소년센터 소개 페이지 링크가 있습니다.

- 배포 주소: https://sanullim-youth-quest.vercel.app/
- GitHub 저장소: https://github.com/sdis888-ops/sanullim-youth-quest (Vercel 팀 echoyouth 에 연결, main 에 올리면 자동 배포)

## 파일 구성

```
index.html      페이지 전체 (디자인·문항·결과·링크 설정)
favicon.svg     브라우저 탭 아이콘
og-image.png    카카오톡·인스타 DM 공유 미리보기 이미지 (1200×630)
fonts/          갈무리 픽셀 글꼴 (SIL OFL 1.1)
```

## 링크 바꾸는 곳

`index.html` 아래쪽 `<script>` 맨 위의 `CONFIG` 만 고치면 됩니다.

```js
var CONFIG = {
  clubRecruitUrl: "노션 모집 공고 주소",
  infoFormUrl: "구글폼 응답 링크 (.../viewform)",
  infoFormResultEntry: "entry.숫자",   // 선택: 테스트 결과 자동 선택
  centerUrl: "https://sanullim-youth-center.vercel.app/",
  recruiting: { a: false, b: false, c: true },   // a 청소년활동가 · b 청년크루 · c 청년 동아리
  recruitUrl: { a: "", b: "", c: "" }
};
```

- **구글폼이 아직 비어 있으면** 신청서 버튼이 "준비 중"으로 회색 처리됩니다.
- **청소년활동가·청년크루 모집이 열리면** `recruiting` 의 해당 값을 `true` 로, `recruitUrl` 에 모집 공고 주소를 넣으면 결과 화면이 "NEW! 모집 중"으로 바뀝니다.

## 구글폼 (2026-12-02 생성 완료, 내 드라이브에 저장됨)

- 응답 링크: https://docs.google.com/forms/d/e/1FAIpQLScWkWSf6aD0uZi4PCeEuMF8Mz_poQzU5f0s5ZC2e1NOb2ck_w/viewform
- 편집 링크: https://docs.google.com/forms/d/1ky2Mipn_k5ylySpXpKdlBrrjCaqspeDZK8NTBhVkDck/edit
- 응답 시트: https://docs.google.com/spreadsheets/d/1aDiKzMa2oJ5kbi5Dm8hfknt3pzappfx5t6Gw4JVmgD8/edit
- 결과 미리채우기 번호: `entry.1159333403` (이미 `CONFIG` 에 들어가 있음)

새로 다시 만들어야 할 때:
`2027년/구글폼_산울림 청년 활동 정보 신청서_생성스크립트.txt` 를 script.google.com 에서 실행하면 폼과 응답 시트가 한 번에 만들어집니다. 실행 로그에 나온 **응답 링크**와 **결과 미리채우기 번호**를 위 `CONFIG` 에 붙여 넣으세요.

## GitHub · Vercel 배포 (처음 한 번)

1. **GitHub** 로그인 → 오른쪽 위 `+` → **New repository**
   - Repository name: `sanullim-youth-quest` · Public → **Create repository**
2. 새 저장소 화면에서 **uploading an existing file** 클릭 → 이 폴더 안의 파일과 `fonts` 폴더를 통째로 끌어다 놓기 → **Commit changes**
3. **Vercel** (vercel.com) 에 GitHub 계정으로 로그인 → **Add New… → Project**
   → `sanullim-youth-quest` **Import** → Framework Preset **Other** 그대로 → **Deploy**
4. 1분 뒤 `https://sanullim-youth-quest.vercel.app` 같은 주소가 나옵니다.
   - 주소가 다르게 나오면 `index.html` 맨 위 `og:url`, `og:image` 두 줄의 주소를 실제 주소로 바꿔 주세요. (카카오톡 미리보기용)

## 수정할 때

GitHub 저장소에서 `index.html` 을 열고 연필(✏️) 버튼으로 고친 뒤 **Commit changes** 를 누르면 Vercel 이 자동으로 다시 배포합니다.

카카오톡 미리보기가 예전 그대로면 [카카오 공유 디버거](https://developers.kakao.com/tool/debugger/sharing)에서 주소를 넣고 캐시 초기화를 해 주세요.

## 기타

- 결과 공유 링크는 `주소?r=c` 형태라, 친구가 열면 "친구가 공유한 결과" 화면과 **나도 테스트하기** 버튼이 보입니다.
- 키보드 1·2·3 으로도 답을 고를 수 있고, 움직임 줄이기 설정을 켠 기기에서는 애니메이션이 꺼집니다.
