배포 패키지 생성 방법 참고 ([ref](https://packaging.python.org/en/latest/tutorials/packaging-projects/#generating-distribution-archives))

1. python build 패키지 설치
    ```
    python3 -m pip install --upgrade build
    ```

2. `pyproject.toml` 파일이 있는 위치에서 패키징 수행
    ```
    python3 -m pip wheel --no-deps .
    ```