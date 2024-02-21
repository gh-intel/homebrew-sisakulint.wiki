## Rules to point out when password is directly hard-coded in the password area

### Problematic code:

```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: "example.com/owner/image"
      credentials:
        username: user
        password: "hardcodedPassword123"
    services:
      redis:
        image: redis
        credentials:
          username: user
          password: "anotherHardcodedPassword456"
    steps:
      - run: echo 'hello'
```

### Correct code:
```yaml
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: "example.com/owner/image"
      credentials:
        username: ${{ github.actor }}
        password: ${{ secrets.github_token }}
    services:
      redis:
        image: redis
        credentials:
          credentials:
            username: ${{ github.actor }}
            password: ${{ secrets.github_token }}
    steps:
      - run: echo 'hello'
```

### Analysis:
```bash
[
  {
    "message": "Password found in container section, do not paste password direct hardcode",
    "position": "container.credentials.password",
    "type": "credential_violation"
  }
]
```

### Rationale:
このルールは単純でpasswordエリアにpasswordがダイレクトハードコードしている場合に指摘するルールです。

### Exceptions: