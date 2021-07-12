# TODO
## 2021/4/19 - 2021/4/26
### ddjddd
* 00.04.00, 00.04.06, 00.04.07, 00.04.08 완료
* 전반적인 '정보공유' UI 완료
### choibo
* 00.01.07 자동완성 기능, 검색결과
* 00.01.08, 00.01.09 완료
### mcdaniel13
* Selected CardView Yellow BorderLine 개발 완료 (00.02.02)
* Page Loading 완료 (00.02.02)
* 00.02.21 완료
## 2021/4/26 - 2021/5/3
### ddjddd
* AppBar 통합
* MyPage 시작
### choibo
* 00.01.09 완료
* Home Main에서 YrkListView variable 삭제 및 수정
### mcdaniel13
* 00.02.21 완료 (사진 로드) 
* 00.02.27 시작
## 2021/5/3 - 2021/5/10
### ddjddd
* 마이페이지 완료
### choibo
* 홈 전체적으로 reformatting & upgrade
### mcdaniel13
* Post & PostCreate 완료
## 2021/5/10 - 2021/5/17
### ddjddd
* 마이페이지 완료
* UI 세세한 이미지 확인 (Padding, 사이즈 (화면 사이즈에 따른 크키 조정 등))  
### choibo
* 홈/서치 완료
* Data - json (Post, ListItem, Comment, etc), Navigator (RootPageItem, SubPageItem, etc) 및 Navigator 4개, REST API Front logic
### mcdaniel13
* Find 진행
## 2021/5/24 - 2021/5/31
### ddjddd
* Navigator 정리 
  * SubPageItem RootPageItem 합칠수 있는지?
  * 공통부분만 onPushNavigator로 관리
  * 페이지 자체에서 Navigator.push 및 Navigator.pop으로 페이지 관리
  * 참고 - PostFacilityReview 관련 코드 
* UI 세세한 이미지 확인 (Padding, 사이즈 (화면 사이즈에 따른 크키 조정 등))  
* (추가) Image Cropping Widget 개발
### choibo
* 홈 Block, Model 예제 코드
* API 설계
* RequestContext, Rest API Post Body 구조 설계
* (추가) Flutter Firebase Setting
* (추가) iOS Naver Map/ Gallery GridView 동작 확인
  * Gallery GridView: No windows have a root view controller, cannot save application state
### mcdaniel13
* UI 수정 및 추가된 부분 수정
* Front-end 공통 logical method interface 분리 (ex) loadfromAsset, reload, update)
  * Back-end가 어느정도 개발이 된 후 진행
* (추가) Firebase 사용법 검토
* (추가) 프로필 사진 변경 로직 구현
## 2021/5/31 - 2021/6/7
### ddjddd
* Navigator 정리 
  * SubPage, RootPage, PageItem 삭제 및 Navigator 통합
* Image Cropper 개발
* Geolocator 개발
### choibo
* home refresh
* screen: stateful > state
  * setblock, initBlock, updateBlock
* subpage item -> block type으로 대체~~
* iOS Gallery GridView 동작 확인
* Android Firbase set up
* Home Model & Block 적용
### mcdaniel13
* Board Model & Block 적용
* Find Model & Block 적용
## 2021/6/30 - 2021/7/5
### ddjddd
* post, postCreate
  * model/block 구조 만들기
### choibo
* 커뮤니티
### mcdaniel13
* navigator, appbar, bottomNavi, floating action btn
### block/model
```
"status": "200",
    "message": "success",
    "type": "BoardMain",
    "title": "게시판",
    "body": [
      {
        "@type": "appbar",
        "blocks": [
          {
            "@type": "appbarnormal",
            "items": [
              {
                "@category": "community",
                "title": "커뮤니티",
                "search": "true",
                "noti": "true"
              }
            ]
          },
```
## 2021/7/5 - 2021/7/12
### ddjddd
* post, postCreate
  * model/block 구조 만들기 finish
### choibo
* 커뮤니티 finish
### mcdaniel13
* navigator, appbar, bottomNavi, floating action btn finish
## 2021/7/5 - 2021/7/12
### ddjddd
* frontend REST API call example implementation
  * post & postCreate models
  * community models
### choibo
* flutter community refresh indicator with tabbarview implemetation
* reformat flutter package 
  * remove v2 dart classes
  * reformat directories 
### mcdaniel13
* django backend server example implemetation
  * django with noSql