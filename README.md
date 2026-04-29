# Git-diff-wargame
Git diff 실습 파일 모음입니다.

<br>

다음의 링크에 접속하여 문제를 풀 수 있습니다.
<br>
[Git diff lv1](https://github.com/kbjk00/Git-diff-wargame-lv1)
<br>
[Git diff lv2](https://github.com/kbjk00/Git-diff-wargame-lv2)

<br>

---

## 풀이

### 핵심 워크플로우

> `git log`로 의심 커밋 찾기 → `git diff`로 차이 추출 → `patch -R`로 파일 복원

<br>

### LV1

**목표**: 삭제된 플래그를 복원해 `Correct!` 출력

1. 커밋 히스토리 확인
   ```bash
   git log --oneline
   ```
   → `Fix: I delete a flag` 메시지가 있는 커밋 발견

2. 패치 파일 생성 (구버전 → 신버전 순서로 diff)
   ```bash
   git diff <이전_해시> <이후_해시> > fix.patch
   ```

3. 패치 내용 확인
   ```bash
   cat fix.patch
   ```
   → `Pay1oad{I_think_you_know_git_diff!}` 가 삭제된 것 확인

4. 역방향 패치로 파일 복원
   ```bash
   patch -R lv1.py -i fix.patch
   python lv1.py
   # Correct!
   ```

<br>

### LV2

**목표**: 여러 커밋 중 플래그가 포함된 변경사항 찾기

1. 커밋 히스토리 확인
   ```bash
   git log --oneline
   ```
   → 4개 커밋 중 `input_info` 변수가 추가되었다가 제거된 커밋 발견

2. 의심 커밋 비교
   ```bash
   git diff f66371e 60875d8 > fix.patch
   ```
   → `Pay1oad{g1t_l0g_1s_k3y!}` 발견

3. 역방향 패치로 파일 복원
   ```bash
   patch -R lv2.py -i fix.patch
   python lv2.py
   # Correct!
   ```
