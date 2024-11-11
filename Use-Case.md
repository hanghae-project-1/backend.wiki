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
