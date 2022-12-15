> 프로젝트 중 발생한 문제를 단순화해보았다.
> 


# 상황

```java
public class Team {

	private Long id;

	@OneToMany(mappedBy = "team")
	private final List<Member> memberList = new ArrayList<>();

	public void addMember(Member member) {
		this.memberList.add(member);
	}

}
```

```java
public class Member {

	private Long id;

	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "team_id")
	private Team team;

	public Member(Team team) {
		this.team = team;
	}
}
```

- 위와 같이 `OneToMany` 관계인 `Team`, `Member` Entity가 있을 때 
<br> 

```java
@Service
@RequiredArgsConstructor
public class MemberService {

	private final TeamRepository teamRepository;
	private final MemberRepository memberRepository;

	@Transactional
	public int save(Long teamId) {
		Team team = teamRepository.findById(teamId).orElseThrow(); // 1

		Member member = new Member(team); // 2, 3
		team.addMember(member); // 3
		memberRepository.save(member); // 4

		return team.getMemberList().size(); // 5
	}
}
```

1. 저장되어있는 Team을 찾아와서,
2. 새로운 Member 생성하고
3. 양쪽 객체에 연관관계를 세팅해준 뒤
4. Member를 repository에 저장해준다.
5. 그러면 `team`의 `memberList`의 size를 리턴한다.

<br>

# 문제

memberList의 size가 `1`일 줄 알았는데 `2`가 나왔다. (같은 객체를 2개 들고 있다)

<img src="https://user-images.githubusercontent.com/92678400/207899505-d9b5caa1-27eb-4e3d-865e-0df8c5c077dc.png" width=40%> </img> 


<br>

# 왜 이런 일이?

### 내 착각

- Team을 가져올 때 team 안의 `memberList`는 프록시 상태이다(=`persistentBag`)
- 비영속 상태인 `member`를 `memberList`에 넣는다
- `member`를 저장함으로써 **영속화**한다
- 그러면 비록 `memberList`는 프록시 상태이지만, 그 안에 저장된 `member`는 영속상태이다.
- 그렇기 때문에 `memberList` 프록시를 초기화 시켰을 때, Select 쿼리가 나가지 않을거라 생각했다. `member`가 이미 그 안에 있음을 인식할 줄 알았다.

### 실상

**memberList**가 프록시일 때는 **영속성 컨텍스트에서 관리하지 않는 상태**이다.

그렇기 때문에 **memberList** 안에 영속화된 `member`가 있든 말든 그것을 인지하지 못한다. 

그래서 뒤늦게 프록시를 초기화를 하게되면 member 객체를 DB에서 또 꺼내오는 것이었다.

<br>

# 해결 방법

`memberRepository.save()`를 호출하기 전에 memberList가 영속성 컨텍스트에서 관리하는 상태가 되도록 하면 된다.

- `Team`을 가져올 때 `Member`를 **fetch join**으로 가져온다
- 또는 `memberRepository.save()` 메서드 호출 전 memberList를 초기화한다
    - ex: `team.getMemberList().size()` 호출.