> swagger 참고

# 이번주 Top10 일기 조회

## 1. request URL

/api/share/popularity

## 2. response body

```java
[
  {
    "diaryId": 13,
    "diaryContent": "테스트3",
    "diaryLikeCount": 8,
    "nickname": "es",
    "createdAt": "2024-03-13 21:21:15"
  },
  {
    "diaryId": 10,
    "diaryContent": "Content3",
    "diaryLikeCount": 6,
    "nickname": "es",
    "createdAt": "2024-03-11 23:21:15"
  },
  {
    "diaryId": 11,
    "diaryContent": "테스트1",
    "diaryLikeCount": 6,
    "nickname": "es",
    "createdAt": "2024-03-12 15:21:15"
  },
  {
    "diaryId": 12,
    "diaryContent": "테스트2",
    "diaryLikeCount": 3,
    "nickname": "es",
    "createdAt": "2024-03-12 20:21:15"
  },
  {
    "diaryId": 14,
    "diaryContent": "내용1",
    "diaryLikeCount": 1,
    "nickname": "es",
    "createdAt": "2024-03-14 22:21:15"
  },
  {
    "diaryId": 15,
    "diaryContent": "내용2",
    "diaryLikeCount": 1,
    "nickname": "es",
    "createdAt": "2024-03-15 23:21:15"
  },
  {
    "diaryId": 16,
    "diaryContent": "내용3",
    "diaryLikeCount": 1,
    "nickname": "es",
    "createdAt": "2024-03-16 23:21:15"
  }
]
```


---

# 최신순 일기 조회

## 1. request URL

ex. /api/share/latest?cursorId=100&size=10

## 2. response body

- 공개, 비공개 포함 일기 데이터이므로 공개된 일기의 데이터만 조회
- `cursorId`보다 작은 ID 값을 가진 Diary를 최신순으로 페이지네이션

```java
[
  {
    "diaryId": 16,
    "content": "내용3",
    "diaryLikeCount": 1,
    "nickname": "es",
    "createdAt": "2024-03-16 23:21:15"
  },
  {
    "diaryId": 15,
    "content": "내용2",
    "diaryLikeCount": 1,
    "nickname": "es",
    "createdAt": "2024-03-15 23:21:15"
  },
  {
    "diaryId": 14,
    "content": "내용1",
    "diaryLikeCount": 1,
    "nickname": "es",
    "createdAt": "2024-03-14 22:21:15"
  },
  {
    "diaryId": 13,
    "content": "테스트3",
    "diaryLikeCount": 8,
    "nickname": "es",
    "createdAt": "2024-03-13 21:21:15"
  },
  {
    "diaryId": 12,
    "content": "테스트2",
    "diaryLikeCount": 3,
    "nickname": "es",
    "createdAt": "2024-03-12 20:21:15"
  },
  {
    "diaryId": 11,
    "content": "테스트1",
    "diaryLikeCount": 6,
    "nickname": "es",
    "createdAt": "2024-03-12 15:21:15"
  },
  {
    "diaryId": 10,
    "content": "Content3",
    "diaryLikeCount": 6,
    "nickname": "es",
    "createdAt": "2024-03-11 23:21:15"
  }
]
```


---

## 참고

Cursor 기반 페이징:

'cursorId'는 특정 데이터 항목의 고유 식별자를 의미.

데이터를 요청할 때, '이전 페이지의 마지막 항목'의 ID(즉, cursorId)를 기준으로 그 다음에 오는 데이터를 불러온다.

ex. 1번부터 10번까지의 데이터를 먼저 불러온 후, 다음 데이터를 요청할 때는 10번 데이터의 ID를 'cursorId'로 제공하면, 11번부터 이어지는 데이터를 가져온다.

이 방식은 데이터가 자주 추가되거나 삭제되는 동적인 환경에서 효율적.

페이지 번호가 변동되어도 특정 ID를 기준으로 데이터를 가져오기 때문에, 중복이나 누락 없이 연속적인 데이터를 불러올 수 있음.


---


## 좋아요 기능 관련 데이터

```sql
-- 컬러코드
INSERT INTO color_code(color_code_id, color_name, rgb) VALUES (1, 'GREEN', '0,255,0');


-- 1번 멤버가 일기 15개 작성
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, 'testContent', '2024-01-01 23:21:15', 'LEVEL_3');
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, 'Content2', '2024-01-07 23:21:15', 'LEVEL_3');
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, 'Content3', '2024-01-24 23:21:15', 'LEVEL_3');
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, '테스트1', '2024-01-30 23:21:15', 'LEVEL_5');
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, '테스트2', '2024-02-01 23:21:15', 'LEVEL_2');
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, '테스트3', '2024-02-04 23:21:15', 'LEVEL_3');
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, 'testContent', '2024-02-26 23:21:15', 'LEVEL_3');
INSERT INTO diary (member_id, content, created_at, condition_level) VALUES (1, 'Content2', '2024-02-27 23:21:15', 'LEVEL_3');
INSERT INTO diary (member_id, content, created_at, condition_level, is_private) VALUES (1, 'Content3', '2024-03-11 23:21:15', 'LEVEL_3', false);
INSERT INTO diary (member_id, content, created_at, condition_level, is_private) VALUES (1, '테스트1', '2024-03-12 15:21:15', 'LEVEL_5', false);
INSERT INTO diary (member_id, content, created_at, condition_level, is_private) VALUES (1, '테스트2', '2024-03-12 20:21:15', 'LEVEL_2', false);
INSERT INTO diary (member_id, content, created_at, condition_level, is_private) VALUES (1, '테스트3', '2024-03-13 21:21:15', 'LEVEL_3', false);
INSERT INTO diary (member_id, content, created_at, condition_level, is_private) VALUES (1, '내용1', '2024-03-14 22:21:15', 'LEVEL_9', false);
INSERT INTO diary (member_id, content, created_at, condition_level, is_private) VALUES (1, '내용2', '2024-03-15 23:21:15', 'LEVEL_7', false);
INSERT INTO diary (member_id, content, created_at, condition_level, is_private) VALUES (1, '내용3', '2024-03-16 23:21:15', 'LEVEL_5', false);

-- 태그 추가
INSERT INTO tag_list (tag) VALUES ('공부');
INSERT INTO tag_list (tag) VALUES ('운동');
INSERT INTO tag_list (tag) VALUES ('여행');
-- 1번 다이어리에 1번, 2번 태그 추가
INSERT INTO member_tags (tag_id, member_id) VALUES (1, 1);
INSERT INTO diary_tag (diary_id, member_tags_id) VALUES (3, 1);
INSERT INTO member_tags (tag_id, member_id) VALUES (2, 1);
INSERT INTO diary_tag (diary_id, member_tags_id) VALUES (3, 2);
-- 3번 다이어리에 3번 태그 추가
INSERT INTO member_tags (tag_id, member_id) VALUES (3, 1);
INSERT INTO diary_tag (diary_id, member_tags_id) VALUES (3, 3);

-- 좋아요 추가
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 3);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 7);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 7);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 7);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 8);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 9);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 9);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 9);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 9);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 9);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 9);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 9);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 10);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 10);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 10);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 10);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 10);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 10);
-- 3월 다이어리
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 11);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 11);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 11);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 11);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 11);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 11);
--
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 12);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 12);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 12);
--
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 13);
--
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 14);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 15);
INSERT INTO diary_like (member_id, diary_id) VALUES (1, 16);
```
