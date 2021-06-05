# 😄 Team Rule


## 1. 생활 규칙(routine)

* **am 10:00** 회의 진행, 금일 해야할 일들을 이슈카드에 작성
* **pm 12:00** 점심 시간 (1시간)
* **pm 06:00** 저녁 시간 (1시간)
* **pm 09:00** 금일 코드 리뷰 + (월,목) KPT 팀회고 작성
* **pm 10:00** 금일 개인 회고록, Dev Log 작성
* **am 02:30** 이후로 코딩을 하지 않는다(건강 챙기기!)

<br/>

## 2. Git Branch 규칙

(Dev Branch에서) $git checkout -b [페이지]<br/>

> 예시: $git checkout -b Workspace

<br/>

## 3. Commit 규칙

[Action] #[이슈번호] [commit 내용]

> 예시: Add #9 logo to header

<br/>

## 4. Task Card 제목 규칙

[Client or Server] [마일스톤] - 작업 내용

> 예시: [Client] [Common] - Board Page 게시판 추가

<br/>

## 5. ESlint & Prettier

### .eslintrc.js

```js
module.exports = {
	parser: '@typescript-eslint/parser',
	extends: ['plugin:react/recommended', 'plugin:@typescript-eslint/recommended'],
	parserOptions: {
		ecmaVersion: 2018,
		sourceType: 'module',
		ecmaFeatures: {
			jsx: true,
		},
	},
	rules: {
		'no-empty': 'error', // 빈 블록문을 지양한다.
		'default-case': 'error', // switch 문에 default가 포함되어야 한다.
		'default-case-last': 'error', // switch 문에 default가 항상 마지막에 작성되어야 한다.
		'dot-notation': 'error', // dot-notation으로 작성이 가능한 구문은 braket-notation을 사용하지 않아야한다.
		'eqeqeq': ['error', 'always'], // '==' 밎 '!=' 사용을 지양한다.
		'prefer-template': 'error', // 문자열 연결 연산자를 지양하고 템플릿 리터럴을 사용한다.
	},
	settings: {
		// 서버 코드에서는 아래의 react 부분 지우고 사용한다
		react: {
			version: 'detect',
		},
	},
};
```

### .prettierrc.json

```json
{
  "printWidth": 120,
  "tabWidth": 2,
  "singleQuote": true,
  "trailingComma": "all",
  "bracketSpacing": true, 
  "semi": true,
  "useTabs": true,
  "arrowParens": "avoid",
}
```