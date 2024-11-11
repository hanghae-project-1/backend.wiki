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