# MSSQL 문법 정리

## 1. 데이터베이스 선택
```sql
-- 데이터베이스 선택
USE DATABASE_NAME;
```

## 2. 변수 선언 및 할당
```sql
-- 지역변수 선언
DECLARE @변수명 VARCHAR(6);

-- 변수에 값 할당
SET @변수명 = '000000';
```

## 3. 데이터 조작 (DML)

### UPDATE 문
```sql
-- 기본 UPDATE
UPDATE 테이블명
SET 컬럼명 = 값
WHERE 조건;

-- JOIN을 사용한 UPDATE
UPDATE 테이블명 AS A
SET A.컬럼명 = 값, 
    A.컬럼명 = B.컬럼명
FROM 테이블명 AS A
LEFT JOIN 테이블명 AS B ON A.컬럼명 = B.컬럼명;
```

### DELETE 문
```sql
-- 기본 DELETE
DELETE FROM 테이블명
WHERE 조건;
```

### INSERT 문
```sql
-- 새로운 행 추가
INSERT INTO [TABLE_NAME] 
VALUES ('값1', '값2', '값3');
```

## 4. 임시테이블 생성
```sql
-- Local 임시테이블 (#) - 프로시저 종료 시 자동 삭제
SELECT * 
INTO #임시테이블명
FROM 테이블명;

-- Global 임시테이블 (##) - 모든 작업 종료 시 삭제
SELECT * 
INTO ##임시테이블명
FROM 테이블명;
```

