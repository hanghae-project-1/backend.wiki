# Customer

- Customer 는 인증을 하기 위해서 회원가입 기능이 필요합니다.
- Customer 는 사용자 권한을 해제하기 위해서 로그아웃 기능이 필요합니다.
- Customer 는 회원가입을 위해 nickname, email, password 를 필수로 입력해야 합니다.
- Customer 는 고유한 email 값을 갖기 위해 중복 확인 기능이 필요합니다.
- Customer 는 회원정보 변화에 대비하여 정보 수정 기능이 필요합니다.
- Customer 는 회원정보, 비밀번호 등 민감한 정보를 변경하기 위해서 2차 인증 기능이 필요합니다.
- Customer 는 영구적인 서비스 중단을 위해서 회원탈퇴 기능이 필요합니다.

- Customer 는 모든 Store 와 Menu 를 조회할 수 있습니다.
- Customer 는 Store 와 Menu 를 조회하기 위해 검색 기능이 필요합니다.

- Customer 는 자신의 Order 를 조회할 수 있습니다.
- Customer 는 Order 를 생성하기 위해 사용자 인증이 필요합니다.
- Customer 는 Order 를 생성하기 위해 결제를 진행해야 합니다.
- Customer 는 온라인과 오프라인에서 Order 를 생성할 수 있습니다.
- Customer 는 Order 를 생성하기 위해 주소지와 요청사항을 입력해야합니다.
- Customer 는 Order 를 수정, 취소 할 수 있습니다. 
  - Order를 수정, 취소하려면 생성 5분 이내에 요청해야합니다.

- Customer 는 Store 의 Review 를 조회할 수 있습니다.
- Customer 는 자신의 Order 에 대한 Review 를 생성할 수 있습니다.
  - Review 를 생성하기 위해서는 평점과 내용이 필요합니다.

# Owner

- Owner 는 Store를 등록할 수 있습니다.
  - Store 를 등록하기 위해서는 Manager 의 승인이 필요합니다.
  - Store 를 등록하기 위해서는 이름, 전화번호, 주소, 카테고리(한식) 정보가 필요합니다.
- Owner 는 Store 의 이름, 전화번호, 주소, 카테고리 정보를 수정할 수 있습니다. 
- Owner 는 Store 를 폐점할 수 있습니다.
  - Store 를 폐점하기 위해서는 Manager 의 승인이 필요합니다.

- Owner 는 Menu 를 생성, 수정, 삭제할 수 있습니다.
  - Menu 를 등록하기 위해서는 이름, 설명, 가격, 상태, 이미지, 옵션 정보가 필요합니다.

- Owner 는 자신의 Store 의 모든 Order 와 Review 를 조회할 수 있습니다.
  - Review 의 상태를 변경하려면 Manager 의 승인이 필요합니다.

# Manager

- Manager 는 Store 를 등록, 수정 할 수 있습니다.
- Manager 는 Owner 의 Store 등록 요청, 삭제 요청을 처리할 수 있습니다.
- Manager 는 Owner 의 Review 상태 변경 요청을 처리할 수 있습니다.

# Master

# Store
- Store 를 등록, 수정, 삭제하기 위해서는 Manager 의 승인이 필요합니다.
- Store 를 등록, 수정하기 위해서는 이름, 전화번호, 주소, 카테고리(한식), 지역 정보가 필요합니다.
  - Store 의 주소는 상세 주소를 뜻합니다. (지역 ≠ 주소)
- Store 는 모든 사용자가 조회할 수 있어야 합니다.

# Menu
- Menu 를 생성, 수정, 삭제하기 위해서는 Owner 의 권한이 필요합니다.
- Menu 를 등록, 수정하기 위해서는 이름, 설명, 가격, 재고 상태(숨김처리), 이미지, 옵션(메인, 사이드) 정보가 필요합니다.
- Menu 를 모든 사용자가 조회할 수 있어야 합니다.

# AI
- AI 요청 시 질문, 답변 값을 50자 이하로 설정이 필요합니다.
- AI 의 답변 값만 DB 에 저장합니다.

# Category
- Category 를 생성, 수정, 삭제하기 위해서는 Owner 또는 Manager 의 권한이 필요합니다.
- Category 를 생성, 수정하기 위해서는 이름(한식, 중식 -) 정보가 필요합니다.

# Region
- Region 을 생성, 수정, 삭제하기 위해서는 Owner 또는 Manager 의 권한이 필요합니다.
- Region 을 생성, 수정하기 위해서는 이름(종로구, 성동구 - ) 정보가 필요합니다.
  - Region 의 이름은 OO구 형식을 요구합니다.

# Order
- Order 를 생성하기 위해서는 사용자 인증이 필요합니다.
- Order 를 생성하기 위해서는 주소지와 요청사항을 필수로 입력해야합니다.
  - OrderDetail 에서는 주문 당시의 가격과 수량을 필수로 입력해야합니다.
- Order 를 취소하기 위해서 사용자는 5분 이내에 취소 해야합니다.
- Order 를 수정하기 위해 사용자는 5분 이내에 주소지를 수정해야합니다.
- Order 는 온라인 주문과 오프라인 주문을 모두 할 수 있어야 합니다.
- Order를 조회할 수 있어야 합니다.
  - 자신의 Order를 조회하기 위해서는 Customer 권한이 필요합니다.
  - Store의 모든 Order 를 조회하기 위해서는 Owner, Manager, Admin 권한이 필요합니다.

# Review
- Review 를 생성, 수정하기 위해서는 사용자 인증이 필요합니다.
  - Customer 는 자신의 주문에 대한 Review를 작성할 수 있습니다.
- Review 를 생성하기 위해서는 평점과 내용이 필요합니다.
  - 리뷰 500자 제한, 이미지 선택
- Review 를 조회할 수 있습니다.
  - Customer 는 Store 의 isPublic=true 인 Review 를 볼 수 있습니다.
  - Owner 는 Store 의 모든 Review 를 볼 수 있습니다.
- Review 의 isPublic 값을 변경하려면 Manager, Master 의 승인이 필요합니다.

# Payment