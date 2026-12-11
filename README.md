# PDF에서 텍스트 추출하기

파이썬으로 PDF 파일의 텍스트를 뽑아 `.txt` 파일로 저장하는 코드입니다. pdfplumber와 PyMuPDF 두 라이브러리로 같은 일을 하는 함수를 만들어 두었고, 실행하면 PyMuPDF 방식으로 폴더 안의 PDF를 모두 처리합니다.

- 기간: 2023.09
- 기술: Python, pdfplumber, PyMuPDF(`fitz`)

## 구성

| 경로 | 내용 |
| --- | --- |
| `pdf_to_txt.py` | PDF 텍스트 추출 함수와 실행 코드 |

`pdf_to_txt.py`의 함수

- `pdf_to_text_by_pdfplumber()`, `pdf_to_text_by_pymupdf()`: 위쪽 상수 `PDF_FILE_PATH`의 PDF 한 개를 `TXT_FILE_PATH`에 저장
- `pdf_to_text_by_pdfplumber2(pdf_path, txt_path)`, `pdf_to_text_by_pymupdf2(pdf_path, txt_path)`: 경로를 인자로 받는 버전
- 파일 맨 아래에서 `INPUT_DIR`의 모든 `.pdf`를 `pdf_to_text_by_pymupdf2`로 변환합니다.

## 실행 방법

```
pip install pdfplumber PyMuPDF
python pdf_to_txt.py
```

- `fitz`는 PyMuPDF의 모듈 이름입니다. `fitz`라는 이름의 패키지가 아니라 `PyMuPDF`를 설치합니다.
- 기본 경로는 입력 `../pdf/학습 데이터`, 출력 `../txt/outputs.txt`로 저장소 바깥 폴더입니다. 파일 위쪽 상수를 자기 환경에 맞게 바꾸고, 출력 폴더는 미리 만들어 둡니다.
- 모든 PDF의 텍스트가 `outputs.txt` 한 파일에 이어 쓰기로 붙습니다. 다시 실행하면 내용이 중복되므로 이전 결과를 지우고 실행합니다.
