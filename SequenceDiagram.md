<details>
<summary>사장님 - 음식점 - 메뉴</summary>

```mermaid
sequenceDiagram
    autonumber
    participant owner as 사장님
    participant store as 음식점
    participant menu as 메뉴
    
    owner->>store: Store 등록 요청
    
    alt Manager 승인 필요
        store->>owner: Manager 승인 필요 응답
    else 승인 완료
        store->>owner: Store 등록 완료
    end

    owner->>store: Store 정보 수정 요청
    
    alt Manager 승인 필요
        store->>owner: Manager 승인 필요 응답
    else 수정 완료
        store->>owner: Store 정보 수정 완료
    end
    
    owner->>store: Store 삭제 요청
    
    alt Manager 승인 필요
        store->>owner: Manager 승인 필요 응답
    else 수정 완료
        store->>owner: Store 삭제 완료
    end
    
    owner->>menu: 메뉴 생성 요청
    menu->>owner: 메뉴 생성 완료
    owner->>menu: 메뉴 수정 요청
    menu->>owner: 메뉴 수정 완료
    owner->>menu: 메뉴 삭제 요청
    menu->>owner: 메뉴 삭제 완료
	
	
```

</details>

<details>
<summary>고객 - 음식점 - AI</summary>

```mermaid
sequenceDiagram
    autonumber
	participant user as 고객
	participant store as 음식점
	participant ai as AI
		
	user->>store: Store 조회 요청
	store->>user: Store 조회 결과 반환
		
	user->>store: 메뉴 조회 요청
	store->>user: 메뉴 조회 결과 반환
		
	user->>ai: AI 질문 요청
	ai->>user: AI 답변 제공
	ai->>ai: 답변 DB 저장
	
	
```

</details>

<details>
<summary>주문 - 결제</summary>

```mermaid
sequenceDiagram
	autonumber
	participant user as 사용자
	participant order as 주문
	participant payment as 결제
	participant review as 리뷰
	
	user->>order: 주문 생성 요청
	
	alt 사용자 인증 실패
		order->> user: 인증 요청
	
			
	else 사용자 인증 성공
		order->>payment: 결제 API 요청
		
			critical POST
				order->>payment: 결제 요청
			option
				payment->>payment: 외부 API 호출
			option
				payment-)order: Response 반환
			end
			
	end
	
	order->>user: Response 반환

	critical POST	
	user -->> review: 리뷰 작성
	end
	
	
```

</details>