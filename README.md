# utility-tools
3-in-1 Utility Tools (Private/Public switchable)

## 비공개 모드(선택)

- `PAGE_LOCKED`(또는 생성기의 `private_mode`)가 켜져 있을 때만 잠금 화면이 뜹니다. 지금은 꺼져 있어 모든 도구가 공개 상태로 동작합니다.
- 비밀번호는 소스에 평문으로 두지 않습니다. `CFG.access_pin_hash`에 PBKDF2-SHA256 해시만 넣습니다. 형식: `pbkdf2-sha256$<반복횟수>$<salt base64>$<hash base64>`
- 값이 비어 있으면 잠금 해제가 되지 않으므로, 비공개 모드를 켜기 전에 새 비밀번호 해시를 넣어야 합니다.
- 새 비밀번호 해시 만들기:

  ```bash
  python3 - <<'PY'
  import hashlib, base64, os
  pin = "새비밀번호"
  it = 300000
  salt = os.urandom(16)
  h = hashlib.pbkdf2_hmac('sha256', pin.encode(), salt, it, 32)
  print(f"pbkdf2-sha256${it}${base64.b64encode(salt).decode()}${base64.b64encode(h).decode()}")
  PY
  ```

- 공개 정적 사이트라 클라이언트 잠금은 완전한 보안 장치가 아닙니다. 정말 감춰야 하는 페이지는 배포 대상에서 빼는 것이 확실합니다.
