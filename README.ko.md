# SC4J 모드 목록

[English](README.md) | **한국어**

`mods.json`은 [SC4J](https://github.com/fogofwarlabs/sc4j/blob/main/README.ko.md) 런처가 모드 설치에서 보여 주는 모드 목록입니다. 런처는 `main`에서 이 파일을 읽고, 모드를 그 저장소의 GitHub 릴리즈에서 설치합니다. 목록에 없는 모드는 저장소를 입력해 설치할 수 있습니다.

## 형식

```json
{
  "format": 1,
  "mods": [
    {"name": {"en": "My Mod", "ko": "내 모드"}, "repository": "owner/my-mod", "description": {"en": "...", "ko": "..."}}
  ]
}
```

| 필드 | 필수 | 값 |
|---|---|---|
| `format` | 예 | `1` |
| `mods` | 예 | 항목, 런처에 보이는 순서 |
| `name` | 예 | 보이는 이름, 모드 매니페스트처럼 언어별: `{"en": "...", "ko": "..."}` |
| `repository` | 예 | GitHub `owner/repo` |
| `description` | 아니요 | 짧은 설명, `name`처럼 언어별 |

- 언어 키는 `en`, `ko`, `pt-BR` 같은 언어 코드입니다.
- 각 텍스트는 비어 있지 않고 앞뒤 공백 없는 한 줄입니다.
- 다른 키는 쓸 수 없습니다.
- 이름(`en` 텍스트, 없으면 첫 텍스트)과 저장소는 대소문자 구분 없이 중복될 수 없습니다.

## 모드 추가

1. 모드의 각 버전을 초안이나 사전 릴리즈가 아닌 GitHub 릴리즈로 내고, `v1.2.0`처럼 버전으로 태그를 붙입니다.
2. 모드 jar `<id>.jar`(`<id>`는 그 `sc4j-mod.json`의 id)와 `sha256sum` 출력을 담은 체크섬 파일 `<id>.jar.sha256`을 첨부합니다.
3. `mods.json`에 항목을 추가하는 풀 리퀘스트를 엽니다.
4. 풀 리퀘스트의 `validate` 검사는 `python3 scripts/validate_mods.py`를 실행하며 통과해야 합니다. 풀 리퀘스트를 열기 전에 로컬에서 실행해 봅니다.

## 라이선스

[Apache License 2.0](LICENSE). 목록의 각 모드는 자기 라이선스를 따릅니다.
