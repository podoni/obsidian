---
type: concept
created: 2026-12-09
updated: 2026-12-09
sources:
  - "[[sources/dbeaver-설정_8669b4]]"
tags:
  - "term"
aliases:
  - "PermGen space"
  - "PermSize"
  - "Permanent Generation"
generation_complete: true
---

# PermGen

## 정의

PermGen(Permanent Generation)은 Java 7 이하 버전에서 JVM(Java Virtual Machine)이 클래스 메타데이터, 메서드 정보, 상수 풀(Constant Pool) 등의 클래스 관련 정보를 저장하던 Non-Heap 메모리 영역입니다.

## 주요 특징

- Java 7 이하에서 JVM이 클래스와 메서드의 메타데이터를 저장하기 위해 고정된 크기로 할당하던 메모리 영역입니다.
- `-XX:PermSize` 및 `-XX:MaxPermSize` JVM 옵션을 사용하여 초기 크기와 최대 크기를 직접 조절할 수 있었습니다.
- 런타임에 동적으로 클래스를 많이 생성하는 프레임워크나 애플리케이션의 경우 `java.lang.OutOfMemoryError: PermGen space` 에러가 자주 발생하는 원인이 되었습니다.
- Java 8부터는 [[Metaspace]] 영역으로 완전히 대체되어 폐기되었으며, 최신 자바 환경에서는 해당 설정 옵션들이 사용되지 않고 무시됩니다.

## 응용

- Java 7 이하 환경에서 대규모 웹 애플리케이션 서버(WAS)를 운영할 때, 메모리 부족 현상을 방지하기 위해 `-XX:MaxPermSize` 값을 수동으로 늘려주는 용도로 활용되었습니다.

## 관련 개념

- [[concepts/heap|Heap]]
- [[concepts/metaspace|Metaspace]]

## 관련 엔티티

## 출처 언급

- "Java 8부터 PermGen이 Metaspace로 대체되었고 PermSize, MaxPermSize 옵션은 무시됩니다." (Java 8부터 PermGen이 Metaspace로 대체되었고 PermSize, MaxPermSize 옵션은 무시됩니다.) — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]