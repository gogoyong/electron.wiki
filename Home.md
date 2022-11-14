### **Git Commit Convention**

---

```bash
[type]: [subject] - [Issue #num] 

[body]

*ex) conf: ESLint, Prettier 설정 추가 - Issue #3*
```

[type] : commit의 타입

[subject] : commit의 제목

[body] : commit의 내용

[Issue] : 이슈 연결 (option 사항, PR을 기준으로 처음 1번만 작성)

- 영어, 한글 자유
- 제목은 간략하게 (기왕이면 `50자`이내)
- 제목 끝에 `.`금지
- 제목과 내용은 한 줄을 띄우기

|type | 종류 |
|---|---|  
|feat | 새로운 기능 추가|  
|fix | 버그 수정|  
|style | 컴포넌트 스타일 추가, 수정, 삭제|  
|docs | 문서 추가, 수정, 삭제|  
|refactor | 코드 리팩토링|  
|conf | 환경 설정|  
|chore | 그 외 자잘한 수정, 설정|  
|asset | 이미지 등 파일 추가|  
|rename | 폴더, 파일 이름 변경|  
|remove | 폴더, 파일 삭제|  


**참고자료**

[[좋은 git 커밋 메시지를 작성하기 위한 8가지 약속](https://djkeh.github.io/articles/How-to-write-a-git-commit-message-kor/)]

[[How to associate commits with Github issues](https://docs.devart.com/studio-for-sql-server/source-controlling-databases/associating-commits-with-github-issues.html)]

### **CSS Name Convention**

---

<aside>
💡 컴포넌트명_부품명

</aside>

id, class 이름 규칙:  Snake Case

### Issue #num

---

- Issue #13 # 평소 커밋시 사용 - 기능에 해당하는 이슈에 연결
- Close #14 # 이슈를 닫을 때 (일반 개발 이슈)
- Fix #15 # 이슈를 닫을 때 (버그 픽스 이슈)

### ****코드 컨벤션****

---

ESLint + Prettier 조합을 사용합니다.

**Prettier**

- .prettierrc
    
    ```jsx
    {
      "singleQuote": true,
      "semi": true,
      "useTabs": false,
      "tabWidth": 2,
      "trailingComma": "all",
      "printWidth": 120,
      "arrowParens": "always",
      "jsxSingleQuote": false
    }
    ```
    

**ESLint**

- .eslintrc.js
    
    ```jsx
    module.exports = {
      root: true,
      env: {
        browser: true,
        es2021: true,
      },
      extends: [
        'eslint:recommended',
        'plugin:react/recommended',
        'plugin:react/jsx-runtime',
        'airbnb',
        'plugin:prettier/recommended',
        'plugin:jsx-a11y/recommended',
        'plugin:react-hooks/recommended',
      ],
      parserOptions: {
        ecmaFeatures: {
          jsx: true,
        },
        ecmaVersion: 'latest',
        sourceType: 'module',
      },
      plugins: ['react', 'react-hooks', 'jsx-a11y'],
      rules: {
        'no-shadow': 'off',
        'no-plusplus': 'off',
        'linebreak-style': 'off',
        'arrow-body-style': 'off',
        'no-param-reassign': 'off',
        'no-use-before-define': 'off',
        'object-curly-newline': 'off',
        'prefer-arrow-callback': 'off',
        'no-underscore-dangle': 'warn',
        'import/prefer-default-export': 'warn',
        'import/extensions': 0,
        'import/no-unresolved': 0,
        'import/no-extraneous-dependencies': 0,
        'prettier/prettier': ['error', { endOfLine: 'auto' }],
        'react/prop-types': 0,
        'react/react-in-jsx-scope': 'off',
        'react/self-closing-comp': 'warn',
        'react/no-array-index-key': 'warn',
        'react/require-default-props': 'off',
        'react/jsx-props-no-spreading': 'off',
        'react/function-component-definition': 'off',
        'react-hooks/rules-of-hooks': 'error',
        'react-hooks/exhaustive-deps': 'warn',
        'jsx-a11y/no-noninteractive-element-interactions': 0,
      },
    };
    ```