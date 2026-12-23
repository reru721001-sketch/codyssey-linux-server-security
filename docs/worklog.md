# 서버 문단속 실습 시범 기록

> WSL 2 practice에서 실행한 예시다. 개인 제출 시 직접 실행한 출력과 본인의 선택 이유 및 사전 복구 계획으로 교체한다. 아래 설정 명령은 새 환경 기준이며 기존 환경에 일괄 재실행하지 않는다.

## 작업 순서

1. student 계정으로 Ubuntu 22.04 x86_64에서 시작했다. 제공 ZIP을 풀어 ELF 형식을 확인하고 `sudo apt-get install -y acl`로 ACL 도구를 설치했다.
2. 기존 /srv/practice는 유지하고 별도 경로에 역할 계정, 그룹, 권한과 환경 변수를 구성했다. 새 파일의 기본 ACL도 검사했다.
3. 과제에서 지정한 시험 값을 임시 파일을 통해 설치했다. sudoers를 검사한 후 일반 사용자로 6초간 실행했다. 앱이 메모리와 CPU 사용량을 늘리므로 확인 후 종료했다.
4. 네트워크 복구 계획을 기록했다. 기존 패키지 목록의 다운로드 주소가 404를 반환해 `sudo apt-get update`로 갱신했다.

## 선택 이유 예시

- UFW가 이미 설치돼 있고 두 TCP 규칙과 기본 인바운드 정책을 한 화면에서 확인할 수 있다.
- 절대 경로를 사용하면 로그인 위치가 달라져도 같은 파일을 찾는다. 포트 고정은 앱과 방화벽 사이의 불일치를 막는다.
- 키 값은 저장소 이력과 셸 기록에 복제될 수 있어 문서에는 경로와 권한만 남겼다.
- root 원격 로그인을 막으면 공격자가 잘 알려진 관리자 계정에 반복적으로 로그인을 시도해 곧바로 최고 권한을 얻을 위험을 줄인다.

5. UFW 규칙을 먼저 추가하고 활성화했다. `sudo apt-get install -y --no-install-recommends openssh-server` 후 SSH 설정을 백업하고 포트와 인증 정책을 변경했다. 암호 인증도 차단했으므로 실제 원격 로그인에는 별도의 공개 키 등록이 필요하다.
6. WSL 콘솔에서 두 허용 규칙과 테스터 ACL을 각각 제거하고 다시 적용했다.

## 결과 확인

|항목|확인 명령어|결과|
|---|---|---|
|SSH 설정 및 리슨|sudo sshd -T, ss -tlnH|20022, permitrootlogin no|
|방화벽|sudo ufw status verbose|활성, TCP 20022·15034만 허용|
|역할|id agent-admin, id agent-dev, id agent-test|공용 3명, 핵심 2명|
|관리자 권한|sudo visudo -cf /etc/sudoers, sudo -iu agent-admin sudo -n ufw status|검사 성공, 상태 조회 성공|
|공용 접근|sudo -u agent-test ls -l upload_files|조회 성공, 생성과 수정 거부|
|보호 경로|sudo -u agent-test ls api_keys, sudo -u agent-test ls /var/log/agent-app|모두 거부|
|ACL| getfacl -p upload_files |일반과 기본 모두 테스터 r-x|
|키와 로그|sudo ls -l api_keys/secret.key, ls -ld /var/log/agent-app|agent-core, 0640과 2770|
|새 로그인 셸|sudo -iu agent-admin env|AGENT_ 변수 4개 확인|
|시작 점검|ps -u agent-admin, ss -tlnH|Agent READY, 앱 2개, 0.0.0.0:15034 확인 후 종료|


## 네트워크 변경 전 복구 계획 예시

WSL 콘솔을 유지한다. 접속이 끊기면 PowerShell에서 `wsl -d practice -u student`로 들어간다. 최초 상태는 SSH 서버 미설치, UFW 비활성, 사용자 규칙 없음이다.

