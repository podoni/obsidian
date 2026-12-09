---
type: entity
created: 2026-12-09
updated: 2026-12-09
sources:
  - "[[sources/dbeaver-설정_8669b4]]"
tags:
  - "product"
aliases:
  - "최신 DBeaver"
  - "디비버"
generation_complete: true
---

# DBeaver

## 설명

DBeaver는 다양한 데이터베이스를 관리할 수 있는 인기 있는 데스크톱 기반 데이터베이스 관리 툴입니다. 최신 버전에는 Java 17 이상이 번들되어 제공되며, 사용 환경에 맞추어 `-Xms`와 `-Xmx` 등의 JVM 메모리 옵션을 설정하여 성능을 최적화할 수 있습니다. 특히 [[concepts/heap|Heap]] 메모리와 [[concepts/metaspace|Metaspace]] 설정을 적절히 조정함으로써 대용량 결과셋을 다룰 때 발생할 수 있는 메모리 부족 오류에 효과적으로 대응할 수 있습니다.

## 관련 엔티티

## 관련 개념

- [[concepts/heap|Heap]]
- [[concepts/metaspace|Metaspace]]

## 출처 언급

- "단, PermSize 계열은 Java 8부터 사라졌기 때문에 최신 DBeaver(Java 17/21 번들)에서는 의미가 없습니다." (단, PermSize 계열은 Java 8부터 사라졌기 때문에 최신 DBeaver(Java 17/21 번들)에서는 의미가 없습니다.) — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]
- "최신 DBeaver는 Java 17 이상이 번들되어 있으므로 아래처럼 설정하면 충분합니다." (최신 DBeaver는 Java 17 이상이 번들되어 있으므로 아래처럼 설정하면 충분합니다.) — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]