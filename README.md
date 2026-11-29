# Linux CPU Load Balancing Experiments

Linux **5.4.214** 기반 CPU 로드밸런싱 개선 후보 **v1~v18 및 v6.1~v6.5**의 커널 소스와 패치, **v19~v24**의 호스트 설정을 보관한다. CPU affinity 제한이 풀렸을 때 분산 복구를 앞당기는 접근과 task hotness 판단 변경을 다룬다.

## 개선 과정 읽기

**[버전별 개선 과정 보고서](docs/DEVELOPMENT_STORY.md)**에서 v1~v24와 v6.1~v6.5의 **변경점 → 시도한 이유 → 결과 → 다음 방식으로 넘어간 이유**를 읽을 수 있다. 버전별 바로가기와 코드·결과 링크를 포함한다.

[전체 결과 비교표](docs/VERSION_RESULTS.md) · [Windows 고정 원본·v18 비교](docs/DEVELOPMENT_STORY.md#kernel-ab) · [동적 hot 실험](docs/DEVELOPMENT_STORY.md#v6-1)

## 최신 실험 v6.5

**v6.5는 채택 보류다.** v6의 복구 경로에 16ms 동안 적용하는 동적 hot 완화를 더했지만, 새 부팅 두 번의 **512회(성능 448회·별도 계측 64회)** 비교에서 목표한 추가 개선을 입증하지 못했다. 같은 커널 이미지 안에서 v6·v6.2·v6.4·v6.5 정책을 교차 비교했다.

| 측정 | 첫 부팅 | 두 번째 부팅 |
|---|---:|---:|
| 200ms 복구 중앙값, v6 → v6.5 | 4.891 → 7.583 ms | 5.719 → 7.289 ms |
| 800ms 복구 중앙값, v6.2 → v6.5 | 1.871 → 2.536 ms | 2.378 → 2.564 ms |
| 800ms 관측 최댓값, v6.2 → v6.5 | 14.361 → 63.401 ms | 3.077 → 59.472 ms |
| pinned-256 작업자 CPU 시간, v6 → v6.5 | 10.341 → 10.314 s | 10.401 → 10.606 s |

별도 v6.5 복구 계측 12회에서 임계값은 58회 낮아졌지만 hot→cold 판정 변경은 **0회**였다. 관찰된 시간 차이를 hot 완화 효과로 확정할 근거가 부족하다. 이 표는 해제 완료 후 CPU 표본상 최초 분산 지연과 **게스트 작업자 CPU 시간**을 사용한다. 아래 과거 그래프의 해제 시작 기준 지연·Windows VM CPU 시간과 직접 합산하지 않는다. v6 정책에도 기존 affinity 복구 기능이 포함돼 있다.

[v6.5 코드와 제어](versions/v6.5/) · [전체 결과와 한계](versions/v6.5/RESULTS.md) · [v6.1~v6.3 738회](experiments/v6-hot-separate-boots-20261123/) · [v6.4 357회](experiments/v6-hot-affinity-only-20261125/)

## 성능 비교

**[v1~v24 전체 결과 비교표](docs/VERSION_RESULTS.md)**에 v1~v3 재측정 100회와 버전별 대조 조건·지표·판정을 정리했다.

공개된 실험 요약을 시각화했다. **커널 수정 효과**와 **Windows 호스트 설정 효과**를 구분하고, 같은 실험 안의 대조 조건끼리 비교한다. 모든 그래프는 낮을수록 좋으며, 이미지를 누르면 확대할 수 있다.

### 원본 커널 vs v18 — 호스트 설정 고정

[![원본과 v18 커널의 5회 부팅별 복구 지연 및 VM CPU 시간 비교](docs/images/kernel-comparison.png)](docs/images/kernel-comparison.svg)

같은 v23 호스트 설정에서 **원본 → v18 → 원본 → v18 → 원본** 순으로 새로 부팅해 총 **180회** 측정했다. v18의 `recovery-200` 복구 지연 중앙값은 인접한 원본 부팅 대비 **97.5~98.2% 감소**했다. pinned-256 CPU 시간의 짝비교 중앙값 변화는 **−1.46~+0.78%** 범위였다.

이는 affinity 제한 해제 후 복구에 대한 결과다. 일반 작업에서는 짝비교 중앙값 기준 실행시간이 최대 **+3.77%**, CPU 시간이 최대 **+3.09%** 증가한 조건도 있었다. [실험 설명과 측정 조건](experiments/fixed-host-kernel-ab-20261108/) · [그래프 집계값](experiments/fixed-host-kernel-ab-20261108/results.json)

### v18·v19·v23·v24 설정 — 같은 커널, 같은 부팅

[![동일한 v18 커널에서 호스트 정책 네 버전의 성능 비교](docs/images/host-policy-comparison.png)](docs/images/host-policy-comparison.svg)

위 그래프의 버전은 **Windows 호스트 설정**이다. 모두 동일한 **v18 게스트 커널**을 사용하며, v24 평가의 한 새 부팅에서 총 **144회** 비교했다. v23 설정은 이 실험의 두 복구 지연 중앙값이 가장 낮았다. v24는 CPU 시간과 835ms 조건의 관측 최댓값이 조금 낮았지만 **v23 대비 사전 추가 개선 기준에 미달**했고, 재부팅 재현은 진행하지 않았다. [v24 결과와 판정 기준](versions/v24/RESULTS.md) · [그래프 집계값](versions/v24/RESULTS.json)

<details>
<summary><strong>v22·v23의 첫 부팅과 재부팅 결과 보기</strong></summary>

각 그래프의 첫 부팅과 재부팅은 별도 측정이다. 부팅 간 절대값을 합치지 않고, 각 부팅 안에서 v18·v19 대조 설정과 비교한다. 두 실험 모두 게스트 커널은 v18이며, 각각 완료된 정식 실행은 **216회**다.

#### v22: 복구 지연 감소, CPU 비용 기준은 재현 실패

[![v22 호스트 설정의 첫 부팅과 재부팅 비교](docs/images/v22-reproduction.png)](docs/images/v22-reproduction.svg)

복구 지연은 두 부팅에서 개선됐지만, pinned-256의 반복별 짝비교 CPU 시간 변화율 중앙값(v18 대비 v22)은 첫 부팅 **−3.98%**, 재부팅 **+20.24%** 수준이었다. 따라서 재부팅에서 **+5% 이내 비용 기준을 충족하지 못했다**. [v22 결과](versions/v22/RESULTS.md)

#### v23: 두 부팅 모두 사전 기준 통과

[![v23 호스트 설정의 첫 부팅과 재부팅 비교](docs/images/v23-reproduction.png)](docs/images/v23-reproduction.svg)

각 부팅에서 세 사용자 기준과 추가 19개 기준을 모두 통과했다. pinned-256의 반복별 짝비교 CPU 시간 변화율 중앙값(v18 대비 v23)은 첫 부팅 **−4.44%**, 재부팅 **−23.37%** 수준이었다. 연결 오류로 29회에서 중단된 별도 시도는 그래프 집계에 포함하지 않았다. [v23 결과](versions/v23/RESULTS.md) · [그래프 집계값](versions/v23/RESULTS.json)

</details>

`recovery-200`은 실험 조건명이며 커널 비교의 실제 affinity 제한 유지시간은 136~257ms다. 835ms 조건의 내부 이름은 `recovery-800`이다. 관측 최댓값은 해당 표본의 최대치이며 p99나 최악시간 보장이 아니다. CPU 시간은 Windows 호스트의 VM 프로세스 CPU 시간으로, 실행시간·CPU 사용률·소비전력과 다르다.

위 그래프는 전체 비교표에 포함된 실험 중 일부를 보여준다. [지표 정의·출처·그래프 재생성 방법](docs/PERFORMANCE.md)

## 버전별 코드

| 버전 | 변경 |
|---|---|
| [v1](versions/v1/) | newly-idle hotness 시간 기준 확대 |
| [v2](versions/v2/) | runnable 수 조건으로 적용 범위 축소 |
| [v3](versions/v3/) | runnable 작업이 있을 때 hotness 시간 기준 축소 |
| [v4](versions/v4/) | pinned backoff 상한 축소 |
| [v5](versions/v5/) | affinity 확장 때 NOHZ 요청 |
| [v6](versions/v6/) | 대상 CPU irq_work와 로컬 복구 요청 |
| [v6.1](versions/v6.1/) | newly-idle에서 hot 임계값을 절반으로 축소 |
| [v6.2](versions/v6.2/) | newly-idle에서 CFS 작업 수에 따라 hot 임계값을 절반 또는 4분의 1로 축소 |
| [v6.3](versions/v6.3/) | newly-idle에서 CFS 작업이 3개 이상일 때 hot 임계값을 25% 축소 |
| [v6.4](versions/v6.4/) | affinity 확장으로 요청된 CPU_IDLE 재분산에만 hot 완화 적용 |
| [v6.5](versions/v6.5/) | affinity 확장 후 원래 runqueue의 16ms 구간에서 idle 목적지에 hot 완화 적용 |
| [v7](versions/v7/) | 일반 루프 특수화와 cold handler 분리 |
| [v8](versions/v8/) | 별도 tasklet으로 복구 경로 분리 |
| [v9](versions/v9/) | 기본 OFF sysctl과 같은 이미지 내 기능 제어 |
| [v10](versions/v10/) | idle 상태가 이어질 때 제한된 재시도 |
| [v11](versions/v11/) | idle CPU에서 적격 작업 하나를 가져오는 경로 |
| [v12](versions/v12/) | idle 대상 CPU에 대한 원격 작업 이동 |
| [v13](versions/v13/) | 실행 중인 CPU에서 강제 밸런싱을 건너뛰는 조건 |
| [v14](versions/v14/) | 원격 이동 뒤 제한된 idle polling |
| [v15](versions/v15/) | 원격 등록 뒤 대상 CPU의 깨우기 IPI를 제한적으로 재전송 |
| [v16](versions/v16/) | idle 상태인 로컬 CPU에서 먼저 적격 작업을 가져오는 경로 |
| [v17](versions/v17/) | idle 경로에서 작업 배치를 한 번 더 확인하는 제어 |
| [v18](versions/v18/) | 작은 시스템에서 활성 CPU에 이미 작업이 배치된 경우 추가 알림 축소 |
| [v19](versions/v19/) | v18 게스트에서 Windows 코어 파킹 해제 |
| [v20](versions/v20/) | v18 게스트에서 Windows 코어 등급별 파킹 하한 조정 |
| [v21](versions/v21/) | v19 설정에 장기 실행 스레드의 P코어 선호 추가 |
| [v22](versions/v22/) | v21 설정에 두 코어 등급의 성능 우선 EPP 추가 |
| [v23](versions/v23/) | 코어 파킹 하한 100%, SCHEDPOLICY 1과 두 등급 EPP 0 비교 |
| [v24](versions/v24/) | v23에 두 코어 등급의 최소 성능 하한 100% 추가 |

v19~v24는 v18 게스트 커널을 사용한다. 각 커널 `changes.patch`는 같은 원본 기준에 독립 적용한다. 다른 버전 패치와 누적하지 않는다. `kernel/sched/` 폴더에는 해당 버전의 변경 파일을 보관하며 전체 커널은 포함하지 않는다.

- [Windows 고정 조건의 원본 및 수정 커널 180회 비교](experiments/fixed-host-kernel-ab-20261108/)
- [v23 비교와 재현 결과](versions/v23/RESULTS.md)
- [v24 추가 개선 비교](versions/v24/RESULTS.md)
- [v22 첫 부팅과 재현 결과](versions/v22/RESULTS.md)
- [코드 변경 설명](docs/VERSIONS.md)
- [빌드와 소스 확인](docs/BUILD.md)
- [비교용 C 프로그램](benchmarks/src/lb_bench.c)
- [affinity 복구 probe](benchmarks/src/lb_affinity_probe.c)
- [버전별 파일 해시](versions/manifest.json)

v6.1~v6.5의 `changes.patch`도 공통 원본에 독립 적용한다. 별도 `changes-from-v6.patch`는 v6 소스에만 적용한다.

`baseline/`은 변경 대상 원본 파일이다. v1~v4는 보존된 원본과 패치에서 복원했고 v5~v18은 보존된 후보 소스와 일치한다. `python3 tools/verify_versions.py`로 모든 버전의 독립 패치와 스냅샷을 확인할 수 있다.

공개 범위는 버전별 코드, 패치, 호스트 설정, 요약 결과와 일반 빌드 설명으로 한정한다. VM 디스크와 커널 바이너리, 실험 원자료, 로컬 경로 및 호스트 환경 기록, 자동 설치·권한 설정 도구는 포함하지 않는다. 실험 후보이므로 범용 성능 개선이나 최종 채택을 주장하지 않는다.

[소스 출처와 라이선스](LICENSING.md)를 참고한다. Linux 파일의 기존 저작권과 SPDX 표기를 유지한다.