- SSH 설치 후 설정을 `sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.before-agent`로 백업한다. 변경 뒤 `sudo sshd -t`가 실패하면 재시작하지 않는다. 장애 시 `sudo service ssh stop` 후 백업을 원래 경로로 복사하고 실습용 설정 파일 /etc/ssh/sshd_config.d/00-agent.conf를 제거한다. `sudo sshd -t`로 검사하고 원래처럼 서버는 중지 상태로 둔다.
- 방화벽 장애 시 콘솔에서 아래 두 규칙을 삭제하고 `sudo ufw disable`로 초기 상태를 복원한다. 보너스에서는 UFW를 켜 둔 채 콘솔에서 규칙만 삭제하고 재적용한다. SSH 포트는 유지한다.
- ACL은 이미 설정한 상태에서 복구 예시를 작성했다. /srv/agent-app에서 실습 파일을 추가하지 않는 동안 아래 순서로 테스트하고 getfacl로 확인한다.

|대상|되돌리기|재적용|
|---|---|---|
|SSH 허용|sudo ufw delete allow 20022/tcp|sudo ufw allow 20022/tcp|
|앱 허용|sudo ufw delete allow 15034/tcp|sudo ufw allow 15034/tcp|
|테스터 ACL|sudo setfacl -x u:agent-test,d:u:agent-test upload_files|sudo setfacl -m u:agent-test:r-x,d:u:agent-test:r-x upload_files|

## 계정과 디렉토리 준비

~~~text
+ set -eu
+ id
uid=1000(student) gid=1000(student) groups=1000(student),27(sudo)
+ uname -m
x86_64
+ dpkg-query -W acl ufw iproute2
acl	2.3.1-1
iproute2	5.15.0-1ubuntu2
ufw	0.36.1-4ubuntu0.1
+ sudo ufw status
Status: inactive
+ sudo ufw show added
Added user rules (see 'ufw status' for running firewall):
(None)
+ for g in agent-common agent-core
+ sudo groupadd agent-common
+ for g in agent-common agent-core
+ sudo groupadd agent-core
+ for u in agent-admin agent-dev agent-test
+ sudo useradd -m -s /bin/bash -N -g users -G agent-common agent-admin
+ for u in agent-admin agent-dev agent-test
+ sudo useradd -m -s /bin/bash -N -g users -G agent-common agent-dev
+ for u in agent-admin agent-dev agent-test
+ sudo useradd -m -s /bin/bash -N -g users -G agent-common agent-test
+ for u in agent-admin agent-dev
+ sudo usermod -aG agent-core agent-admin
+ for u in agent-admin agent-dev
+ sudo usermod -aG agent-core agent-dev
+ id agent-admin
uid=1003(agent-admin) gid=100(users) groups=100(users),1004(agent-common),1005(agent-core)
+ id agent-dev
uid=1004(agent-dev) gid=100(users) groups=100(users),1004(agent-common),1005(agent-core)
+ id agent-test
uid=1005(agent-test) gid=100(users) groups=100(users),1004(agent-common)
+ getent group agent-common agent-core
agent-common:x:1004:agent-admin,agent-dev,agent-test
agent-core:x:1005:agent-admin,agent-dev
+ sudo install -d -m 0755 /srv/agent-app
+ cd /srv/agent-app
+ sudo install -d -g agent-common -m 2770 upload_files
+ sudo install -d -g agent-core -m 2770 api_keys /var/log/agent-app
+ sudo setfacl -m u:agent-test:r-x,d:u:agent-test:r-x,d:g::rwx,d:o::--- upload_files
+ getfacl -p upload_files
# file: upload_files
# owner: root
# group: agent-common
# flags: -s-
user::rwx
user:agent-test:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:agent-test:r-x
default:group::rwx
default:mask::rwx
default:other::---

