# 연구 워크플로우 아키텍처

## Python 환경

### env-research (메인)
- tidy3d (시뮬레이션)
- phidl (GDS 설계)
- pandas, numpy, scipy (데이터 분석)
- matplotlib (시각화)
- jupyter (프로토타이핑)

활성화:
```bash
conda activate env-research
```

## 데이터 저장 규칙

### 측정 원본 데이터
위치: `data/raw/YYYY/MM/DD/`
파일명: `YYYY-MM-DD_HHMMSS_description_raw.csv`

예: `2025-01-15_140000_wavelength-sweep_raw.csv`

메타데이터: 항상 함께
파일명: `YYYY-MM-DD_HHMMSS_description_metadata.json`

**절대 수정 금지!**

### 처리된 데이터
위치: `data/processed/YYYY/MM/DD/`
파일명: `YYYY-MM-DD_HHMMSS_description_processed.h5`

### SEM 이미지
위치: `data/SEM-images/YYYY-MM-sample-name/`
폴더: `raw/` (원본), `annotated/` (주석)

### 시뮬레이션
설정: `data/simulations/configs/YYYY-MM-design-name.yaml` (Git 추적)
결과: `data/simulations/results/YYYY-MM-design-name/run-timestamp_*/` (선택적)

## 백업 정책

### 일일 (자동)
Time Machine: `~/research` 전체

### 주간 (수동)
```bash
cd ~/research/code
git add .
git commit -m "YYYY-MM-DD: 변경 내용"
git push origin main
```

### 분기별 (수동)
외부 SSD에:
- `data/raw/` 전체
- `notes/obsidian-vault/` ZIP 압축
- 중요 시뮬레이션 결과

---

업데이트: 2026-04-26
