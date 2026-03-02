# 🎓 AI Teacher Agent - Multi-modal LLM Lecture Generator

> **PPT 기반 자동 강의 생성 AI Agent 시스템**  
> 슬라이드 분석 → 강의 스크립트 생성 → 음성 변환 → 영상 제작까지 자동화

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
![LLM](https://img.shields.io/badge/LLM-GPT--4o-blueviolet?style=for-the-badge)
![Gradio](https://img.shields.io/badge/Gradio-UI-orange?style=for-the-badge)
![Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)

---

## 📖 목차

- [프로젝트 개요](#-프로젝트-개요)
- [주요 기능](#-주요-기능)
- [시스템 아키텍처](#-시스템-아키텍처)
- [기술 스택](#-기술-스택)
- [프로젝트 구조](#-프로젝트-구조)
- [빠른 시작](#-빠른-시작)
- [설계 포인트](#-설계-포인트)
- [관련 프로젝트](#-관련-프로젝트)

---

## 🎯 프로젝트 개요

**AI Teacher Agent**는 PPT 파일을 입력받아  
자동으로 강의 콘텐츠를 생성하는 **멀티모달 AI Agent 시스템**입니다.

### 핵심 목표

- 📄 PPT를 자동 분석하여 **강의 흐름을 구조화**
- ✍️ LLM으로 **페이지별 강의 스크립트 생성**
- 🔊 스크립트를 **TTS로 변환**
- 🎬 슬라이드 이미지와 음성을 합성하여 **강의 영상 제작**
- 🧩 전체 과정을 **Agent(멀티스텝 파이프라인)**로 통합

> 단순 LLM 호출이 아니라, 입력→분석→생성→변환→합성까지 이어지는  
> **워크플로우 자동화(Agent 시스템 설계)**에 초점을 맞췄습니다.

---

## ✨ 주요 기능

### 1️⃣ PPT 슬라이드 분석

- 슬라이드 텍스트/구조 추출
- 제목/본문 분리 및 불필요 텍스트 정리
- 강의 콘텐츠 생성을 위한 입력 데이터 구조화

---

### 2️⃣ 강의 스크립트 생성 (LLM)

- 슬라이드별 핵심 내용을 기반으로 **강의 설명문 자동 생성**
- 전체 강의 흐름이 자연스럽도록 연결 문장 생성
- 프롬프트 엔지니어링 기반 **톤/스타일 제어**

---

### 3️⃣ 음성 생성 (TTS)

- 생성된 스크립트 → 음성 변환
- 강의 톤 조절(자연스러운 발화)
- 결과 음성 파일 저장 및 후속 단계 전달

---

### 4️⃣ 강의 영상 생성

- 슬라이드 이미지 캡처
- 이미지 + 음성 합성
- 최종 강의 영상 파일 출력

---

### 5️⃣ Agent 기반 파이프라인 통합

- 단계별 모듈 분리로 확장 가능 구조 설계
- 입력 → 분석 → 생성 → 변환 → 합성의 멀티스텝 실행
- v1 → v2로 갈수록 구조 개선 및 통합 강화

---

## 🏗 시스템 아키텍처

```text
PPT Input
   ↓
Slide Parsing
   ↓
LLM Content Analysis
   ↓
Lecture Script Generation
   ↓
TTS Conversion
   ↓
Image + Audio Composition
   ↓
Final Lecture Video Output

🛠 기술 스택
Language

Python 3.10+

LLM / Prompt Engineering

GPT-4o (강의 스크립트 생성)

Prompt Engineering (톤/구조 제어)

Multimedia

TTS (Text-to-Speech)

슬라이드 이미지 처리 및 합성

영상 생성 로직

Interface

Gradio (웹 UI)

Environment

Google Colab (개발 및 실행 환경)

📁 프로젝트 구조
ai-agent-project/
├── notebooks/
│   ├── Step1_AI Teacher Agent v1.0.ipynb   # 기본 파이프라인 구현
│   └── Step2_AI Teacher Agent v2.0.ipynb   # 구조 고도화 + Agent 통합
└── README.md

v1.0: 기본 강의 자동 생성 파이프라인 구현

v2.0: 모듈화/구조 개선 및 Agent 통합 강화

🚀 빠른 시작
1) Colab에서 실행

Google Colab에서 노트북(.ipynb)을 열거나 업로드합니다.

필요한 패키지 설치 셀을 실행합니다.

API Key(환경 변수)를 설정합니다.

예시:

import os
os.environ["OPENAI_API_KEY"] = "YOUR_OPENAI_API_KEY"

⚠️ 주의: API Key는 절대 GitHub에 커밋하지 마세요.

2) PPT 업로드 후 실행

노트북 내 안내 순서대로 실행하면 다음 단계가 자동 진행됩니다.

PPT 슬라이드 분석

강의 스크립트 생성

TTS 변환

강의 영상 출력

🎯 설계 포인트

모듈 분리: 단계별 책임을 분리해 유지보수/확장 용이

워크플로우 자동화: LLM 결과를 다음 단계의 입력으로 안정적으로 연결

멀티모달 처리: 텍스트(스크립트) + 오디오(TTS) + 이미지(슬라이드) + 비디오(합성)

Agent 구조: 복잡한 작업 흐름을 하나의 파이프라인으로 통합
