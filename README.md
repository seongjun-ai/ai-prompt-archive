# 실전 AI 에이전트 세팅 & 프롬프트 아카이브

클로드·뮤즈·피클을 실제로 굴리는 세팅법과 그대로 복사해 쓰는 프롬프트 모음입니다.
GitHub Pages로 자동 배포됩니다: https://seongjun-ai.github.io/ai-prompt-archive/

## 레시피 추가하는 법 (DB 없음)

`data/recipes.json`에 항목 하나만 추가해서 푸시하면 웹사이트 카드가 자동으로 늘어납니다.

```json
{
  "id": "my-recipe",
  "category": "pickle",
  "title": "[피클] 레시피 제목",
  "summary": "한 줄 설명",
  "tags": ["예약", "자동화"],
  "steps": ["1단계", "2단계", "3단계"],
  "prompt": "그대로 복사해 쓰는 프롬프트 전문"
}
```

- `category`는 `pickle` / `muse` / `claude` / `combo` 중 하나입니다.
  - `pickle`: 피클(Pickle) / `muse`: Meta Muse / `claude`: 클로드(Claude) / `combo`: 자동화 조합
- `id`는 영문·숫자·하이픈만 사용하고 중복되지 않게 지어주세요.

## GitHub Pages 켜는 법 (최초 1회)

1. 레포 상단 **Settings** → 왼쪽 **Pages**
2. **Build and deployment → Source**에서 **Deploy from a branch** 선택
3. **Branch**를 `main`, 폴더를 `/(root)`로 선택하고 **Save**
4. 잠시 뒤 https://seongjun-ai.github.io/ai-prompt-archive/ 로 접속됩니다.
