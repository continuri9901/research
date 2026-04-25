# Research Workstation

MacBook Pro (M5 Pro) 연구 워크스테이션

## 폴더 구조

- `code/` - Python 코드, Jupyter 노트북
  - `projects/` - 프로젝트별 폴더
  - `shared-utils/` - 공유 함수/유틸리티
  - `matlab-library/` - MATLAB 함수
  
- `data/` - 데이터 (Git 추적 X)
  - `raw/` - 측정 원본 (읽기 전용)
  - `processed/` - 분석된 데이터
  - `simulations/` - 시뮬레이션 설정/결과
  - `reference/` - 공유 상수/교정값
  - `SEM-images/` - SEM 이미지
  
- `notes/` - 개인 노트
  - `obsidian-vault/` - Obsidian vault
  
- `documents/` - 논문, 회의 자료
  - `papers-in-progress/` - 진행 중인 논문
  - `lab-meetings/` - 랩 회의 자료
  - `journal-club/` - 저널 클럽 정리
  - `reports/` - 진행 보고서
  - `reference-papers/` - 참고 논문

## Python 환경

```bash
conda activate env-research
```

주요 패키지:
- tidy3d (시뮬레이션)
- phidl (GDS 설계)
- pandas (데이터 분석)
- matplotlib (시각화)
- jupyter (프로토타이핑)

## Git 규칙

✅ Git에 커밋:
- `code/` - 모든 Python 코드

❌ Git에 커밋하지 않음:
- `data/` - 모든 데이터 (측정, 시뮬레이션, SEM 이미지)
- `notes/obsidian-vault/.obsidian/` - 설정 파일
- `__pycache__`, `.ipynb_checkpoints`

## 백업 정책

- Time Machine: 시간당 1회 (자동)
- GitHub: 주간 커밋 (수동)
- External SSD: 분기별 아카이브 (수동)

---

작성자: nurihan
수정일: 2026-04-26
