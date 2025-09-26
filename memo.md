
2025.09.23 에러 해결_-장소영
1. 원인1:상품 list에서 이미지 파일을 불러오지 못함
2. 해결:실제 파일경로와 jsp 요청 경로가 달라서 image_file을 못불러옴
3. 예시) 기존 파일 -> <img src="<%=cp%>/resources/images/uploads/${dto.image_file}" alt="상품 이미지"/>
	   수정 파일 -> <img src="<%=cp%>/resources/uploads/${dto.image_file}" alt="상품 이미지"/>
4. 상품 list 및 상세페이지 파일 경로 -> C:\sts-bundle\work\.metadata\.plugins\org.eclipse.wst.server.core\tmp0\wtpwebapps\fundee\resources\uploads

5. 원인2: 상품 이미지 파일과 상세 이미지 파일이 동일하게 나옴
6. 해결: article.jsp 부분에  dto.image_file -> dto.detail_imagefile로 변경
<c:when test="${not empty dto.detail_imagefile}">
 	<img src="<%=cp%>/resources/uploads/${dto.detail_imagefile}" alt="상품 대표 이미지">
</c:when>

7. 로그인 했을 때 관리자/일반 회원에 따라 상품등록,수정창 다르게 띄우기 두 가지 방법
두 가지 방법 비교
1)기존 창 복사/수정: 관리자용으로 만든 list.jsp와 article.jsp를 복사하여 일반 회원용으로 따로 만들고, 복사한 파일에서 등록, 수정, 삭제 기능을 삭제하는 방법

2)버튼 노출/숨김 기능 구현: 로그인한 사용자의 권한(관리자/일반 회원)에 따라 기존 list.jsp와 article.jsp 파일 내에서 특정 버튼(상품 등록, 수정, 삭제)을 보이거나 숨기는 방법

2번이 더 효율적임 -> 2번이 코드 중복이 최소화, 유지보수하기 쉬움, 확장성->vip등 세분화시 회원 등급에 따라 버튼 노출 조건을 추가하는 방식으로 확장

 2025.09.24 에러 해결_-장소영
1. 원인1:로그인 부분에서 주소 찾기 기능 추가 후 관리자로 로그인했을 때 상품창이 안떴음 
2. 해결:dto에 있는 변수명이 userName 이었으나 name으로 바뀌어서 관리자 name을 못찾아서 아래와 같이 수정
<span style="margin-left: 10px;">${sessionScope.loginUser.userName}님</span>
<span style="margin-left: 10px;">${sessionScope.loginUser.name}님</span>
3.진행 사항: 상품등록,수정창 스타일 적용 및 상품 목록 및 상세 페이지 창 css 적용

2025.09.25 진행사항_장소영
1. 현재까지 상품 목록창 상세페이지창,상품등록,수정창,삭제, 로그인을 회원/관리자에 따른 상품 창을 다르게 띄우기 까지 연결 성공,
-> + css 기능 추가: 상품이미지 클릭하면 상세 페이지로 넘어감, 상세페이지 이미지 레이아웃 고정, list,article창, 하단 footer추가

6. index.jsp 에 실시간 급상승 펀딩 이미지띄움
-> 기존 코딩에서 const img_location = dto.image_file.substr(19); 이부분 삭제
-> 삭제한 이유는 이미지를 업로드할때 파일명 이름 길이가 제한되어 올라가지 못함
-> <img src="`+cp+`/resources/images/`+ img_location +`" class="main-rcm-img"  
            			onclick="openProductDetail(`+dto.posts_num+`)"/>
-> 이 코딩에서 경로 변경  /images/ -> /uploads/ 로 변경 후 이미지 창 띄어짐           			

25.09.26 진행사항 및 에러 해결
1. index.jsp 창 지금,참여해야할 펀딩 이미지 띄움
1) 원인: 지금,참여해야할 펀딩 이미지를 불러오지 못함
2) 이유: url 충돌로 인해 이미지를 불러오지 못함
postscontroller에 List<PostsDTO> getRecommendedProducts() 메소드를 추가하였는데,  
homeController에서 index 주소로 가는 메소드가 있어 postscontroller와 homeController에 
index 주소창으로 넘어가는 url이 충돌남
@RequestMapping(value = "/", method = RequestMethod.GET)
	public String home(HttpServletRequest req, HttpServletResponse resp) throws Exception {	
	return "index";
	}
3) 해결: 	postscontroller 메소드를 지우고 homeController안 메소드에 recommendedProducts를 가져오는 메소드를 추가함
 		// 이 부분에 아래 코드를 추가하여 추천 상품 목록을 추가함
	    List<PostsDTO> recommendedProducts = postsDAO.getRecommendedProducts();
	    req.setAttribute("recommendedProducts", recommendedProducts);
	

	   