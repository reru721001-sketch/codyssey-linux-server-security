# Linux 서버 접속과 권한 관리 실습

여러 사람이 함께 쓰는 서버에서 **어떤 포트로 접속할 수 있고, 접속한 뒤에는 어떤 파일을 다룰 수 있는지** 확인한 시범 실습입니다.
[지난 계정·권한 실습](https://github.com/reru721001-sketch/linux-permission-lab)에 이어 이번에는 같은 그룹에 속한 개발자와 테스터의 쓰기 권한을 다르게 설정했습니다.

- Ubuntu 22.04 (WSL2), 작업 계정 `student` (sudo 가능한 일반 계정)
- 실습 디렉토리 `/srv/agent-app`
- 역할 계정 `agent-admin`(관리자), `agent-dev`(개발자), `agent-test`(테스터)

| 문서 | 내용 |
|---|---|
| [docs/worklog.md](docs/worklog.md) | 작업 순서, 점검표, 복구 절차와 실제 실행 출력 |

> 아래는 수행 내역서에서 목표별로 고른 기록입니다. `$`는 실행한 명령이고 그 아래는 출력입니다. 일부 출력은 필요한 줄만 발췌했습니다.

---

## 목표 1. SSH 접속과 방화벽 설정 확인

SSH 설정에 실제로 적용된 포트와 로그인 정책을 확인했습니다.

```console
$ sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication) '
port 20022
permitrootlogin no
passwordauthentication no
$ ss -tlnH 'sport = :20022'
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
LISTEN 0      128       [::]:20022    [::]:*
```

`permitrootlogin no`는 root로 직접 접속할 수 없다는 뜻입니다. `ss` 출력에서도 SSH가 20022번 포트에서 연결을 기다리고 있습니다.

```console
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW IN    Anywhere
15034/tcp                  ALLOW IN    Anywhere
20022/tcp (v6)             ALLOW IN    Anywhere (v6)
15034/tcp (v6)             ALLOW IN    Anywhere (v6)
```

허용 규칙은 네 줄이지만 포트는 두 개입니다. SSH용 20022와 앱용 15034가 IPv4와 IPv6에 각각 표시됩니다.

## 목표 2. 역할에 따라 그룹 나누기

```console
$ id agent-admin
uid=1003(agent-admin) gid=100(users) groups=100(users),1004(agent-common),1005(agent-core)
$ id agent-dev
uid=1004(agent-dev) gid=100(users) groups=100(users),1004(agent-common),1005(agent-core)
$ id agent-test
uid=1005(agent-test) gid=100(users) groups=100(users),1004(agent-common)
```

세 계정 모두 `agent-common`에 속합니다. 키와 로그를 다루는 `agent-core`에는 관리자와 개발자만 넣었습니다.

## 목표 3. 테스터가 공용 파일을 수정할 수 있는지 확인

`/srv/agent-app`에서 개발자가 빈 파일을 만들고 테스터가 그 파일을 조회한 뒤 수정 시각을 바꿔 봤습니다.

```console
$ sudo -u agent-dev touch upload_files/check.txt
$ sudo -u agent-test ls -l upload_files
total 0
-rw-rw----+ 1 agent-dev agent-common 0 Dec 22 12:35 check.txt
$ sudo -u agent-test touch upload_files/check.txt
touch: cannot touch 'upload_files/check.txt': Permission denied
$ sudo -u agent-test touch upload_files/new.txt
touch: cannot touch 'upload_files/new.txt': Permission denied
$ sudo -u agent-test ls api_keys
ls: cannot open directory 'api_keys': Permission denied
$ sudo -u agent-test ls /var/log/agent-app
ls: cannot open directory '/var/log/agent-app': Permission denied
```

테스터는 파일 목록을 볼 수 있지만 기존 파일의 수정 시각을 바꾸거나 새 파일을 만들 수 없습니다. 디렉토리에 설정한 ACL은 현재 접근을 제한하고, 기본 ACL은 새로 생기는 파일에도 제한을 이어 줍니다. 키와 로그 디렉토리에서는 목록 조회도 거부됐습니다.

## 목표 4. 일반 계정으로 앱 실행하기

새 로그인 셸에서 환경 변수 네 개를 확인하고 관리자 역할의 일반 계정으로 앱을 실행했습니다.

```console
$ sudo -iu agent-admin env | grep '^AGENT_'
AGENT_UPLOAD_DIR=/srv/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/srv/agent-app/api_keys
AGENT_HOME=/srv/agent-app
$ sudo -iu agent-admin timeout 6s stdbuf -oL /srv/agent-app/agent-app-linux-x86
[1/5] Checking User Account               [OK]
[2/5] Verifying Environment Variables     [OK]
[3/5] Checking Required Files             [OK]
[4/5] Checking Port Availability          [OK]
[5/5] Verifying Log Permission            [OK]
Agent READY
```

```console
$ ps -u agent-admin -o pid,ppid,comm,args
    PID    PPID COMMAND         COMMAND
    298     297 timeout         timeout 6s stdbuf -oL /srv/agent-app/agent-app-linux-x86
    304     298 agent-app-linux /srv/agent-app/agent-app-linux-x86
    305     304 agent-app-linux /srv/agent-app/agent-app-linux-x86
$ ss -tlnH 'sport = :15034'
LISTEN 0      1      0.0.0.0:15034 0.0.0.0:*
```

`timeout`은 실행 시간을 제한한 명령입니다. 앱 프로세스는 PID 304와 305 두 개이고, 305의 부모 번호가 304입니다. 실행 중 `0.0.0.0:15034`를 확인한 뒤 6초 제한에 따라 앱을 종료했습니다.

## 보너스. 설정을 되돌렸다가 다시 적용하기

WSL 콘솔에서 SSH 포트는 그대로 두고 방화벽 허용 규칙 두 개를 삭제한 뒤 다시 추가했습니다. 테스터의 일반 ACL과 기본 ACL도 제거한 뒤 복원했습니다.

[복구 실습 출력](docs/worklog.md#방화벽-ssh와-복구-실습)에서 `ufw status verbose`의 허용 목록과 `getfacl`의 두 줄(`user:agent-test:r-x`, `default:user:agent-test:r-x`)이 사라졌다가 다시 나타나는 것을 확인할 수 있습니다.