**임시테이블 특징:**
- PK, NULL, CHECK 제약조건만 허용
- Local(#): 프로시저 종료 시 자동 삭제
- Global(##): 모든 작업 종료 시 삭제

## 5. TOP 함수
```sql
-- 상위 N개 레코드 조회 (MySQL의 LIMIT와 유사)
SELECT TOP 100 *
FROM DATABASE..TABLE;
```

## 6. 데이터 형변환

### CONVERT 함수
```sql
SELECT CONVERT(data_type(length), expression, style);
```

### CAST 함수
```sql
SELECT CAST(expression AS data_type(length));
```

**참고 링크:** [CAST 및 CONVERT 공식 문서](https://learn.microsoft.com/ko-kr/sql/t-sql/functions/cast-and-convert-transact-sql?view=sql-server-ver16)

## 7. 날짜 함수

### 현재 날짜/시간
```sql
-- 현재 년월일 시분초 출력
SELECT GETDATE();
```

### 날짜 연산
```sql
-- 날짜 더하기/빼기
DATEADD(단위, 더하거나_뺄_수, 기준_날짜)

-- 예시: 현재 날짜에서 1개월 빼기
SELECT DATEADD(mm, -1, GETDATE());
```

**참고 링크:** [DATEADD 공식 문서](https://learn.microsoft.com/ko-kr/sql/t-sql/functions/dateadd-transact-sql?view=sql-server-ver16)

## 8. 테이블 구조 변경 (DDL)

### 컬럼 추가
```sql
-- 새로운 컬럼 추가
ALTER TABLE [TABLE_NAME] 
ADD [COLUMN_NAME] [DATA_TYPE(LENGTH)];
```

### 컬럼 값 업데이트 (CASE 사용)
```sql
UPDATE A 
SET NEW_COLUMN = CASE
    WHEN B.COLUMN_A = '1' THEN 'X'
    WHEN B.COLUMN_A = '2' THEN 'Y'
    ELSE B.COLUMN_A 
END
FROM TABLE_A A 
LEFT JOIN TABLE_B B ON A.KEY = B.KEY;
```

## 9. 윈도우 함수 (Window Functions)

### 행 번호
```sql
-- 컬럼 기준 행번호 매기기
ROW_NUMBER() OVER (PARTITION BY 컬럼 ORDER BY 컬럼)
```

### 순위 함수
```sql
-- 순위 매기기 (1, 2, 2, 4, 5)
RANK() OVER (PARTITION BY 컬럼 ORDER BY 컬럼)

-- 밀집 순위 (1, 2, 2, 3, 4, 5)
DENSE_RANK() OVER (PARTITION BY 컬럼 ORDER BY 컬럼)
```

### LAG/LEAD 함수
```sql
-- 다음 값 가져오기
LEAD(컬럼, offset, default) OVER (PARTITION BY 컬럼)

-- 이전 값 가져오기
LAG(컬럼, offset, default) OVER (PARTITION BY 컬럼)
```

## 10. OPENQUERY (연결된 서버 쿼리)

### SELECT
```sql
SELECT 컬럼명
FROM OPENQUERY(서버별칭, 'SELECT 컬럼명 FROM 테이블명');
```

### INSERT
```sql
INSERT INTO OPENQUERY(서버별칭, 'SELECT 컬럼명 FROM 테이블명')
VALUES('값1', '값2', '값3');
```

### UPDATE
```sql
UPDATE OPENQUERY(서버별칭, 'SELECT 컬럼명 FROM 테이블명 WHERE 조건절')
SET 컬럼명 = '값';
-- 주의: 조건절의 문자열은 ''문자''로 입력
```

### DELETE
```sql
DELETE OPENQUERY(서버별칭, 'SELECT 컬럼명 FROM 테이블명 WHERE 조건절');
```

### 테이블 복사
```sql
-- 테이블 구조와 데이터 복사
SELECT 컬럼명
INTO 새로운_테이블명
FROM OPENQUERY(서버별칭, 'SELECT 컬럼명 FROM 테이블명');

-- 기존 테이블에 레코드 복사
INSERT INTO 새로운_테이블명
SELECT 컬럼명 
FROM OPENQUERY(서버별칭, 'SELECT 컬럼명 FROM 테이블명');
```

## 11. 테이블 삭제 명령어 비교

| 명령어 | 삭제 범위 | 특징 |
|--------|-----------|------|
| **DELETE** | 행(ROW)만 삭제 | 인덱스, 컬럼 구조 유지 |
| **TRUNCATE** | 행(ROW) + 인덱스 삭제 | 컬럼 구조 유지, 빠른 삭제 |
| **DROP** | 테이블 완전 삭제 | 테이블 자체가 사라짐 |

### 예시
```sql
-- 원본 테이블
이름     | 주소   | 연락처
홍길동   | 서울   | 010-1234-5678
오대쌀   | 철원   | 010-5678-1234
김삿갓   | 양주   | 010-8765-4321

-- DELETE 후: 빈 행들만 남음
이름     | 주소   | 연락처
         |        |
         |        |
         |        |

-- TRUNCATE 후: 컬럼 헤더만 남음
이름     | 주소   | 연락처

-- DROP 후: 테이블 자체가 사라짐
```

## 12. 유용한 팁

### 중복 제거
```sql
-- GROUP BY를 통한 간단한 중복 제거
SELECT 컬럼명
FROM 테이블명
GROUP BY 컬럼명;
```

### JOIN 조건 최적화
```sql
-- JOIN의 ON절에서 조건 설정 (JOIN 전 필터링)
SELECT *
FROM 테이블A A
LEFT JOIN 테이블B B ON A.ID = B.ID AND B.상태 = 'Y';
```

### 동적 쿼리 작성 팁
```sql
-- WHERE 절에 1=1 사용으로 조건 ON/OFF 용이
SELECT *
FROM 테이블명
WHERE 1=1
  -- AND 조건1 = '값1'  -- 주석으로 ON/OFF 가능
  AND 조건2 = '값2';
```

---

## 13. 테이블 힌트 (Table Hints)

### NOLOCK 힌트
```sql
-- 공유 잠금 없이 데이터 읽기 (Dirty Read 허용)
SELECT * FROM 테이블명 WITH (NOLOCK);

-- 다른 힌트들과 함께 사용
SELECT * FROM 테이블명 WITH (NOLOCK, INDEX(인덱스명));
```

### 주요 테이블 힌트
```sql
-- 공유 잠금 방지 (가장 많이 사용)
WITH (NOLOCK)

-- 업데이트 잠금 사용
WITH (UPDLOCK)

-- 배타적 잠금 사용
WITH (XLOCK)

-- 테이블 잠금 사용
WITH (TABLOCK)

-- 특정 인덱스 강제 사용
WITH (INDEX(인덱스명))

-- 인덱스 사용 금지 (테이블 스캔 강제)
WITH (INDEX(0))

-- 페이지 잠금 사용
WITH (PAGLOCK)

-- 행 잠금 사용
WITH (ROWLOCK)
```

### 힌트 사용 예시
```sql
-- 여러 힌트 조합 사용
SELECT A.*, B.*
FROM 테이블A A WITH (NOLOCK)
JOIN 테이블B B WITH (NOLOCK, INDEX(IX_테이블B_컬럼))
  ON A.ID = B.ID;
```

## 14. 조인 (JOIN) 상세

### 조인 종류
```sql
-- INNER JOIN (교집합)
SELECT * FROM A INNER JOIN B ON A.ID = B.ID;

-- LEFT JOIN (왼쪽 테이블 기준)
SELECT * FROM A LEFT JOIN B ON A.ID = B.ID;

-- RIGHT JOIN (오른쪽 테이블 기준)
SELECT * FROM A RIGHT JOIN B ON A.ID = B.ID;

-- FULL OUTER JOIN (합집합)
SELECT * FROM A FULL OUTER JOIN B ON A.ID = B.ID;

-- CROSS JOIN (카티션 곱)
SELECT * FROM A CROSS JOIN B;
```

## 15. 서브쿼리 (Subquery)

### EXISTS/NOT EXISTS
```sql
-- EXISTS 사용
SELECT * FROM 테이블A A
WHERE EXISTS (
    SELECT 1 FROM 테이블B B 
    WHERE A.ID = B.ID
);

-- NOT EXISTS 사용
SELECT * FROM 테이블A A
WHERE NOT EXISTS (
    SELECT 1 FROM 테이블B B 
    WHERE A.ID = B.ID
);
```

### IN/NOT IN
```sql
-- IN 사용
SELECT * FROM 테이블A
WHERE ID IN (SELECT ID FROM 테이블B);

-- NOT IN 사용 (NULL 주의)
SELECT * FROM 테이블A
WHERE ID NOT IN (SELECT ID FROM 테이블B WHERE ID IS NOT NULL);
```

## 16. 집계 함수 (Aggregate Functions)

### 기본 집계 함수
```sql
-- 개수
SELECT COUNT(*), COUNT(컬럼명) FROM 테이블명;

-- 합계
SELECT SUM(컬럼명) FROM 테이블명;

-- 평균
SELECT AVG(컬럼명) FROM 테이블명;

-- 최대값/최소값
SELECT MAX(컬럼명), MIN(컬럼명) FROM 테이블명;
```

### GROUP BY와 HAVING
```sql
-- GROUP BY 사용
SELECT 컬럼명, COUNT(*)
FROM 테이블명
GROUP BY 컬럼명;

-- HAVING 사용 (그룹화 후 조건)
SELECT 컬럼명, COUNT(*)
FROM 테이블명
GROUP BY 컬럼명
HAVING COUNT(*) > 1;
```

## 17. 문자열 함수

### 주요 문자열 함수
```sql
-- 문자열 길이
SELECT LEN('문자열');

-- 문자열 자르기
SELECT LEFT('문자열', 2);    -- 왼쪽에서 2자
SELECT RIGHT('문자열', 2);   -- 오른쪽에서 2자
SELECT SUBSTRING('문자열', 2, 3); -- 2번째부터 3자

-- 문자열 찾기
SELECT CHARINDEX('찾을문자', '전체문자열');

-- 문자열 바꾸기
SELECT REPLACE('원본문자열', '찾을문자', '바꿀문자');

-- 공백 제거
SELECT LTRIM('  문자열  ');  -- 왼쪽 공백 제거
SELECT RTRIM('  문자열  ');  -- 오른쪽 공백 제거
SELECT TRIM('  문자열  ');   -- 양쪽 공백 제거

-- 대소문자 변환
SELECT UPPER('문자열');      -- 대문자 변환
SELECT LOWER('문자열');      -- 소문자 변환
```

## 18. 조건문 (CASE, IIF, ISNULL)

### CASE 문
```sql
-- 단순 CASE
SELECT 
    CASE 컬럼명
        WHEN '값1' THEN '결과1'
        WHEN '값2' THEN '결과2'
        ELSE '기본값'
    END
FROM 테이블명;

-- 검색 CASE
SELECT 
    CASE 
        WHEN 조건1 THEN '결과1'
        WHEN 조건2 THEN '결과2'
        ELSE '기본값'
    END
FROM 테이블명;
```

### IIF 함수 (SQL Server 2012+)
```sql
-- 간단한 조건문
SELECT IIF(조건, '참일때값', '거짓일때값') FROM 테이블명;
```

### NULL 처리
```sql
-- ISNULL 사용
SELECT ISNULL(컬럼명, '기본값') FROM 테이블명;

-- COALESCE 사용 (여러 컬럼 중 첫 번째 NOT NULL 값)
SELECT COALESCE(컬럼1, 컬럼2, 컬럼3, '기본값') FROM 테이블명;

-- NULLIF 사용 (두 값이 같으면 NULL 반환)
SELECT NULLIF(컬럼1, 컬럼2) FROM 테이블명;
```

## 19. 인덱스 관련

### 인덱스 생성
```sql
-- 클러스터드 인덱스 (테이블당 1개만 가능)
CREATE CLUSTERED INDEX IX_테이블명_컬럼명 
ON 테이블명 (컬럼명);

-- 논클러스터드 인덱스
CREATE NONCLUSTERED INDEX IX_테이블명_컬럼명 
ON 테이블명 (컬럼명);

-- 복합 인덱스
CREATE INDEX IX_테이블명_복합 
ON 테이블명 (컬럼1, 컬럼2);

-- 유니크 인덱스
CREATE UNIQUE INDEX IX_테이블명_유니크 
ON 테이블명 (컬럼명);
```

### 인덱스 삭제
```sql
DROP INDEX IX_인덱스명 ON 테이블명;
```

## 20. 트랜잭션 (Transaction)

### 기본 트랜잭션
```sql
-- 트랜잭션 시작
BEGIN TRANSACTION;

-- 작업 수행
UPDATE 테이블명 SET 컬럼 = '값' WHERE 조건;

-- 커밋 (확정)
COMMIT;

-- 또는 롤백 (취소)
ROLLBACK;
```

### 트랜잭션 격리 수준
```sql
-- 격리 수준 설정
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;  -- NOLOCK과 유사
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;    -- 기본값
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

## 21. 저장 프로시저 (Stored Procedure)

### 프로시저 생성
```sql
CREATE PROCEDURE 프로시저명
    @매개변수1 VARCHAR(50),
    @매개변수2 INT = 0  -- 기본값 설정
AS
BEGIN
    -- 프로시저 내용
    SELECT * FROM 테이블명 
    WHERE 컬럼1 = @매개변수1 AND 컬럼2 = @매개변수2;
END;
```

### 프로시저 실행
```sql
-- 프로시저 실행
EXEC 프로시저명 '값1', 123;

-- 또는
EXECUTE 프로시저명 @매개변수1 = '값1', @매개변수2 = 123;
```

## 22. 성능 최적화 팁

### 실행 계획 확인
```sql
-- 실행 계획 표시
SET SHOWPLAN_ALL ON;
SELECT * FROM 테이블명;
SET SHOWPLAN_ALL OFF;

-- 또는 SSMS에서 Ctrl+M으로 실행 계획 확인
```

### 통계 정보 확인
```sql
-- I/O 통계 확인
SET STATISTICS IO ON;
SELECT * FROM 테이블명;
SET STATISTICS IO OFF;

-- 시간 통계 확인
SET STATISTICS TIME ON;
SELECT * FROM 테이블명;
SET STATISTICS TIME OFF;
```

### 성능 개선 방법
```sql
-- 1. 적절한 인덱스 사용
-- 2. WHERE 절에서 함수 사용 피하기
-- 나쁜 예: WHERE YEAR(날짜컬럼) = 2023
-- 좋은 예: WHERE 날짜컬럼 >= '2023-01-01' AND 날짜컬럼 < '2024-01-01'

-- 3. SELECT * 대신 필요한 컬럼만 조회
-- 4. EXISTS 대신 JOIN 사용 고려
-- 5. UNION 대신 UNION ALL 사용 (중복 제거가 불필요한 경우)
```

**참고 자료:**
- [Microsoft SQL Server 공식 문서](https://learn.microsoft.com/ko-kr/sql/)
- [T-SQL 참조](https://learn.microsoft.com/ko-kr/sql/t-sql/)
- [SQL Server 성능 튜닝 가이드](https://learn.microsoft.com/ko-kr/sql/relational-databases/performance/)
