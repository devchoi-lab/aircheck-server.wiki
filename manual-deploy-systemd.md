> **기록용 문서**
> 처음 서버를 손으로 세팅할 때(Java 직접 설치 + systemd로 JAR 실행) 배운 내용이다. 지금은 이 방식을 쓰지 않는다.
> 현재는 Docker Compose(nginx·app·db 컨테이너) + GitHub Actions 자동 배포다 — 저장소 README의 "배포" 참고.
> 저장소의 `docs/DEPLOYMENT.md`에서 학습 내용만 추려 옮겼다 (#158).

# 서버 수동 배포 (systemd 방식)

## 기본 명령어

| 명령어 | 설명 |
|--------|------|
| `sudo` | 관리자(root) 권한으로 실행. 시스템 설정 변경 시 필요 |
| `yum` | Yellowdog Updater Modified. Amazon Linux의 패키지 관리자 (Ubuntu는 apt, macOS는 brew) |
| `systemctl` | systemd 서비스 관리 명령어 (start/stop/restart/status/enable) |
| `chmod` | 파일 권한 변경. 600 = 소유자만 읽기/쓰기 |
| `chown` | 파일 소유자 변경 |
| `ssh` | Secure Shell. 원격 서버에 암호화된 접속 |
| `scp` | Secure Copy. SSH를 통한 파일 복사 (로컬 ↔ 서버) |
| `curl` | Client URL. URL로 HTTP 요청 보내기 |
| `-y` 옵션 | "설치할까요? [y/N]" 질문에 자동으로 yes |

---

## Lightsail

AWS의 간단한 VPS 서비스. EC2보다 설정이 쉽고 가격이 고정되어 있다.

## 방화벽

기본적으로 서버의 모든 포트는 막혀 있다. 필요한 포트만 열어야 외부에서 접속할 수 있다.

| 포트 | 용도 |
|------|------|
| 22 | SSH (서버 관리) |
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | Spring Boot 앱 (nginx 없이 직접 받을 때) |

## SSH 키

비밀번호 대신 키로 접속한다. 더 안전하고, Lightsail은 기본적으로 키 방식만 허용한다.

```bash
# 키 파일 권한: 본인만 읽기. 안 하면 "too open" 에러
chmod 600 ~/.ssh/<키파일>.pem

# -i = identity file, ec2-user = Amazon Linux 기본 유저
ssh -i ~/.ssh/<키파일>.pem ec2-user@<서버IP>
```

---

## Java 설치

Amazon Corretto는 AWS가 관리하는 무료 OpenJDK 배포판이다.

```bash
sudo yum install java-17-amazon-corretto -y
java -version
```

## MariaDB 설치와 보안 설정

MariaDB는 MySQL과 호환되는 무료 DB다.

```bash
sudo yum install mariadb105-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb   # 부팅 시 자동 시작

# DB와 앱 전용 유저 생성
sudo mysql -e "
CREATE DATABASE IF NOT EXISTS aircheck;
CREATE USER IF NOT EXISTS 'aircheck'@'localhost' IDENTIFIED BY '<DB_PASSWORD>';
GRANT ALL PRIVILEGES ON aircheck.* TO 'aircheck'@'localhost';
FLUSH PRIVILEGES;
"
```

설치 직후 기본 상태는 위험하다:
- root 비밀번호가 없다 → 설정
- 익명 사용자가 있다 → 삭제
- root가 원격 접속 가능 → localhost만 허용
- test DB가 있다 → 삭제

---

## /opt

`/opt`는 리눅스에서 추가 소프트웨어를 두는 관례적인 위치다. 앱 파일은 `/opt/aircheck`에 두고 소유자를 `ec2-user`로 바꿔야 업로드할 때 권한 에러가 안 난다.

```bash
sudo mkdir -p /opt/aircheck                     # -p = 중간 디렉터리도 생성
sudo chown ec2-user:ec2-user /opt/aircheck
```

---

## systemd 서비스

### 왜?
```
직접 java -jar로 실행하면:
- 터미널 닫으면 앱도 죽음
- 서버 재부팅하면 수동으로 다시 실행
- 앱이 크래시하면 그냥 죽어 있음

systemd로 등록하면:
✅ 재부팅 → 자동 시작
✅ 크래시 → 자동 재시작
✅ 로그 관리 (journalctl)
✅ start/stop/restart 명령 통일
```

(Docker로 옮긴 뒤에는 이 역할을 `restart: unless-stopped`와 `docker logs`가 한다.)

### 서비스 파일 — `/etc/systemd/system/aircheck.service`

```ini
[Unit]
Description=Aircheck Server
# 네트워크 준비된 후에 시작
After=network.target

[Service]
Type=simple
# root가 아닌 유저로 실행 (보안)
User=ec2-user
WorkingDirectory=/opt/aircheck
# -Xmx256m: JVM 최대 힙 256MB (512MB 서버에 맞춤)
ExecStart=/usr/bin/java -Xmx256m -jar /opt/aircheck/app.jar --spring.profiles.active=prod
# 종료되면 항상 재시작, 10초 대기 (바로 재시작하면 같은 에러로 무한루프 가능)
Restart=always
RestartSec=10
Environment=DB_PASSWORD=<DB_PASSWORD>

[Install]
# enable하면 부팅 시 자동 시작 (multi-user = 일반 서버 모드)
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload    # 서비스 파일을 다시 읽음
sudo systemctl enable aircheck  # 부팅 시 자동 시작
sudo systemctl start aircheck
sudo systemctl status aircheck  # active (running)이면 성공

sudo journalctl -u aircheck -f      # 실시간 로그 (-f = follow)
sudo journalctl -u aircheck -n 100  # 최근 100줄
```

---

## Fat JAR

`./gradlew :app:bootJar`는 앱 코드와 모든 라이브러리를 JAR 하나에 담는다(Fat JAR). 그래서 서버에는 Java만 있으면 `java -jar`로 실행된다.

```bash
./gradlew :app:bootJar
scp -i ~/.ssh/<키파일>.pem app/build/libs/app-*.jar ec2-user@<서버IP>:/opt/aircheck/app.jar
```

(지금은 이 JAR을 Docker 이미지 안에 넣어 ghcr.io로 배포한다.)
