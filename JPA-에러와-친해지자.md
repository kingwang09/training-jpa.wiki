# exception : org.hibernate.PersistentObjectException: detached entity passed to persist: com.christoper.jin.domain.User
- @Id를 @GeneratedValue로 지정한 이후에 setId로 값을 지정할 경우 위에 에러가 발생한다.
- 에러로그만 보고는 처음에 뭘 잘못했는지 이해를 못했음.