+ sudo -u agent-dev touch upload_files/check.txt
+ sudo -u agent-test ls -l upload_files
total 0
-rw-rw----+ 1 agent-dev agent-common 0 Dec 22 12:35 check.txt
+ sudo -u agent-test touch upload_files/check.txt
touch: cannot touch 'upload_files/check.txt': Permission denied
+ sudo -u agent-test touch upload_files/new.txt
touch: cannot touch 'upload_files/new.txt': Permission denied
+ sudo -u agent-test ls api_keys
ls: cannot open directory 'api_keys': Permission denied
+ sudo -u agent-test ls /var/log/agent-app
ls: cannot open directory '/var/log/agent-app': Permission denied
+ sudo -u agent-dev unlink upload_files/check.txt
+ ls -ld upload_files api_keys /var/log/agent-app
drwxrws---  2 root agent-core   4096 Dec 22 12:35 /var/log/agent-app
drwxrws---  2 root agent-core   4096 Dec 22 12:35 api_keys
drwxrws---+ 2 root agent-common 4096 Dec 22 12:35 upload_files
+ printf '%s\n' 'export AGENT_HOME=/srv/agent-app' 'export AGENT_PORT=15034' 'export AGENT_UPLOAD_DIR=/srv/agent-app/upload_files' 'export AGENT_KEY_PATH=/srv/agent-app/api_keys'
+ sudo tee /etc/profile.d/agent-app.sh
export AGENT_HOME=/srv/agent-app
export AGENT_PORT=15034
export AGENT_UPLOAD_DIR=/srv/agent-app/upload_files
export AGENT_KEY_PATH=/srv/agent-app/api_keys
+ sudo -iu agent-admin env
+ grep '^AGENT_'
AGENT_UPLOAD_DIR=/srv/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/srv/agent-app/api_keys
AGENT_HOME=/srv/agent-app
+ cd -
[로컬 작업 경로 생략]
+ sudo install -m 0755 제공자료/agent-app-linux-x86 /srv/agent-app/
+ file /srv/agent-app/agent-app-linux-x86
/srv/agent-app/agent-app-linux-x86: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=d3d060968c2b8c41aa17bbc6e127f0d462c98025, stripped
~~~

## 키 설치, sudoers와 앱 점검

~~~text
+ set -eu
++ mktemp
+ tmp=/tmp/tmp.ii2MWaLiWZ
+ trap 'rm -f "$tmp"' EXIT
+ python3 -c 'import re; print(re.search(r"그 안에 (\w+)라는 글자",open("분야.md").read()).group(1))'
+ sudo install -m 0640 -g agent-core /tmp/tmp.ii2MWaLiWZ /srv/agent-app/api_keys/secret.key
+ ls -l /srv/agent-app/api_keys/secret.key
+ sudo ls -l /srv/agent-app/api_keys/secret.key
-rw-r----- 1 root agent-core 19 Dec 22 12:35 /srv/agent-app/api_keys/secret.key
+ printf '%s\n' 'agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw status'
+ sudo visudo -cf /tmp/tmp.ii2MWaLiWZ
/tmp/tmp.ii2MWaLiWZ: parsed OK
+ sudo install -m 0440 /tmp/tmp.ii2MWaLiWZ /etc/sudoers.d/agent-admin
+ sudo visudo -cf /etc/sudoers
/etc/sudoers: parsed OK
/etc/sudoers.d/README: parsed OK
/etc/sudoers.d/agent-admin: parsed OK
/etc/sudoers.d/student: parsed OK
+ sudo -iu agent-admin sudo -n ufw status
Status: inactive
+ sudo -iu agent-admin timeout 6s stdbuf -oL /srv/agent-app/agent-app-linux-x86
+ pid=295
+ sleep 2
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1003)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [OK]
   ... Port 15034 is available.
[5/5] Verifying Log Permission            [OK]
   ... Log directory is writable: /var/log/agent-app
------------------------------------------------------------
All Boot Checks Passed!
Agent READY
2026-12-22 12:35:51,878 [INFO] [SafetyGuard] Process priority lowered (nice=10).
2026-12-22 12:35:51,879 [INFO] Agent listening at port 15034
2026-12-22 12:35:51,879 [INFO] === Agent Worker Started ===
2026-12-22 12:35:51,880 [INFO]    > Cycle: 0 -> 256MB/Lv10 -> 0
2026-12-22 12:35:51,880 [INFO] --- Step Info: Mode=UP, CPU Lv=1, Mem=0MB ---
2026-12-22 12:35:51,900 [INFO] [Memory] Increasing... (+25 MB) Total: 25 MB
2026-12-22 12:35:51,901 [INFO] [CPU] Occupy core for 1s (Level 1)
+ ps -u agent-admin -o pid,ppid,comm,args
    PID    PPID COMMAND         COMMAND
    298     297 timeout         timeout 6s stdbuf -oL /srv/agent-app/agent-app-linux-x86
    304     298 agent-app-linux /srv/agent-app/agent-app-linux-x86
    305     304 agent-app-linux /srv/agent-app/agent-app-linux-x86
