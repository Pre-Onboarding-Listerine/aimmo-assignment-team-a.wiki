# `BASE_URL/api`

# 인증 인가

## 회원가입 `POST` `/users/signup`

```python
# request

{
	name,
	email,
	password,
}

# response
{
}
```

## 로그인 `POST` `/users/signin`

```python
# request
{
	email,
	password,
}
```

## 로그아웃 `DELETE` `/user/signout`

```python
# request
{}
```

# 포스트

## 포스트 조회 `GET` `/posting`

```python
# request
{}
```

- 댓글도 함께 조회하면 될 것.

## 포스트 생성 `POST` `/posting`

```python
# request
{
	"title",
  "content",
	"category"
}
```

## 포스트 상세 페이지 `GET` `/posting/<id:int>`

```python
# request
{}
```

## 포스트 수정 `PUT` `/posting/<id:int>`

```python
# request
{
	"title",
  "content",
	"category"
}
```

## 포스트 삭제 `DELETE` `/posting/<id:int>`

```python
# request
{}
```

## 검색 기능 `GET` `/posting?keyword=value`

```python
# request
{}
```

# 댓글

## 댓글 생성 `POST` `/posting/<id:int>/comment`

```python
# request
{
	content,
}
```

## 댓글 페이지네이션
`GET` `/posting/<id:int>/comment?offset=5&limit=10`

```python
# request
{}
```

## 댓글 수정 `PUT` `/posting/<id:int>/comment/<id:int>`

```python
# request
{
	content,
}
```

## 댓글 삭제 `DELETE` `/posting/<id:int>/comment/<id:int>`

```python
# request
{}
```