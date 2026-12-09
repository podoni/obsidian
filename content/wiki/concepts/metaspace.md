---
type: concept
created: 2026-12-09
updated: 2026-12-09
sources:
  - "[[sources/dbeaver-설정_8669b4]]"
tags:
  - "term"
aliases:
  - "메타스페이스"
generation_complete: true
---

# Metaspace

## 정의

Metaspace는 Java 8 이후 기존의 PermGen 영역을 대체하여 클래스 메타데이터를 저장하는 네이티브 메모리 영역입니다.

## 주요 특징

- Java 8 이후 PermGen 영역을 대체하여 도입됨
- 클래스 메타데이터를 저장하는 네이티브 메모리 영역
- 필요한 만큼 자동으로 확장되는 특성을 가짐
- 대부분의 경우 별도의 설정이 불필요함
- `-XX:MetaspaceSize` 및 `-XX:MaxMetaspaceSize` 옵션을 통해 임계치와 최대 크기를 제어할 수 있음

## 응용

- Java 애플리케이션 실행 시 메모리 부족 오류 발생 시 설정을 조정하여 대응하는 데 활용됨

## 관련 개념

- [[concepts/heap|Heap]]
- [[concepts/permgen|PermGen]]

## 관련 엔티티

## 출처 언급

- "Java 8부터 PermGen이 Metaspace로 대체되었고 PermSize, MaxPermSize 옵션은 무시됩니다." (Java 8부터 PermGen이 Metaspace로 대체되었고 PermSize, MaxPermSize 옵션은 무시됩니다.) — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]