+ ss -tlnH 'sport = :15034'
LISTEN 0      1      0.0.0.0:15034 0.0.0.0:*
+ wait 295
2026-12-22 12:35:53,906 [INFO] --- Step Info: Mode=UP, CPU Lv=2, Mem=25MB ---
2026-12-22 12:35:53,943 [INFO] [Memory] Increasing... (+25 MB) Total: 50 MB
2026-12-22 12:35:53,944 [INFO] [CPU] Occupy core for 2s (Level 2)
2026-12-22 12:35:56,949 [INFO] --- Step Info: Mode=UP, CPU Lv=3, Mem=50MB ---
2026-12-22 12:35:56,984 [INFO] [Memory] Increasing... (+25 MB) Total: 75 MB
2026-12-22 12:35:56,985 [INFO] [CPU] Occupy core for 3s (Level 3)
+ test 124 = 124
+ ss -tlnH 'sport = :15034'
+ rm -f /tmp/tmp.ii2MWaLiWZ
~~~

## 방화벽, SSH와 복구 실습

~~~text
+ set -eu
+ sudo ufw allow 20022/tcp
Rules updated
Rules updated (v6)
+ sudo ufw allow 15034/tcp
Rules updated
Rules updated (v6)
+ sudo ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)
+ sudo ufw --force enable
Firewall is active and enabled on system startup
+ sudo ufw status verbose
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

+ sudo -iu agent-admin sudo -n ufw status
Status: active

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW       Anywhere                  
15034/tcp                  ALLOW       Anywhere                  
20022/tcp (v6)             ALLOW       Anywhere (v6)             
15034/tcp (v6)             ALLOW       Anywhere (v6)             

+ sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.before-agent
+ printf '%s\n' 'Port 20022' 'PermitRootLogin no' 'PasswordAuthentication no' 'KbdInteractiveAuthentication no'
+ sudo tee /etc/ssh/sshd_config.d/00-agent.conf
Port 20022
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
+ sudo mkdir -p /run/sshd
+ sudo sshd -t
+ sudo sshd -T
+ grep -E '^(port|permitrootlogin|passwordauthentication) '
port 20022
permitrootlogin no
passwordauthentication no
+ sudo service ssh restart
 * Restarting OpenBSD Secure Shell server sshd
   ...done.
+ ss -tlnH 'sport = :20022'
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
LISTEN 0      128       [::]:20022    [::]:*
+ cd /srv/agent-app
+ sudo ufw delete allow 20022/tcp
Rule deleted
Rule deleted (v6)
+ sudo ufw delete allow 15034/tcp
Rule deleted
Rule deleted (v6)
+ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
+ sudo ufw allow 20022/tcp
Rule added
Rule added (v6)
+ sudo ufw allow 15034/tcp
Rule added
Rule added (v6)
+ sudo ufw status verbose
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

+ sudo setfacl -x u:agent-test,d:u:agent-test upload_files
+ getfacl -p upload_files
# file: upload_files
# owner: root
# group: agent-common
# flags: -s-
user::rwx
group::rwx
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:mask::rwx
default:other::---

+ sudo setfacl -m u:agent-test:r-x,d:u:agent-test:r-x upload_files
+ getfacl -p upload_files
# file: upload_files
# owner: root
# group: agent-common
# flags: -s-
user::rwx
user:agent-test:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:agent-test:r-x
default:group::rwx
default:mask::rwx
default:other::---

+ ss -tlnH 'sport = :20022'
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
LISTEN 0      128       [::]:20022    [::]:*
~~~
