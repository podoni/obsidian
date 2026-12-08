---
aliases:
tags:
  - dbeaver
publish: true
---
**TL;DR**
`-Xms`와 `-Xmx`는 **힙(Heap) 메모리**의 최소/최대 크기이고, `-XX:PermSize`와 `-XX:MaxPermSize`는 **클래스 메타데이터 영역(PermGen)** 의 초기/최대 크기입니다. 단, PermSize 계열은 **Java 8부터 사라졌기 때문에** 최신 DBeaver(Java 17/21 번들)에서는 의미가 없습니다.

---

## 1. 메모리 구조 한눈에 보기

```
JVM 메모리
├─ Heap (객체가 생성되는 공간)   ← -Xms / -Xmx 로 조절
└─ Non-Heap
   ├─ PermGen (Java 7 이하)     ← -XX:PermSize / -XX:MaxPermSize 로 조절
   └─ Metaspace (Java 8 이상)   ← -XX:MetaspaceSize / -XX:MaxMetaspaceSize 로 조절
```

비유하자면 힙은 **작업 책상**(데이터를 펼쳐놓는 공간), PermGen/Metaspace는 **책장**(프로그램이 사용하는 클래스 정보를 꽂아두는 공간)입니다.

---

## 2. 각 옵션 설명

| 옵션 | 의미 | 대상 |
|---|---|---|
| `-Xms` | 힙의 **초기** 크기 | 모든 Java 버전 |
| `-Xmx` | 힙의 **최대** 크기 | 모든 Java 버전 |
| `-XX:PermSize` | PermGen의 **초기** 크기 | Java 7 이하 |
| `-XX:MaxPermSize` | PermGen의 **최대** 크기 | Java 7 이하 |

> 대소문자: `-Xms`, `-Xmx`는 소문자 `m`, `-XX:PermSize`는 대소문자를 구분합니다. 소문자(`-xms`)로 쓰면 인식되지 않을 수 있으니 주의하세요.

---

## 3. 값을 변경하면 생기는 영향

### `-Xms` (초기 힙)

| 값을 올리면                                      | 값을 낮추면                                |
| ------------------------------------------- | ------------------------------------- |
| 시작 시 메모리를 미리 확보해 **힙 확장 횟수가 줄어** 초반 성능이 안정적 | 시작 시 메모리 사용량이 적어 **가볍게 기동**           |
| 시작부터 RAM을 많이 점유                             | 사용량이 늘 때마다 JVM이 힙을 늘리느라 **일시적 지연** 발생 |

### `-Xmx` (최대 힙)

| 값을 올리면 | 값을 낮추면 |
|---|---|
| 대용량 결과셋을 다뤄도 `OutOfMemoryError: Java heap space` 위험 감소 | 메모리 부족 오류가 자주 발생 |
| 단, GC(가비지 컬렉션) 한 번에 **멈춤 시간이 길어질 수** 있음 | GC가 자주 돌아 **느려지거나 멈춘 듯** 보임 |
| 너무 크게 잡으면 OS 메모리 부족 → **스왑 발생으로 오히려 느려짐** | 다른 프로그램에 RAM을 양보할 수 있음 |

**실무 팁**: 서버 환경에서는 `-Xms`와 `-Xmx`를 **같은 값**으로 맞춰 힙 크기 변동에 따른 오버헤드를 없애는 경우가 많습니다. 하지만 DBeaver 같은 데스크톱 도구는 `-Xms`를 작게(256m~512m), `-Xmx`를 크게 두는 편이 PC 자원 활용에 유리합니다.

### `-XX:PermSize` / `-XX:MaxPermSize` (Java 7 이하)

| 값을 올리면 | 값을 낮추면 |
|---|---|
| JDBC 드라이버·플러그인이 많아도 `OutOfMemoryError: PermGen space` 방지 | 클래스를 많이 로드할 때 PermGen 오류 발생 |
| 힙과 별도로 메모리를 추가로 소비 | 메모리는 절약되지만 오류 위험 증가 |

---

## 4. 중요: Java 8 이후의 변화

Java 8부터 PermGen이 **Metaspace**로 대체되었고 `PermSize`, `MaxPermSize` 옵션은 **무시됩니다**. 사용하면 다음과 같은 경고가 뜹니다.

```
Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=256m; support was removed in 8.0
```

Metaspace는 기본적으로 네이티브 메모리를 필요한 만큼 자동으로 확장하므로 대부분 설정할 필요가 없습니다. 필요하다면 다음 옵션을 사용합니다.

```ini
-XX:MetaspaceSize=128m       # 초기 임계치 (이 값에 도달하면 GC 수행)
-XX:MaxMetaspaceSize=512m    # 최대 크기 (미설정 시 무제한)
```

---

## 5. DBeaver 기준 권장 설정

최신 DBeaver는 Java 17 이상이 번들되어 있으므로 아래처럼 설정하면 충분합니다.

```ini
-vmargs
-Xms512m
-Xmx4096m
```

- PermSize / MaxPermSize는 **넣을 필요 없습니다** (넣어도 무시됨).
- Metaspace 관련 오류(`OutOfMemoryError: Metaspace`)가 날 때만 `-XX:MaxMetaspaceSize`를 추가하세요.

DBeaver의 Java 버전은 **Help → About DBeaver → Installation Details → Configuration**에서 `java.version`으로 확인할 수 있습니다.

---

## 6. 오류 메시지별 대응표

| 오류 메시지 | 조정할 옵션 |
|---|---|
| `Java heap space` | `-Xmx` 증가 |
| `GC overhead limit exceeded` | `-Xmx` 증가 (또는 조회 데이터량 축소) |
| `PermGen space` (Java 7 이하) | `-XX:MaxPermSize` 증가 |
| `Metaspace` (Java 8 이상) | `-XX:MaxMetaspaceSize` 증가 |

---

DBeaver 버전이나 Java 버전을 알려주시면, 해당 환경에 맞춰 불필요한 옵션을 정리해 드릴 수 있어요.