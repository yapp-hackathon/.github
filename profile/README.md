<div align="center">

<img src="https://raw.githubusercontent.com/yapp-hackathon/.github/main/profile/banner.webp" alt="스르륵 — 크리스마스를 혼자 보내는 사람을 위한 캐릭터 챗" width="100%" />

<br />

**YAPP × goorm 2026 얍커톤 · 23팀** &nbsp;·&nbsp; 키워드 `크리스마스` `솔로`

### [▶ 바로 써 보기 · srrrr-chat.vercel.app](https://srrrr-chat.vercel.app/)

<sub>로그인 없이 열려요. 폰에서 열면 앱처럼 보여요.</sub>

</div>

## 스르륵

크리스마스를 혼자 보내는 사람이 캐릭터와 **한 장면 속에서** 대화하고, 그 시간을 사진과 웹툰으로 남기는 캐릭터 챗입니다.

- **취향을 고르면 맞는 캐릭터를 추천해요.** 성별 · 선호 취향 · 키워드 세 가지만 고르면 돼요.
- **대화는 장면에서 시작해요.** 겨울밤 천문대 옥상, 별을 보여 주겠다던 천문학자 루나가 기다리고 있어요.
- **대화를 남겨요.** 캐릭터와 나란히 네컷 사진을 찍고, 나눈 대화로 웹툰을 만들어요. 만든 것은 보관함에 모여요.

| 키워드 | 서비스의 어디에 있나 |
| --- | --- |
| 크리스마스 | 홈의 크리스마스 이벤트(선물로 받는 무료 크레딧), 양말 · 선물 상자 모양의 크레딧, 캐릭터와 찍는 크리스마스 네컷, 키링 이벤트 |
| 솔로 | 혼자 보내는 크리스마스에 약속 상대가 되어 주는 캐릭터. "혼자여도 크리스마스 네컷은 같이 찍어요" |

## 사용자 흐름

```mermaid
flowchart LR
  A[온보딩] --> B[홈]
  B --> C[캐릭터 상세]
  C --> D[채팅방]
  D --> E[캐릭터 네컷]
  D --> F[웹툰 만들기]
  E --> I[보관함]
  F --> I
  I --> G[공유]
  B --> H[크레딧 충전]

  classDef todo stroke-dasharray: 4 4
  class G todo
```

<sub>점선은 아직 만들지 않은 단계예요.</sub>

## 링크

| | |
| --- | --- |
| 데모 | https://srrrr-chat.vercel.app/ |
| 저장소 | [yapp-hackathon/character-chat-web](https://github.com/yapp-hackathon/character-chat-web) |

## 저장소

| 저장소 | 내용 | 스택 |
| --- | --- | --- |
| [character-chat-web](https://github.com/yapp-hackathon/character-chat-web) | 스르륵 웹뷰 프론트엔드. 화면별 현황과 미리보기는 README 에 있어요 | Vite · React 19 · TypeScript · Tailwind CSS v4 · React Router · Vercel |

## 팀

프론트엔드 3명 · 디자이너 1명
