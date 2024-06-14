# 1. qorud
- `customer`와 `nationality` 테이블이 있다.
- `customer` 테이블은 `nationality` 테이블의 자식 테이블이며 `nation_code`를 FK로 가지고 있다.
- ORM으로는 JPA Hibernate를 사용한다.
- `nationality` 테이블에 있는 `nation_name`의 오름차순/내림차순으로 `customer` 테이블을 정렬하기 원한다.

# 2. `Pageable`, `JPA Specification`, 그리고 `Sort.by(orderBy)`를 사용하여 Page<CustomerEntity> 객체를 만들기 위한 간편한 방법
1. 관계를 맺은 테이블에 @OnetoMany, @ManyToOne 어노테이션을 적절히 달아 JPA에게 엔티티 간 관계를 알려준다.
```java
// CustomerEntity.java

@ManyToOne
@JoinColumn(name = "nation_code_fk", insertable = false, updatable = false)
private NationEntity nation;
```

2. CustomerEntity에 nationName 필드를 추가하고 해당 필드에 @Formula(SQL문) 어노테이션을 달아 SQL문 자리에 쿼리를 작성한다. 이 때 낙타봉 표기법으로 바꾼 클래스명, 변수명을 쓰는 것이 아닌, DB의 테이블명, 컬럼명을 사용해야 한다.

```java
// CustomerEntity.java

@Formula(
		"(SELECT n.nation_name "
			+ "FROM nationality_tb n "
			+ "WHERE n.nation_code_pk = nation_code_fk)"
	)
private String nationName;
```
![image](https://github.com/1oT-organization/hotelity-backend/assets/123242520/07c8b341-3e99-4747-bad8-142114aed7fe)

3. CustomerSpecification 클래스에 두 테이블의 관계 정보를 작성한다.
```java
public static Specification<CustomerEntity> equalsNationName(String nationName) {
	return (root, query, criteriaBuilder) ->
	{
		Join<CustomerEntity, NationEntity> joinNation = root.join("nation");
		return criteriaBuilder.equal(joinNation.get("nationName"), nationName);
	};
}
```